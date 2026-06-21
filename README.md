# Phase-Conditioned Diffusion Policy

Phase trajectory conditioning과 phase synchronization loss를 사용해 MuJoCo Ant locomotion의 gait frequency를 제어하는 Diffusion Policy 연구 코드베이스입니다.

기본 Diffusion Policy는 observation만으로 action chunk를 생성합니다. 이 프로젝트는 target gait phase를 action horizon 전체에 조건으로 제공하고, frozen phase estimator가 생성 action에서 읽어낸 phase를 target phase와 정렬하도록 학습합니다. 최종 실험은 **Phase Trajectory + Sync Loss**를 main model로 두고, Sync v2와 Phase Continuation을 ablation으로 비교합니다.

![Main frequency tracking result](artifacts/figures/eval_figure3_target_vs_measured_freq.png)

## 연구 범위와 기여

이 repository는 observation-only Diffusion Policy에서 시작해 보행 주기 정보를 단계적으로 추가합니다.

1. **Trajectory-level conditioning**: action horizon 전체의 `(cos phi_t, sin phi_t)`를 U-Net residual block에 per-step FiLM으로 주입합니다.
2. **Differentiable synchronization**: demonstration으로 사전학습한 phase estimator를 freeze하고, 생성 action의 추정 phase와 target phase를 정렬합니다.
3. **Controllability-first evaluation**: survival/reward뿐 아니라 target-to-measured frequency error와 PLV를 사용해 명령 추종 성능을 평가합니다.
4. **Controlled ablation**: Sync v2의 velocity/SNR weighting과 Phase Continuation condition을 동일 rollout protocol에서 비교합니다.

## 핵심 결과

- **Periodic Phase는 command를 거의 따르지 못했습니다.** Target이 `1.550–2.550 Hz`로 변해도 measured frequency는 약 `1.3 Hz`에 머뭅니다.
- **Full Phase Trajectory가 가장 큰 구조적 개선을 만들었습니다.** 모든 frequency zone에서 Periodic baseline보다 tracking error가 크게 감소했습니다.
- **Main Sync는 OOD-high에서 가장 강했습니다.** `2.550 Hz` command에서 error `0.299 Hz`, PLV `0.739`로 최종 ablation 중 가장 좋은 high-frequency robustness를 보였습니다.
- **복잡한 extension이 항상 더 좋지는 않았습니다.** Sync v2는 OOD-low와 q50, Phase Continuation은 q25와 q75에서 가장 좋았지만 어느 ablation도 모든 zone을 지배하지 못했습니다.

### In-distribution gait quality

Training mean frequency `2.023 Hz`, 20 seeds, 1,000 rollout steps. 값은 mean ± 95% CI입니다.

| Model | Survival ↑ | Reward / step ↑ | Mean x-velocity ↑ | Measured freq (Hz) |
|---|---:|---:|---:|---:|
| Vanilla DP | 862 ± 144 | 1.013 ± 0.282 | 0.477 ± 0.312 | 1.425 ± 0.091 |
| Periodic Phase | **907 ± 122** | 0.934 ± 0.155 | 0.411 ± 0.184 | 1.355 ± 0.080 |
| Phase Trajectory | 696 ± 137 | 1.467 ± 0.183 | 1.104 ± 0.154 | 1.904 ± 0.079 |
| **Phase Trajectory + Sync Loss (main)** | 609 ± 170 | **1.476 ± 0.216** | **1.115 ± 0.188** | 1.919 ± 0.093 |

![In-distribution reward comparison](artifacts/figures/eval_figure1_reward_per_step_comparison.png)

Survival만 보면 Periodic Phase가 가장 높지만 reward, forward velocity, measured frequency는 낮습니다. 따라서 이 프로젝트는 survival보다 **target-to-measured frequency error와 PLV**를 primary controllability metric으로 사용합니다.

### Frequency command tracking

각 모델을 5개 target frequency에서 10 seeds로 평가했습니다. 아래 표는 absolute frequency error이며 낮을수록 좋습니다.

| Target (Hz) | Zone | Periodic Phase | Phase Trajectory | Main Sync |
|---:|---|---:|---:|---:|
| 1.550 | OOD-low | 0.245 | 0.052 | **0.050** |
| 1.925 | in-dist q25 | 0.596 | 0.059 | **0.055** |
| 2.050 | in-dist q50 | 0.715 | 0.125 | **0.075** |
| 2.175 | in-dist q75 | 0.877 | **0.109** | 0.290 |
| 2.550 | OOD-high | 1.174 | 0.387 | **0.299** |

Main Sync는 OOD-low, q25, q50, OOD-high에서 Phase Trajectory보다 낮은 error를 기록했습니다. 반면 q75에서는 Phase Trajectory가 더 좋으므로 sync loss가 모든 in-distribution command에서 일관되게 우월하다고 해석하지 않습니다.

<p align="center">
  <img src="artifacts/figures/eval_figure2_reward_per_step_vs_freq.png" width="49%" alt="Reward per step over target frequency">
  <img src="artifacts/figures/eval_figure4_zone_tracking_metrics.png" width="49%" alt="Tracking metrics by frequency zone">
</p>

전체 수치는 [`table2_frequency_tracking.md`](artifacts/results/table2_frequency_tracking.md)와 [`eval_results.npz`](artifacts/results/eval_results.npz)에 저장됩니다.

## Final Ablation

Main Sync를 기준으로 다음 세 가지 extension을 비교합니다.

1. **Sync v2**: absolute phase sync에 phase velocity loss와 diffusion SNR weighting을 추가합니다.
2. **Phase Continuation + Sync**: `(cos φ_t, sin φ_t)`에 `(cos Δφ_t, sin Δφ_t)` condition을 추가합니다.
3. **Phase Continuation + Sync v2**: 두 extension을 결합합니다.

| Target / Zone | Main Sync | Sync v2 | Continuation + Sync | Continuation + Sync v2 | Best |
|---|---:|---:|---:|---:|---|
| 1.550 / OOD-low | 0.050 | **0.036** | 0.051 | 0.043 | Sync v2 |
| 1.925 / q25 | 0.055 | 0.091 | **0.044** | 0.101 | Continuation |
| 2.050 / q50 | 0.075 | **0.029** | 0.122 | 0.151 | Sync v2 |
| 2.175 / q75 | 0.290 | 0.099 | **0.080** | 0.133 | Continuation |
| 2.550 / OOD-high | **0.299** | 0.374 | 0.371 | 0.429 | Main Sync |

Sync v2의 가장 강한 결과는 q50 error `0.029`, PLV `0.922`입니다. Phase Continuation은 q25와 q75에서 가장 낮은 error를 기록합니다. 그러나 OOD-high에서는 Main Sync가 가장 낮은 error를 보이며, combined variant는 error `0.429`, PLV `0.697`로 가장 약합니다.

<p align="center">
  <img src="artifacts/figures/sync_ablation_target_vs_measured_freq.png" width="49%" alt="Ablation target versus measured frequency">
  <img src="artifacts/figures/sync_ablation_zone_tracking_metrics.png" width="49%" alt="Ablation tracking metrics by zone">
</p>

최종 모델은 single best cell이 아니라 **가장 어려운 OOD-high command에 대한 robustness**를 기준으로 **Phase Trajectory + Sync Loss**로 선택했습니다. 상세 결과는 [`table3_sync_phase_continuation_ablation.md`](artifacts/results/table3_sync_phase_continuation_ablation.md)와 [`sync_phase_continuation_ablation_results.npz`](artifacts/results/sync_phase_continuation_ablation_results.npz)에 있습니다.

## Method

### Demonstration data and phase labels

- Dataset: Minari `mujoco/ant/expert-v0`
- Observation/action/phase trajectory를 episode 단위로 저장
- Ant observation index `19`의 hip joint position을 Gaussian smoothing한 뒤 Hilbert transform으로 instantaneous phase 추출
- Phase quality filtering: monotonicity, spectral peak sharpness, frequency stability
- Phase encoding: `z_t = (cos φ_t, sin φ_t)`
- Default window: `obs_horizon=2`, `pred_horizon=16`, `action_horizon=8`

각 training sample은 다음 세 window를 공유합니다.

```text
obs[t - obs_horizon + 1 : t + 1]  -> observation window
action[t : t + pred_horizon]      -> action chunk
phase[t : t + pred_horizon]       -> phase trajectory
```

### Model progression

| Config | Condition | Extra objective | Role |
|---|---|---|---|
| `vanilla` | observation only | none | uncommanded baseline |
| `periodic_phase` | first phase as global `(cos φ₀, sin φ₀)` | none | single-phase baseline |
| `phase_trajectory` | per-step phase trajectory | none | conditioning baseline |
| `phase_trajectory_sync` | per-step phase trajectory | circular sync loss | **final main model** |
| `phase_trajectory_sync_v2` | per-step phase trajectory | phase + velocity + SNR sync | ablation |
| `phase_continuation` | phase + phase advance | none | continuation initialization |
| `phase_continuation_sync` | phase + phase advance | circular sync loss | ablation |
| `phase_continuation_sync_v2` | phase + phase advance | phase + velocity + SNR sync | ablation |

### Frozen Phase Estimator and Sync Loss

`PhaseEstimatorMLP`는 normalized observation window와 action chunk를 입력받아 prediction horizon의 phase vectors `(B, H, 2)`를 출력합니다. Demonstration data로 estimator를 먼저 학습한 뒤 고정하고, generated clean action estimate의 implied phase를 읽는 differentiable observer로 사용합니다.

```text
z_target,t = (cos φ_t, sin φ_t)
z_pred,t   = FrozenEstimator(obs, action_hat_0)_t

L_sync  = mean_t [1 - dot(z_target,t, z_pred,t)]
L_total = L_diffusion + 0.12 * L_sync
```

![Frozen phase estimator training](artifacts/figures/frozen_phase_estimator_training.png)

Sync v2는 여기에 consecutive phase increment alignment와 SNR weighting을 추가합니다. Final ablation 설정은 `phase_velocity_weight=0.5`, `snr_gamma=5.0`, `lambda_phase=0.12`입니다.

## Evaluation Protocol

| Setting | Value |
|---|---|
| In-distribution evaluation | 20 seeds × 1,000 steps at `2.023 Hz` |
| Frequency sweep | 10 seeds × 1,000 steps per target |
| In-distribution targets | `1.925`, `2.050`, `2.175 Hz` |
| OOD targets | `1.550`, `2.550 Hz` |
| DDPM training timesteps | `100` |
| DDIM inference steps | `16` |
| Sampling | deterministic |

Rollout observation에서 phase를 다시 추출해 다음 metric을 계산합니다.

- **Measured frequency**: unwrapped measured phase의 slope를 `2π`로 나눈 값
- **Absolute frequency error**: `|f_target - f_measured|`; lower is better
- **PLV**: `|mean(exp(i(φ_measured - φ_command)))|`; higher is better
- **Reward / step**, **survival**, **mean x-velocity**: locomotion quality guardrail

![Representative phase tracking](artifacts/figures/eval_figure5_phase_tracking_timeseries.png)

## Repository Structure

```text
phase_conditioned_diffusion_policy/
├── pcdp/                         # shared dataset, model, training, rollout code
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_vanilla_dp.ipynb
│   ├── 03_phase_periodic.ipynb
│   ├── 04_phase_trajectory.ipynb
│   ├── 05_frozen_phase_estimator.ipynb
│   ├── 06_evaluation.ipynb
│   └── 07_sync_phase_continuation_ablation.ipynb
├── artifacts/
│   ├── results/                  # markdown summaries and raw NPZ arrays
│   └── figures/                  # evaluation and ablation plots
├── requirements.txt
└── pyproject.toml
```

주요 모듈:

| Module | Responsibility |
|---|---|
| `pcdp.data_extraction` | Minari loading, Hilbert phase extraction, quality filtering |
| `pcdp.data_pipeline` | episode split, train-only normalization, dataset artifacts |
| `pcdp.dataset` | windowed `AntPhaseDataset`, phase/continuation encoding |
| `pcdp.models` | Conditional 1D U-Net and per-step FiLM conditioning |
| `pcdp.training` | diffusion training, EMA validation, checkpoint I/O |
| `pcdp.frozen_phase_estimator` | estimator pretraining and sync fine-tuning |
| `pcdp.sampling` | DDIM action sampling and MuJoCo rollout |
| `pcdp.phase` | command trajectory, measured phase, frequency and PLV metrics |
| `pcdp.evaluation` | model loading, sweeps, tables, NPZ serialization |
| `pcdp.experiment_plots` | evaluation and ablation figures |

## Installation

Python 3.10 이상을 사용합니다.

```bash
git clone <repo-url>
cd phase_conditioned_diffusion_policy
pip install -e .
```

또는 requirements 파일로 설치할 수 있습니다.

```bash
pip install -r requirements.txt
```

주요 dependency는 PyTorch, Diffusers, Gymnasium/MuJoCo, Minari, SciPy, pandas, Matplotlib입니다.

## Running the Experiments

Notebook을 다음 순서로 실행합니다.

```text
01_data_preparation.ipynb
    -> 02_vanilla_dp.ipynb
    -> 03_phase_periodic.ipynb
    -> 04_phase_trajectory.ipynb
    -> 05_frozen_phase_estimator.ipynb
    -> 06_evaluation.ipynb
    -> 07_sync_phase_continuation_ablation.ipynb
```

| Step | Notebook | Role | Main outputs |
|---:|---|---|---|
| 01 | `01_data_preparation.ipynb` | Minari demo 추출, phase label 생성, train/validation split과 normalization | `data/demos_ant.npz`, `data/norm_stats.npz` |
| 02 | `02_vanilla_dp.ipynb` | observation-only baseline 학습 | `checkpoints/vanilla_dp_ckpt.pt` |
| 03 | `03_phase_periodic.ipynb` | first-phase global condition baseline 학습 | `checkpoints/phase_periodic_ckpt.pt` |
| 04 | `04_phase_trajectory.ipynb` | per-step trajectory condition 모델 학습 | `checkpoints/phase_trajectory_ckpt.pt` |
| 05 | `05_frozen_phase_estimator.ipynb` | estimator pretraining, Main Sync와 Sync v2 fine-tuning | estimator 및 두 sync checkpoint |
| 06 | `06_evaluation.ipynb` | 4개 main model의 Table 1·2와 Figure 1–5 생성 | `results/eval_results.npz` |
| 07 | `07_sync_phase_continuation_ablation.ipynb` | continuation initialization/fine-tuning과 4-way ablation | Table 3, ablation NPZ와 figures |

Artifact root는 기본적으로 `<repo>/artifacts`입니다. 다른 위치를 사용하려면 실행 전에 `PCDP_ARTIFACT_ROOT`를 설정합니다.

```bash
export PCDP_ARTIFACT_ROOT=/absolute/path/to/artifacts
```

Windows PowerShell:

```powershell
$env:PCDP_ARTIFACT_ROOT = "D:\path\to\artifacts"
```

### Colab and headless MuJoCo

Colab에서는 repository를 Google Drive에 준비한 뒤 root에서 `pip install -e .`을 실행합니다. Render가 필요한 headless runtime은 `libosmesa6-dev`, `libgl1-mesa-glx`, `libglfw3`, `patchelf`를 설치하고 notebook 실행 전에 다음 환경 변수를 설정합니다.

```bash
export MUJOCO_GL=osmesa
export PYOPENGL_PLATFORM=osmesa
```

로컬 실행에서는 Drive mount 셀을 건너뛰고 repository root를 current working directory로 유지합니다.

## Artifact Layout and Data Formats

`pcdp.paths`는 명시적 함수 인자, `PCDP_ARTIFACT_ROOT`, `<repo>/artifacts` 순으로 artifact root를 선택합니다.

```text
artifacts/
├── data/          # demonstrations and normalization metadata
├── checkpoints/   # model and frozen-estimator states
├── results/       # markdown tables and raw NPZ metrics
├── figures/       # training, evaluation, and ablation plots
└── videos/        # optional rendered rollouts
```

`data/demos_ant.npz`에는 padded `observations`, `actions`, `phases`, `episode_lengths`와 episode별 `estimated_freqs`, `monotonicity`, `peak_sharpness`, `freq_stability`가 저장됩니다. `data/norm_stats.npz`에는 train-only observation/action statistics, train/validation episode indices, horizon/dimension metadata와 frequency window가 저장됩니다.

## Experiment Configs and Checkpoints

Named config는 `pcdp.configs.get_experiment_config()`에서 모델 builder, training/sampling condition과 checkpoint를 일관되게 연결합니다.

| Config | Checkpoint | Produced by |
|---|---|---|
| `vanilla` | `vanilla_dp_ckpt.pt` | Notebook 02 |
| `periodic_phase` | `phase_periodic_ckpt.pt` | Notebook 03 |
| `phase_trajectory` | `phase_trajectory_ckpt.pt` | Notebook 04 |
| `phase_trajectory_sync` | `phase_trajectory_sync_lambda0.12.pt` | Notebook 05 |
| `phase_trajectory_sync_v2` | `phase_trajectory_sync_vel0.5_snr5_lambda0.12.pt` | Notebook 05 |
| `phase_continuation` | `phase_continuation_ckpt.pt` | Notebook 07 |
| `phase_continuation_sync` | `phase_continuation_sync_lambda0.12.pt` | Notebook 07 |
| `phase_continuation_sync_v2` | `phase_continuation_sync_v2_vel0.5_snr5_lambda0.12.pt` | Notebook 07 |

공통 설정은 batch size `256`, base training `60` epochs, DDPM `100` timesteps, DDIM `16` steps, `squaredcos_cap_v2` beta schedule입니다. Estimator는 `40` epochs, sync variants는 동일 base checkpoint에서 `15` epochs(`lr=5e-5`, one-epoch phase warm-up) fine-tune합니다.

## Current Result Artifacts

```text
artifacts/results/
├── eval_results.npz
├── sync_phase_continuation_ablation_results.npz
├── table1_indist_quality.md
├── table2_frequency_tracking.md
└── table3_sync_phase_continuation_ablation.md

artifacts/figures/
├── eval_figure1_reward_per_step_comparison.png
├── eval_figure2_reward_per_step_vs_freq.png
├── eval_figure3_target_vs_measured_freq.png
├── eval_figure4_zone_tracking_metrics.png
├── eval_figure5_phase_tracking_timeseries.png
├── frozen_phase_estimator_training.png
├── sync_ablation_reward_per_step_vs_freq.png
├── sync_ablation_target_vs_measured_freq.png
└── sync_ablation_zone_tracking_metrics.png
```

### Figure catalog

| File | Contents |
|---|---|
| `eval_figure1_reward_per_step_comparison.png` | in-distribution reward/step comparison |
| `eval_figure2_reward_per_step_vs_freq.png` | reward/step over five frequency commands |
| `eval_figure3_target_vs_measured_freq.png` | target versus measured frequency |
| `eval_figure4_zone_tracking_metrics.png` | frequency error and PLV by OOD/in-distribution zone |
| `eval_figure5_phase_tracking_timeseries.png` | representative command/measured phase trajectories |
| `frozen_phase_estimator_training.png` | estimator train/validation convergence |
| `sync_ablation_reward_per_step_vs_freq.png` | ablation locomotion quality over commands |
| `sync_ablation_target_vs_measured_freq.png` | ablation frequency tracking |
| `sync_ablation_zone_tracking_metrics.png` | ablation error and PLV by zone |

## Quick Usage

준비된 artifacts를 named config로 불러오는 최소 예시는 다음과 같습니다.

```python
import torch

from pcdp.configs import get_experiment_config, set_global_seed
from pcdp.dataset import build_loaders, load_project_data

set_global_seed(42)
device = "cuda" if torch.cuda.is_available() else "cpu"
cfg = get_experiment_config("phase_trajectory_sync")
data = load_project_data()
train_ds, val_ds, train_loader, val_loader = build_loaders(
    data,
    batch_size=cfg.data.batch_size,
    num_workers=cfg.data.num_workers,
)
model = cfg.build_model(data, device=device)
ema = cfg.build_ema(model)
noise_scheduler = cfg.build_noise_scheduler()
```

학습과 checkpoint load는 `pcdp.experiment_runner`, rollout과 table export는 `pcdp.evaluation` wrapper를 사용합니다.

## Quick Validation

공유 모듈을 수정한 뒤 syntax를 확인합니다.

```bash
python -m py_compile \
  pcdp/dataset.py pcdp/models.py pcdp/training.py \
  pcdp/sampling.py pcdp/evaluation.py pcdp/frozen_phase_estimator.py
```

결과를 다시 생성할 때는 Table 1·2와 `eval_results.npz`, Table 3와 ablation NPZ/figure를 각각 같은 notebook run에서 함께 갱신해야 합니다.

## Final Conclusion

Phase trajectory conditioning은 single-phase conditioning의 frequency collapse를 해결하는 핵심 요소입니다. Frozen-estimator sync loss는 대부분의 command zone에서 tracking을 추가로 개선하고, 특히 OOD-high에서 가장 강한 최종 결과를 제공합니다. Velocity/SNR sync와 Phase Continuation은 특정 frequency에서는 더 좋지만 일관된 generalization을 제공하지 않으므로, 이 repository의 최종 모델은 **Phase Trajectory + Sync Loss**입니다.
