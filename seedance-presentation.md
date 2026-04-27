# Seedance 系列技术汇报

> 范围：Seedance 1.0 → 1.5 Pro → 2.0  

---

## 一、Seedance 1.0 — 基础视频生成模型

> 论文：arXiv:2506.09113（2025-06）

### 1. 结构

**核心范式**：Causal Diffusion Transformer + 3D VAE + Flow Matching

**推理流程**（论文 Figure: Training & Inference Stage）：

![Training & Inference Stage](./latex/seedance1.0/figures/stage.png)

```
User Prompt ──> Prompt Engineering ──> Optimized Prompt ──> Text-Encoder ──> Base Model (DiT) ──> Diffusion Refiner ──> Outputs
```

**DiT 架构图**（见论文 Figure: Diffusion Transformer Architecture — `figures/framework.png`）：

![DiT Architecture](./latex/seedance1.0/figures/framework.png)

**结构总览（按推理流程）**：

| 推理阶段 | 结构模块 | 功能说明 |
|---------|---------|---------|
| 提示词优化 | **PE 模型** | 基于 Qwen2.5-14B 微调，将用户简短提示转换为密集视频标注格式（动作/摄像机/角色/美学等维度），弥合用户输入与模型期望的 gap |
| 文本编码 | **Text Encoder（LLM）** | 微调的 decoder-only LLM，将密集标注编码为文本 token 序列 |
| 去噪生成 | **DiT（Spatial + Temporal Block × N）** | 核心生成模块。**空间层**：帧内 MMDiT 自注意力（视觉/文本 token 联合计算，独立权重），MM-RoPE 位置编码（视觉 3D + 文本 1D）。**时间层**：跨帧注意力（纯视觉，无文本交互），窗口分割支持全局时间感受野。两层交替堆叠，解耦空间语义与时间运动。通过统一任务公式支持 T2V/I2V/T2I（I2V 时条件图像经 VAE 编码器编码后与噪声帧沿通道维拼接） |
| 超分辨率 | **Diffusion Refiner** | 级联超分：480p → 720p/1080p。以低分辨率视频的 VAE latent 为条件，与扩散噪声拼接输入独立的 DiT |
| 视频解码 | **3D VAE 解码器** | 将潜在表示还原为像素空间视频。VAE 采用 MAGVIT 风格时间因果卷积，压缩比 $(4, 16, 16)$，通道 $C=48$，无 patchify，支持任意分辨率。有"瘦解码器"加速版（2x 加速，无质量损失） |

#### PE 模型（Prompt Engineering）

用户输入的提示词通常简短随意（如"一只猫在跑"），而 DiT 训练时使用的是多维度密集标注（动作、摄像机运动、角色外观、美学风格等）。PE 模型负责弥合这个 gap。

- **基座**：Qwen2.5-14B
- **工作方式**：将用户提示改写为 DiT 期望的密集视频标注格式
- **I2V 和 T2V 分别处理**：两类任务的用户提示风格不同，PE 模型分别训练
- **DPO 消除幻觉**：通过正确/错误改写对的偏好学习，防止 PE 模型"编造"用户未提及的内容

#### Text Encoder（LLM）

微调的 decoder-only LLM，将 PE 模型输出的密集标注编码为文本 token 序列，供 DiT 空间层进行跨模态交互。文本 token 与视觉 token 拼接后一起送入 Transformer。

#### DiT — 核心生成模块

DiT 是 Seedance 1.0 的核心，采用**空间-时间解耦**设计，Spatial Block 和 Temporal Block 交替堆叠 N 层：

**Spatial DiT Block（空间层）**— 决定"画面里有什么"：

- 在**单帧内**做自注意力，视觉 token 和文本 token 联合参与
- 采用 **MMDiT 设计**（参考 SD3）：视觉和文本共享 QKV 投影空间（可交互），但 AdaLN、QKV 投影权重、MLP 各自独立（各自特化）
- 位置编码使用 **MM-RoPE**：视觉 token 用 3D RoPE（时间 + 高度 + 宽度），文本 token 用 1D RoPE
- Q/K 在注意力计算前做归一化，防止训练不稳定

**Temporal DiT Block（时间层）**— 决定"怎么动"：

- 在**跨帧**做自注意力，**仅视觉 token 参与，无文本交互**
- 帧内做窗口分割，每个窗口在时间维度拥有全局感受野
- 位置编码使用标准 RoPE

一句话理解：**Spatial DiT 管单帧内的空间关系，Temporal DiT 管跨帧的时间关系。**

**解耦的设计动机**：文本语义主要影响空间内容，运动模式更多由视觉本身驱动。解耦后两者独立优化，且时间层不引入文本 token 降低计算量。这是 Seedance 与 Wan（完整时空注意力）最核心的架构分歧。

**统一任务公式**：噪声输入与清晰/零填充帧沿通道维连接，二进制掩码标记指令帧。T2V 时所有帧为噪声；I2V 时首帧为条件图像的 VAE 编码、其余为噪声。一套架构、一组权重统一支持 T2V / I2V / T2I。

**原生多镜头**：MM-RoPE 支持交错的视觉/文本 token 序列，多个镜头按时间顺序组织，每个镜头有独立标注，通过位置编码自然拼接。

#### Diffusion Refiner（级联超分）

基础模型生成 480p 视频后，Refiner 将其上采样至 720p / 1080p，增强视觉细节和纹理。

- **条件输入**：低分辨率视频先上采样至目标分辨率，再与扩散噪声沿通道维拼接
- **初始化**：从预训练基础模型初始化，结构与基础模型相同
- **效果**：见论文 `figures/sr_compare.png`（480p → 1080p+SR → 1080p+SR+RLHF，逐步提升细节和美感）

#### 3D VAE

采用 MAGVIT 风格的时间因果卷积架构，编码器和解码器共享同一设计。

- **压缩**：将 $(T'+1, H', W', 3)$ 的 RGB 视频压缩为 $(T+1, H, W, C)$ 的连续潜在表示
- **压缩比**：$(r_t, r_h, r_w) = (4, 16, 16)$，通道 $C=48$
- **因果设计**：$T=0$ 时退化为图像处理，图像和视频统一架构
- **无 patchify**：与 Wan 不同，Seedance 去掉了 DiT 侧的 patchify 操作（参考 DCAE），以适配更高的 VAE 下采样率并追求更好的生成性能
- **训练损失**：L1 重建 + KL 散度 + LPIPS 感知 + PatchGAN 对抗（混合判别器同时建模外观和运动）
- **推理加速**：有"瘦解码器"版本，缩减接近像素空间阶段的通道宽度，2x 加速无质量损失

### 2. 功能

| 功能 | 详情 |
|------|------|
| **T2V（文生视频）** | 原生支持，核心任务 |
| **I2V（图生视频）** | 统一公式支持，无需额外模型 |
| **原生多镜头叙事** | 多镜头按时间序组织，各自独立标注 |
| **电影技法** | 反打镜头、切入/切出、匹配切、动作切 |
| **多风格适配** | 写实（黑白默片、港式、好莱坞）、艺术（动漫、赛博朋克、水墨） |
| **中英双语** | 原生双语提示词支持 |
| **最高分辨率** | 1080p（级联超分） |
| **最长时长** | ~12 秒 |

### 3. 效果

**Artificial Analysis 竞技场（2025-06）**：

| 任务 | 排名 | vs 竞品 |
|------|------|---------|
| T2V | **第 1** | 超 Veo 3 和 Kling 2.0 >100 Elo 分 |
| I2V | **第 1** | 显著超越竞争对手 |

**核心亮点**：
- **单一统一模型同时 T2V/I2V 双 SOTA**（竞品通常仅擅长其一）
- 指令遵循能力突出：精确遵循复杂提示词，是核心差异化优势
- 推理速度：5 秒 1080p 视频仅需 **41.4 秒**（NVIDIA L20，端到端 >10x 加速）

**SeedVideoBench 1.0 内部评估（对标 Kling 2.1 / Veo 3 / Wan 2.1 / Sora）**：

| 维度 | 表现 |
|------|------|
| 运动质量 | 与 Kling 2.1 匹配 |
| 提示跟随 | **领先**（精确遵循复杂指令） |
| 美学质量 | 竞争力强 |
| I2V 保存性 | 运动匹配 Kling，保存性和复杂转换优于 Kling |

### 技术细节

#### VAE encoder 与 LLM 输出特征的融合机制

VAE encoder 输出的视觉 latent 与 LLM 输出的文本特征并不在"输入端"直接融合，而是在 **Spatial DiT Block 内部通过 MMDiT 自注意力**交互。

**Step 1：各自独立 tokenize**

视觉侧（VAE encoder 路径）：
- RGB 视频 → 3D VAE encoder → latent $(T+1, H, W, C=48)$
- 与噪声 latent 沿通道维拼接 + binary mask（统一任务公式）
- 无 patchify，直接展平成视觉 token 序列
- 位置编码：**3D MM-RoPE**（时间 + 高 + 宽）

文本侧（LLM 路径）：
- 密集标注 → decoder-only LLM → 文本 token 序列
- 位置编码：**1D RoPE**

**Step 2：Spatial Block 内部做 MMDiT 自注意力（核心融合点）**

参考 SD3 的 MMDiT 设计：

```
         视觉 tokens          文本 tokens
            │                     │
      ┌─────┴─────┐         ┌─────┴─────┐
      │ AdaLN_v   │         │ AdaLN_t   │   ← 独立 AdaLN（各自特化）
      │ W_q/k/v_v │         │ W_q/k/v_t │   ← 独立 QKV 投影权重
      └─────┬─────┘         └─────┬─────┘
            └────── concat ───────┘
                     │
              ┌──────┴──────┐
              │ Self-Attn   │            ← 共享注意力空间（可交互）
              │ (with QK-Norm)│
              └──────┬──────┘
                     │
            ┌────────┴────────┐
            │                 │
      ┌─────┴─────┐     ┌─────┴─────┐
      │   MLP_v   │     │   MLP_t   │   ← 独立 MLP
      └───────────┘     └───────────┘
```

关键点：
- **共享的是注意力计算空间**——视觉和文本 token 拼成一个长序列共同参与 $\text{softmax}(QK^\top/\sqrt{d})V$，跨模态交互在此发生
- **独立的是权重**——AdaLN、QKV 投影、MLP 在视觉/文本两侧各有一套参数，分别特化
- **MM-RoPE 兼容**：视觉 token 带 3D 位置、文本 token 带 1D 位置，同一注意力矩阵中各算各的相对位置

**MMDiT 里的 concat 在哪个维度？——sequence 维**

需要先区分 Seedance 里两处容易混的 concat：

| concat 位置 | 对象 | 维度 | 目的 |
|---|---|---|---|
| **VAE 输入端**（统一任务公式） | noisy_latent + condition_frames | **channel 维** $(C)$ | 把"条件帧"当作额外通道喂给 DiT，支持 T2V/I2V/T2I |
| **MMDiT Spatial Block 内部** | 视觉 token + 文本 token | **sequence 维** $(L)$ | 让两类 token 进入同一个自注意力 |

MMDiT 的 sequence-dim concat 细节：设某一层某一帧
- 视觉 token：$x_v \in \mathbb{R}^{B \times L_v \times D}$（$L_v = H \cdot W$）
- 文本 token：$x_t \in \mathbb{R}^{B \times L_t \times D}$

经各自 AdaLN + 独立 QKV 投影得到 $Q_v, K_v, V_v$ 和 $Q_t, K_t, V_t$，然后沿 **L 维拼接**：

$$
Q = [Q_v; Q_t] \in \mathbb{R}^{B \times (L_v + L_t) \times D},\quad K, V \text{ 同理}
$$

再做一次**联合 softmax 自注意力**，矩阵形状 $(L_v+L_t) \times (L_v+L_t)$：

```
           K_v       K_t
        ┌────────┬────────┐
  Q_v   │ V→V    │ V→T    │   ← 视觉同时看视觉和文本
        ├────────┼────────┤
  Q_t   │ T→V    │ T→T    │   ← 文本同时看视觉和文本
        └────────┴────────┘
```

跨模态交互在 V→T 和 T→V 两个对角外子块发生；若只走 Cross-Attention（Wan 的做法），只会有 V→T 这一侧单向。注意力算完后再按 $L_v / L_t$ **拆回两支**，各自走独立 MLP——这是 MMDiT 与普通 Joint-Attention 的关键区别。

**Step 3：Temporal Block 不参与融合**

- 只有视觉 token 进入跨帧自注意力
- 文本 token **不进入** Temporal 层（动机：运动模式主要由视觉驱动，且减少计算量）

**与 Wan 的核心差异**：

| | Seedance 1.0 | Wan 2.x |
|---|---|---|
| 文本注入方式 | **MMDiT 自注意力**（视觉/文本同一注意力、共享 QKV 空间、独立权重） | **Cross-Attention**（文本作为 K/V 单向注入视觉） |
| 交互深度 | 更深（双向） | 较浅（单向） |
| 计算开销 | 更高 | 更低 |

#### MM-DiT 与 Spatial/Temporal DiT 的关系

两者不在同一层级——**MM-DiT 是"注意力怎么做"的设计模式**，**Spatial/Temporal 是"DiT 怎么切层"的架构拆分**。Seedance 把两者**正交组合**了：只在 Spatial 层套 MM-DiT，Temporal 层不套。

**三个概念的层级**：

```
        ┌──────────── DiT 主干（N 层交替堆叠）────────────┐
        │                                               │
        │  Spatial Block     ⇄     Temporal Block         │
        │  （帧内注意力）            （跨帧注意力）            │
        │  ├─ MM-DiT 自注意力       ├─ 纯视觉自注意力         │
        │  │  （视觉+文本）          │  （无文本）             │
        │  └─ 独立 AdaLN/MLP        └─ 独立 AdaLN/MLP        │
        └───────────────────────────────────────────────┘
```

| 维度 | Spatial / Temporal DiT | MM-DiT |
|---|---|---|
| **本质** | 架构层面的**空-时解耦**：两种 Block 交替堆叠 | 注意力层面的**多模态融合设计**（源自 SD3） |
| **解决什么** | 把"画面里有什么"和"怎么动"分开建模 | 让视觉与文本 token 在同一 self-attention 中双向交互 |
| **作用范围** | 整个 DiT 主干 | 单个 Block 内部的 Attention 模块 |
| **与另一个的关系** | Spatial Block **采用** MM-DiT；Temporal Block **不采用** | MM-DiT 是 Spatial Block 的**实现方式**之一 |

**为什么 Temporal 层不用 MM-DiT**：

1. **文本语义主要影响空间内容**（人物、场景、构图），对运动模式影响较弱
2. **运动模式主要由视觉本身驱动**（帧间连贯性、物理规律）
3. **降低计算量**：跨帧注意力序列长度 = $帧数 \times L_v$，再塞文本 token 代价更高
4. **避免干扰**：文本 token 参与跨帧注意力可能引入不必要的信号噪声

所以 Temporal 层是 **pure-visual cross-frame self-attention**，文本 token 不进入。

**与其他架构的横向对比**：

| 方案 | 时空切分 | 文本注入 |
|---|---|---|
| **Seedance 1.0** | Spatial / Temporal 解耦 | Spatial 层用 **MM-DiT**（双向） |
| **Wan 2.x** | **Full ST-Attention**（时空不拆） | **Cross-Attention**（单向） |
| **SD3** | 单帧图像，无 Temporal | 全模型都是 **MM-DiT** |
| **原始 DiT (Peebles)** | 单帧图像 | 无文本，仅 class embedding via AdaLN |

一句话总结：
- Seedance = **SD3 的 MM-DiT**（空间层继承） × **视频的空-时解耦**（新增 Temporal 层）
- Wan = 时空不拆 + 传统 Cross-Attn
- SD3 = 只有空间、没有时间

#### Spatial / Temporal Block 如何组织：串联逐层交替

Spatial Block 和 Temporal Block 在 Seedance 1.0 中**串联**——具体是**逐层交替堆叠**（interleaved），不是并联分支。

**数据流走向**：

```
VAE latent + 噪声 ──┐
                    ├──> Spatial Block₁ ──> Temporal Block₁ ──>
LLM text tokens ───┘                │                     │
                          (视觉+文本参与)        (仅视觉参与)
                                                          │
                                                          ▼
                    Spatial Block₂ ──> Temporal Block₂ ──> ...
                    (视觉+文本参与)      (仅视觉参与)
                           │                    │
                           ▼                    ▼
                    ... × N 层交替 ...
                                                │
                                                ▼
                                         Noise prediction
```

论文原文（`latex/seedance1.0/sections/Model_Design.tex:20, 29`）：
> "we build the diffusion transformer with **decoupled** spatial and temporal layers"
> "a multi-modality self-attention layer is applied **exclusively in spatial layers** ... whereas a self-attention layer only processes the visual tokens **in temporal layers**"

**文本 token 的进出机制**：

```
Spatial Block 入口：   [视觉 tokens] + [文本 tokens]   ← 文本进入
     │
     └─ MMDiT self-attention + 独立 MLP
     │
Spatial Block 出口：   [视觉 tokens'] + [文本 tokens']  ← 文本仍在
     │
Temporal Block 入口：  [视觉 tokens'] only              ← 文本被抽出
     │
     └─ pure-visual cross-frame attention + 窗口分割
     │
Temporal Block 出口：  [视觉 tokens''] only
     │
下一个 Spatial Block： [视觉 tokens''] + [文本 tokens']  ← 文本重新拼回
```

- 进 Temporal 层前**先把文本 token 拿出来**（仅视觉参与跨帧注意力）
- 出 Temporal 层后**再把文本 token 拼回去**，给下一个 Spatial 层用
- 文本 token 在 Temporal 层中**不更新**（跳过该层）

**Token 重排的开销**：每个 Block 交界都要 reshape
- Spatial 层：token 按 `(frame, H×W)` 组织，attention 在 `H×W` 维度做（所有帧共享权重并行）
- Temporal 层：token 按 `(H×W 位置, frame)` 组织，attention 在 `frame` 维度做（窗口分割）
- 实现上是 `rearrange` / 轴置换，不涉及 GPU 额外拷贝

**为什么串联解耦能大幅降低计算量**：

把一个原本需要 $O((THW)^2)$ 的时空联合注意力，**拆成两个串联的低阶注意力**：
- Spatial：$O((HW)^2)$，每帧独立并行
- Temporal：$O(T^2)$，每个空间位置独立并行，且有窗口分割进一步降低

总开销 $O(T \cdot (HW)^2 + (HW) \cdot T^2) \ll O((THW)^2)$，当 $T$、$HW$ 都较大时差距显著。这就是 Seedance 标榜"训练和推理效率优势"的核心来源。

**与其他设计的组织方式对比**：

| 方案 | 组织方式 | 单层成本 |
|---|---|---|
| **Seedance 1.0（串联/解耦）** | `[Spatial → Temporal] × N` | 两次 attention，但各自序列短 |
| **Latte（串联/解耦）** | 与 Seedance 类似，但无 MMDiT | 两次 attention |
| **Wan 2.x（Full ST-Attention）** | 每层一次**时空联合** attention | 一次 attention，但序列长度 $= T \cdot H \cdot W$，平方级开销 |
| **Sora / 原生 3D-DiT** | 同 Wan，时空联合 | 同 Wan |

#### 与 Wan 2.1 DiT 的深度对比

前面提到 Seedance 1.0 和 Wan 2.1 是两套**不同哲学**的 DiT 实现。展开到模块级：

**Wan 2.1 DiT 关键设计**（论文 arXiv:2503.20314, `latex/wan/content/4_2_model_training.tex`）：

- **Patchify 模块**：3D 卷积 kernel $(1, 2, 2)$，flatten 成 $(B, L, D)$，序列长度 $L = (1 + T/4) \times H/16 \times W/16$。配对一个 unpatchify 还原
- **Full Spatio-Temporal Attention**：时空不解耦，一整块自注意力覆盖整个序列
- **Cross-Attention 注入文本**：umT5 编码文本，作为 K/V 单向注入视觉 Q
- **Shared AdaLN（AdaLN-single）**：参考 PixArt，仅在首个 block 预测一组全局 scale/shift，**所有 30 个 block 共享**。消融显示共享版本性能与非共享相当但省约 25% 参数
- **I2V 图像注入**：SFT 阶段用 **decoupled cross-attention**（IP-Adapter 风格）把图像 encoder 的全局特征注入 DiT

**模块级对比**：

| 模块 | Seedance 1.0 | Wan 2.1 |
|---|---|---|
| **VAE** | 3D 因果（MAGVIT 风格），压缩 $(4, 16, 16)$，$C=48$ | 3D 因果（Wan-VAE 127M），压缩 $(4, 8, 8)$ |
| **Patchify** | **无**（VAE 侧高下采样直接进 DiT） | **有**：3D conv $(1, 2, 2)$ + unpatchify |
| **注意力拆分** | **解耦 Spatial/Temporal 交替** | **Full ST-Attention**（时空不拆） |
| **文本注入** | **MM-DiT 自注意力**（视觉+文本共同 softmax，双向） | **Cross-Attention**（文本→视觉单向） |
| **AdaLN** | **独立 AdaLN**（视觉/文本两侧各一套，逐 block 独立） | **Shared AdaLN**（首 block 算一套，全部共享） |
| **文本编码器** | 微调 decoder-only LLM | **umT5 5.3B**，双向注意力，强多语言 |
| **位置编码** | **MM-RoPE**：视觉 3D + 文本 1D | RoPE（标准 3D） |
| **I2V 条件化** | 条件帧 VAE latent 沿 **channel 维** concat + binary mask（统一公式） | **Decoupled Cross-Attention** 注入图像特征（另起分支） |
| **参数量/容量** | 未公开具体规模 | 1.3B / 14B 两档 |

**两条技术路线的取舍**：

| 维度 | Seedance 1.0（MMDiT + 空-时解耦） | Wan 2.1（Full Attn + Cross-Attn） |
|---|---|---|
| 跨模态交互深度 | **更深**：每层 Spatial Block 视觉/文本双向交互 | **较浅**：文本仅作为 K/V 注入，不被更新 |
| 时空建模 | 解耦后各自优化；但解耦本身是归纳偏置，可能损失复杂时空耦合 | 完整时空耦合，更适合复杂动作；序列长度平方级开销 |
| 计算开销 | MMDiT 扩展视觉 token 的 attention；Temporal 层无文本，有所节省 | Cross-Attn 便宜；但 Full ST-Attention 序列长、开销大 |
| 参数效率 | 独立 AdaLN 参数多、特化强 | Shared AdaLN 省约 25% 参数，性能持平 |
| 任务统一 | **channel-concat + mask**：单模型覆盖 T2V/I2V/T2I | T2V 基座 + I2V 用额外 cross-attn 分支，模块化但非单模型 |
| 工程可控性 | 解耦层便于独立调优、剖析 | 统一注意力内核，易于 FlashAttention/序列并行 |
| 文本多语能力 | 依赖定制 LLM text encoder | **umT5 双向**优势明显（开源生态加分项） |

**一句话总结 Wan 2.1 路线**：**"少归纳偏置 + 模块解耦 + 开源友好"**——Full ST-Attention 让模型自己学时空耦合；Cross-Attention + Shared AdaLN 极简且易加速；I2V、Personalization、Sound 等下游任务以**独立 adapter / cross-attn 分支**扩展，保持主干纯净，方便社区二次开发（与 Seedance 追求单模型大一统的哲学相反）。

#### Diffusion Refiner 的输入输出

Refiner 是 Base 模型之后的级联超分模块，**输入 LR latent（需先空间上采样到 HR 分辨率）+ HR 噪声 latent，输出 HR latent**。

**论文原文**：
> "the diffusion refiner model is trained with conditioning on the low-resolution (LR) videos. Specifically, **the LR video is upsampled to a high resolution first, then concatenated with the diffusion noise along the channel dimension** to form the input of the diffusion transformer."
>
> "low-resolution **VAE latent space representations** serve as conditional inputs to the super-resolution model"

两段结合说明：条件是 LR **latent**（不是像素），但要先空间插值放大到 HR latent 的 $H \times W$。

**精确数据流**：

```
LR video (480p pixel)
     │
     ▼
VAE encoder  ──> LR latent    shape: (T, H_lr, W_lr, C=48)
     │
     │   空间插值放大（bilinear / nearest，在 latent 上做）
     ▼
LR latent@HR resolution       shape: (T, H_hr, W_hr, C=48)
     │
     │   沿 channel 维 concat
     ▼
[ LR latent@HR (C=48) ; HR noise latent (C=48) ]   shape: (T, H_hr, W_hr, 96)
     │
     │   + text tokens
     ▼
Diffusion Refiner (DiT)
     │   flow matching 去噪
     ▼
HR latent (预测)               shape: (T, H_hr, W_hr, C=48)
     │
     ▼
VAE decoder
     │
     ▼
HR video (720p / 1080p pixel)
```

**要点速查**：

| 问题 | 答案 |
|---|---|
| 输入是 LR latent 吗？ | **是**，但要先在 latent 空间上采样到 HR 的 $H \times W$ |
| 输入到 DiT 的还有什么？ | HR 尺寸的**随机噪声 latent**（与 LR 条件沿 channel 维 concat）+ 文本 tokens |
| 输出是 HR latent 吗？ | **是**，DiT 预测 HR 视频的 VAE latent（flow matching 速度场） |
| 最终 HR 像素怎么来？ | HR latent → **VAE decoder** → 像素空间 HR 视频 |
| Refiner 结构和 Base 一样吗？ | 结构相同（也是解耦 Spatial/Temporal + MMDiT），**从 Base 预训练权重初始化**，只是输入多了 LR latent 这一通道 |
| 是 end-to-end 串联吗？ | **级联（cascaded）**：Base 生成 480p latent → VAE decode → 上采样 → 条件给 Refiner → Refiner 生成 HR latent → VAE decode |

**与 Base 统一公式的一致性**：

Base 模型的**统一任务公式**也是"条件帧 latent + 噪声 latent 沿 channel 维 concat"——Refiner 完全复用了该条件化范式，只是把"条件帧"换成"LR 上采样 latent"。这就是为什么它能**从 Base 权重初始化**并快速收敛——框架、token 组织、MMDiT、MM-RoPE 全都共享。

**HR noise latent 从哪里来**：

HR noise latent 不是从某个模块"计算"出来的——它就是**直接从标准高斯分布采样的随机噪声张量**，形状与 HR latent 完全一致 $(T, H_{hr}, W_{hr}, C=48)$。训练 / 推理两阶段略有差异：

*训练阶段（flow matching）*：

```
ground-truth HR video (720p/1080p pixel)
     │
     ▼
VAE encoder → HR latent  x₀         shape: (T, H_hr, W_hr, 48)

Gaussian 采样 → 纯噪声    ε ~ N(0, I)    shape: (T, H_hr, W_hr, 48)

采样 flow-matching 时间  t ∈ [0, 1]
     │
     ▼
"HR noise latent" (此处即 x_t)：
     x_t = (1 - t) · x₀  +  t · ε       ← 模型的噪声分支输入

模型目标：预测速度场   v = ε - x₀    （条件 = LR latent 上采样 + text）
```

训练时 "HR noise latent" = **干净 HR latent 与纯噪声按时间 $t$ 的插值**，覆盖从近乎干净到纯噪声的整个区间。

*推理阶段*：

```
直接从 Gaussian 采纯噪声：
     x_1 ~ N(0, I)                       shape: (T, H_hr, W_hr, 48)
     │
     │   沿 channel 维与 LR-upsampled latent concat，喂给 Refiner DiT
     │   按 flow matching ODE 逆向积分（NFE 步）
     ▼
x_0 ≈ HR latent
```

推理时 "HR noise latent" = **纯高斯噪声**（$x_1$），没有别的来源。

**关键点速查**：

| 问题 | 答案 |
|---|---|
| HR noise latent 怎么"生成"？ | `torch.randn(T, H_hr, W_hr, 48)`——标准高斯采样 |
| 和 LR latent 有关系吗？ | **无关**——两者在 channel 维 concat，但噪声本身独立于 LR 条件 |
| 形状怎么确定？ | 由目标 HR 分辨率和 VAE 压缩比 $(4, 16, 16)$ 反推：720p 时 $H_{hr}=720/16=45$，$W_{hr}=1280/16=80$ |
| 训练 vs 推理的差异？ | 形状相同；训练时是 $x_t$（干净 latent 与噪声插值），推理时是 $x_1$（纯噪声） |
| 为什么 Refiner 要"从噪声开始生成"而不是直接变换 LR latent？ | Refiner 本质是**条件扩散模型**（不是传统超分网络），生成空间保证细节多样性和高频纹理；LR 条件只给"大结构约束" |

#### 小结：论文明确支持什么，哪些是合理重建

**论文明确支持的内容**：

- Refiner 是 Base 之后的**级联超分模块**：Base 先生成 `480p`，Refiner 再生成 `720p / 1080p`
- Refiner **从 Base 预训练权重初始化**
- Refiner 采用**条件扩散生成**：`LR video` 先上采样，再与 `diffusion noise` 沿 channel 维拼接
- RLHF 章节又明确说：`low-resolution VAE latent space representations` 是超分模型的条件输入
- 全模型训练框架使用 **flow matching with velocity prediction**
- VAE latent 通道数是 `C=48`，并且 DiT 侧 **去掉了 patchify**

**据此可以较稳地重建出的数据流**：

- 条件分支：`LR latent`，通道数 `48`
- 噪声分支：`HR noisy latent`，通道数 `48`
- 主视觉输入：二者沿 channel 维拼接，得到 `96` 通道输入
- 模型输出：不是回传这 `96` 通道，而是只预测 **HR latent 分支** 的更新量；在 flow matching 口径下，就是 `48` 通道的 velocity / update

也就是说：
- `96` 通道是**输入表示**
- `48` 通道是**预测目标**

**为什么要拼接 noise，而不是只用上采样后的 LR 特征**：

- 因为 Refiner 被训练成**条件扩散生成器**，不是普通确定性超分网络
- `LR latent` 提供条件，告诉模型“该长成什么样”
- `HR noise latent` 提供当前去噪状态，告诉模型“现在生成到哪一步了”
- 如果只输入 LR 特征，问题会更接近直接回归超分，模型更容易输出平滑、保守的平均解，而不是学习 `p(HR | LR)` 这样的条件分布

**论文没有明确写出的细节**：

- 上采样到底是在 **pixel 空间** 做，还是在 **latent 空间** 做
- `96 -> d_model` 的具体输入投影怎么做
- `d_model -> 48` 的输出头怎么做
- 具体插值方式是不是 `bilinear / nearest`
- Refiner 的文本条件路径是否与 Base 完全相同
- Refiner 是否逐层完全复用 Base 的全部 block 结构

一句话总结：**论文能确认的是“Refiner = 条件扩散超分模块，输入由 LR 条件和 HR 噪声拼接组成，目标是预测 HR latent 分支”；论文没明说的是这个 `96 -> 48` 在网络内部到底通过什么精确层实现。**

### Q&A

**Q：DiT 架构图表述的是视频生视频的架构？为什么输入还有 video frames？**

A：不是 video-to-video。`figures/framework.png` 展示的是 Seedance 1.0 的**统一任务公式（unified task formulation）**，一套架构 + 一组权重同时支持 T2V / I2V / T2I。

输入端画的 video frames 不是"源视频"，而是**条件帧 + 噪声帧沿通道维拼接**的统一格式：

```
输入 = concat_channel( noisy_latent, condition_frames ) + binary_mask
```

- **condition_frames**：已知的、经 VAE 编码后的"干净帧"或零填充帧
- **binary_mask**：标记哪些位置是"指令帧"（1 = 条件，0 = 待生成）

三种任务如何统一：

| 任务 | condition_frames | mask |
|------|------------------|------|
| **T2V**（文生视频） | 全部零填充 | 全 0（纯噪声去噪） |
| **I2V**（图生视频） | 首帧 = 图片的 VAE latent，其余零填充 | 首帧=1，其余=0 |
| **T2I**（文生图） | 单帧，零填充 | 全 0 |

所以图里画 video frames 是为了覆盖 I2V 这种"有部分帧作为条件"的情形——对 T2V 来说这一路输入就是零。这种设计也天然可扩展到视频续写/插帧（给中间或末尾若干帧作为条件），但论文主线任务仍是 T2V/I2V/T2I，**不是 V2V**。

---

## 二、Seedance 1.5 Pro — 在 1.0 基础上的改变

> 论文：arXiv:2512.13507（2025-12）

### 1. 结构变化：新增音频分支

在 1.0 的 DiT 主干旁边新增一个**独立的音频 DiT 分支**，通过跨模态联合模块连接：

```
                   ┌──────────────┐  跨模态联合模块  ┌──────────────┐
    文本 ────────> │ 视频 DiT 分支  │ <════════════> │ 音频 DiT 分支  │
                   │（继承1.0权重）  │  深层跨模态交互  │（从零预训练）   │
                   └──────┬───────┘               └──────┬───────┘
                          ▼                              ▼
                   ┌──────────────┐               ┌──────────────┐
                   │ 视频 VAE 解码  │               │ 音频 VAE 解码  │
                   │ （继承 1.0）   │               │ （全新开发）    │
                   └──────────────┘               └──────────────┘
```

**结构变化要点**：

| 组件 | 1.0 | 1.5 Pro |
|------|-----|---------|
| DiT | 单分支（纯视频） | **双分支**（视频 + 音频） |
| 跨模态模块 | 无 | **新增**，连接两个 DiT 主干 |
| VAE | 视频 3D VAE | + **新增音频 VAE**（语音/音效/音乐） |
| 任务 | T2V / I2V | + **T2VA / I2VA**（音视频联合） |

**未变**：视频分支架构（解耦空间-时间层、MMDiT、MM-RoPE）、Refiner、PE 模型均继承 1.0。

### 2. 功能变化

| 功能 | 1.0 | 1.5 Pro 变化 |
|------|-----|-------------|
| **音频生成** | ❌ | ✅ **原生音视频联合生成**（非后期叠加） |
| **唇形同步** | ❌ | ✅ 音素级精度，精准对应说话人数量和身份 |
| **多语言/方言** | 中英双语 | + **四川话、台湾国语、粤语、上海话**等方言 |
| **摄像机控制** | 基础 | ✅ **电影级**：环绕、弧形、跟踪、希区柯克变焦、长镜头 |
| **文化适配** | 通用 | + **中国戏曲**（京剧念白节奏、兰花指手势、喜剧眼神） |
| T2V / I2V | ✅ | 维持 |
| 多镜头叙事 | ✅ | 维持 |
| 分辨率 / 时长 | 1080p / ~12s | 维持 |

### 3. 效果变化

**视频维度**（对标 Kling 2.5/2.6、Veo 3.1、Seedance 1.0）：
- T2V 指令遵循**继续领先**
- I2V 高效保持细节一致性
- 与 1.0 基本持平——核心优势从纯视频转移到音视频联合

**音频维度（新增，对标 Veo 3.1 / Wan 2.5 / Kling 2.6 / Sora 2）**：

| 维度 | 表现 |
|------|------|
| **中文音频** | **领先** — 对话/方言/独白清晰，无掉字/读错 |
| **音视频同步** | **超越 Veo 3.1 和 Kling 2.6** |
| **表现力** | 比 Sora 2 更稳定，避免过度夸大 |

### 技术细节

#### 1.0 与 1.5 Pro 的输入模态差异

这个问题需要分成两层看，否则很容易把“新增音频能力”误读成“用户多了一路音频条件输入”。

**第一层：用户侧条件输入（prompt / reference）**

- **Seedance 1.0**：核心任务是 **T2V / I2V**，也就是“文本 → 视频”或“图片 + 文本 → 视频”
- **Seedance 1.5 Pro**：扩展为 **T2VA / I2VA**，也就是“文本 → 音视频”或“图片 + 文本 → 音视频”，同时仍保留 **T2V / I2V**

所以如果只看**用户喂给模型的条件模态**，1.5 Pro 并没有像 2.0 那样显式新增“用户上传音频/视频”这类输入形态；它仍然主要是 **文本 / 图片条件输入**。

**第二层：模型内部联合建模的模态**

- **Seedance 1.0** 本质是 **视觉 + 文本** 联合建模
- **Seedance 1.5 Pro** 升级为 **视觉 + 音频 + 文本** 联合建模

这是两代模型真正的结构性变化。1.5 Pro 在 1.0 的视频 DiT 主干旁边新增了 **audio DiT 分支** 和 **audio VAE**，并通过 **Joint Module** 与视频分支做深层跨模态交互。换句话说，1.0 是“文本/图片条件下生成视频”，而 1.5 Pro 变成了“文本/图片条件下联合生成视频和音频”。

**一个容易混淆的点**：

- `Data.tex` 里出现的 “videos, images, audio, and text” 说的是**训练数据管线**需要处理的多模态数据
- 它不等于“用户推理时可以直接上传音频作为条件”

因此更准确的结论是：

| 维度 | Seedance 1.0 | Seedance 1.5 Pro |
|---|---|---|
| **用户条件输入** | 文本 / 图片 | **仍主要是文本 / 图片** |
| **输出** | 视频 | **视频 + 音频** |
| **模型联合建模模态** | 视觉 + 文本 | **视觉 + 音频 + 文本** |
| **新增任务** | T2V / I2V | **T2VA / I2VA** |

#### 1.5 Pro 的多模态特征融合机制

论文架构图（`figures/model.png`）：

![1.5 Pro Dual-Branch DiT](./latex/seedance1.5pro/figures/model.png)

这一节把 1.5 Pro 的特征融合拆成三层来看：**分支内融合**、**分支间融合**、**I2VA 条件传递**。

**整体流程**：

```text
User Prompt
   -> PE 模型
   -> caption-style audio/visual prompt
   -> text tokens

Image / Video
   -> video VAE
   -> visual latents

Audio target space
   -> audio VAE
   -> audio latents

visual + text -> video DiT
audio  + text -> audio DiT
video DiT <-> Joint Module <-> audio DiT
```

**1. 分支内融合：文本如何进入两个 DiT**

根据 `Model_Design.tex:15` / `Model_Train.tex:2`，1.5 Pro 不是把所有模态一开始就做 early fusion，而是先走**双分支**：

- `video DiT` 处理 **visual + text**
- `audio DiT` 处理 **audio + text**

文本对 audio DiT 的控制可分成**直接注入 + 间接桥接**两条路径：

**路径 A：text token 直接进入 audio 分支**（主通道）
- Audio DiT 本身就是 **MMDiT 架构**（论文明说 "MMDiT-based audio branch"）
- 文本 token 与 audio token 在 audio 分支内部**同一 self-attention 里联合 softmax**——沿用 1.0 video 分支的 MMDiT 套路
- Audio DiT 里也有 $Q = [Q_\text{audio}; Q_\text{text}]$ 的 sequence-维拼接

**路径 B：Joint Module 桥接 video 分支的"文本-调制特征"**（辅通道）
- Video DiT 先把文本语义消化进视觉特征
- Joint Module 把 video-side 特征注入 audio 分支（双向箭头）
- 让 audio DiT 能看到"被文本调制过的视觉表征"——保证唇形同步、音画事件对齐

**caption 本身是"video/audio 合一"的密集标注**（`Data.tex:35-40`）：
> "we further **added audio descriptions in the caption, covering multiple types such as dialogue, music, and sound effects**"

所以同一条文本 token 序列既对 video DiT 解释"画什么"，又对 audio DiT 解释"放什么声音"。

**2. 分支间融合：Joint Module 如何交换 video/audio 特征**

Joint Module 是 1.5 Pro 实现"原生音视频联合生成（非后合成）"的**关键结构件**。没有它，两个 DiT 就只是共享同一份文本条件的并行模型，很难做到严格的唇形同步和事件对齐。

**论文明确内容**：

| 属性 | 描述 |
|---|---|
| **位置** | video DiT 和 audio DiT 两个主干之间的桥接模块 |
| **作用** | "Structural bridge, enabling the effective learning of cross-modality information" |
| **连接性** | **双向**——`Video DiT ↔ Joint module ↔ Audio DiT`，两个方向都有箭头 |
| **目标** | 保证 **时间同步（temporal synchronization）** 和 **语义一致性（semantic consistency）** |
| **训练状态** | 可训练（图中带火焰图标）；训练时**所有模块**（两个 DiT + Joint）全部更新 |
| **初始化** | video 分支从 Seedance 1.0 Pro 权重，audio 分支从零预训练；Joint module 本身未明说 |
| **设计基座** | "Based on MMDiT architecture" + "deep cross-modal interaction" |

**论文未公开的细节（paper 刻意低调）**：
- 具体层数（是每层都有？还是每 N 层插一个？）
- 内部算子（cross-attn / concat-then-self-attn / gated fusion）
- 参数量
- video token 与 audio token 的**时间对齐方式**（两者时间尺度相差数量级）

**合理推断（reasoned guess，有依据但非论文官方口径）**：

*最可能的实现：Bidirectional Cross-Attention 块*

```
            Video DiT 第 k 层输出 x_v
                        │
                        ▼
        ┌───────── Joint Module ─────────┐
        │                                │
        │   ┌──────────────┐             │
        │   │ Cross-Attn:  │  ← K/V      │    Audio DiT 第 k 层输出 x_a
        │   │ Q=x_v, KV=x_a│             │              │
        │   └──────┬───────┘             │              │
        │          │                     │              │
        │          ▼                     │              │
        │   Δx_v (audio-aware update)    │              │
        │                                │              │
        │   ┌──────────────┐             │              │
        │   │ Cross-Attn:  │  ← K/V ─────┼──────────────┘
        │   │ Q=x_a, KV=x_v│             │
        │   └──────┬───────┘             │
        │          │                     │
        │          ▼                     │
        │   Δx_a (video-aware update)    │
        └────────────────────────────────┘
                        │
              (加回各自分支作为残差)
                        │
                        ▼
              Video DiT 第 k+1 层 / Audio DiT 第 k+1 层
```

为什么这么猜：
1. 双向箭头 → 两方向都要更新
2. "Deep cross-modal interaction" → 多层插入而非一次融合
3. MMDiT 血统 → cross-attn 比 MLP-based 融合更符合 DiT 家族惯例
4. 行业先例：Meta MovieGen audio、JEN-1、diffsound 等类似工作多采用双向 cross-attn

*次可能：Joint Self-Attention —— video 与 audio token 拼接做一次 self-attn*

```
第 k 层：
   [x_v; x_a]  ──> concat(L_v + L_a 维) ──> joint self-attn ──> 拆回 x_v', x_a'
```

这个方案更接近 SD3 MMDiT 对 vision/text 的处理，把"text"换成"audio"；与论文反复强调的 "**MMDiT architecture** based" 高度契合，也可能是更准确的解读。

*可以排除的方案*：
- **单向 cross-attn（仅 audio ← video）**：与图中双向箭头矛盾
- **完全 early fusion**（一开始就把两类 token 拼在一起）：与"双分支"的说法矛盾

**3. I2VA 的条件传递路径**

如果任务是 `I2VA`，参考图像不会直接喂给 audio DiT，而是先进入 **video 分支**，再通过 **Joint Module** 间接影响音频生成。

因此可以把 1.5 Pro 里的控制信号分成三层：

| 层级 | Audio DiT 接收到的控制信号 | 来源 |
|---|---|---|
| **L1 直接** | 音频相关的文本 token（对白/音乐/音效描述） | caption 里的音频段落 |
| **L2 间接** | 被文本调制的 video 特征 | Joint Module 从 video DiT 桥接 |
| **L3 条件（I2VA 时）** | 图像 condition 特征 | 通过 video 分支经 Joint Module 传递 |

**时间对齐：论文未答但必须解决的硬问题**

- **Video token**：视频 VAE 的时间压缩比是 `4`，所以若输入是 **5 秒、24fps**，原始共有 `5 × 24 = 120` 帧，压缩后约 **30** 个时间步。

- **Audio token**：论文没有公开 audio VAE 的时间下采样率。若只作示例，假设 audio latent 是 **50 Hz**，则 **5 秒**对应约 **250** 个时间步。

- 这样算下来，在这个示例里 audio/video 的 latent 时间维比例约为 **250 / 30 ≈ 8.3**。

也就是说，**进入 latent space 后，两者时间维仍有明显尺度差异，但还不能说“差几个数量级”**。只有在原始信号空间里，`24 fps` 对比 `16/48 kHz`，才可以说 audio 的时间分辨率高出约 `10^2 ~ 10^3` 倍。

Joint Module 如何把它们对齐到同一时间戳？可能的方式：
1. **RoPE 时间戳对齐**：给 video / audio 都标绝对或相对时间戳，cross-attn 按时间 bias 自然对齐
2. **预插值对齐**：把 audio 时间轴 downsample 到匹配视频 $T$，或反之 upsample
3. **Learned bias**：Joint Module 自己学时间对齐

论文未给答案，但这很可能是该模块真正的技术复杂性所在。

**小结（paper-supported 口径）**：Joint Module 是双分支 DiT 之间的**可训练、双向、逐层（可能）**桥接模块，基于 MMDiT 设计范式，负责跨模态信息交互，保证时间同步和语义一致。具体算子论文未明说，主流猜测是 bidirectional cross-attention 或 joint self-attention on concatenated tokens。

---

## 三、Seedance 2.0 — 统一多模态端到端生成

> 2026-02 发布，已有论文源码（见 `latex/seedance2.0`）

### 1. 结构变化

- **从音视频联合生成，升级为统一四模态音视频联合生成框架**：把 `text / image / audio / video` 四类输入统一纳入同一个 multi-modal audio-video joint generation framework
- **参考、编辑、续写/扩展并入同一系统**：不再只是 `T2V / I2V` 外加少量控制，而是把 `reference / editing / continuation / extension` 都纳入统一多模态框架
- **控制侧增强**：支持组合 `text + image + video + audio` 参考，也可直接参考 `text-based storyboards`，并具备基础的 shot sequencing / visual presentation reasoning 能力
- **音频生成模块升级**：论文明确写到 `upgraded audio generation module`，并集成 `binaural audio technology`，支持双耳/双声道、多轨同时输出，以及更严格的音画时间对齐
- **视频主能力优化目标变化**：重点提升 human motion modeling、temporal coherence、physical plausibility、多主体复杂交互、细微表情与复杂运镜，朝“真实世界复杂度建模”推进

**说明**：2.0 论文没有单独公开 `Model Design` 章节，也没有像 1.5 那样给出明确的双分支结构图；因此这里总结的是论文明确写出的系统级结构更新，而不是更细的 backbone 模块名。

### 2. 功能变化

| 功能 | 1.5 Pro | 2.0 变化 |
|------|---------|---------|
| **输入模态** | 文本 / 图片 | **四类输入**：文本 + 图片（最多 9 张）+ 音频（最多 3 段）+ 视频（最多 3 段） |
| **分辨率** | 1080p | **原生 480p / 720p**（论文口径） |
| **时长** | ~12s | **4-15s** |
| **音频** | 原生联合 | **双耳/双声道 + 多轨输出** |
| **音画控制** | 多语言方言 | 更强音画同步，支持对白 / 环境音 / BGM 分层生成 |
| **导演级控制** | 基础摄像机 | 支持 storyboard 参考 + shot sequencing / visual presentation reasoning |
| **视频编辑** | ❌ | ✅ 定向编辑指定片段/角色/动作 |
| **多参考图** | ❌ | ✅ 最多 9 张同时输入 |
| **多场景叙事** | 多镜头 | + 视频续写 / 扩展 + 专业多镜头叙事 |

#### 2.0 的输入模态与 22 种组合任务

这里的“四模态”指 **4 类输入类型**，不是 `1 + 9 + 3 + 3 = 16` 个模态。论文里的 `22` 种输入，更准确地说是 **R2V（Reference-to-Video）场景下的 22 种输入组合任务**。

这些组合默认都带**文本指令**；差别在于还额外叠加了哪些参考输入。论文正文写的是 `supports 20 of 22 input modalities`，支持矩阵表实际列出 20 行，另有 2 种在正文中被单独点名为“所有模型都不支持”，合起来正好是 22 种。

| 编号 | 任务组 | 输入组合 |
|------|------|---------|
| 1 | 主体参考 | 主体图参考（Image Reference） |
| 2 | 主体参考 | 主体视频参考（Video Reference） |
| 3 | 主体参考 | 主体音视频参考（Audio-Visual Reference） |
| 4 | 主体参考 | 音频 + 主体图联合参考（Audio + Image Reference） |
| 5 | 主体参考 | 主体音视频 + 额外音频参考（Subject Audio-Visual + Audio Reference，**不支持**） |
| 6 | 动作参考 | 视频动作参考（Video Motion Reference） |
| 7 | 动作参考 | 视频动作 + 图片参考（Video Motion Reference + Image Reference） |
| 8 | 动作参考 | 视频动作 + 首帧参考（Video Motion Reference + First Frame） |
| 9 | 特效 / 创意参考 | 特效 / 创意参考（Visual Effects / Creative Reference） |
| 10 | 特效 / 创意参考 | 特效 / 创意 + 图片参考（Visual Effects / Creative Reference + Image Reference） |
| 11 | 特效 / 创意参考 | 特效 / 创意 + 首帧参考（Visual Effects / Creative Reference + First Frame） |
| 12 | 风格参考 | 风格图参考（Style Image Reference） |
| 13 | 风格参考 | 风格图 + 主体图参考（Style Image + Subject Image Reference） |
| 14 | 风格参考 | 风格视频参考（Style Video Reference） |
| 15 | 风格参考 | 风格视频 + 主体图参考（Style Video + Subject Image Reference） |
| 16 | 视频编辑 | 视频指令编辑（Video Instruction Editing） |
| 17 | 视频编辑 | 视频 + 参考图编辑（Video Reference Image Editing） |
| 18 | 视频编辑 | 视频音频编辑（Video Audio Editing，**不支持**） |
| 19 | 续写 / 扩展 | 续写（Continuation） |
| 20 | 续写 / 扩展 | 续写 + 主体图参考（Continuation + Subject Image Reference） |
| 21 | 续写 / 扩展 | 扩展（Extension） |
| 22 | 续写 / 扩展 | 扩展 + 主体图参考（Extension + Subject Image Reference） |

**如何理解这 22 种输入**：
- `reference`：参考已有素材，生成一段新的目标视频
- `editing`：直接修改输入视频本身
- `continuation / extension`：以输入视频为上下文，向后续写或扩展
- `video reference` 不是单一含义，可能是在借主体、借动作、借风格，具体要看它落在哪个任务组里

**与 1.0 / 1.5 的区别**：
- 在 **1.0 / 1.5** 里，用户侧的 `image` 输入本质上是 **reference / condition**，主要对应 `I2V` 或 `I2VA`
- 但这两代并没有把 `video` 正式做成独立的用户侧 `reference` 模态；论文主线仍是 `T2V / I2V`（1.5 额外支持 `T2VA / I2VA`）
- 1.0 里虽然有 low-resolution video 作为 Refiner 条件输入，但那是**模型内部超分链路**，不是用户上传视频给模型做 reference
- 到 **2.0**，`video` 才被明确提升为独立输入模态，可用于主体参考、动作参考、风格参考、编辑、续写和扩展

### 3. 技术细节

#### 多模态联合生成框架

Seedance 2.0 的“多模态联合生成框架”不是单纯把输入模态从 `text + image` 扩成 `text + image + audio + video`，而是把**多模态条件理解、音视频联合生成、参考/编辑/续写统一建模**合到同一个系统里。

- **统一输入侧**：把 `text / image / audio / video` 四类输入放进同一个 multi-modal audio-video joint generation framework，支持单独使用，也支持组合使用
- **统一控制侧**：模型不只读 prompt，还能综合参考图、参考视频、参考音频以及 text-based storyboard，提取构图、运镜、动作节奏、音频特征等控制信号
- **统一生成侧**：目标不是“先生成视频再后配音”，而是原生 joint generation，视觉流和音频流一起生成，并强调严格的音画同步
- **统一任务侧**：论文评测把它落到三大任务族：`T2V`、`I2V`、`R2V`；其中 `R2V` 又覆盖主体参考、动作参考、风格参考、视频编辑、续写、扩展等多种组合任务

一句话概括：**2.0 的多模态联合生成框架，本质上是“多模态条件理解 + 音视频联合生成 + 参考/编辑/续写统一建模”的系统。**

#### 多模态任务如何被分类建模

论文在评测框架里把多模态任务明确拆成 4 组，这能反映 2.0 的系统设计重点：

- **Reference tasks**：主体、动作、特效/创意、风格参考
- **Editing tasks**：主体、风格、场景、音频内容编辑
- **Extension tasks**：剧情续写与无缝扩展
- **Combination tasks**：多种条件联合，例如“参考 + 编辑”的真实工作流组合

这说明 2.0 不是单一生成模型外挂几个控制接口，而是把多模态任务族本身纳入统一建模范围。

#### 多模态输入到底控制哪些维度

论文明确写到，多模态参考输入控制的不只是“像不像参考素材”，而是更细的生成维度：

- **frame composition**：画面构图
- **cinematographic design**：镜头语言/调度方式
- **motion rhythm**：动作与剪辑节奏
- **acoustic characteristics**：声音特征

另外，模型还支持直接参考 **text-based storyboard**，说明它开始面向更完整的创作工作流设计。

#### 音频模块的升级点

相比 1.5，2.0 的音频升级不只是“音质更好”，论文明确提到：

- **binaural audio technology**：双耳/双声道空间音频
- **simultaneous multi-track output**：多轨同时输出
- **分层音频生成**：背景音、环境音、人物旁白可同时生成
- **更严格的音画时间对齐**：强调视觉节奏与音频节奏同步

这一点说明 2.0 的联合生成框架已经不再把音频当成附属输出，而是作为与视频同等重要的生成目标。

#### 论文没有公开哪些关键结构细节

2.0 的论文更偏系统能力和评测展示，公开的结构细节明显少于 1.0 / 1.5。当前论文**没有明确公开**：

- 独立的 `Model Design` 章节
- 类似 1.5 的 backbone 结构图
- token 级的多模态融合方式
- 2.0 版本的 VAE / DiT / Refiner 具体实现细节

所以对 2.0 的介绍，适合停留在“统一多模态联合生成系统”的层面；再往下的模块级实现，就需要明确标注为**论文未披露**。

### 4. 效果变化

| 指标 | 1.5 Pro | 2.0 |
|------|---------|-----|
| 物理准确性（Megaton） | 53.0 | **73.0**（+37.7%） |
| 废片率 | 80%+ | **<10%** |
| Arena T2V 排名 | — | **全球第 1**（Elo ~1268） |
| Arena I2V 排名 | — | **全球第 1**（Elo ~1355） |
| Arena I2V+音频 排名 | — | **全球第 1**（Elo ~1174） |

超越 Kling 3.0、Veo 3、Runway Gen-4.5、Sora。

---

## 四、1.0 → 1.5 Pro → 2.0 速查表

| 维度 | 1.0 | 1.5 Pro（变化） | 2.0（变化） |
|------|-----|----------------|------------|
| **架构** | 单分支 DiT | + 音频分支 + 跨模态模块 | **统一四模态音视频联合生成框架** |
| **VAE** | 视频 3D VAE | + 音频 VAE | 未公开 |
| **分辨率** | 1080p（级联超分） | 同 | **原生 480p / 720p**（论文口径） |
| **时长** | ~12s | 同 | **4-15s** |
| **任务** | T2V / I2V | + T2VA / I2VA | + 多模态参考 / 视频编辑 / 续写扩展 |
| **音频** | 无 | 原生联合 + 唇形同步 | **双耳/双声道 + 多轨输出** |
| **输入** | 文本 / 图片 | 同 | **四模态混合** |
| **语言** | 中英双语 | + 方言 | **多语言 + 方言 + 戏曲/唱歌** |
| **多镜头** | 原生支持 | 同 | + 专业多镜头叙事 + 续写/扩展 |
| **推理速度** | 5s 1080p = 41.4s (L20) | 同量级 | **Fast 版本面向低延迟场景** |
| **Arena 排名** | T2V/I2V 双第一 | 音频维度领先 | **T2V/I2V/I2V+音频 全球第一** |
