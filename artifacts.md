---
layout: page
title: ArtIFacts
permalink: /artifacts/
---

Public research artifacts from the [Causality Lab]({{ "/members/" | relative_url }}), including **AI-assisted** work in formalization and implementation.

## Formalization & Software

### [Open Causal Science](https://github.com/snu-causality-lab/open-causal-science)

Open Causal Science is a Lean 4 library of definitions, proofs, and worked examples in causal inference and causal discovery. Its paper records connect statements in the literature to the corresponding Lean results and document the source version and assumptions. Readers can reproduce a check and see whether it covers a general theorem or a particular example.

### [Causal Graph Algorithms](https://github.com/snu-causality-lab/cga)

Causal Graph Algorithms is a Python library for causal discovery and inference. It provides routines for checking graphical separation, learning graph structure, finding adjustment sets, and deriving formulas for causal effects. The documentation helps researchers choose an algorithm for their graph, available distributions, and target effect.

## Benchmarks

### [OBS–RCT Benchmark](https://github.com/snu-causality-lab/obs-rct-benchmark)

When can a large observational sample improve estimates of how treatment effects vary with participant characteristics, given a small randomized trial? This benchmark compares methods that combine the two sources against a trial-only reference. It uses simulations with known conditional average treatment effects to examine how performance varies with hidden confounding, differences between study populations, and trial size.

### [Conditional Independence Test Benchmark](https://github.com/snu-causality-lab/ci-test-benchmark)

This benchmark compares conditional independence tests on the same simulated datasets with continuous, categorical, and mixed inputs. It measures type I error and power alongside runtime and memory use. It also evaluates how the choice of test affects graph recovery in PC-Stable and FCI.
