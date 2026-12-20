---
title: "Unpacking an Archive Is a Filesystem Write"
date: "2026-12-20"
updated: "2026-12-20"
slug: "unpacking-an-archive-is-a-filesystem-write"
description: "An archive entry name is an instruction for creating a filesystem tree. Treat extraction as a bounded write operation, not a convenience step after upload."
summary: "A ZIP or tar file does not merely contain bytes: it carries names, link types, and expansion costs that an extractor may turn into filesystem effects. Validate the whole manifest, enforce containment and resource budgets, and move only reviewed outputs into the next stage."
tags: [security, developer tooling, software engineering, APIs]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/unpacking-an-archive-is-a-filesystem-write/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

A team accepts a ZIP of customer documents, writes it to temporary storage, and calls `extractAll()` before an import job scans the files. It looks like parsing. It is actually a batch of filesystem writes whose paths, object types, and eventual byte count came from an untrusted archive.

An entry named `../../config/worker.yml` can escape the intended directory if the extractor joins it carelessly. A link entry can make a later, harmless-looking path write somewhere else. A small compressed upload can expand beyond the worker's disk or memory budget. These are separate failure modes, so one check for `..` is not an archive-extraction design.

Treat extraction as a controlled materialization step: inspect a manifest first, reject unsupported entry kinds and unsafe names, reserve explicit file/count/expanded-size budgets, extract into an isolated fresh directory, and promote only the files the next stage is allowed to consume.

## A name inside the archive is an instruction

The July post [The File Name Is Not the File Type](https://my-slops.github.io/Blog/posts/2026/07/the-file-name-is-not-the-file-type/) concerns a client-supplied upload name and the type of its bytes. Archives add another question. They contain *many* names, often with directory structure and metadata that an extraction library may interpret.

Consider this simplified worker:

```ts
for (const entry of archive.entries()) {
  await writeFile(path.join(destination, entry.name), await entry.bytes());
}
```

The archive controls `entry.name`. On a Unix-like host, `path.join(destination, "../../config/worker.yml")` does not keep the result under `destination`. An absolute path is another escape. Windows introduces additional path forms that a Unix-only test may never exercise.

This is the archive form of path traversal, often called Zip Slip. OWASP's current path-traversal guidance explicitly calls out archive entries with parent-directory or absolute paths, and recommends checking every entry's final containment before writing it. [OWASP Path Traversal Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Path_Traversal_Prevention_Cheat_Sheet.html)

The important model is not “sanitize a filename.” It is “do not grant this artifact authority to select a filesystem target.” Extraction is a translation from an archive namespace into a real filesystem namespace. The destination policy has to own that translation.

## Validate the manifest before allocating the tree

Read entry metadata before opening output files. The exact API differs among ZIP, tar, and language libraries, but the policy is stable. For each archive, decide in advance:

| Property | A conservative default |
| --- | --- |
| Entry name | Relative, normalized, non-empty, and contained in the extraction root |
| Entry kind | Regular files and directories only unless the product has a reviewed need for others |
| Link entries | Reject symbolic and hard links |
| File count | A finite product limit, including directories if the library exposes them |
| Per-file and total expanded bytes | Explicit limits enforced while streaming, not only from metadata |
| Compression/encryption method | Allow only what the chosen parser supports and the product accepts |
| Duplicate or colliding paths | Reject rather than let archive order decide which content wins |

The last two rows are easy to underestimate. A header may report an expanded size, but the extraction loop must still stop a stream that crosses the budget. A limit based only on compressed upload size is not a limit on the resources the worker will spend after expansion. OWASP's file-upload guidance specifically notes that, when an application extracts an archive, size limits need to account for decompressed content. [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

Do not silently rewrite unsafe names into safe-looking ones. Mapping `../../invoice.pdf` to `invoice.pdf` feels forgiving, but it can create collisions and makes the import's meaning depend on extractor policy that the sender never saw. Rejection gives the producer a clear contract and leaves an audit trail.

## A lexical check is necessary, not sufficient

A containment check should operate on the resolved destination path, not only on a string search for `..`. The following is pseudocode; a production implementation must use the path and file-descriptor safety primitives of its own runtime.

```ts
function outputPath(root: string, archiveName: string): string {
  if (archiveName.includes("\\0") || isAbsoluteOnAnyTarget(archiveName)) {
    throw new Error("archive entry has an absolute or NUL-containing name");
  }

  const candidate = resolve(root, archiveName);
  const prefix = root.endsWith(separator) ? root : root + separator;

  if (!candidate.startsWith(prefix)) {
    throw new Error("archive entry escapes extraction root");
  }
  return candidate;
}
```

The check must be applied to every entry, after normalizing according to the platform that will receive the write. Prefix comparisons also need separator awareness: `/work/outside` starts with `/work/out`, but is not inside it.

Even a correct lexical test does not solve links or races. Suppose an archive is allowed to create `reports` as a symbolic link to another directory, then later contains `reports/quarterly.csv`. A path that originally appeared beneath the root can be redirected when the write follows the link. Existing writable directories can create a similar time-of-check/time-of-use problem if another process can replace a component between validation and file creation.

That is why a robust design does more than call `resolve`. Create a fresh, access-restricted extraction directory that untrusted processes cannot modify; reject link and special-file entries; use the platform's no-follow/descriptor-relative APIs when they are available; and run extraction with the least filesystem authority possible. If the library exposes a safe-extraction mode, enable it—but verify precisely what it rejects. Go's standard `archive/zip`, for example, can report an insecure-path error for non-local names or backslashes when its relevant runtime setting is enabled; that is useful detection, not a complete application policy. [Go `archive/zip` documentation](https://pkg.go.dev/archive/zip)

## Separate extraction from consumption

The process that makes archive members visible should not automatically give them the authority to become application inputs, web assets, or executable jobs.

An import pipeline can use two boundaries:

```text
untrusted archive
  -> inspect manifest and reserve budgets
  -> isolated extraction workspace
  -> validate each allowed file as data for this import
  -> promote selected outputs under server-chosen names
  -> importer / previewer / downstream processor
```

This keeps a malformed or unwanted member from being “accepted” merely because it was physically extracted. If a product accepts only CSV reports, an extracted `install.sh`, `.env`, or second nested archive has no reason to be promoted. The importer should enumerate the reviewed workspace, classify each candidate by the format it expects, and write accepted records to a server-owned location. Do not serve the workspace as a download directory or place it on an executable search path.

The boundary also makes cleanup simpler. Give each archive a unique workspace and delete that specific workspace when the operation reaches a terminal state. A generic shared `tmp/extract` directory turns stale files, collisions, and cleanup failures into cross-request behavior.

## Make resource limits part of the request contract

Archive handling has at least three resource dimensions that ordinary upload middleware often conflates:

1. **Input bytes:** how much compressed data the service will accept from the client.
2. **Manifest complexity:** number of members, path depth, name length, and metadata the service will inspect.
3. **Materialized bytes:** how much data the extractor may write and the downstream parser may read.

Set independent budgets for each. A 50 MiB upload limit does not answer how many entries are allowed, how much disk a 50 MiB archive can require, or how long decompression may take. Count actual bytes while copying each regular file, and reserve from a total budget before the next copy begins. Put a deadline and a cancellation path around the job as well; an archive worker that cannot stop is another way an inexpensive request occupies scarce capacity.

The appropriate numbers are product decisions. A service importing five CSVs might allow 10 files and 100 MiB expanded. A source-code ingestion pipeline may need far more files but should still declare a maximum, isolate parsing, and avoid recursively unpacking arbitrary nested archives by default. The policy should appear in user-facing errors and operational metrics, not exist only as a memory-size accident in a library call.

## Test the policy as a write policy

Happy-path archives are not enough. Build a small adversarial corpus and run it through the deployed extractor, including its container, mounted volumes, and cleanup job:

```text
../escape.txt
/absolute/path.txt
dir/../../escape.txt
two entries with the same normalized destination
case-colliding names when the target filesystem is case-insensitive
a symbolic-link entry followed by a nested file entry
too many entries
one entry and a total payload that exceed their expanded-byte budgets
an unexpected regular file type and a nested archive
```

For each archive, assert more than an error message. Assert that nothing was written outside the dedicated root, no links or special files exist in the workspace, disk and time budgets are respected, the operation reports the rejected entry or limit, and a retry starts from a new empty workspace. If a safety control cannot be tested against the actual extraction library, it is not yet a reliable control.

## Trade-offs

Some products genuinely need archives with symlinks, permissions, or source-tree layouts. A package manager, backup restore tool, or build system cannot simply reject every non-regular entry. Those products need a narrower, format-aware policy and usually a stronger sandbox than a document importer. “Support tar files” is not a sufficient requirement; decide which metadata semantics the product intends to honor.

For a small internal tool that accepts a handful of trusted exports, a full sandbox may be disproportionate. It still needs path containment, quotas, and a unique workspace, because trust can change when the tool is reused or automated. Conversely, a disposable container is valuable isolation but not a substitute for limits: it can still exhaust its own disk, CPU quota, or shared backing storage.

The goal is not to make archives unusable. It is to make the files they create deliberate. The same archive can be a convenient batch format when its manifest is treated as untrusted input and a dangerous capability when it is treated as a directory tree the sender is entitled to materialize.

## References

- OWASP, [Path Traversal Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Path_Traversal_Prevention_Cheat_Sheet.html)
- OWASP, [File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- Go Project, [`archive/zip` package documentation](https://pkg.go.dev/archive/zip)
- This repository, [The File Name Is Not the File Type](https://my-slops.github.io/Blog/posts/2026/07/the-file-name-is-not-the-file-type/)

## Final Take

An archive is not merely a compressed blob of files. It is an untrusted proposal for a filesystem tree and a request to spend resources creating it. Review that proposal before writing anything: own the destination mapping, reject entries whose semantics you do not support, bound the work, and promote only validated outputs. That is the difference between parsing an upload and letting an upload author your disk.

## Changelog

- 2026-12-20: Initial publish.
