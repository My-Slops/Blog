---
title: "What Does a Passing Property Test Actually Prove?"
date: "2026-12-24"
updated: "2026-12-24"
slug: "what-a-passing-property-test-does-not-prove"
description: "Generated inputs are useful only when the property distinguishes correct results from plausible wrong ones. Build stronger tests by combining independent properties and concrete examples."
summary: "A property-based test samples inputs, but its assertions define what it can detect. Use sorting to see why order, preservation, and independent examples answer different questions, and why a green run is not a proof."
tags: [testing, developer tooling, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/what-a-passing-property-test-does-not-prove/"
license: "MIT"
audience: "general"
reading_time: "6 min"
---

## TL;DR

A test can generate thousands of inputs and still accept an implementation that always returns an empty list. The generator decides what the test tries; the assertion decides what counts as wrong. Spend at least as much attention on the second part.

For a sorting function, ascending order alone is insufficient: `[]` is ordered. Preservation alone is insufficient: returning the input unchanged preserves every element. Combine independent obligations, keep a few examples with known answers, and be precise about the input domain. A passing run is evidence about the cases sampled and properties asserted, not proof of the entire specification.

## The sorted list that lost its contents

Imagine a function `sort_items` that promises to return the input integers in ascending order, retaining duplicates. A first property might be:

```python
def is_ordered(xs):
    return all(a <= b for a, b in zip(xs, xs[1:]))

assert is_ordered(sort_items(values))
```

An implementation that returns `[]` for every input passes that check. So does one that sorts the values and silently removes duplicates. Increasing the number of generated lists does not help: those results satisfy the assertion for *every* input.

Add a separate obligation: the output must contain the same values with the same multiplicities. The following example uses [Hypothesis](https://hypothesis.readthedocs.io/en/latest/tutorial/introduction.html) and Python's `Counter` for integer lists. `sort_items` is the function under test, imported from the application.

```python
from collections import Counter

from hypothesis import example, given, strategies as st
from my_sort import sort_items


@example(values=[2, 1, 2])
@given(values=st.lists(st.integers()))
def test_sort_contract(values):
    original = values.copy()
    result = sort_items(values)

    assert all(a <= b for a, b in zip(result, result[1:]))
    assert Counter(result) == Counter(original)
```

The copy matters if `sort_items` mutates its argument: comparing the result to the argument *after* the call could compare the output to itself. This test permits mutation; if the API promises not to mutate its input, assert `values == original` separately. `Counter` works for this chosen domain of hashable integers. A different element type or comparison rule needs an appropriate preservation check.

The order and multiset assertions cover each other's obvious blind spots. Neither is a full specification for every sorting API. This one says nothing about stability for records with equal keys, a custom comparator, error behavior, performance, or memory usage. Add those only when the contract requires them. For a stable sort, generate records with a key and an original position, then check that records with equal keys retain their relative order. A list of bare integers cannot expose that particular bug.

## The input domain is part of the claim

The strategy above deliberately generates integer lists. If production accepts floating-point values, strings under locale-specific collation, or records with missing keys, the green result does not say how those values behave. Even an exhaustive test over all small integer lists would establish only the stated properties in that bounded domain.

Constraints can also erase the interesting case. Suppose a deduplication function is meant to handle repeated IDs. A generator restricted to unique IDs makes its preservation assertions much less useful. Instead, construct inputs that include duplicates, including adjacent and non-adjacent copies, as well as empty and singleton cases. Avoid assuming that a particular random run will hit every shape you care about; add explicit examples for important boundaries.

When a precondition is real, express it honestly. Hypothesis supports strategies, filters, and `assume()` for this purpose. Its [strategy documentation](https://hypothesis.readthedocs.io/en/latest/tutorial/adapting-strategies.html) also explains a subtle trap: an early `return` counts as a passing example even though the assertion did not run, while `assume()` tells Hypothesis to reject that example. Excessive filtering can make generation inefficient, so directly constructing valid inputs is often clearer. Do not filter out a failure just because it is inconvenient; first decide whether the input is actually outside the supported contract.

## Independent checks catch shared mistakes

Round trips are attractive properties:

```text
decode(encode(value)) == value
```

They can reveal data loss and are often worth testing. But an encoder and decoder can agree on the same wrong wire format. If both reverse a field that the published format says must remain in order, the round trip can pass while another implementation rejects or misinterprets the result.

Use a few independently specified examples alongside the round trip: a known value with its expected encoded bytes, and a known encoded message with its expected decoded value. For a public format, use authoritative fixtures where available; for a private format, write and review the bytes as part of the contract. An independent implementation can be another useful comparison, provided both implementations are supposed to implement the same version and options. Agreement is evidence, not a guarantee that neither has the same defect.

This distinction extends the earlier argument to [test the invariant, not the happy path](https://my-slops.github.io/Blog/posts/2026/09/test-the-invariant-not-the-happy-path/). An invariant gives generated testing a direction; independent examples and complementary properties help establish that the invariant is strong enough to distinguish the behavior users actually need.

## A failure is a starting point, not a verdict

Hypothesis attempts to simplify a failing generated case so that it is easier to understand. The resulting example is a useful counterexample to the assertion under the current test conditions; it is not necessarily the globally smallest possible failure, and it does not by itself say whether the application, test, or environment is wrong.

Reproduce it, inspect the input and expected contract, and fix the appropriate side. If the case represents a product requirement, preserve it as a readable regression example. Hypothesis can replay failures from its local example database, but its [replay documentation](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html) also supports explicit `@example` cases. A checked-in example makes a significant regression visible to other machines and reviewers without depending on a local cache.

For tests involving clocks, networks, or shared mutable state, first make the outcome reproducible enough for repeated execution. Generated input alone does not control scheduling or external systems. A focused concurrency or integration test may be a better place to establish those properties.

## Trade-offs

A property test costs more to design than a single example, and a broad or expensive generator can slow feedback. Some requirements are clearest as examples: an invoice's expected tax amount, a published protocol vector, or a specific error message. Keep those. Generated cases are especially useful when a compact rule covers many inputs and failures are reproducible.

The practical review question is simple: **name a wrong implementation that would pass this test**. If it is plausible, add an independent obligation or example that excludes it. If it is outside the contract, document that boundary instead of claiming the test covers it.

## References

- Hypothesis, [Introduction to Hypothesis](https://hypothesis.readthedocs.io/en/latest/tutorial/introduction.html)
- Hypothesis, [Adapting strategies](https://hypothesis.readthedocs.io/en/latest/tutorial/adapting-strategies.html)
- Hypothesis, [Replaying failed tests](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html)
- This blog, [Test the Invariant, Not the Happy Path](https://my-slops.github.io/Blog/posts/2026/09/test-the-invariant-not-the-happy-path/)

## Final Take

A generator finds inputs you did not think to write down. It cannot tell whether your assertion is too weak. Design the properties so that plausible wrong implementations fail, then use concrete examples to anchor behavior that relationships alone cannot specify.

## Changelog

- 2026-12-24: Initial publication.
