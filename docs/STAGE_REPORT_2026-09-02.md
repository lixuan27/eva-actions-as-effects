**EVA 阶段报告 — 2026-09-02 凌晨**（Actions as Effects: Learning World-Centric Representations for Robot Control）

这个项目复现并超越实验室前作（arXiv 2608.24101，代码与模型散失），核心思想是把机器人动作的表示从"电机怎么转"换成"它将对世界造成什么视觉效应"。raw action（joint/end-effector delta）是以机器人为坐标系的语言，与画面中实际发生的变化只有微弱联系；EVA（Effect-based Visual Action）让 policy 在输出每个 16 步 action chunk 的同时，联合预测一个 39 槽的结构化轨迹张量——agent 第三视角的 7 个夹爪关键点、腕视角的 7 个夹爪点、腕视角 5×5 网格的 25 个场景点，每点带 16 步归一化 2D 轨迹与逐步可见性掩码。网格只铺腕视角（ego-motion 让全画面携带动作几何），双臂本体是同一布局的扩展（新增的 RoboTwin 接口用 42 槽=3 视角×14 双臂点，靠 per-sample view/slot ids 机制承载），数据源缺什么槽就 mask 什么槽——这是跨语料混采预训练与跨 benchmark 适配都能成立的机制底座。

完整系统是四个组件的闭环。Policy 用 π0.5，在 suffix 里并联效应头做 action 与 effect 的 joint flow matching——同一次去噪积分同时产出配对的 {action, EVA}，效应头实测零成本（同数据对照 96.45 vs 96.3）。World model 把 Cosmos-Predict2.5-2B 改造成效应条件预测器（EWM）：39 槽轨迹光栅化成稀疏控制视频（关键点画小高斯斑）经零初始化加性分支注入，raw action 硬置零；训练带 10% 条件 dropout，推理做 effect-CFG（w=1.5 定档，倒 U 实测）。对照臂 AWM 同底座同数据同步数、条件换 raw action。本周新增的第三臂 CWM(O+A+M) 把 AWM 的动作通路与 EWM 的效应通路同时接上（配置差分机器验证仅 3 叶不同）。Outcome critic 用 RoboReward-8B+LoRA 对想象未来打任务进度分（真实帧上验证优秀：成功 4.95/5、指令不匹配 1.16/5、随截断单调；生成帧域差是已定位负结果，v2 适配方案就绪）。推理闭环：温度采样 K=5 个 {action, EVA} 候选 → 各自经世界模型 roll out 想象未来 → critic 打分 → 执行最优。

伪标签全自监督：LIBERO 重放用 simulator state 解析投影夹爪点 + CoTracker3 追腕网格；DROID 走标定投影（亚像素验证）；RoboSet/DROID/AgileX 腕网格走 CoTracker 免标定；EgoDex 31.4 万条人手视频投影每手 14 点（效应监督不需要动作标签，任何"带手的视频"都是数据）。训练数据规模：LIBERO effects 约 2000 集（另有 1693 修复子集）、libero_90 共训语料 4500 集标注中、DROID 29,954 集、RoboSet 4,100 去重 trial、EgoDex 314,839 集、AgileX 300GB（34 任务嵌套阶梯）、RH20T 242GB（flexiv/ur5/kuka 三个非 Franka 腕平台，带完整标定）、RoboTwin 149 集已标注——数据线总账 4.28TB/7,167 文件全过发布方 sha256。训练设置要点：效应预训练 30K 步/batch 128/4×H200/11 小时；LIBERO 政策臂 15K 步 step-matched（v2 6× 样本、v3 全量修复数据、v4 加 libero_90 共训 45.4/54.6 帧份额）；EWM/AWM/CWM 各 25K 步 step-matched；全部臂间比较同 manifest 配对 + bootstrap CI，全部"有效"主张对预注册退化地板。

表征证据链（取代"critic 打分选 action"作为核心证明）现有八级，判决全部落地或在途：可预测性 PASS（ADE 7.02px 对地板 16-25px；预训练头 held-out RoboSet 34.6px 显著胜四地板含跨本体地板）；更好的单一接口 PASS（EWM>AWM 逐 clip 配对全胜 + FID/FVD 打平=优势在可控保真不在真实感）；充分性 FAIL 转化为更强结论——**效应与动作互补**（A+M 比 M 高 0.89dB CI 干净、CWM 全指标最优 FID 7.61/FVD 26.86）；因果使用 PASS（shuffle 干预 Δ_M=10.42dB > Δ_A=8.57dB，FVD 侧 173 vs 88）；机制定位真阴性（增益广谱均匀，非集中于动作-效应歧义态）；本体不变性零样本 FAIL（AgileX held-out 51.6px 比 copy-first 地板差 2 倍——"效应空间跨本体共享"需要训练暴露，催生规范物理时间网格配方与 RH20T 语料）；接口鲁棒性双机制量化（剂量曲线：同 ADE 的 iid 噪声保 12.2% 条件价值、结构化 M̂ 只保 0.4%；**喂错效应比不喂更糟**的 FVD 病理）；8c 修复判决部分成功（robust 微调把恢复率提到 15.7%、治好病理，但 GT 性能掉 2.3dB 且 M̂ 条件仍低于 AWM——按预注册 fallback，表征主张限定在 GT 效应层）。充分性与鲁棒性两个"失败"合流出部署架构结论：**闭环应改用联合条件 CWM(A_k, M̂_k)**——动作在部署时精确可得、锚定候选身份，M̂ 提供空间接地，绕开 M̂ 保真瓶颈（N2b 验证实验在跑）。

战场布局按用户指令重构：Standard LIBERO 降为锚，主线是 PRO 难度级多 benchmark。已定案名单与状态：LIBERO-PRO（官方 20 格协议 + 自建 49-suite 含 OOD 格）、LIBERO-Plus（6 轴 8,429 集）、CALVIN ABC→D、**LIBERO-X**（RSS'26 五级扰动、同栈同协议零距离、P0 冒烟等卡）、**RoboTwin 2.0**（双臂 C2C/C2R 两档、42 槽接口已实现、训练冒烟排队）、**VLABench**（MuJoCo+官方 openpi 适配+官方 π0.5 权重 40.6% 靶、physical-series 任务与效应主张耦合最紧、6-8 人日排期）、MetaWorld（SR 对照臂，语料需双相机重渲染+去特权信息）、RoboCasa365（P2 冻结，栈已在盘成本低）、AXIS（勘探否决：无 harness、其评测集就是 LIBERO-Plus、数据宣称三处不符）。各战场微调起点按权威指南锁定（PRO 用 pi05_libero；RoboTwin/MetaWorld 从 pi05_base；VLABench 用官方 ckpt；禁 pi05_droid），执行铁律=EVA 臂先行、官方发表数字作锚不复跑 baseline。

```mermaid
flowchart TB
  subgraph L["效应伪标签（全自监督，缺槽 mask）"]
    L1[LIBERO/libero_90 重放<br>state 投影+CoTracker] --> S[39/42 槽效应 sidecar]
    L2[DROID/RoboSet/AgileX<br>标定投影+腕网格] --> S
    L3[EgoDex 人手 14 点] --> S
    L4[RoboTwin 双臂 42 槽] --> S
    L5[RH20T 三平台<br>标定全齐, 盘点中] -.-> S
  end
  S --> PT[效应预训练 30K 步] -->|19× step-0 迁移<br>⚠️朴素热启伤控制 -3.65pp| FT[LIBERO 微调各臂<br>v1/v2/v3/v4/ft15k]
  FT --> P[π0.5+效应头<br>joint flow matching]
  subgraph I["推理闭环（Phase D，架构更新中）"]
    O[obs+语言] --> P
    P -->|K=5 候选| C["{action, EVA} 配对"]
    C --> RA[光栅化] --> W["世界模型三臂:<br>EWM(M) / AWM(A) / **CWM(A+M)全指标最优**<br>部署拟用 CWM(A_k, M̂_k) ← N2b 验证中"]
    W --> V[想象未来] --> OC[RoboReward-8B critic<br>v2 适配方案就绪] --> X[执行最优]
  end
  S -->|GT 效应| W
  subgraph B["PRO 难度级战场"]
    B1[LIBERO-PRO 官方20格+49suite]
    B2[LIBERO-Plus 6轴]
    B3[LIBERO-X 五级]
    B4[RoboTwin C2C/C2R]
    B5[VLABench 5 tracks]
    B6[CALVIN ABC→D]
  end
  P --> B
```

**2026-09-02 凌晨增量（本节写于 04:30，覆盖总表中相应行）**：LIBERO-Plus v3 全轴定档 **83.03%**（8,429 集，六轴全部反超基线 80.6，robot +4.1/camera +2.5）；官方 LIBERO-PRO 20 格 v3 版 0.5405（与 v1 持平，π0.5 官方 0.532；Pos/Task 维为协议硬墙，Sem 0.95→0.99）；世界模型条件地形七格定档并出三判决：ctrl-zero FAIL（共适应 −1.58dB）、N2b FAIL（联合模型被预测效应毒化 −5.29dB vs AWM）、8c 部分修复（恢复率 0.4→15.7%、治好"喂错更糟"病理）⇒ 根因统一为条件侧 exposure bias，主攻方案 CWM-SF（读出头+自强迫+两遍推理）已实现、冒烟排队；跨本体语料线：RH20T 标注全量已发（1,942 场景/1.26M 窗/8.5 GPU·h）、EgoDex ego 网格 pilot 实测 34.6 win/s（采纳 100K@stride4，17.6 GPU·h）、AgileX 300GB 嵌套阶梯在盘；新战场：LIBERO-X 零距离集成（冒烟跑中）、RoboTwin 2.0 42 槽双臂接口全链至训练冒烟、VLABench INTEGRATE、MetaWorld 降为 SR 对照臂、AXIS 否决。

**结果总表**（✅=已定档实测；🎯=在途实验的理想目标）：

| 战场 / 度量 | 对照锚 | EVA 结果 | 状态 |
|---|---|---|---|
| Standard LIBERO 四 suite（50 trials） | π0.5 基线 98.05 | v1 96.3（数据差归因）→ v2 97.75（object 100.0）→ **v3 98.50 首次净胜基线** | ✅ |
| Standard，预训练→微调 | v1 冷启 96.3 | ft_v2 5K：92.65（朴素预训练 −3.65pp，诚实阴性）；🎯 ft15k step-matched 判决预算翻盘 | ✅ / 🎯 训练中 |
| LIBERO-Plus 全轴（8,429 集） | 基线 80.6 | v1 79.19 → **v3 83.03（+2.43pp，六轴全反超：light 96.4/background 94.2/layout 87.7/language 88.7/robot 80.7/camera 58.3）** | ✅ |
| LIBERO-PRO 官方 20 格 | π0.5 官方发表 0.532 | v1 **0.5405（已超官方）**；v3 0.5405（持平；Pos 0.24/Task 0.05 为协议硬墙，Sem 0.99）；🎯 v4 定向攻 Pos/Env | ✅ / 🎯 |
| LIBERO-X 五级扰动（新） | π0.5 论文 65.2→18.0（待独立核实） | 🎯 EVA v3 零样本五级曲线（协议与论文微调数字分开申报） | 🎯 冒烟等卡 |
| RoboTwin 2.0 C2C/C2R（新，双臂） | 公开 π0.5 ckpt / MoAE 账本 47-49.5%（量级参照） | 🎯 EVA 42 槽臂 30K 训练→双档评测 | 🎯 冒烟排队 |
| VLABench Track1-6（新） | 官方 π0.5 ckpt 40.6% | 🎯 EVA 叠加臂 | 🎯 集成 6-8 人日 |
| CALVIN ABC→D | 3.51（我方复评） | 🎯 效应臂 >3.51 | 🎯 backlog |
| UR5 零样本整机替换 | π0.5 5.0% | EVA v1 1.0%（双双地板、CI 重叠、无差异可宣称） | ✅ |
| 世界模型逐 clip（PSNR/SSIM/LPIPS） | AWM 29.55/0.9428/0.0212 | EWM **30.36/0.9496/0.0201** 全胜；**CWM(A+M) 31.25 级** | ✅ |
| 世界模型分布级（FID/FVD） | AWM 7.99/32.00；无条件 12.93/91.61 | EWM 8.21/31.79（打平=真实感不牺牲）；**CWM 7.61/26.86 全臂最优** | ✅ |
| 效应预测质量 | 地板 16.3–25.0px | **ADE 7.02px** | ✅ |
| 效应预训练迁移 | 冷启 step-0 损失 1.273 | **0.067（19×），语料零 LIBERO** | ✅ |
| G2 held-out（in-corpus RoboSet） | 四地板 43.3–44.8px / dir≤0.073 | **34.6px / 0.148 双判据显著 PASS** | ✅ |
| G2 held-out embodiment（AgileX 零样本） | copy-first 24.9px | 51.6px **FAIL**（诚实阴性→时间网格配方+适配阶梯） | ✅ |
| 因果使用（shuffle 干预） | Δ_A=8.57dB / FVD 88 | **Δ_M=10.42dB / FVD 173，配对显著** | ✅ |
| 充分性（A+M vs M） | 判据=CI 含 0 | FAIL→**互补结论**：A+M−M=+0.89dB CI 干净 | ✅ |
| 接口鲁棒性（8a/8c） | — | 剂量曲线量化双机制；robust 微调恢复率 0.4→15.7%+治好 FVD 病理，M̂ 仍<AWM（主张限 GT 层）；🎯 N2b 联合条件绕开瓶颈 | ✅ / 🎯 在跑 |
| 闭环 reranking 增益 | 单样本 policy | 机制跑通（270 决策 0 错）；🎯 CWM(A,M̂)+critic v2 拿增益 | ✅ 机制 / 🎯 |

**在途任务与 ETA**（00:40 快照）：PRO v3 官方重扫 4 shard（跑 15-30 分钟，约 3 小时完，出官方 20 格 v3 版）；Plus v3 s4/s5（收尾中，1-2 小时全轴定档）；ft15k（2:39h/约 14h，明午判决）；v4 数据链（标注 array 排队，FIFO 第 6，全链约 21-25 小时后训练可发）；N2b 联合条件验证（agent 实施中，1 卡 20 分钟级）；LIBERO-X 冒烟双作业（等卡，集群 280/280 满）；RoboTwin 训练冒烟 271323（排队，三 PASS 判据预注册）；RH20T 解包盘点（271166 在跑）；8b/8c 链已完。预计明天中午前落地：Plus/PRO v3 定档、ft15k 判决、N2b 判决、LIBERO-X 首曲线；明晚：v4 训练发车、RoboTwin 30K 训练发车。
