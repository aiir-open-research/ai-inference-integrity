# AI Inference Integrity Research (AIIR)

## Observability and Identifiability of Inference States in Black-Box AI Systems

**Status:** Open research proposal — design stage  
**Version:** 0.2 (draft) · November 2026

AIIR is an independent research initiative investigating what an external observer can reliably infer about an AI system's latent inference state, and where such inference becomes fundamentally impossible.

## Motivation

AI systems are increasingly delivered through hosted services whose internal inference configurations are not directly observable. A persistent model identifier alone does not establish that weights, numerical precision, conditional computation, inference budgets, routing, or serving configurations are unchanged.

Changes may improve or degrade performance, and may reflect ordinary engineering, safety requirements, or infrastructure conditions. A behavioral change does not establish its cause, and a stable output does not establish an unchanged internal state.

The resulting uncertainty matters for scientific reproducibility, reliable deployment, and independent evaluation. Evidence should be assessable independently of the authority of either a service provider or an individual observer.

## Research question

**What are the fundamental limits of identifying latent inference states from black-box AI observations?**

AIIR studies this as a statistical inverse problem, not as a campaign against any provider. We do not presume intentional degradation or claim that hidden interventions have been demonstrated.

| Research layer | Question |
| --- | --- |
| Detection | Has an observable distribution changed? |
| Identification | Which underlying changes can be distinguished? |
| Quantification | How large is an identifiable change, with what uncertainty and cost? |
| Impossibility | Under what explicit assumptions are distinct states observationally equivalent or statistically indistinguishable? |

Failure to distinguish states with one classifier or finite sample is not a proof of non-identifiability. Positive findings, counterexamples, negative findings, and rigorous limits are equally valuable.

## Proposed approach

Begin with controlled interventions in licensed open-weight models, separating latent inference states from nuisance variables. Compare observation regimes (text, timing, telemetry, and available output probabilities) and query-selection strategies independently. Evaluate both clean laboratory and realistic serving conditions using blinded ground truth, held-out data, uncertainty estimates, and independent replication.

Commercial API evaluation is a conditional later stage for ecological validity, not an initial experiment. It requires a documented review of applicable terms and appropriate authorization. No proprietary model extraction, distillation, safeguard circumvention, or unauthorized architectural inference is within scope.

## Start here

- [Research charter](RESEARCH_CHARTER.md)
- [Research questions](RESEARCH_QUESTIONS.md)
- [Theoretical framework](docs/theoretical-framework.md)
- [Draft pilot protocol](docs/pilot-protocol.md)
- [Research ethics](docs/research-ethics.md)
- [Related work and literature review](docs/related-work.md)
- [How to contribute](CONTRIBUTING.md)
- [Community conduct](CODE_OF_CONDUCT.md)

## Open invitation

We welcome independent researchers interested in statistical inverse problems, information theory, ML systems, AI evaluation, cryptographic verification, reproducibility, and research ethics. Critical reviews and counterexamples are particularly welcome.

### How to engage

- [Theory: observational equivalence and non-identifiability](https://github.com/friendly-neighborhood-coding-man/ai-inference-integrity/issues/1) — propose a definition, proof, or counterexample.
- [Systems: serving nuisance variables](https://github.com/friendly-neighborhood-coding-man/ai-inference-integrity/issues/2) — suggest a confound or experimental control.
- [Literature: missing prior work and counterexamples](https://github.com/friendly-neighborhood-coding-man/ai-inference-integrity/issues/3) — share even one relevant reference.

A short comment is a useful contribution; no commitment to join the project is required. For document revisions, see [Contributing](CONTRIBUTING.md).

This initiative is at the proposal stage. No experimental results, confirmed novelty, institutional endorsement, or provider approval are claimed. The protocol and governance are open to review before confirmatory experiments.

**AI capability should not only be measurable at release, but independently verifiable over time.** The purpose of AIIR is to understand the conditions and limits of that verification.
