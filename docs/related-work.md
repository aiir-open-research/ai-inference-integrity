# Related work — Living literature review

This is a preliminary reading list, not a systematic review or claim of novelty. Review primary sources, versions, assumptions, datasets and limitations before making comparative claims.

## Established starting points
- [Did the Model Change? Efficiently Assessing Machine Learning API Shifts](https://arxiv.org/abs/2107.14203) — API shift detection.
- [How Is ChatGPT's Behavior Changing over Time?](https://arxiv.org/abs/2307.09009) — longitudinal model behavior evaluation.
- [A postmortem of three recent issues (Anthropic)](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues) — provider-reported serving issues; not evidence of intentional degradation.

## Candidate papers for verification and comparison
The following identifiers were identified during preliminary discussion; their bibliographic details and precise scope must be independently checked before citing them as established findings.
- [arXiv:2603.19022](https://arxiv.org/abs/2603.19022)
- [arXiv:2607.01313](https://arxiv.org/abs/2607.01313)
- [arXiv:2607.20860](https://arxiv.org/abs/2607.20860)
- [arXiv:2602.22700](https://arxiv.org/abs/2602.22700)
- [arXiv:2608.16391](https://arxiv.org/abs/2608.16391) — candidate suggested during review; bibliographic details and scope pending verification.

## Candidate comparison to investigate

For work on model substitution or routing dilution, examine whether its assumptions and query-budget bounds transfer to within-model interventions, such as numerical precision, conditional computation and inference budgets. Test whether unknown serving confounds create overlapping observation laws. These are proposed comparison axes, not established differences or claims of novelty.

## Review questions
Compare shift detection, fingerprinting, model substitution, statistical identifiability, inverse problems, and provider-assisted verification. Identify which observation regimes, nuisance assumptions and query budgets are used. Distinguish empirical classification from information-theoretic lower bounds. Clarify how cryptographic attestation complements rather than competes with black-box inference.

Contributors are encouraged to add primary references, exact bibliographic information, counterexamples and overlap with AIIR's proposed scope. Novelty is explicitly unresolved.
