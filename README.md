# Gareth Clarke

Experimental scientist (PhD, Trinity College Dublin) and Adjunct Assistant Professor in Smart Manufacturing. I took an in-line near-infrared instrument and its analytics software from concept to market, and I now build reproducible research workbenches where software agents do scientific or engineering work and every claim is checked against an exact verifier.

![Portfolio verification map](docs/figures/visual-abstract.svg)

**[Explore all seven interactive visual abstracts →](https://garethclarkephd.github.io/garethclarkephd/)**

Each repository pairs a stated hypothesis with a deterministic check: a known minimum logical depth, a seeded microworld, an analytical fluid-dynamics solution, or a published experimental bound. When an earlier result turns out to be wrong or underpowered, the correction or null replaces it in the same repository. Code is licensed under MIT and research prose under CC BY 4.0.

## A worked example

In December 2026 I found four defects in my own benchmark harness: shifted seeded random streams, clamping, prompt leaks, and cache reuse. All four are fixed and covered by regression tests. One defect changed a headline figure: an unmatched 25-seed run put a majority-vote gain under Byzantine worker faults at `+0.114`; once the conditions were properly matched across 2,000 seeds, it fell to `+0.014 ± 0.011`. The [correction](https://github.com/garethclarkephd/reasoning-eval-suite/blob/main/docs/FINDINGS.md) replaced the original figures rather than sitting beside them.

## Agent and reasoning evaluation

- **[reasoning-eval-suite](https://github.com/garethclarkephd/reasoning-eval-suite)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/reasoning-eval-suite/interactive.html)) — a seeded Python runner comparing single agents against multi-agent teams under partitioned rule discovery, hidden confounders, silent drift, and Byzantine worker faults, with leave-one-out stressor attribution, alongside a zero-backend nine-module browser sandbox.
- **[multi-model-review](https://github.com/garethclarkephd/multi-model-review)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/multi-model-review/interactive.html)) — tests when critique by a second model family beats fresh-context same-model self-review. Twelve arXiv-verified sources rated by evidence strength reframed the study away from free-form debate toward evidence-gated verification. Phase 2 defines a four-protocol comparison on a 24-artefact corpus with 25% audited clean negative controls.
- **[adaptation-frontier](https://github.com/garethclarkephd/adaptation-frontier)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/adaptation-frontier/interactive.html)) — a substrate-independent adaptation test with prior bits, online experience, compute, and memory all externally metered. Subsystems 1 and 2 pass all eight anti-circularity requirements with byte-identical reruns across a 15-seed calibration sweep (135 worlds); Subsystem 3 model comparisons are next.

## Scientific computing and physics

- **[starling](https://github.com/garethclarkephd/starling)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/starling/interactive.html)) — coding agents build a 2D incompressible computational fluid dynamics solver graded after completion against Poiseuille flow, the Taylor-Green vortex, and Ghia et al. (1982) lid-driven cavity profiles. Ten executed runs (six clean primary, two each at `N = 1, 2, 4`) all passed 6/6 hidden staff checks, while 5 of 7 multi-worker runs failed 42 of their own public tests (41 input-validation mismatches with separate solver and test authors, plus 1 numerical error). Track B currently holds 6 active-flux windows against a pre-registered minimum of 12 (`null_b_unidentifiable`).
- **[murmuration](https://github.com/garethclarkephd/murmuration)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/murmuration/interactive.html)) — scores emergent accounts of particles and spacetime (`H01`–`H13`) against Lorentz-invariance, solar-system Post-Newtonian, gravitational-wave, and precision electroweak bounds, separating `derived`, `assumed`, `reference`, and `open` cells so assumptions cannot pass as derivations.
- **[latent-logic](https://github.com/garethclarkephd/latent-logic)** ([interactive](https://garethclarkephd.github.io/garethclarkephd/visuals/latent-logic/interactive.html)) — small-model experiments on propositional-logic, Kripke fixed-point, and role-filler binding tasks where the minimum parallel and sequential computation depth is known for every item. Ninety-four pilot runs exposed a position-parity shortcut via counterfactual testing; once removed, no run composed beyond two steps. An 18-seed Phase 2 protocol (1,104 runs) is specified.

## Elsewhere

[Google Scholar](https://scholar.google.com/citations?user=9Y-jvV0AAAAJ) · [LinkedIn](https://www.linkedin.com/in/gareth-clarke-a8754820)
