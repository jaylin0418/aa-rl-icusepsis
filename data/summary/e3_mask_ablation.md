# Table 2 — Mask ablation (C1)

Paired comparison of each baseline vs its AA variant. Δ > 0 means the mask helps.

| Algorithm | No-mask | + Mask | Δ | paired-t p |
|---|---|---|---|---|
| Sarsa | 0.789±0.006 | 0.799±0.005 | +0.010 | 0.376 |
| Q-Learning | 0.785±0.005 | 0.811±0.002 | +0.026 | 0.013 |
| PPO (tabular) | 0.833±0.006 | 0.862±0.003 | +0.030 | 0.009 |
| DQN (tabular) | 0.787±0.008 | 0.823±0.002 | +0.036 | 0.007 |
