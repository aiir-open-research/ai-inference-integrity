# Theoretical framework — Draft

## Observation model
Let theta be a latent inference state and eta a nuisance state. Let C specify observable information and X the admissible input set. A single observation has law P_C(dy | x, theta, eta). Candidate state components include architecture, weights, precision, expert and layer execution policies, inference budget, and routing. The division between target and nuisance depends on the estimand and must be declared.

For sequential experiments, a query policy pi selects inputs from observable history. Let P^(n)_{C,pi,theta,eta} denote the full transcript law through n observations, including any measured metadata. Dependence, time-varying state, and stochastic serving may require explicit history-conditioned kernels rather than independent samples.

## Identification
For a fixed observation regime and admissible policy class, define observational equivalence by equality of transcript laws for every admissible policy and budget under the stated nuisance assumptions. Equality of all history-conditioned observable kernels on admissible histories is sufficient for equality of induced transcript laws for any common adaptive policy. A functional g(theta) is identifiable only if observationally equivalent admissible states agree on g(theta).

When nuisance variables are unknown, compare the sets of admissible observation laws for different target states. Overlap implies an indistinguishable pair under those nuisance assumptions; it does not imply that every pair is indistinguishable.

## Finite-budget limits
For two simple hypotheses with equal priors and transcript laws P and Q, optimal Bayes error is (1 - TV(P,Q))/2, where TV = sup_A |P(A)-Q(A)|. This is a statement about the chosen transcript experiment, not about a single fitted classifier. Upper bounds on TV (e.g. via Pinsker's inequality and an appropriate KL bound) can yield lower bounds on discrimination error; assumptions and direction of inequalities must be explicit. An achieved classifier accuracy gives evidence of achievable performance, not a universal impossibility bound.

Separate exact equivalence, finite-budget lower bounds, empirical discrimination, and unresolved cases. A non-significant test, a classifier near chance, or an unsuccessful search does not prove equivalence.

## Observation and design axes
Channels: text-only; text plus timing; text plus exposed telemetry; combined observations; output log probabilities where available. Record exactly which signals each regime includes. Timing and telemetry are not necessarily nested; claims about monotonicity require genuinely nested information.

Query strategies: fixed, randomized, adaptive (only within authorized scope). Compare under equivalent cost budgets. Query strategy is not itself an observation channel.

## Open tasks
Derive concrete equivalence examples in controlled model families; formalize nuisance classes; distinguish estimation of a scalar functional from complete state recovery; establish lower bounds and their conditions; quantify uncertainty and sample complexity. No theorem specific to a commercial endpoint is asserted here.
