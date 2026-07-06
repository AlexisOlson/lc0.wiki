# Papers & external references

The theory literature this wiki draws on. Each links to the canonical source (arXiv/OpenReview/author page) and notes which concept pages it bears on.

The five-lever frame (λ schedule · divergence/anchor · backup operator · root-vs-tree objective · unvisited-arm boundary) comes from Grill et al. 2020 (`grill2020-rpo`, below).

| slug | paper | venue | link | bears on |
|---|---|---|---|---|
| grill2020-rpo | Grill, Altché, Tang et al. — *Monte-Carlo Tree Search as Regularized Policy Optimization* | ICML 2020 | [arXiv:2007.12509](https://arxiv.org/abs/2007.12509) | the whole RPO frame; all 5 levers; π̄ tracking |
| danihelka2022-gumbel | Danihelka, Guez, Schrittwieser, Silver — *Policy Improvement by Planning with Gumbel* | ICLR 2022 | [OpenReview:bERaNdoegnO](https://openreview.net/forum?id=bERaNdoegnO) | [[root-selection-gumbel]] (Gumbel-Top-k + Sequential Halving); completed Q-values ([[fpu]]) |
| orseau2024-superexp-regret | Orseau & Munos — *Super-Exponential Regret for UCT, AlphaGo and Variants* | 2024 | [arXiv:2405.04407](https://arxiv.org/abs/2405.04407) | λ schedule; deep-tree worst-case correction cost ([[puct-formula]]) |
| weichart-variance-puct | Weichart — *Variance-Aware Prior-Based Tree Policies for MCTS* (inverse-RPO, PUCT-V) | 2025 | [arXiv:2512.21648](https://arxiv.org/abs/2512.21648) | variance-aware exploration ([[value-uncertainty]]); node-level UCB-V bounds |
| dam2024-power-mean | Dam, D'Eramo, Peters, Pajarinen — *Power Mean Estimation in Stochastic MCTS* | 2024 | [arXiv:2406.02235](https://arxiv.org/abs/2406.02235) | power-mean backup operator ([[backup-operators]]) |
| dam2021-convex-reg | Dam, D'Eramo, Peters, Pajarinen — *Convex Regularization in Monte-Carlo Tree Search* | ICML 2021 | [arXiv:2007.00391](https://arxiv.org/abs/2007.00391) | divergence/anchor: Tsallis/entropy (MENTS); [[policy-decay]] endpoints |
| wasserstein-mcts-2025 | Dam et al. — *MCTS with Uncertainty Propagation via Optimal Transport* | ICML 2025 | [arXiv:2309.10737](https://arxiv.org/abs/2309.10737) | distributional backup via Wasserstein barycenters ([[value-uncertainty]], [[backup-operators]]) |
| rosin2011-pucb | Rosin — *Multi-armed Bandits with Episode Context* (original PUCB) | ISAIM 2010 | [chrisrosin.com](https://chrisrosin.com/isaim2010final.pdf) | the original non-multiplicative PUCB naphthalin prefers ([[puct-formula]]) |
| rmcts-posterior-policies | Frankston & Howard — *Accelerating MCTS with Optimized Posterior Policies* (RMCTS) | 2026 | [arXiv:2601.01301](https://arxiv.org/abs/2601.01301) | breadth-first batch MCTS; posterior policies |

**Provenance note:** arXiv IDs `2512.21648` (Weichart) and `2601.01301` (RMCTS) were each independently verified against title/author/abstract — flagged because both are recent and easy to hallucinate. Danihelka is the ICLR/OpenReview version, not an "et al. Silver" attribution (see [[root-selection-gumbel]] for the chess-specific reading of Fig. 4b).

## Other external references

- **Practitioner sources**: KataGo methods & issues (#1046, #1179), Monty TCEC questionnaire — for cross-engine comparison ([[value-uncertainty]], [[root-selection-gumbel]]).
