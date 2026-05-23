# Table 1 — Main results

All numbers measured by us. Reference values (Random/Expert/Optimal) are
computed exactly on env dynamics; trained values are mean ± SE over seeds.

| Method | Final return | Episodes-to-converge (k) |
|---|---|---|
| Random (reference)            | 0.780 | — |
| Expert / clinician (reference)| 0.782 | — |
| Optimal (VI, oracle)          | 0.875 | — |
| | | |
| **Baselines** | | |
| Sarsa | 0.789 ± 0.006 | 28 |
| Q-Learning | 0.785 ± 0.005 | 23 |
| PPO (tabular) | 0.833 ± 0.006 | 185 |
| DQN (tabular) | 0.787 ± 0.008 | 44 |
| **C1 — Admissibility mask** | | |
| AA-Sarsa | 0.799 ± 0.005 | 47 |
| AA-Q-Learning | 0.811 ± 0.002 | 35 |
| AA-PPO | 0.862 ± 0.003 | 105 |
| AA-DQN | 0.823 ± 0.002 | 125 |
| **C2 — Model-based + mask** | | |
| AA-MBRL | 0.874 ± 0.003 | 227 |
| **C3 — AA-MBRL + extra priors** | | |
| AA-MBRL-Shaped | 0.871 ± 0.002 | 153 |
| AA-MBRL-KL | 0.879 ± 0.004 | 191 |
| AA-MBRL-Full | 0.877 ± 0.003 | 176 |
| **C3 — AA-PPO + extra priors** | | |
| AA-PPO-Shaped | 0.866 ± 0.006 | 118 |
| AA-PPO-KL | 0.866 ± 0.002 | 263 |
| AA-PPO-Full | 0.857 ± 0.002 | 217 |
