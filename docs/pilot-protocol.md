# Pilot protocol v0.1 — Discussion draft, not preregistered

## Aim
Test the feasibility of blinded discrimination of known, controlled inference states. This pilot is exploratory and is not evidence of hidden changes in any commercial service.

## Candidate environment
Start with a small licensed open-weight transformer on local CPU where feasible; a small MoE model is a second-stage candidate if resources permit. Select model revisions, licenses, runtime and hardware during review. No GPU purchase or paid calls are authorized by this draft.

## Candidate interventions
- Baseline repeated under unchanged settings (negative control).
- Numerical precision or quantization changes, with runtime support verified.
- Explicitly controlled inference length/budget, distinguishing visible truncation from actual computation changes.
- Expert execution configuration only in a local MoE runtime with verifiable intervention support.
- Serving workload, batching and caching changes as nuisance factors.
- Optional known model replacement as positive control.

Run clean single-request conditions first, then realistic workload conditions if feasible. Verify actual interventions independently using local instrumentation; keep those internal labels unavailable to the detector. Do not interpret an imposed token limit as evidence of a hidden reduction in active parameters.

## Measurements and analysis
Record text, reproducible task scores, TTFT, inter-token timings, total latency, exposed token usage and supported log probabilities, as applicable. Document transport, device, cache, model revision, random seeds, sampling configuration, clock method, and workload. Timing can be confounded by batching, speculative decoding, cache and hardware; analyze these explicitly. Separate fixed/random/adaptive query policies from observation channels.

Candidate deliverables:
- Pairwise held-out discrimination/confusion matrices, stratified by channel and nuisance regime.
- Confidence intervals, false-positive and false-negative rates, baseline comparisons, and cost versus sample size curves.
- Cross-seed, prompt-family and environment validation; avoid leakage between train and test.
- Separate theoretical bounds/equivalence examples from empirical failures.
- A record of unexpected results and all attempted conditions.

Predefine blinded evaluation, grouped splits, independent units, thresholds, multiplicity control, sample-size rationale, stopping rule, and computation cap before confirmation. Strong baselines and independent evaluation are required. Pilot estimates may inform a later preregistration, but the confirmation split must remain untouched.

## Open decisions
Model/runtime choice, intervention magnitudes, workload, prompts, scoring, sample sizes, budgets, and evaluation plan are open for collaborator review. Commercial API calls, experiments, and funding commitments have not started.
