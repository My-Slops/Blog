---
title: "Rotating a Key Does Not Rotate Your Data"
date: "2026-12-22"
updated: "2026-12-22"
created_at: "2026-12-22T10:00:00-05:00"
published_at: "2026-12-22T10:00:00-05:00"
scheduled_at: "2026-12-22T10:00:00-05:00"
slug: "rotating-a-key-does-not-rotate-your-data"
description: "A successful encryption-key rotation often changes only future encryption. If old ciphertext, wrapped data keys, replicas, or backups still depend on the prior version, retirement is a migration and recovery problem—not a scheduler result."
summary: "Treat an encryption-key rotation as two separate jobs: select the version for new writes, then account for every old ciphertext dependency before retiring old key material. A green rotation event does not prove either that stored data was re-encrypted or that old data remains recoverable."
tags: [security, data modeling, reliability, operations, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/rotating-a-key-does-not-rotate-your-data/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

An encryption-key rotation often has a deliberately modest immediate effect: a new key version becomes the one used for future encryption, while old versions remain available to decrypt old ciphertext. That preserves availability, but it means a dashboard event saying `rotation_succeeded` says almost nothing about the data already in databases, object storage, queues, replicas, and backups.

Treat rotation as two different jobs:

1. **Forward protection:** decide which key version protects newly written data.
2. **Historical disposition:** identify every retained ciphertext that depends on an old version, then intentionally retain, re-encrypt, expire, or destroy it according to the reason for rotation.

Do not retire old key material merely because a new version is primary. Retire it only when the remaining ciphertext inventory and the recovery promise make that safe.

## The scheduler changed a default, not necessarily the estate

Consider a customer record encrypted with a locally generated data-encryption key (DEK). The application stores three things together:

```text
ciphertext
wrapped DEK
key-encryption-key reference and version
```

The DEK encrypts the record; a key-encryption key (KEK) in a key-management service wraps that DEK. This is a common envelope-encryption arrangement. Google Cloud's documentation describes the same shape: encrypt the data with a DEK, wrap the DEK with a KEK, and retain the encrypted data with the wrapped DEK. [Google Cloud: Envelope encryption](https://cloud.google.com/kms/docs/envelope-encryption)

At 09:00, a rotation makes version `v7` of the KEK primary. A write at 09:01 can create a fresh DEK and wrap it with `v7`. The customer records written yesterday still contain DEKs wrapped by `v6`. Nothing about changing the primary version changes those existing bytes.

That behavior is normal, not evidence that the key manager failed. Google Cloud states directly that rotating a key does not automatically re-encrypt data protected by earlier versions. Old versions remain usable until they are deliberately disabled or destroyed. [Google Cloud: Key rotation](https://cloud.google.com/kms/docs/key-rotation)

Even the word *rotation* can hide material differences. AWS KMS automatic rotation changes backing key material for future encryption while transparently selecting the historical material needed to decrypt existing ciphertext; it does not re-encrypt protected data or rotate generated data keys. [AWS KMS: Rotate keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) For a cloud service that uses a customer-managed key, the service may re-wrap old DEKs, use the new version only for future data, or keep using the original version depending on that service and resource type. [Google Cloud: CMEK key rotation](https://cloud.google.com/kms/docs/cmek-rotation)

So “we rotate our keys every 90 days” is not a complete security property. Ask the operational question hidden behind it: **which ciphertext can still be decrypted by each old key version, and is that acceptable?**

## Why the reason for rotation changes the plan

A scheduled rotation and a suspected key compromise should not automatically produce the same runbook.

For a routine cryptoperiod policy, retaining older material to serve historical records may be the intended design. The system is trying to limit the material used for *new* encryption while preserving normal reads and restores. AWS KMS, for example, retains prior material for decryption within the same logical KMS key, which makes application migration unnecessary but also means the old protected data remains readable through that key. [AWS KMS: Rotate keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)

For a suspected compromise, leaving sensitive ciphertext dependent on the exposed material may defeat the objective. The work may need to include re-encrypting active data, handling copies, changing access policy, investigating what the attacker could have read, and deciding whether old backups can remain recoverable. Google Cloud's re-encryption guidance makes this ordering explicit: rotate, use the old version to decrypt, re-encrypt with the new primary version, and only then disable or schedule destruction of the old version. [Google Cloud: Re-encrypting data](https://cloud.google.com/kms/docs/re-encrypt-data)

Neither response is universally right. Some systems cannot afford to re-encrypt a petabyte before the next business day. Some legal or recovery requirements make an old backup necessary. The mistake is treating a rotation timestamp as if it chose between those constraints.

## A key version needs a ciphertext inventory

The useful unit of planning is not just a key record. It is the relationship between a key version and the ciphertext that still needs it.

For each encryption boundary, make the relationship inspectable:

| Store or flow | What to record | Why it matters |
| --- | --- | --- |
| Primary application data | Ciphertext format, key/version or wrapped-DEK reference, creation time | Selects an exact migration set instead of guessing from a deployment date. |
| Object storage and derived files | Object generation/version and encryption metadata | An overwritten object name can hide an older encrypted version. |
| Queues and dead-letter stores | Encryption boundary, retention, replay policy | An old message can become unreadable only when someone tries to replay it. |
| Replicas, exports, analytics copies | Copy identity, owner, and freshness | Re-encrypting the primary does not update an independent copy. |
| Backups | Backup point, encryption dependency, restoration path | Destroying an old version can convert a recoverable incident into permanent data loss. |

The exact schema is provider-specific. It may be an explicit `key_version` column, a wrapped-DEK header, object metadata, or an inventory API from a storage service. What matters is that a retirement decision has evidence. “Most data should have been rewritten by now” is not evidence when a cold partition, attachment, or backup becomes important three months later.

If the storage format cannot identify its decrypting version directly, create a bounded migration register rather than inferring it from wall-clock time. For example:

```text
migration batch: 2026-q4-customer-records
selection rule:  encrypted_at < rotation_cutover AND key_version = v6
source snapshot: customer-records@2026-12-22T14:00:00Z
completed:       8,420,991 / 8,421,013
exceptions:      22 records held for legal review
verification:    decrypt-and-authenticate sample plus count by version
```

This is not ceremony. It answers questions an incident reviewer will otherwise have to reconstruct from logs: which records were in scope, which were not, and why the old version is still enabled.

## Re-encryption is a data migration with cryptographic failure modes

It is tempting to write a job that reads a row, decrypts it, encrypts it with the new key, and overwrites the row. That is the happy path, but it leaves several decisions implicit:

```text
read immutable record version N
  -> decrypt and authenticate with its recorded old key reference
  -> encrypt with the chosen current version
  -> write replacement with a new ciphertext/version marker
  -> commit only if the record is still version N
```

The compare-and-swap condition matters when the record can change while the migration runs. Without it, a background re-encryptor can overwrite a legitimate newer update with an older plaintext snapshot. The data migration rules still apply even though the application-visible value is intended to remain identical.

Keep the new ciphertext's metadata together with the bytes needed to decrypt it: algorithm or format version, nonce/IV as applicable, authentication tag, wrapped-DEK reference, and key identifier/version when the design exposes one. Do not rely on a currently configured default to interpret historical ciphertext. Defaults change; stored data outlives them.

Treat authentication failures as data-integrity events, not rows to skip quietly. A migration that reports 99.99% success but silently drops records it cannot authenticate may make the dashboard look safe while permanently reducing recoverability. Quarantine failures with bounded identifying metadata, halt if the error rate exceeds a predeclared threshold, and retain an auditable record of which ciphertext was not migrated.

The same care applies to re-wrapping a DEK versus re-encrypting bulk data. Re-wrapping an existing DEK with a new KEK can be much cheaper because the large ciphertext need not move. It can be a sound design when the goal is to remove dependence on the old KEK. It does **not** change the cryptoperiod or exposure history of the DEK itself. Be explicit about which layer is being rotated and what threat it addresses.

## Backups are not an exception to the retirement decision

Backups create the hardest tension. They are precisely the old data you may need when current systems are unavailable, yet they can keep an old decryption dependency alive long after primary data has moved.

There are only a few honest options:

- Preserve the old key material, with access controls and an explicit end date, so a permitted backup can still be restored.
- Re-encrypt or recreate backup artifacts under a new dependency, then verify a restore through the new key path.
- Declare the older backup unrecoverable and remove it under an approved retention and incident policy.

The first option is often right for a scheduled rotation. The third may be necessary after a severe compromise, but it is a data-loss decision, not routine key hygiene. Google Cloud warns that destroying a key version still in use can cause permanent loss, and requires confirming that the version is no longer needed before destruction. [Google Cloud: Key rotation](https://cloud.google.com/kms/docs/key-rotation)

This is why an encrypted-backup test must include the decryption path. A restore exercise that reads a backup only while an old key happens to remain enabled does not prove the planned post-retirement state. [The Backup Dashboard Is Missing the Recovery Test](https://my-slops.github.io/Blog/posts/2026/12/the-backup-dashboard-is-missing-the-recovery-test/) covers the broader recovery distinction: an artifact is not usable recovery until it has been restored and checked through the promised application boundary.

## Define a retirement proof before you disable anything

Do not make “last key rotation date” the completion metric. For every old version, define a completion claim you can test:

```text
Old key version v6 is not required by:
  - live primary data in the retained scope
  - replicas, exports, and retained object versions
  - recoverable queues and dead-letter messages
  - backups within the declared recovery window
  - an approved legal-hold or archival exception

and a controlled restoration/decryption check passes without v6.
```

That proof can be partial by design. An archive with a seven-year legal hold might intentionally remain on an old version, with that version held in a restricted processing-only state. NIST's key-management guidance distinguishes a key's ability to protect new data from its ability to process existing protected data; the lifecycle need not be a single on/off switch. [NIST SP 800-57 Part 1 Rev. 5](https://doi.org/10.6028/NIST.SP.800-57pt1r5)

The important thing is that the exception is named. A version retained for a specific recovery or retention purpose is very different from a version that was forgotten because nobody knew which data needed it.

Test the plan in the direction failure will take:

```text
Given: an object, row, message, and backup created before the cutover
When: the current key version is used for all new writes
Then: each old item has an intentional disposition and an observable version dependency

Given: the old-version migration claims completion
When: the old version is blocked in an isolated recovery exercise
Then: current production-scope data and the promised restore path still work

Given: an approved archival exception still requires the old version
When: an ordinary application identity attempts decryption
Then: access is denied; only the documented recovery path may use it
```

The final test prevents a common half-success: reducing access in a policy document while leaving broad production roles able to decrypt every historical record anyway.

## Trade-offs

Version inventories, migration jobs, and key-path restore drills add cost. Re-encrypting large data sets can consume I/O and KMS quota. Re-wrapping may be cheaper but may not satisfy a requirement to rotate lower-level data keys or to respond to an actual compromise. Keeping legacy material for backups preserves availability while extending the window in which a compromise could matter.

For low-risk data with a managed service whose documented rotation behavior meets the threat model, automatic rotation plus a tested restore path can be enough. Do not build a custom encryption migration system merely because a provider exposes a rotation button.

But for data whose confidentiality depends on being able to retire an old version—tenant secrets, regulated records, customer-managed encryption boundaries, or a compromised key—the migration is the work. The rotation event is only its starting gun.

## References

- Google Cloud, [Envelope encryption](https://cloud.google.com/kms/docs/envelope-encryption)
- Google Cloud, [Key rotation](https://cloud.google.com/kms/docs/key-rotation)
- Google Cloud, [Re-encrypting data](https://cloud.google.com/kms/docs/re-encrypt-data)
- Google Cloud, [CMEK key rotation](https://cloud.google.com/kms/docs/cmek-rotation)
- AWS Key Management Service, [Rotate keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- NIST, [SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://doi.org/10.6028/NIST.SP.800-57pt1r5)
- This repository, [The Backup Dashboard Is Missing the Recovery Test](https://my-slops.github.io/Blog/posts/2026/12/the-backup-dashboard-is-missing-the-recovery-test/)

## Final Take

New encryption needs a current key. Old ciphertext needs an explicit fate.

Keep those as separate operational facts. Rotate the default for future writes, inventory the data that still relies on prior versions, and prove the recovery path you intend to preserve. Only then does disabling an old key become a security decision instead of an irreversible guess.

## Changelog

- 2026-12-22: Initial publication.
