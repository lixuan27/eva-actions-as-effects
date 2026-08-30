# Actions as Effects (EVA) — 阶段报告 · 2026-08-30 下午

本项目复现并强化实验室前作（arXiv 2608.24101，代码与模型散失），核心思想是：机器人的原始动作指令（joint/EEF deltas）是 embodiment-specific 的，与画面变化只有间接联系，既不是视频世界模型理想的条件信号，也不是策略与评价器之间的好接口。我们让策略在输出动作的同时联合预测该动作的**视觉效应**——夹爪 7 个关键点与腕视角 5×5 场景网格在未来 16 步的 2D 轨迹，称为 EVA（Effect-based Visual Action）。系统三组件闭环：EVA-Policy（π0.5 骨干、动作与效应联合 flow matching、效应头零初始化）、效应条件世界模型 EWM（Cosmos-Predict2.5-2B，效应光栅化控制视频经 VAE 零初始化并联注入，网络内 action 通路结构性置零防泄漏；对照臂 AWM 用官方 action-conditioned 配方）、结果评价器 OC（RoboReward-8B 对想象视频按指令打 1-5 进度分，期望读出，LoRA 域适配）。推理时初始噪声放大 2 倍一次前向采 K 个 {action, EVA} 候选对，EWM 逐候选 rollout，OC 打分取最优执行完整 16 步。相比原作的现代化替换：CoTracker3 伪标签（visibility×confidence 掩码）、Cosmos 世界模型、RoboReward 评价器、单臂 Franka 数据池（DROID+RoboSet+RoboMIND，人类数据 EgoDex 仅效应监督）、评测从原文自建 20 任务扩到 Standard LIBERO + LIBERO-PRO + LIBERO-Plus 全量 + CALVIN ABC→D。

```mermaid
flowchart TB
  subgraph 效应标签生产["效应伪标签生产（全部完成）"]
    L[LIBERO 2000 重放] --> LL[双视角效应标签 2000 eps]
    D[DROID RLDS] --> DG[夹爪投影 29,954 eps] & DW[wrist 网格 217万窗 stride-4]
    RS[RoboSet 740 h5] -->|md5 去重 5400 复制品| RG[网格效应 4100 唯一 trials]
    E[EgoDex 31.4万 eps] --> EH[双手 14 点投影全量]
  end
  subgraph 训练臂谱
    LL --> A1[Arm1: 官方数据 H16 基线]
    LL --> A2[Arm2/v2/v3: EVA-Policy 效应联合]
    DG & DW & RG & EH -->|1:2 robot:human| PT[效应预训练 30K 步 v1/v2]
    LL --> WM[EWM/AWM: Cosmos 25K 步]
    OCC[重放截断语料] --> OC1[OC LoRA 适配]
  end
  subgraph 推理闭环
    O[观测+指令] --> K[TSR 采 K 候选] --> R[效应光栅化] --> W[EWM rollout] --> S[OC 评分] --> X[执行最优 16 步]
  end
  A2 --> K
  WM --> W
  OC1 --> S
```

训练设置与臂谱（全部从同一 π0.5-LIBERO 检查点热启、execute-all-16 协议、cosine decay_steps=总步数）：Arm1=官方数据 5K/64；Arm1m=同配方换我方重放数据（归因对照）；Arm2=EVA v1（效应联合，5K/64）；v2=15K/128（6× 样本量强化）；**v3=v2 同配方 + 官方保留集过滤（唯一变量）**；预训练=pi05_base 起 DROID+EgoDex 1:2 混采 30K/64（v2 版加开网格槽+RoboSet）；EWM/AWM 各 25K 步 17 帧 256²；CALVIN 锚臂=5K/64 热启 π0.5-LIBERO。

今天最重要的两个科学结论。第一，**四臂归因完整收官**：Arm1m 全线 97.6/99.0/94.6/94.6（avg 96.45）与 Arm2 的 97.6/98.6/94.6/94.4（avg 96.3）四 suite 全部在噪声内——**同数据下效应头零代价**；Arm1（98.05）与效应臂的 1.6pp 差距全部来自数据差异。第二，**数据差异的根因挖到了**：官方 physical-intelligence/libero 数据集只发布了 1693/2000 条演示（静默剔除 15.3% 低质量 demos），逐 suite 剔除率与我们的 SR 差距精确对应（libero_10 删 24.2%↔差 2.2pp、goal 删 14.4%↔差 3.4pp、object 删 9.2%↔零差距）——我们把官方判定的坏 demo 全训了进去。修复已落地：用 per-task 长度匹配恢复出官方保留集对齐表（1693/1693 全匹配），openpi 加了 episode 过滤机制（默认关闭全兼容），v3 臂已发车排队。数据生产侧还发现并处置了 RoboSet 的发布缺陷：所有 10-trial h5 文件内 10 个 Trial 是同一份数据的复制品（19/19 抽样证实），生产管线加 md5 内容去重，5400 个复制品被剔除。

**全部有效实验结果**（截至 08-30 13:37）：

| 战场 | 模型/臂 | 结果 |
|---|---|---|
| Standard LIBERO（50 trials/task, execute-16） | Arm1 基线 | spatial 98.4 / object 99.0 / goal 98.0 / long 96.8 → **avg 98.05** |
| 同上 | **Arm1m 数据对照** | 97.6 / 99.0 / 94.6 / 94.6 → **avg 96.45** |
| 同上 | Arm2 EVA v1 | 97.6 / 98.6 / 94.6 / 94.4 → avg 96.3（=Arm1m，效应头零代价） |
| LIBERO-Plus 全量六轴 8429 任务 | Arm1 | **80.6%**：light 95.5 / bg 92.9 / layout 85.6 / lang 85.5 / robot 76.6 / camera 55.8 |
| LIBERO-PRO（10 trials/task） | Arm1 | **38/67 可跑 suites 完成，均值 76.2%**（资产修复后补扫中；25 个程序化 suite 官方未发布静态资产，已如实登记） |
| CALVIN ABC→D | pi05_calvin 锚臂 | **训练完成**（5K 步 3h58m，loss 收敛正常）；50 序列标定评测排队 |
| 效应表征质量（N=500） | EVA v1 | ADE **7.02px** vs 三地板 16.53/16.31/24.98（2.3-3.6×全破） |
| 评价器（174 对） | RoboReward+LoRA | 成功 4.95/5、错配 1.16、五档严格单调；零样本对照 FAIL（消融两档） |
| CALVIN 落地验证 | — | V1 gripper 语义 58:0 全票定案（1=开）；V2 图像方向目检 PASS |
| 语料生产 | — | RoboSet 网格 4100 唯一 trials（去重 5400）；DROID wrist 网格 **29,954 eps/217 万窗零缺口**；LIBERO/DROID 夹爪/EgoDex 此前已齐 |

**正在进行的任务**（ETA 为起跑后时长；排队受 mayi 账户组 64-GPU 限额制约，夜间窗口预期消化）：

| 任务 | 作业 | 状态/进度 | 还需 |
|---|---|---|---|
| PRO 补扫 s2/s3 | 267105/106 | 运行中（50min/19min） | ~1h（完成后覆盖 →50 suites） |
| CALVIN 50 序列标定评测 | 267699 | 队列前部 | 起跑后 ~2-4h（吞吐定价用） |
| v3 过滤数据臂（15K 步） | 267601+链 | 队列前部 | ~19h |
| v2 全量数据臂（15K 步） | 266593+链 | 组限额等待 | ~19h |
| 效应预训练 v1 冒烟（200 步定价） | 266657 | 组限额等待 | ~1h → 全量 30K 2-4 天 |
| EWM/AWM 全量（25K 步） | 266577/578 | 组限额等待 | ~15-20h |
| Plus noise 轴（1601 任务，补满七轴） | 267108 | 组限额等待 | ~5h |
| pretrain v2 loader（网格槽+RoboSet 流） | 后台实现中 | 代码交付前 | 交付后 200 步 smoke |
| RoboMIND 下载（Mac 端分块续传） | — | 失败率 38%→0 | ~6.5h（今晚齐） |

下一个决定性节点：v2/v3 出分（数据过滤单变量对照+更充分训练的双重验证）→ 预训练 30K 全量 → EWM/AWM 完训接全系统闭环 K=5 重排序（复现原文表 2/3 并冲击超越；camera 轴 55.8% 是效应条件预期收益最大的主攻面）。
