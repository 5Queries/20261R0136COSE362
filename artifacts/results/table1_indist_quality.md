# Table 1. In-distribution rollout quality @ 2.023 Hz

| Model                               | Phase condition                   | Survival ↑    | Reward / step ↑   | Mean x-velocity ↑   | Measured freq (Hz)   | Δ reward/step vs Vanilla ↑   |
|:------------------------------------|:----------------------------------|:--------------|:------------------|:--------------------|:---------------------|:-----------------------------|
| Vanilla DP                          | none                              | 862 ± 144     | 1.013 ± 0.282     | 0.477 ± 0.312       | 1.425 ± 0.091        | +0.000                       |
| Periodic Phase                      | first phase only                  | **907 ± 122** | 0.934 ± 0.155     | 0.411 ± 0.184       | 1.355 ± 0.080        | -0.079                       |
| Phase Trajectory                    | full phase trajectory             | 696 ± 137     | 1.467 ± 0.183     | 1.104 ± 0.154       | 1.904 ± 0.079        | +0.453                       |
| Phase Trajectory + Sync Loss (main) | full phase trajectory + sync loss | 609 ± 170     | **1.476 ± 0.216** | **1.115 ± 0.188**   | 1.919 ± 0.093        | +0.463                       |
