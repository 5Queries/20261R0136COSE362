# Table 2. Frequency command tracking

| Target freq (Hz)   | Zone                  | Model                               | Measured freq (Hz)   | |freq error| (Hz) ↓   | PLV ↑             | Reward / step ↑   |
|:-------------------|:----------------------|:------------------------------------|:---------------------|:----------------------|:------------------|:------------------|
| 1.550              | OOD-low (q25-1.5IQR)  | Phase Trajectory + Sync Loss (main) | 1.500 ± 0.021        | 0.050 ± 0.021         | 0.896 ± 0.015     | 0.988 ± 0.049     |
| 1.550              | OOD-low (q25-1.5IQR)  | Sync v2 (Velocity + SNR)            | 1.514 ± 0.017        | **0.036 ± 0.017**     | 0.898 ± 0.014     | 0.949 ± 0.066     |
| 1.550              | OOD-low (q25-1.5IQR)  | Phase Continuation + Sync Loss      | 1.499 ± 0.018        | 0.051 ± 0.018         | **0.900 ± 0.012** | **1.123 ± 0.112** |
| 1.550              | OOD-low (q25-1.5IQR)  | Phase Continuation + Sync v2        | 1.507 ± 0.016        | 0.043 ± 0.016         | 0.876 ± 0.016     | 0.910 ± 0.057     |
| 1.925              | in-dist (q25)         | Phase Trajectory + Sync Loss (main) | 1.870 ± 0.053        | 0.055 ± 0.053         | 0.887 ± 0.043     | 1.348 ± 0.300     |
| 1.925              | in-dist (q25)         | Sync v2 (Velocity + SNR)            | 1.847 ± 0.120        | 0.091 ± 0.117         | 0.847 ± 0.135     | 1.563 ± 0.270     |
| 1.925              | in-dist (q25)         | Phase Continuation + Sync Loss      | 1.882 ± 0.024        | **0.044 ± 0.024**     | **0.896 ± 0.046** | **1.684 ± 0.169** |
| 1.925              | in-dist (q25)         | Phase Continuation + Sync v2        | 1.824 ± 0.096        | 0.101 ± 0.096         | 0.839 ± 0.135     | 1.375 ± 0.250     |
| 2.050              | in-dist (q50)         | Phase Trajectory + Sync Loss (main) | 1.975 ± 0.099        | 0.075 ± 0.099         | 0.875 ± 0.056     | **1.822 ± 0.182** |
| 2.050              | in-dist (q50)         | Sync v2 (Velocity + SNR)            | 2.021 ± 0.015        | **0.029 ± 0.015**     | **0.922 ± 0.008** | 1.759 ± 0.207     |
| 2.050              | in-dist (q50)         | Phase Continuation + Sync Loss      | 1.928 ± 0.117        | 0.122 ± 0.117         | 0.826 ± 0.146     | 1.550 ± 0.366     |
| 2.050              | in-dist (q50)         | Phase Continuation + Sync v2        | 1.899 ± 0.111        | 0.151 ± 0.111         | 0.827 ± 0.105     | 1.618 ± 0.298     |
| 2.175              | in-dist (q75)         | Phase Trajectory + Sync Loss (main) | 1.885 ± 0.271        | 0.290 ± 0.271         | 0.699 ± 0.200     | 1.312 ± 0.424     |
| 2.175              | in-dist (q75)         | Sync v2 (Velocity + SNR)            | 2.076 ± 0.039        | 0.099 ± 0.039         | 0.842 ± 0.055     | 1.520 ± 0.352     |
| 2.175              | in-dist (q75)         | Phase Continuation + Sync Loss      | 2.095 ± 0.032        | **0.080 ± 0.032**     | **0.869 ± 0.035** | 1.583 ± 0.266     |
| 2.175              | in-dist (q75)         | Phase Continuation + Sync v2        | 2.042 ± 0.123        | 0.133 ± 0.123         | 0.841 ± 0.097     | **1.695 ± 0.348** |
| 2.550              | OOD-high (q75+1.5IQR) | Phase Trajectory + Sync Loss (main) | 2.251 ± 0.040        | **0.299 ± 0.040**     | **0.739 ± 0.033** | 1.305 ± 0.525     |
| 2.550              | OOD-high (q75+1.5IQR) | Sync v2 (Velocity + SNR)            | 2.176 ± 0.080        | 0.374 ± 0.080         | 0.736 ± 0.038     | 1.413 ± 0.304     |
| 2.550              | OOD-high (q75+1.5IQR) | Phase Continuation + Sync Loss      | 2.179 ± 0.099        | 0.371 ± 0.099         | 0.738 ± 0.045     | **1.509 ± 0.248** |
| 2.550              | OOD-high (q75+1.5IQR) | Phase Continuation + Sync v2        | 2.121 ± 0.185        | 0.429 ± 0.185         | 0.697 ± 0.118     | 1.224 ± 0.265     |
