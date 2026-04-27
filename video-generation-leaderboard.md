# 视频生成模型排行榜（2026 年 4 月）

> 数据来源：Artificial Analysis Video Arena（盲评 Elo）、VBench（自动化基准）  
> 整理日期：2026-04-16  
> 说明：Elo 分数随投票持续变动，以下为 2026 年 4 月中旬的近似快照

---

## 关于 Elo 评分

**Elo** 是一种源自国际象棋的等级分系统，用于量化选手（或模型）的相对实力。在 Artificial Analysis Video Arena 中的工作方式：

1. **盲评对战**：用户看到同一提示词生成的两段视频，不知道分别来自哪个模型，选择更好的一段
2. **动态更新**：每次对战后，胜者加分、败者减分，分差越大的"爆冷"调整幅度越大
3. **基准线**：新模型初始 Elo 为 1000，高于 1000 说明整体胜率 > 50%
4. **解读**：两模型 Elo 差 ~100 分，约对应高分方 **64%** 的胜率；差 ~200 分约 **76%** 胜率

> 优势：完全基于人类主观偏好，避免自动化指标与感知脱节  
> 局限：受投票量和对战匹配分布影响，小样本时分数波动较大

---

## 1. Artificial Analysis Video Arena — T2V 总榜（无音频）

基于用户盲评投票的 Elo 排名，涵盖闭源与开源模型。

| 排名 | 模型 | Elo | 机构 | 开源 |
|------|------|-----|------|------|
| #1 | HappyHorse-1.0 | ~1360 | 阿里（淘天·未来生活实验室） | 声称将开源，尚未兑现 |
| #2 | **Wan 2.5 Preview** | **~1305** | **阿里巴巴** | **✅** |
| #3 | Dreamina Seedance 2.0 720p | ~1268 | 字节跳动 | ❌ |
| #4 | Kling 3.0 1080p (Pro) | ~1246 | 快手 | ❌ |
| #5 | PixVerse V6 | ~1240 | PixVerse | ❌ |
| #6 | SkyReels V4 | ~1234 | 昆仑万维 | ❌ |
| #7 | Grok Imagine Video | ~1232 | xAI | ❌ |
| ... | Runway Gen-4.5 | ~1247 | Runway | ❌ |
| ... | **Wan 2.6** | **~1189** | **阿里巴巴** | **✅** |
| ... | Veo 3.1 | 排名波动中 | Google | ❌ |
| ... | Sora 2 Pro | ~1070 | OpenAI | ❌ |

> 注：Wan 2.5 Preview（Elo ~1305）位列总榜约第 2-7 名区间，是**整体排名最高的开源模型**。Wan 2.6 反而低于 2.5，可能与 2.6 版本侧重功能扩展而非纯 T2V 质量有关。

---

## 2. Artificial Analysis Video Arena — T2V 总榜（含音频）

| 排名 | 模型 | Elo | 机构 | 开源 |
|------|------|-----|------|------|
| #1 | HappyHorse-1.0 | ~1225 | 阿里（淘天） | 即将开源 |
| #2 | Dreamina Seedance 2.0 720p | ~1221 | 字节跳动 | ❌ |
| #3 | SkyReels V4 | ~1135 | 昆仑万维 | ❌ |
| #4 | Kling 3.0 1080p (Pro) | ~1100 | 快手 | ❌ |
| #5 | Kling 3.0 Omni 1080p (Pro) | ~1100 | 快手 | ❌ |

> Wan 系列未出现在含音频 T2V 榜单前列（Wan 2.1/2.2 不具备原生音频联合生成能力）。

---

## 3. Artificial Analysis Video Arena — I2V 总榜（无音频）

| 排名 | 模型 | Elo | 机构 | 开源 |
|------|------|-----|------|------|
| #1 | HappyHorse-1.0 | ~1392 | 阿里（淘天） | 即将开源 |
| #2 | Dreamina Seedance 2.0 720p | ~1355 | 字节跳动 | ❌ |
| #3 | PixVerse V6 | ~1338 | PixVerse | ❌ |
| #4 | Grok Imagine Video | ~1333 | xAI | ❌ |
| #5 | Kling 3.0 Omni 1080p (Pro) | ~1297 | 快手 | ❌ |

---

## 4. Artificial Analysis Video Arena — 开源模型 T2V 排行（无音频）

仅包含开放权重的模型，Elo 来自同一投票池。

| 排名 | 模型 | Elo | 机构 | 备注 |
|------|------|-----|------|------|
| #1 | **Wan 2.5 Preview** | **~1305** | 阿里巴巴 | 开源最强，总榜前 7 |
| #2 | **Wan 2.6** | **~1189** | 阿里巴巴 | 功能更全（S2V/Animate） |
| #3 | LTX-2 Fast | ~1127 | Lightricks | 轻量，推理快 |
| #4 | LTX-2 Pro | ~1126 | Lightricks | |
| #5 | LTX-2.3 Fast | ~1124 | Lightricks | |
| #6 | LTX-2.3 Pro | ~1115 | Lightricks | |
| ... | **Wan 2.2 A14B** | 未公开确切分数 | 阿里巴巴 | MoE 架构，27B/14B active |
| ... | **Wan 2.1 14B** | 未公开确切分数 | 阿里巴巴 | 原始基座论文版 |
| ... | HunyuanVideo-1.5 | 未公开确切分数 | 腾讯 | 13B，电影级写实 |
| ... | Mochi-v1 | 总榜约 #23 | Genmo | 早期开源先驱 |

> 注：Wan 2.1 / 2.2 的确切 Arena Elo 未在搜索结果中获取到，但从总榜排名推断应低于 Wan 2.5/2.6，大致在 ~1050-1100 区间。

---

## 5. Artificial Analysis Video Arena — 开源模型排行（含音频）

| 类别 | #1 | Elo | #2 | Elo | #3 | Elo |
|------|-----|-----|-----|-----|-----|-----|
| T2V | LTX-2.3 Fast | ~971 | LTX-2.3 Pro | ~951 | LTX-2 Fast | ~935 |
| I2V | LTX-2.3 Fast | ~959 | LTX-2.3 Pro | ~956 | LTX-2 Fast | ~952 |

> Wan 系列无原生音频联合生成，不参与含音频开源排行。

---

## 7. VBench 自动化基准排行

VBench 是学术界广泛使用的视频生成自动化评测框架（非人类盲评），覆盖 50+ 模型。

| 排名 | 模型 | 总分 | 质量分 | 语义分 | 开源 |
|------|------|------|--------|--------|------|
| #1 | **Wan 2.1 14B** | **86.22%** | 86.67% | 84.44% | ✅ |
| #2 | Sora | 84.28% | — | — | ❌ |
| #3 | Wan 2.1 1.3B | 83.96% | — | 80.10% | ✅ |
| ... | HunyuanVideo | 排名约 #12 | — | — | ✅ |
| ... | CogVideoX-1.5-5B | 排名约 #15 | — | — | ✅ |

> VBench 侧重自动化指标（时序一致性、美学、运动质量等），与人类盲评（Arena Elo）的偏好存在差异。Wan 2.1 在 VBench 上表现突出但在 Arena 中排名中上游，说明自动化指标与人类感知之间仍有 gap。

---

## 8. 综合分析

### 各梯队划分（T2V 效果，2026-04）

| 梯队 | 模型 | Arena Elo 区间 | 特点 |
|------|------|---------------|------|
| **T0 — 领跑** | HappyHorse-1.0 | 1350+ | 匿名登顶，阿里淘天出品 |
| **T1 — 头部** | Seedance 2.0, Wan 2.5, Kling 3.0 | 1240-1310 | 主流顶级商业/开源模型 |
| **T2 — 强竞争** | SkyReels V4, Grok, PixVerse V6, Runway Gen-4.5 | 1190-1250 | 各有所长 |
| **T3 — 中游** | Wan 2.6, Veo 3.1, Wan 2.2 | 1050-1190 | 开源生态强或功能全面 |
| **T4 — 基础** | Sora 2 Pro, Wan 2.1, Mochi | 950-1070 | 早期产品或基座模型 |

### Wan 系列在排行中的位置总结

| 版本 | 定位 | Arena 排名 | VBench |
|------|------|-----------|--------|
| **Wan 2.5 Preview** | 开源 T2V 最强 | 总榜 ~#7，开源 #1 | — |
| **Wan 2.6** | 功能最全（S2V/Animate） | 总榜中游，Elo ~1189 | — |
| **Wan 2.2 A14B** | MoE 架构，效率最优 | 总榜中下游 | — |
| **Wan 2.1 14B** | 基座论文版 | 总榜下游 | **#1（86.22%）** |

**一句话**：Wan 2.5 是当前开源视频生成的天花板（Arena 总榜前 7），但与 Seedance 2.0 / HappyHorse 等闭源头部仍有 60-100 Elo 差距。Wan 系列的核心价值在于**开源可控 + 低成本部署 + 丰富的模型家族**，而非极限生成质量。

---

## Q&A

### Q: 为什么 Wan 2.5 Preview 的 Arena Elo 比更新的 Wan 2.6 更高？

**核心原因：专精 vs 全能的取舍。**

Wan 2.5 Preview 是一个**纯 T2V 质量优化版本**，而 Wan 2.6 是一个**功能扩展版本**，两者优化方向不同：

| | Wan 2.5 Preview | Wan 2.6 |
|---|----------------|---------|
| **侧重点** | 纯视频生成质量（分辨率、运动、美学） | 功能扩展（多镜头叙事、角色一致性、口型同步、长视频） |
| **时长** | ≤10s | ≤15s |
| **画幅** | 16:9 / 9:16 | 新增 1:1 / 4:3 / 3:4 |
| **新增能力** | 无，专注基础 T2V 质量 | Reference-to-Video、多镜头、lip-sync、角色扮演 |

Arena 盲评的 T2V（无音频）榜单评的是**单段视频的生成质量**——用户只看一段视频好不好看，不关心模型是否支持多镜头、口型同步等高级功能。在这个维度上：

- **Wan 2.5** 把所有模型容量集中在"生成一段好看的视频"上，质量更高
- **Wan 2.6** 为了支持更多功能（多镜头/lip-sync/角色一致性/更长时长），模型容量被分摊到多个任务上，纯 T2V 质量有所让步

这与 Seedance 系列的情况类似——1.0 专注纯视频时单项很强，1.5 Pro 加入音频后视频维度没有拉开额外差距，核心优势转移到了音视频联合能力上。

**结论**：Arena Elo 只度量单一维度的偏好，无法反映功能广度的价值。Wan 2.6 的综合产品力（多镜头 + lip-sync + 角色一致性 + 15s 长视频）远强于 2.5，但这些优势在纯 T2V 盲评中体现不出来。

### Q: Artificial Analysis 是什么背景？排行榜是否权威？

**平台背景**：

| | 详情 |
|---|------|
| **定位** | 独立第三方 AI 模型评测平台，强调不接受任何 AI 厂商影响 |
| **覆盖** | LLM、图像生成、视频生成、语音合成等多个 Arena 排行榜 |
| **Video Arena 投票量** | 累计 10 万+ 票（SiliconFlow 引用数据） |

**优势**：
- 行业内认可度高，被各大 AI 实验室和开发者广泛引用（各家发产品都会提 Arena 排名）
- 方法论透明：盲评 + Elo，与 LMSys Chatbot Arena（LLM 领域的标杆盲评）思路一致
- 独立性：不依附任何模型厂商

**局限**：
- 本质上是两人创业公司，非学术机构
- 投票质量：专家审核显示 93% 的投票合理，仍有约 7% 噪声
- 投票分布不均：热门模型对战次数多、Elo 稳定，冷门模型样本少、分数波动大
- 非学术基准：不像 VBench 有标准化自动化指标体系，完全依赖众包主观偏好

**结论**：Artificial Analysis Video Arena 是当前视频生成领域**最被广泛引用的人类偏好排行榜**，地位类似 LLM 领域的 Chatbot Arena。权威性中等偏上——足以作为技术分享中的参考依据，但不宜作为唯一评判标准，建议结合 VBench 等自动化基准综合判断。

---

## 数据来源

- [Artificial Analysis Text to Video Leaderboard](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- [Artificial Analysis Image to Video Leaderboard](https://artificialanalysis.ai/video/leaderboard/image-to-video)
- [VBench Leaderboard (HuggingFace)](https://huggingface.co/spaces/Vchitect/VBench_Leaderboard)
- [CNBC: Alibaba revealed as HappyHorse creator](https://www.cnbc.com/2026/04/10/alibaba-happyhorse-ai-video-model-benchmark-reveal.html)
- [SiliconFlow T2V Leaderboard Analysis](https://www.siliconflow.com/articles/benchmark/text-to-video-models)
- [HappyHorse Arena Analysis](https://help.apiyi.com/en/happyhorse-model-mystery-ai-video-lmarena-analysis-en.html)
