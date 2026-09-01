# CWM 主线设计：把「效应 + 动作」联合世界模型做成可部署的控制收益机制

2026-09-02 02:40 定稿（用户指令：主攻方向=CWM，同时用 Motion Effect 与 Action 作为输入；
CAT 跨本体经验为参考；必须直接作用于 benchmark SR 与 WM 视频质量/准确性；保证训练充分性）。

## 0. 实证地形（同 200 held-out clips，全部配对 bootstrap 定档）

| 条件组合 | PSNR | FID / FVD | 含义 |
|---|---|---|---|
| CWM(A_GT, M_GT) | **31.08** | **7.61 / 26.86** | 联合条件全指标最优；效应与动作互补（A+M−M=+0.89dB） |
| EWM(M_GT) w1.5 | 30.36 | 8.21 / 31.79 | 效应是更好的单一接口（>AWM +0.81dB） |
| AWM(A_GT) | 29.55 | 7.99 / 32.00 | 动作单条件 |
| CWM(A_GT, ∅) ctrl-zero | 27.97 | 8.28 / 35.43 | **共适应**：联合模型动作通路依赖效应通道，关掉效应比专用 AWM 差 1.58dB |
| CWM(A_GT, M̂_policy) | 24.26 | 10.36 / 57.40 | **毒化**：错误效应压过正确动作（比 AWM 差 5.29dB） |
| robust-EWM(M̂_policy) | 23.24 | 13.46 / 81.61 | 噪声增强只救回 15.7% 条件价值 |
| EWM(M̂_policy) | 22.44 | 15.40 / 108.80 | ≈无条件地板 22.41；喂错比不喂更糟 |

**诊断**：所有失败共享一个根因——**训练时效应通道永远是 oracle（GT），部署时永远是预测**。
这是条件侧的 exposure bias（teacher-forcing 失配）。噪声增强（8b）模拟不了预测误差的全部结构
（bias_fraction 0.83 的相干平移 + 逐步漂移），且共适应让"关掉通道"也不是退路。
⇒ 修法不能停留在"让模型容忍坏效应"，必须让**部署时的效应生产者进入训练回路**。

## 1. 核心算法：CWM-SF（Self-Forced Effect Conditioning）

联合世界模型的三个改动，全部在现有 cwm_am 架构上增量实现：

**(a) 效应读出头（effect readout）**：DiT 特征上加一个轻量回归头，输出 39 槽×16 步×2 的效应轨迹
（缺槽 mask，与 policy 效应头同格式、同损失）。世界模型因此**自己会预测效应**——
它见过的动作-视频对远多于 policy 的效应监督，读出应当 ≥ policy 的 5.85px（agent 槽）。
辅助效应目标对渲染本身也应有增益（policy 侧"效应头零成本→净增益"的同构预期）。

**(b) 效应自强迫（self-forcing）训练**：条件通道的效应来源按课程混合
{GT-M（oracle） / **模型自己的读出 M̂_WM（stop-grad，来自 ctrl=∅ 的第一遍）** / policy M̂ / 8b 扰动}，
自强迫比例随训练从 0 升到 ≥0.5。模型于是学会两件事：对自身预测误差的形态鲁棒；
把效应通道当"可纠错的建议"而非"真值"。这是 Self-Forcing/DAgger 在条件侧的直接对应。

**(c) 两遍推理（predict-then-condition）**：部署时 (O, A_k) → 第一遍 ctrl=∅ 得 M̂_WM,k →
第二遍以 M̂_WM,k 为条件渲染。训练与部署的效应来源完全一致，exposure bias 消失。
policy 的 M̂ 可作为第三输入或用于一致性检验（§2）。

**预注册判据（同 200 clips，配对 bootstrap 10k）**：
- R1 部署主张：CWM-SF(A, M̂_WM) − AWM 的 CI 下界 > 0；
- R2 代价可控：CWM-SF(A, M_GT) 相对 CWM(A, M_GT) 的掉幅 CI 上界 ≥ −0.5dB；
- R3 兼容 policy 效应：CWM-SF(A, M̂_policy) − AWM 的 CI 下界 > 0（此前 −5.29dB 的翻转）；
- R4 读出质量：M̂_WM 的 agent-槽 ADE ≤ policy 的 5.85px（配对），且 ≪ 四地板；
- R5 视频质量：CWM-SF(A, M_GT) 的 FID/FVD 不劣于 CWM 的 7.61/26.86 超噪声尺（GT 自检）。
任一失败按预注册 fallback 如实报告，不改判据。

## 2. 控制收益机制：效应共识选择（比 critic 更直接的转化）

现状：K=5 候选 → 世界模型渲染 → critic 打任务分 → 选最优。critic 是链上最弱环（域差）。
CWM-SF 提供第二条、更便宜也更"表征本位"的选择信号：
**共识分 = −ADE(M̂_policy,k, M̂_WM,k)**——policy 对自己动作的效应预期与世界模型对同一动作的
效应预测是否一致。一致=该候选的"意图-后果"闭合；分歧=物理不可达/意图不清。
这是"效应作为 policy 与世界模型之间接口"的字面实现：两个模型在效应空间握手。
- 零渲染成本版：读出头第一遍即可给分（不必完整扩散采样）；
- 组合版：共识分 × critic 分（critic v2 就绪后）。
**预注册**：在 LIBERO-10（硬战场）K=5 下，共识选择 SR 相对 (i) 单样本 policy、(ii) best-of-N
序统计零假设（随机挑一个/挑第一个）、(iii) critic 选择，配对 bootstrap；报 variance_fraction。
（`lesson_best_of_n_needs_order_statistic_null` 铁律）

## 3. 跨本体 CWM（CAT 经验的严选整合）

CAT 的三条可迁移结论及其在 CWM 上的落点：
1. **"身份在信号里不在标注里"**（2×2 交换 0.74 vs 41.28）⇒ 共享词表需内容级本体无关信号；
   规范动作向量做不到，**像面位移做得到**。落点：**M 通道是跨本体迁移载体；A 通道用 CAT 规范
   26-D part 分组动作（运动学定义，未见本体上有定义）承载本体特有精度**，不指望它单独迁移。
   这与我们"效应与动作互补"的实证严丝合缝：迁移靠 M，精度靠 A。
2. **Leg X1 四地板**（none/copy-first/shuffled-flow/cross-embodiment-flow）= 我们 G2 协议；
   held-out=RH20T kuka（满 39 槽）。CWM-SF 的读出头在 kuka 上须过四地板 + 读出侧
   predict-zero/mean/nearest-embodiment 三地板；夹爪事件报 flipF1；**下游 SR 有否决权**。
3. **⚠️分辨率×本体共线**（CAT 5b：1080p⟹人手概率 1）——我们更严重：LIBERO 256²、
   RoboSet 424×240、DROID 320×180、AgileX 640×480、RH20T 640×360、EgoDex 1080p，
   **分辨率单独就能识别本体**。强制：v3/CWM 语料做分辨率与宽高比随机化 + res-matched 对照臂，
   否则 held-out 迁移失败无法归因于形态还是清晰度；逐窗记录几何/时基属性（勿按源假定）。

## 4. 训练充分性与执行切分

| 编号 | 内容 | 预算 | 状态 |
|---|---|---|---|
| C1 | CWM-SF 微调臂：cwm_am 25K ckpt 热启 + 读出头 + 自强迫课程 10K 步（4×H200 ~3h）→ R1-R5 | 4 卡 3h + 评测 1 卡 1h | 设计定稿，04:50 限额重置后派发 |
| C1' | CWM-SF 全程臂（从 AWM/EWM 同起点 25K + 自强迫）——若 C1 正，做 step-matched 科学对照 | 4 卡 ~7h | C1 后 |
| C2 | 效应共识选择评测（Phase D harness，LIBERO-10，K=5，三对照） | 2 卡 ~4h | C1 后 |
| C3 | 系统主力 CWM-SF 50K 长训（"训练充分性"）：与 25K 对做科学对照，50K 版做部署 | 4 卡 ~14h | C1 正后 |
| C4 | 规范动作 A 通道（CAT 26-D，RoboTwin/RH20T 数据到位后）+ 分辨率随机化语料 | — | v3 语料后 |
| — | robust-CWM 链（271407-271410，8b 配方）继续作为 C1 的对照臂 | 已在队 | 进行中 |

铁律：预注册先于结果；配对同 clips；零结果带正控制；分支/读出健康遥测；禁"track"用语。
