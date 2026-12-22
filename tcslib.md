---
layout: page
title: TCSlib
permalink: /projects/tcslib/
sidebar: true
order: 4
---

[TCSlib](https://shilun-allan-li.github.io/tcslib/) is an open-source library of definitions and proofs in theoretical computer science. We use [Lean 4](https://lean-lang.org/) and [Mathlib](https://leanprover-community.github.io/mathlib4_docs/) to formalize mathematical arguments and check them by computer.

I co-lead the project with Prof. [Venkatesan Guruswami](https://people.eecs.berkeley.edu/~venkatg/) through UC Berkeley's [Undergraduate Research Apprentice Program](https://urap.berkeley.edu/), working alongside undergraduate researchers.

[Browse theorems](https://shilun-allan-li.github.io/tcslib/theorems/) · [Read the blueprint](https://shilun-allan-li.github.io/tcslib/blueprint/) · [View on GitHub](https://github.com/Shilun-Allan-Li/tcslib)

## Selected formalizations

- **Boolean and Gaussian analysis** — The invariance principle and Majority Is Stablest connect the behavior of functions on the Boolean cube to their Gaussian counterparts.
- **Approximation algorithms** — The Goemans–Williamson algorithm for Max-Cut uses Gaussian rounding to turn a semidefinite solution into a cut with a guaranteed expected value.
- **Complexity theory** — Our work on Arora and Barak's textbook covers the deterministic time hierarchy theorem, PSPACE-completeness of TQBF, and NL = coNL.

The library also covers error-correcting codes, including the MacWilliams identity and bounds for quantum codes, as well as cryptography, information theory, and universal hashing.

## Autoformalization

The [autoformalization dataset](https://shilun-allan-li.github.io/tcslib/dataset/) pairs informal mathematical statements and proofs with their Lean counterparts. Each entry records dependencies and sources so readers can trace results back to TCSlib and other contributing projects.

Our tools include **Proofmatch**, which connects informal arguments to Lean declarations, and **Have-to-Lemma**, which extracts reusable lemmas from proofs and checks the revised proofs in Lean.

[Visit TCSlib →](https://shilun-allan-li.github.io/tcslib/){:.btn.btn-primary}
