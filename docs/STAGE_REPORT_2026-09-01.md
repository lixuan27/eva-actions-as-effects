# EVA 阶段报告 — 2026-09-01 凌晨

**Actions as Effects: Learning World-Centric Representations for Robot Control**
（复现并超越实验室前作 2608.24101，全部术语用 EVA = Effect-based Visual Action）

## 一、本期头条（相对 08-31 报告的增量）

1. **效应预训练 v2 完训 + 微调终臂在跑**：269148 四语料混采（DROID 夹爪+网格 / RoboSet 网格 / EgoDex 人手）30K 步 11 小时完训。微调终臂 `eva_pi05_libero_ft_v2`（269909）从 pretrain ckpt 热启，**Step 0 效应损失 0.0672 vs v1 冷启动 1.2725（低 19 倍）**，且预训练语料不含任何 LIBERO 数据——效应空间跨语料共享的直接量化证据。
2. **G2 效应表征判决 PASS（双判据配对显著）**：pretrain v2 效应头在 RoboSet 腕部网格 2000 个 held-out 窗上 ADE **34.63px**（最好退化地板 43.27px，−21%）、方向一致性 **0.148**（最好地板 0.070，2.1×），配对 bootstrap 95% CI 双显著，四条预注册地板（含跨本体 DROID-flow 地板）全部大幅超越。诚实边界：RoboSet 在 v2 语料内，本轮属 in-corpus held-out clips。
3. **跨本体语料两判决**：UR 子集（615G，179 文件 sha256 双源验证）确认为**单第三视角相机 + 无标定 + 本体反馈死流**——39 槽中仅 agent 夹爪 7 槽可标，腕部 32 槽不可标；随即转向 AgileX 子集，pilot 确认 **camera_front + camera_left_wrist + camera_right_wrist 三相机（RGB+depth）**，腕视角 ego-motion 实证 ⇒ wrist-grid 真 held-out embodiment 语料成立。最小 10 任务档 46GB 已下载并双源 sha256 验证（全子集 2.97TB 刻意不取），腕部网格标注 pilot 进行中。
4. **官方 LIBERO-PRO 20 格补全中**：Env 维四个 suite 的官方 init 状态生成完毕（bddl 10/10 + init 10/10 全验证），评测枚举器运行时自动纳入，s0/s1 两 shard 在跑。
5. **基础设施**：下载 driver 的静默校验缺陷三处整改（in-driver verify 移除，强制显式 sbatch 复校）；登录节点校验看门狗（~2min SIGTERM）与 `N sha256-checked` 判别器写入持久记忆。

## 二、结果总表（✅=已有定档结果；🎯=进行中实验的理想目标）

| 战场 / 度量 | 对照锚（π0.5 基线） | EVA 结果 | 状态 |
|---|---|---|---|
| Standard LIBERO 四 suite 均值 | 98.05（官方 ckpt 复评） | 96.3（v1，数据差距已归因：官方管线弃 15.3% demo）；96.45（Arm1m，效应头零成本证据） | ✅ |
| Standard LIBERO（v3 全量数据恢复臂） | 98.05 | 🎯 ≥98（拉平数据后应闭合差距） | 🎯 训练中（10.2K/30K 步） |
| Standard LIBERO（预训练→微调终臂 ft_v2） | 98.05；原文全系统 98.3 | 🎯 >98.3（超原文全系统） | 🎯 训练中（1.3K/5K 步） |
| LIBERO-Plus 全轴 | 80.6 | v1 OOD 8 格：均值 −1.3pp（在 −1.75pp 数据差距内），layout 3W1L，10_camera +6.2；全轴扫描部分均值 0.814（20 suite） | ✅ 部分 / 🎯 全轴补齐（s3/s5 在跑） |
| LIBERO-PRO（自建 40-suite 协议） | 78.8 | 49 suite-cell 已产出 | ✅ |
| LIBERO-PRO（**官方 20 格协议**，对照 π0.5 官方 53.3） | π0.5 官方表 0.533 | 0.504（16/20 格）；🎯 补满 20 格（Env 维 4 格评测中） | ✅ 部分 / 🎯 补全中 |
| CALVIN ABC→D 平均链长 | 3.51（我方复评；π0.5 文献 4.313） | 🎯 效应臂 >3.51（标定→build_effects→训练，QOS backlog） | 🎯 排队 |
| 世界模型对照（LIBERO val，PSNR/SSIM/LPIPS） | AWM（动作条件）29.55 / 0.9448 / 0.0234 | **EWM（效应条件）w=1.5：30.36 / 0.9496 / 0.0201**（全指标胜）；效应条件相对无条件 +7.8dB；effect-CFG 呈倒 U，w=1.5 定档 | ✅ |
| 世界模型分布级（同 200 clips，FID/FVD） | AWM 7.99 / 32.00；无条件 w0 地板 12.93 / 91.61 | EWM w1.5：**8.21 / 31.79**——与 AWM 统计不可区分（Δ≪小样本尺度），条件本身驱动分布质量（vs w0 ΔFVD≈60）；**效应优势在逐 clip 可控保真而非真实感，两者不冲突**。三臂重生成 PSNR 与档案逐位吻合=协议同一性铁证；GT 自检（split-half/噪声尺）与 FVD@200 caveat 入 JSON | ✅ |
| 效应表征质量（G2 held-out，ADE px / 方向一致性） | 四地板 43.3–44.8 / ≤0.073 | **34.63 / 0.148**（双判据配对显著 PASS） | ✅ |
| 效应预训练迁移（LIBERO step-0 effect_loss） | 冷启动 1.2725 | **热启 0.0672（19×）** | ✅ |
| Phase D 全系统闭环（K=5 重排序） | 单样本 policy | 闭环跑通（270 决策 0 错误）；OC 域差已定位，OC v2 三门控 kit 就绪 | ✅ 机制 / 🎯 增益（OC v2 backlog） |
| 跨本体 UR5 仿真替换（LIBERO-10 Franka→UR5 零样本） | 原文阶梯 0.17→0.50 | 🎯 冒烟→双臂全量 | 🎯 排队（269261） |
| 跨本体 held-out 效应评测（AgileX wrist-grid） | 同一四地板协议（AgileX 上重算） | 🎯 pretrain 模型显著超地板 = 真跨本体效应泛化 | 🎯 标注 pilot 中 |
| RoboTwin 双臂（效应标签） | — | 标签 pilot PASS（帧×标定×手爪半开度模型全验证） | ✅ 管线 / 🎯 π0.5 双臂接口 |

## 三、当前在跑 / 排队（01:17 快照）

| 作业 | 内容 | 进度 / ETA |
|---|---|---|
| 269909 ft_v2 | 预训练→LIBERO 微调终臂（4 卡 overflow） | 1.3K/5K 步，3.5s/it，ETA ~04:50 |
| 269832 policy v2 | 6× 样本量臂恢复段（4 卡） | 13.2K/15K，ETA ~04:05 |
| 268680 policy v3 | 全量数据恢复臂（2 卡） | 10.2K/30K，~550 步/h，余 ~36h（269611 保险接续已挂） |
| 268959/268960 pro_EVA s0/s1 | 官方 PRO 20 格补全（Env 维在内，overflow） | ~2h 已跑，幂等补缺 |
| 268956/268958 plus_EVA s3/s5 | LIBERO-Plus 全轴扫描收尾 shard | 2.2–2.7h 已跑 |
| 270023 agilex_grid（排队） | AgileX 腕网格 CoTracker 标注 pilot | 等 GPU 槽 |
| 269261 ur5_smoke（排队） | UR5 注入冒烟（2 任务×3 trial） | 等 GPU 槽 |
| 后台 agent | AgileX 标注管线（解压 10 档已完成） | pilot 作业出结果后报告 |

## 四、方法要点备忘（与 08-31 报告一致处从略）

- EVA 39 槽：agent 夹爪 7 + wrist 夹爪 7 + wrist 5×5 网格 25（网格仅腕视角；双臂 L→0-6 / R→7-13）。
- 政策：π0.5 + 效应 suffix 联合 flow matching（效应头零成本证据 Arm1m≈Arm2）。
- 世界模型：Cosmos-Predict2.5-2B + 效应光栅控制分支（零初始化加性注入，动作硬置零）；ctrl_dropout 0.1 → effect-CFG，w=1.5 定档；EMA bf16 服务。
- 选择器：K=5 候选 → EWM rollout → OC 评分 → 执行最优；OC v2 = 分段条件 rollout + GT 效应扰动硬负例 + 50/50 混合，三门控（G-real/G-gen/G-sep median≥0.30）。
- 预训练 v2：四语料混采 30K 步 @4×H200 11h，batch 128；微调 5K 步 lr 2.5e-5 cosine。
- G2 协议：预注册四地板（copy-first / target-mean-disp / target-mean-abs / **cross-embodiment-flow**）+ 配对 bootstrap；同一脚本 `--target` 参数化复用到 AgileX。

## 五、风险与边界（诚实申报）

- G2 当前结论限 in-corpus held-out clips（RoboSet 在 v2 语料内）；真 held-out embodiment 判决等 AgileX 标注完成。
- 官方 PRO 尚差 Env 4 格；partial 0.504 vs π0.5 0.533 的差距与 Standard 上的数据差距同源（v3/ft_v2 出分后应重评）。
- v3 慢（2 卡），36h 尾巴带保险接续；CALVIN 效应臂仍在 QOS backlog 未起跑。
- UR 语料只能做 partial-slot 监督（夹爪 7 槽），fps 未定标（官方三处文档均无，待实测估计）。
