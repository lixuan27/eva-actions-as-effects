# Actions as Effects (EVA) — 阶段报告 · 2026-08-31 午

本项目复现并强化实验室前作（arXiv 2608.24101，代码与模型散失）：机器人原始动作（joint/EEF deltas）是 embodiment-specific 的，与画面变化联系间接，不是世界模型的好条件、也不是策略与评价器之间的好接口。我们让策略在输出 16 步 action chunk 的同时联合预测其**视觉效应**——夹爪 7 个关键点与腕视角 5×5 场景网格在未来 16 步的 2D 轨迹（EVA, Effect-based Visual Action）。三组件闭环：EVA-Policy（π0.5 骨干、动作与效应在同一注意力块联合 flow matching、效应头零初始化）、效应条件世界模型 EWM（Cosmos-Predict2.5-2B，效应光栅化经 VAE 零初始化并联注入、action 通路结构性置零、训练带 10% 条件 dropout 使 effect-CFG 良定义）、结果评价器 OC（RoboReward-8B images 模式期望读出 + LoRA 域适配）。推理时噪声放大 2 倍批式采 K 个 {action, EVA} 候选，EWM 逐候选 rollout（CFG w=1.5 最优档），OC 打分取优执行。与 CAT 项目的整合给出理论升级：CAT 的 2×2 交换实验独立证明像面位移是唯一构造上跨本体的动作内容信号——EVA 效应恰是此信号，robot+human 混合预训练由此从工程便利升为理论必然。

```mermaid
flowchart TB
  subgraph 数据["效应标签（全部完成）"]
    A[LIBERO 2000 重放] & B[DROID 夹爪 29,954 + wrist 网格 217万窗] & C[RoboSet 4100 唯一 trials] & D[EgoDex 31.4万 双手]
  end
  subgraph 训练["训练臂谱"]
    A --> P1[v1 5K/64 ✅ → v2 15K/128 训练中 → v3 官方保留集 训练中]
    B & C & D --> PT[效应预训练 v1 排队 / v2 30K 训练中]
    A --> WM[EWM/AWM 25K ✅ 完训]
    A --> OC1[OC LoRA ✅]
  end
  subgraph 闭环["推理闭环（smoke 运行中）"]
    O[观测+指令] --> K[K=5 候选] --> R[光栅化] --> W[EWM w=1.5] --> S[OC 打分] --> X[执行最优]
  end
  P1 --> K
  WM --> W
  OC1 --> S
```

训练设置：全部 LIBERO 臂同一 π0.5-LIBERO 热启、execute-all-16、cosine decay=总步数。v2=15K/128（6× 样本）、v3=v2 配方+官方保留集 1693 eps（我们发现官方数据集静默剔除了 15.3% 低质量演示、逐 suite 剔除率与我们的分差精确对应——v3 是数据修复臂）、pretrain v2=30K/64 四语料混采（robot:human=1:2、DROID:RoboSet=92:8、开 wrist 网格槽）。跨本体两翼：训练数据=RoboMIND UR 子体（1.2TiB 下载中，AgileX/人形分级待扩）；测评=RoboTwin 2.0 双臂（调研判决主推：51 任务在盘、π0.5 同栈、双 wrist+sim 状态使效应标签可按 LIBERO 配方生产）。

**结果总表（✅=已有实测 / 🎯=进行中实验的理想目标）**：

| 战场/指标 | 臂/模型 | 状态 | 数字 |
|---|---|---|---|
| Standard LIBERO avg | Arm1 基线（官方数据） | ✅ | **98.05**（spatial 98.4/object 99.0/goal 98.0/long 96.8） |
| Standard LIBERO avg | Arm1m 数据对照 | ✅ | 96.45（证明效应头零代价：与 Arm2 逐 suite 相同） |
| Standard LIBERO avg | Arm2 EVA v1 | ✅ | 96.3 |
| Standard LIBERO avg | EVA v2（15K 强化） | 🎯 | ≥98（更充分训练回收+超越；~4.5h 后完训） |
| Standard LIBERO avg | EVA v3（数据修复） | 🎯 | ~98（回收 1.6pp 数据差；~13h 后完训） |
| Standard LIBERO avg | 预训练→微调终臂 | 🎯 | **>98.3（超原文全系统）** |
| WM 视频预测（200 held-out clips） | EWM w=1.5 | ✅ | **PSNR 30.36 / SSIM 0.9496 / LPIPS 0.0201** |
| 同上 | AWM 动作条件对照 | ✅ | 29.55 / 0.9428 / 0.0212（**EWM 三指标全胜=表 1 主张复现**） |
| 同上 | EWM 无条件（w=0） | ✅ | 22.41（条件重要性 +7.8dB；CFG 曲线倒 U、w=1.5 峰） |
| 全系统重排序 vs 无重排（spatial smoke） | eva_v1+EWM+OC K=5 | 🎯 | SR 差分 >0（原文 +0.3pp 对应物；~3h 出分） |
| LIBERO-Plus 六轴 8429 任务 | 基线（封账锚点） | ✅ | 80.6%（light 95.5/bg 92.9/layout 85.6/lang 85.5/robot 76.6/camera 55.8） |
| LIBERO-Plus 六轴 | EVA v1 | ✅(首批) | camera 轴低于基线（spatial_camera 43.9 vs 54.5——混淆数据差，如实登记） |
| LIBERO-Plus 六轴 | EVA v3 | 🎯 | ≥基线、camera 轴为主攻面（v3 完训后发） |
| LIBERO-PRO 49 可跑 suites | 基线（封账） | ✅ | 78.8%（自制资产修复、libero_10_with_milk=官方 bddl bug 排除） |
| LIBERO-PRO | EVA v1/v3 | 🎯 | ≥基线（EVA s0/s1 排队中） |
| CALVIN ABC→D 1000 seq | π0.5 锚臂（封账） | ✅ | **Avg.Len 3.51**（链长 90.5/79.6/69.1/60.0/51.8；公开榜 π0.5=4.313） |
| CALVIN ABC→D | EVA 效应臂 | 🎯 | >3.51（效应标签管线已交付，标定排队） |
| 效应表征质量（N=500） | EVA v1 | ✅ | ADE **7.02px** vs 三地板 16.53/16.31/24.98（2.3-3.6×） |
| 评价器（174 对） | RoboReward+LoRA | ✅ | 成功 4.95/5、错配 1.16、五档单调（零样本对照 FAIL） |
| G2 held-out 本体效应预测 | 四地板（预注册） | ✅ | ADE 43.3-44.4px 打平、cross-embodiment 地板零迁移（判据锋利化） |
| G2 同格 | pretrain v1/v2 模型 | 🎯 | ADE 显著<43px 且方向一致性≫0.07=无地板可解释的真泛化 |
| RoboTwin 双臂（跨本体测评） | EVA 适配 | 🎯 | 首个完整数字（~1.5-2 周路径；harness 冒烟排队） |

**进行中任务与 ETA**（RUNNING 为实时，PD 等组限额）：pretrain v2 全量（269138 overflow 起跑，30K 步 ~29h）；Phase D rerank smoke（269137 overflow，双臂并跑，~3h 出全系统首个差分）；v2 策略臂（17.5h/22h，~4.5h 完）；v3 策略臂（Step 2100/15000=14%，~13h 完）；EVA Plus s0/s1（3.8h/2.3h，六 shard 全出约需再 1-2 天窗口）；noise 尾段（4.8h 收尾中）；UR 子体下载（~42G+/1229G 持续）；排队：EVA Plus s2-s5、PRO EVA s0/s1、robotwin 冒烟、pretrain v1 冒烟、CALVIN 标定（QOS backlog）。

近两日的方法学产出同样重要：官方数据集隐性剔除的发现与 keep-list 修复机制、RoboSet 发布数据重复缺陷（5400 复制品剔除）、LIBERO-PRO 三层资产缺陷修复（含官方放错位置与彻底缺失的自制补齐）、noise 轴 NumPy 2 兼容根因、CALVIN gripper 语义 58:0 定案与 URDF 指尖 21mm 传感器偏置发现——每一项都以预注册/自动门/目检门的方式固化进管线。
