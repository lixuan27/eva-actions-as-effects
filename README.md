# Actions as Effects: Learning World-Centric Representations for Robot Control

**EVA (Effect-based Visual Action)** — work in progress, updated 2026-09-02 (rev 7: the effect-headed policy now **beats the π0.5 baseline on Standard LIBERO (98.50 vs 98.05) and on the full LIBERO-Plus sweep (83.03 vs 80.6, all six perturbation axes)**, and matches the published π0.5 on the official LIBERO-PRO 20-cell protocol (0.5405 vs 0.532); the world-model interface study is now a seven-condition map with three new verdicts — effect and action are *complementary* (joint conditioning is best on every metric), but predicted effects poison conditioning (train/deploy exposure bias), which motivates the self-forced joint world model now training).

Raw robot actions (joint / end-effector deltas) are embodiment-specific and correlate only weakly with what actually changes in the image. EVA replaces them as the interface between policy, world model, and outcome evaluation: alongside each 16-step action chunk, the policy jointly predicts the **visual effect** of that chunk — the future 2D trajectories of 7 gripper keypoints plus a 5×5 scene grid, in both agent and wrist views. A candidate-generation loop then turns this into control: sample K paired {action, effect} candidates with temperature-scaled noise, roll each effect forward with an effect-conditioned video world model (Cosmos-Predict2.5-2B), score the imagined futures with a task-progress critic (RoboReward-8B, LoRA-adapted), and execute the best candidate.

```mermaid
flowchart LR
  O[observation + language] --> P[EVA-Policy π0.5<br>joint flow matching]
  P -->|K candidates| C["{action, effect} pairs"]
  C --> RA[effect rasterizer]
  RA --> W[EWM Cosmos-2.5-2B<br>effect-conditioned video]
  W --> S[Outcome Critic<br>RoboReward-8B + LoRA]
  S --> X[execute best 16-step chunk]
```

## Current results (interim)

| Benchmark | Model | Score |
|---|---|---|
| LIBERO Standard (4 suites, 50 trials/task) | H16 fine-tune (baseline arm, official data) | spatial 98.4 / object 99.0 / goal 98.0 / long 96.8 → **avg 98.05** |
| LIBERO Standard | Data-matched control (same recipe, our replayed data) | 97.6 / 99.0 / 94.6 / 94.6 → avg 96.45 |
| LIBERO Standard | EVA-Policy v1 (same data as control) | 97.6 / 98.6 / 94.6 / 94.4 → avg 96.3 — **the effect head is cost-free**; the entire gap to the baseline is data provenance (the official release silently drops 15.3% of demos; per-suite removal rates match the SR gaps exactly) |
| LIBERO-Plus, full 8,429-task 6-axis sweep | H16 baseline arm | **overall 80.6%** — light 95.5 / background 92.9 / layout 85.6 / language 85.5 / robot 76.6 / camera 55.8 (7th axis "noise" queued after dependency repair) |
| LIBERO-PRO (10 trials/task) | H16 baseline arm | **78.8% over all 49 runnable suites** (asset-repaired; the one excluded suite hits an upstream bddl bug, logged) |
| CALVIN ABC→D, official 1000-sequence protocol | π0.5 anchor arm | **Avg. Len 3.51** (chain SR 90.5/79.6/69.1/60.0/51.8) |
| **World-model video prediction** (200 held-out clips) | **EWM (effect-conditioned), CFG w=1.5** | **PSNR 30.36 / SSIM 0.9496 / LPIPS 0.0201** |
| same protocol | AWM (action-conditioned control) | 29.55 / 0.9428 / 0.0212 — **effect conditioning wins on all three metrics**, reproducing the original claim on a fully modern stack |
| same protocol | EWM unconditional (w=0) | 22.41 — conditioning contributes +7.8 dB; the CFG sweep is a textbook inverted U peaking at w=1.5 |
| **Distribution-level** (same 200 clips, frames 1..16) | EWM w=1.5 / AWM / uncond | FID **8.21 / 7.99 / 12.93** · FVD **31.79 / 32.00 / 91.61** — conditioning (either kind) drives distributional quality; effect vs. action conditioning is statistically indistinguishable here, so the EWM advantage lives in **per-clip controllable fidelity** (PSNR/SSIM/LPIPS), not realism. Regenerated PSNR matches the archived run bit-for-bit on all three arms (protocol identity); GT split-half & noise-scale instrument checks + FVD@200 caveat recorded in the JSON |
| Effect prediction quality (N=500) | EVA-Policy v1 | **ADE 7.02 px** @256² vs. copy-first 16.53 / mean-disp 16.31 / mean-abs 24.98 floors |
| Outcome critic (val 174 pairs) | RoboReward-8B + LoRA | success clips 4.95/5, mismatched instruction 1.16/5, strictly monotone over truncation levels |
| **LIBERO Standard — policy ladder** (50 trials/task) | EVA-Policy v1 → v2 → **v3** | 96.3 (data-gapped) → 97.75 (6× samples; object 100.0) → **98.50 (full repaired data): spatial 99.4 / object 99.6 / goal 97.0 / long 98.0 — beats the π0.5 baseline 98.05**; with equal data the effect head is a net gain, not just cost-free |
| **LIBERO-Plus, full 8,429-task sweep** | **EVA-Policy v3** | **overall 83.03%** vs baseline 80.6 — every axis above baseline: light 96.4 / background 94.2 / language 88.7 / layout 87.7 / robot 80.7 (+4.1) / camera 58.3 (+2.5) |
| LIBERO-PRO, official 20-cell protocol | EVA-Policy v3 | 0.5405 (= v1; π0.5 published 0.532). The Pos (object swap) and Task cells are a protocol wall for both arms (≤0.24 / ≤0.05); Sem 0.95→0.99. Targeted training (libero_90 co-training, init randomization) is the next lever, not more same-distribution steps |
| Pretrain → finetune (naive) | pretrained init, 5K finetune | 92.65 vs 96.3 cold-start at matched budget — **naive effect pretraining hurts control** (−3.65pp; action head drifts during effect pretraining, action loss converges 7× higher). A 15K step-matched arm is running to test whether budget recovers it |
| **World-model conditioning map** (same 200 clips) | GT joint / GT effect / GT action / joint with ctrl zeroed / joint with predicted effect / EWM with predicted effect | PSNR **31.08** / 30.36 / 29.55 / 27.97 / 24.26 / 22.44 — **effect and action are complementary** (joint +0.89 dB over effect-only, best FID 7.61 / FVD 26.86), but a predicted effect *poisons* the joint model (5.29 dB below action-only) and the action pathway co-adapts to the effect channel. Root cause: oracle effects at train time, predicted at deploy time. Fix under test: self-forced effect conditioning (world model predicts its own effects, trains on them, predict-then-condition at inference) |
| Held-out embodiment (AgileX dual-arm, never seen) | pretrained effect head, zero-shot | **FAIL** — 51.6 px vs copy-first floor 24.9 px: effect prediction does not transfer zero-shot to an unseen embodiment at this corpus breadth; RH20T (flexiv/UR5/KUKA, fully calibrated wrist cameras) and EgoDex ego grids are being labeled to test whether transfer emerges with breadth + canonical time normalization |
| **Effect pretraining transfer** (LIBERO fine-tune, step 0) | pretrained effect head (four-corpus mixture, **zero** LIBERO data seen) | effect loss **0.067 vs 1.273** cold-start — **19× lower**, direct evidence the effect space is shared across corpora |
| **Held-out effect prediction vs. pre-registered floors** (RoboSet wrist grid, 2,000 windows) | pretrained model (30K steps) | **ADE 34.6 px / direction-consistency 0.148** vs. best floors 43.3 px / 0.070 — beats all four floors incl. the cross-embodiment DROID-flow floor, paired bootstrap significant on both criteria |

Training/evaluating now: the self-forced joint world model (CWM-SF: effect readout head + self-forcing curriculum + predict-then-condition inference, pre-registered R1–R5), a 15K step-matched pretrain→finetune arm, a libero_90 co-training arm (v4) aimed at the PRO Pos/Env cells, RH20T (flexiv/UR5/KUKA) and EgoDex ego-grid effect labels for the held-out-embodiment test, and the first runs on new PRO-difficulty battlegrounds (LIBERO-X five-level, RoboTwin 2.0 dual-arm, VLABench). Closed-loop candidate selection will use the joint model plus an effect-consensus score (policy-predicted vs world-model-predicted effect agreement) alongside the adapted critic.

## Gallery

### Learned effect prediction vs. ground truth (LIBERO, EVA-Policy v1)

Green = ground-truth future keypoint tracks, red = policy-predicted effect, yellow = query points.

| Agent view (gripper points) | Agent view (2nd episode) |
|---|---|
| ![](assets/effect_pred_agent_1.png) | ![](assets/effect_pred_agent_0.png) |

| Wrist view: scene grid | Wrist view: gripper points |
|---|---|
| ![](assets/effect_pred_wrist_grid_1.png) | ![](assets/effect_pred_wrist_gripper_1.png) |

### Effect label pipeline (pseudo-label generation)

LIBERO replay with exact simulator-state gripper projection (left), CoTracker3 scene-grid tracks in the wrist view (right):

| Gripper 7-point projection | Wrist grid tracks |
|---|---|
| ![](assets/libero_gripper_agent.png) | ![](assets/libero_grid_wrist.png) |

### Real-robot pretraining labels — DROID (29,954 episodes labeled)

Calibrated camera projection of the Franka gripper onto real videos (external + wrist cameras, verified to sub-pixel RMSE on motion-consistency checks):

| External camera | Wrist camera |
|---|---|
| ![](assets/droid_ext1.png) | ![](assets/droid_wrist.png) |

| DROID training sample (agent) | DROID training sample (wrist) |
|---|---|
| ![](assets/pretrain_droid_agent.png) | ![](assets/pretrain_droid_wrist.png) |

### Human-hand pretraining labels — EgoDex (314,839 episodes labeled)

68-joint SE(3) hand poses projected through per-frame camera extrinsics; 14 keypoints per hand serve as the human analogue of the robot effect representation:

| Two-hand keypoints | Manipulation close-up |
|---|---|
| ![](assets/egodex_hands_1.png) | ![](assets/egodex_hands_2.png) |

### Scene-grid effect labels for pretraining — RoboSet & DROID

CoTracker3 scene-grid tracks over real kitchen teleop (RoboSet, top + wrist cameras; the corpus ships duplicated trials in its 10-trial files — our pipeline content-deduplicates them) and over DROID wrist streams (stride-4 anchors, 2.17M windows in production):

| RoboSet top camera | RoboSet wrist camera |
|---|---|
| ![](assets/roboset_grid_agent.png) | ![](assets/roboset_grid_wrist.png) |

| DROID wrist grid (AUTOLab) | DROID wrist grid (IRIS) |
|---|---|
| ![](assets/droid_grid_wrist_1.png) | ![](assets/droid_grid_wrist_2.png) |

### World model: effect-conditioned prediction vs. ground truth

16-step rollouts on held-out clips. Top row = ground truth, middle = model prediction, bottom (EWM only) = the sparse effect-raster control video the model is conditioned on (7 gripper keypoints as small gaussians):

Effect-conditioned (EWM, PSNR 30.36):
![](assets/wm_ewm_gt_pred_ctrl.png)

Action-conditioned control arm (AWM, PSNR 29.55):
![](assets/wm_awm_gt_pred.png)

### Cross-embodiment corpus scouting — UR-5e and AgileX (RoboMIND)

Where can the effect representation be tested on a **held-out embodiment**? Two corpus verdicts, decided by probe jobs before committing any download budget. UR-5e (left): a single external top camera, no calibration, and frozen proprio streams — only the 7 agent-view gripper slots are labelable, so UR serves as partial-slot pretraining data. AgileX dual-arm (middle/right): genuine `camera_left_wrist` / `camera_right_wrist` streams whose border-motion ≈ center-motion confirms ego-motion — wrist-grid effect labels are feasible **calibration-free**, making AgileX the held-out-embodiment evaluation corpus (10 smallest tasks, 46 GB, double sha256-verified; the full 2.97 TB subset deliberately not fetched):

| UR-5e: the only camera (external top) | AgileX: left wrist camera | AgileX: front camera |
|---|---|---|
| ![](assets/ur_top_t120.png) | ![](assets/agilex_left_wrist.png) | ![](assets/agilex_front.png) |

### CALVIN ABC→D evaluation stack

Left/middle: calvin_env render smoke (scene D). Right: a decoded frame from the ABC training mirror — orientation/color conventions verified against the renderer, and the gripper open/close semantics of the action stream pinned by a 58:0 self-consistency vote before any training run.

| Static camera | Gripper camera | Training-data frame (scene ABC) |
|---|---|---|
| ![](assets/calvin_static.png) | ![](assets/calvin_gripper.png) | ![](assets/calvin_rlds_frame.png) |

## More

Interim reports (Chinese): [08-30 am](docs/STAGE_REPORT_2026-08-30.md) · [08-30 pm — attribution & data discovery](docs/STAGE_REPORT_2026-08-30_pm.md) · [08-31 — full results table](docs/STAGE_REPORT_2026-08-31.md) · [09-01 — pretraining lands](docs/STAGE_REPORT_2026-09-01.md) · [**09-02 — v3 beats the baseline on Standard + Plus; world-model conditioning map; CWM-SF design**](docs/STAGE_REPORT_2026-09-02.md) · [CWM mainline design (EN/ZH)](docs/design_cwm_mainline.md)
