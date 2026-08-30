# Actions as Effects: Learning World-Centric Representations for Robot Control

**EVA (Effect-based Visual Action)** — work in progress, updated 2026-08-30 (rev 3: four-arm attribution complete, official-subset discovery, PRO asset repair).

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
| LIBERO-PRO (10 trials/task) | H16 baseline arm | **76.2% over 38/67 runnable suites** (asset-repaired sweep in progress; 25 registered suites ship no static assets in any official channel and are logged as such) |
| CALVIN ABC→D | π0.5 anchor arm | training complete (5K steps); 50-sequence calibration eval queued. Gripper semantics pinned by a 58:0 self-consistency vote, image conventions eyeball-verified |
| Effect prediction quality (N=500) | EVA-Policy v1 | **ADE 7.02 px** @256² vs. copy-first 16.53 / mean-disp 16.31 / mean-abs 24.98 floors |
| Outcome critic (val 174 pairs) | RoboReward-8B + LoRA | success clips 4.95/5, mismatched instruction 1.16/5, strictly monotone over truncation levels |

Effect-conditioned world model (EWM) and action-conditioned baseline (AWM), a 15K-step strengthened policy, and DROID+EgoDex effect pretraining (30K steps, 1:2 robot:human) are training/queued. Full closed-loop reranking evaluation follows.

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

### CALVIN ABC→D evaluation stack

Left/middle: calvin_env render smoke (scene D). Right: a decoded frame from the ABC training mirror — orientation/color conventions verified against the renderer, and the gripper open/close semantics of the action stream pinned by a 58:0 self-consistency vote before any training run.

| Static camera | Gripper camera | Training-data frame (scene ABC) |
|---|---|---|
| ![](assets/calvin_static.png) | ![](assets/calvin_gripper.png) | ![](assets/calvin_rlds_frame.png) |

## More

Interim reports (Chinese): [morning](docs/STAGE_REPORT_2026-08-30.md) · [afternoon — attribution & data discovery](docs/STAGE_REPORT_2026-08-30_pm.md)
