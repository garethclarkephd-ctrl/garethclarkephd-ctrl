# Gareth Clarke

Experimental scientist, PhD from Trinity College Dublin and Adjunct Assistant Professor in
Smart Manufacturing there. I took an in-line near-infrared instrument and its analytics
software from concept to market, and I now build research tools where software agents do
scientific work and the result can be checked.

Everything here follows one rule: a stated hypothesis paired with an exact verifier. A
known minimum logical depth, a seeded micro-world, an analytical fluid-dynamics solution,
or a published experimental bound. No qualitative demos. When a result turns out to be
wrong, the correction replaces it in the same repository.

## A worked example

In December 2026 I found four defects in my own benchmark harness: shifted seeded random
streams, clamping, prompt leaks and cache reuse. All four are now fixed and covered by
regression tests. One of them mattered to a published number. An unmatched 25-seed run had
put a majority-vote gain under Byzantine faults at `+0.114`; once the conditions were
properly matched across 2,000 seeds, it is `+0.014 (+/-0.011)`. The
[correction](https://github.com/garethclarkephd/reasoning-eval-suite/blob/main/docs/FINDINGS.md)
replaced the original figures rather than sitting alongside them.

## Agent and reasoning evaluation

- **[reasoning-eval-suite](https://github.com/garethclarkephd/reasoning-eval-suite)** — a
  seeded Python runner pitting single agents against multi-agent teams under partitioned
  rule discovery, silent drift and Byzantine worker faults, with leave-one-out stressor
  attribution, alongside a zero-backend nine-module browser sandbox.
- **[multi-model-review](https://github.com/garethclarkephd/multi-model-review)** — when
  does critique by a second model family beat fresh-context self-review? Twelve sources
  rated by evidence strength, whose findings reframed the study away from free-form debate
  toward evidence-gated verification. Phase 2 compares four protocols on a 24-artefact
  ground-truthed corpus with audited clean negative controls.
- **[adaptation-frontier](https://github.com/garethclarkephd/adaptation-frontier)** — a
  substrate-independent adaptation test with compute, memory, prior bits and online
  experience all metered. Eight anti-circularity requirements, byte-identical reruns, and
  a 15-seed calibration sweep across 135 worlds.

## Scientific computing and physics

- **[starling](https://github.com/garethclarkephd/starling)** — coding agents build a 2D
  incompressible CFD solver, graded by hidden checks against Poiseuille flow, the
  Taylor-Green vortex and Ghia et al. (1982) lid-driven cavity profiles. The first runs
  passed 6 of 6. The coordination-model track is pre-registered and currently reports a
  null, because one active-flux window is not enough to identify it.
- **[murmuration](https://github.com/garethclarkephd/murmuration)** — scores emergent
  accounts of particles and spacetime against astrophysical Lorentz-invariance,
  solar-system PPN, gravitational-wave and precision electroweak bounds.
- **[latent-logic](https://github.com/garethclarkephd/latent-logic)** — small-model
  experiments on logic tasks where the minimum parallel and sequential step depth is known
  for every item: propositional logic, Kripke fixed points, role-filler binding.

## Elsewhere

[Google Scholar](https://scholar.google.com/citations?user=9Y-jvV0AAAAJ) ·
[LinkedIn](https://www.linkedin.com/in/gareth-clarke-a8754820)
