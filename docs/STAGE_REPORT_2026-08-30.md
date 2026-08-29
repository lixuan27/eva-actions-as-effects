# Actions as Effects (EVA) — 阶段报告 · 2026-08-30

本项目在复现并强化实验室前作（arXiv 2608.24101，代码与模型已散失）的基础上，构建一个以"动作的预期视觉效应"为核心表征的机器人操作系统。原论文的核心洞察是：机器人的原始动作指令（joint/EEF deltas）是 embodiment-specific 的，与图像空间的变化只有微弱的对应关系，因此既不是世界模型理想的 conditioning 信号，也不是策略与评价器之间理想的接口。取而代之，我们让策略在输出动作的同时，联合预测这个动作将在图像空间引起的一组关键点运动——夹爪上 7 个固定点在未来 16 步的 2D 轨迹，加上腕视角下 5×5 场景网格点的运动。我们把这一中间表征称为 Effect-based Visual Action（EVA）：raw action 描述"机器人怎么动"，EVA 描述"这个动作预期让世界发生什么视觉变化"。整个系统由三个组件构成闭环：EVA-Policy（π0.5 骨干，联合 flow matching 同时生成 action chunk 与 EVA）、效应条件世界模型 EWM（Cosmos-Predict2.5-2B，以 EVA 光栅化后的空间控制信号预测未来视频）、以及结果评价器 OC（RoboReward-8B，对预测视频按任务指令打 1-5 进度分）。推理时策略经温度放大的初始噪声一次性采样 K 个 {action, EVA} 候选对，世界模型为每个候选 rollout 未来视频，评价器选出最优，机器人执行对应动作的完整 16 步。

相比原作，我们在保持研究问题与管线结构完全不变的前提下做了五个现代化替换：点跟踪伪标签从 CoTracker 换成 CoTracker3（带 visibility×confidence 掩码）；世界模型从 SVD+ControlNet 换成 Cosmos-Predict2.5-2B（EWM 用控制视频经 VAE 编码后在 patch-embed 处零初始化并联注入，且在网络内结构性置零 action 通路防泄漏；AWM 对照臂直接从官方 robot/action-cond 权重初始化）；评价器从 InternVL2/VLAC 换成 RoboReward-8B 并在自产语料上 LoRA 适配；机器人数据池按单臂 Franka 口径扩充（DROID 为主 + RoboSet Teleoperation + RoboMIND Franka 子集，明确排除 cross-embodiment）；评测战场从原文自建的 20 任务 LIBERO-INTEGRAL 换成 Standard LIBERO + full LIBERO-PRO + full LIBERO-Plus（10030 任务七扰动轴）+ CALVIN ABC→D。

```mermaid
flowchart TB
  subgraph 训练数据与标签
    L[LIBERO 2000 demos<br>重放渲染 256²] -->|sim 精确投影| G7[夹爪 7 点效应标签]
    L -->|CoTracker3 窗口式| G25[5×5 网格效应标签]
    D[DROID 76K RLDS] -->|标定投影 29,954 eps| DG[DROID 夹爪效应 sidecar]
    E[EgoDex 314,839 eps] -->|68 关节 SE3+内外参投影| EH[人手 14 点效应 sidecar]
  end
  subgraph 训练
    G7 & G25 --> P1[EVA-Policy 微调<br>π0.5 + 效应头 联合 flow matching]
    DG & EH -->|1:2 robot:human 混采| P0[效应预训练 30K 步<br>action 仅 robot / 效应头全数据]
    P0 --> P1
    G7 & G25 --> WM1[EWM: Cosmos-2.5-2B<br>+效应光栅控制分支 25K 步]
    G7 & G25 --> WM2[AWM 对照: action 条件<br>官方 robot/action-cond 初始化]
    RB[重放截断语料 3.4K 对] --> OC1[OC: RoboReward-8B<br>LoRA rubric 适配]
  end
  subgraph 推理闭环
    O[观测+指令] --> K[TSR 采样 K 个action+EVA候选]
    K --> R[效应光栅化 agent红/wrist蓝]
    R --> W[EWM 批式 rollout K 段视频]
    W --> S[OC 期望分打分]
    S --> X[argmax 执行完整 16 步 chunk]
  end
  P1 --> K
  WM1 --> W
  OC1 --> S
```

训练设置上，所有 LIBERO 系微调臂从同一个 pi05_libero 检查点热启，execute-all-16 协议（H=16 全执行，与 openpi 默认 replan-5 明确区分），cosine 学习率且 decay_steps 恒等于总步数（吸收了兄弟项目"中途快照不可比"的教训）。目前的臂谱是：Arm1 = 官方数据 H16 微调（5K 步 batch 64）；Arm1m = 同配置但换我们重放的数据集（隔离数据差异）；Arm2 = EVA-Policy v1（效应头联合训练，λ=1，5K 步）；v2 强化臂 = 15K 步 batch 128（约 6 倍样本量）；预训练臂 = pi05_base 起、DROID+EgoDex 1:2 混采 30K 步 batch 64（对齐原文完整配方，action loss 仅对 robot 样本、效应 loss 全数据、网格 slot 暂 mask），之后接 LIBERO 微调。世界模型两臂各 25K 步 global batch 16、17 帧 256²、空文本 embedding（避开 15G 文本编码器依赖）。工程侧为本集群沉淀了一整套补丁（NFS FileLock 重定向、tensorstore ENOLCK、cgroup CPU 亲和容错、CoTracker3 上游 batch bug vendor 修复），全部封装成可复用层。

预期结果按原文靶标设定：Standard LIBERO 上四臂排序应为 π0.5 ≤ EVA-Policy ≤ +AWM 重排 < 全系统（原文 96.8→98.0→98.0→98.3）；视频指标上 EWM 应全面显著优于 AWM（原文 sim agent 视角 PSNR 24.5 vs 15.1）；OOD 战场上效应条件的收益应集中在 camera/robot-init 等视觉扰动轴；K=5 应已恢复大部分重排序收益。我们的强化目标是在预训练+更充分训练后，各项超过原文对应数字。

**已产出的全部有效实验结果**（截至 2026-08-30 00:20）：

| 战场 | 模型/臂 | 结果 |
|---|---|---|
| Standard LIBERO（4 suites, 50 trials/task, execute-16） | Arm1 官方数据 H16 | spatial **98.4** / object **99.0** / goal **98.0** / libero_10 **96.8** → **avg 98.05**（原文 π0.5 96.8、原文全系统 98.3；libero_10 超原文最好值 +2.8pp） |
| 同上 | Arm2 EVA-Policy v1（无预训练） | spatial 97.6 / object 98.6 / goal 94.6 / libero_10 94.4 → **avg 96.3**（≈原文 π0.5 档；效应头无灾难性成本，差距归因等 Arm1m） |
| Standard LIBERO（replan-5 官方口径锚点） | π0.5 pretrained | spatial 98.2 / goal 97.2 / libero_10 91.0 / object 99.2 |
| **LIBERO-Plus 全量**（8429 任务六轴, TRIALS=1 官方协议） | Arm1 H16 | **总体 80.6%**。按轴：light 95.5 / background 92.9 / layout 85.6 / language 85.5 / robot 76.6 / **camera 55.8**（camera 为最脆弱轴=效应条件主攻面；noise 轴因环境 stub 依赖暂缓并如实登记） |
| LIBERO-PRO（10 trials/task） | Arm1 H16 | 已完成 29/143 个 10-task suite，均值 **71.2%**（4 个 shard 作业部分产出后退出，幂等续跑中） |
| 效应表征质量（N=500, 256² 像素误差） | EVA-Policy v1 | **ADE 7.02px / FDE 更低阶**，vs predict-first 16.53 / predict-mean-disp 16.31 / predict-mean-abs 24.98 —— **三地板全破 2.3-3.6×**；目检预测轨迹与 GT 形状方向一致 |
| 评价器适配（val 174 对） | RoboReward-8B + LoRA | 成功片段均分 **4.95±0.18**（满分 5）/ 错配指令 1.16 / 五档严格单调 / TRUE-MISMATCH 区分度 4.95 vs 1.23；同 runtime 零样本对照 FAIL（3.34/1.84）——构成"评价器质量"消融两档 |
| 世界模型冒烟 | AWM & EWM (Cosmos) | 40 步训练+checkpoint 保存全通；全量 25K 步排队 |
| 闭环编排 | 全链路 MOCK | K=5 候选→光栅→WM→OC→argmax 全链路通，0.5s/决策（mock 后端），15/15 单测绿 |
| CALVIN 评测端 | calvin_env | 冒烟双臂 PASS（0.019s/step EGL）；关键发现=官方评测初始状态程序化生成，无需 517GB 数据 |

数据资产侧：LIBERO 效应标签 2000 episodes 全量（含 noop 过滤、双视角、可见性掩码）；DROID 夹爪效应 29,954 episodes / 867 万帧（占可标定上限的 99.2%，投影链经跨 lab 目检+机械核对双验证）；EgoDex 人手效应 314,839 train + 3,243 test episodes 全标零缺口（68 关节投影，官方元数据一处方向性错误被数值对拍纠正）；RoboSet Teleoperation 396 GiB 与 EgoDex RLDS 422 GiB 均 sha256-vs-oid 全量校验 PASS；CALVIN ABC 训练集 54G 落地（镜像 2 个错位分片被 sha256 定案排除）；RoboMIND 2.2TB 在下载（用户已解 gate）。

**正在进行的任务与进度**（队列时间受集群 FIFO 影响，ETA 为起跑后的运行时长）：

| 任务 | 作业 | 进度 | 起跑后还需 |
|---|---|---|---|
| Arm1m matched-data 对照四 suite（分解数据差异 vs 效应头成本的关键） | 266557-560 | 排队 | ~1.5h/suite |
| **效应预训练冒烟**（200 步定价+目检门） | 266657 | 排队 | ~1h；绿后发 30K 全量（预计 2-4 天，4-8 卡） |
| **EVA v2 强化臂**（15K 步 batch128=6× 样本） | 266593+续跑链 | 排队 | ~19h |
| **EWM/AWM 全量**（25K 步，视频指标复现的主体） | 266577/578 | 排队 | ~15-20h |
| LIBERO-PRO 续扫（剩 ~114 suites） | 待重发（幂等续） | 29/143 | ~8-10h |
| DROID 网格效应全量 | 已定价 25 win/s | 试点完成 | 全量需批量优化后排产 |
| RoboMIND A+B+E 下载（Mac 侧） | sweep | 进行中 | ~26h |
| OC 第二轮适配（EWM 生成 rollout 语料，修生成分布漂移） | 待 EWM | 未开始 | EWM 完训后 ~3h |
| 全系统闭环真后端评测（Phase D） | 待 EWM+OC | 编排代码全就绪 | EWM 完训后即可组装 |

下一个决定性节点：Arm1m 出分（完成四臂归因分解）→ EWM/AWM 完训（复现原文表 1 的视频指标对比）→ 全系统闭环在 Standard/Plus 上跑 K=5 重排序（复现原文表 2/3 的主张并冲击超越）。
