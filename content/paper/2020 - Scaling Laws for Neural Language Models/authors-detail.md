这篇论文（*Scaling Laws for Neural Language Models*，Kaplan 等人，2020）由 **8 个正文章节**和 **4 个附录（A–D）**组成。以下为你梳理其章节目录（含检索到的二级/三级子标题）及各部分的核心内容：

---

### 1. 引言（1 Introduction）
概述使用 Transformer 架构在语言建模任务上跨越七个数量级规模开展的经验性缩放研究，包含以下二级小节：
* **1.1 摘要（Summary）**：总结核心发现——语言模型性能主要强烈依赖于三个规模因素（非嵌入参数量 $ N $、数据集大小 $ D $ 和训练算力 $ C $），在较宽范围内几乎不依赖深度或宽度等具体架构超参数；当不受另外两个因素瓶颈限制时，性能与各因素均呈平滑的幂律关系；并概括了过拟合的普适规律（$ N^{0.74}/D $）和训练曲线的普适性。
* **1.2 缩放律汇总（Summary of Scaling Laws）**：给出损失随单一变量（如 $ L(N) = (N_c/N)^{\alpha_N} $，$ \alpha_N \approx 0.076 $）以及联合变量 $ L(N,D) $、$ L(N,S_{\min}) $ 变化的幂律公式，并总结算力预算最优分配的幂律关系（$ N \propto C_{\min}^{0.73} $、$ B \propto C_{\min}^{0.24} $、$ S \propto C_{\min}^{0.03} $）。
* **1.3 符号说明（Notation）**：定义文中使用的核心符号，包括交叉熵损失 $ L $、非嵌入参数量 $ N $、非嵌入训练算力 $ C \approx 6NBS $（以 PF-days 计量）、数据集大小 $ D $、临界批大小 $ B_{\text{crit}} $、最小算力 $ C_{\min} $、最小步数 $ S_{\min} $ 及幂律指数 $ \alpha_X $。

---

### 2. 背景与方法（2 Background and Methods）
介绍实验设定与模型计算量估算方法：
* **数据与模型**：主要在经过 BPE 分词（词表大小 $ n_{\text{vocab}} = 50257 $）的 WebText2 数据集上训练，上下文长度为 1024 个 token，以自回归交叉熵损失作为核心评估指标。主干模型为仅解码器（decoder-only）的 Transformer，同时训练了 LSTM 和 Universal Transformer 作为对比。
* **参数与算力统计（Table 1）**：列出 Transformer 的参数量与前向计算量估算方式，并在 $ d_{\text{model}} \gg n_{\text{ctx}}/12 $ 的设定下忽略与上下文长度相关的次要项，将每训练一个 token 的非嵌入总算力估算为 $ C \approx 6N $ 次浮点运算。

---

### 3. 经验结果与基本幂律（3 Empirical Results and Basic Power Laws）
展示当不受其他因素限制时，测试损失分别随 $ N $、$ D $ 和训练算力 $ C $ 呈现的幂律下降规律（如 $ L(C) \approx (C_c/C)^{\alpha_C} $），并指出大模型具有更高的样本效率，以及在 WebText2 上训练的模型在其他文本分布（如 Books、Wikipedia、Common Crawl 等）上也呈现几乎相同斜率的幂律泛化趋势。
* **3.2.1 与 LSTM 及 Universal Transformer 的对比（Comparing to LSTMs and Universal Transformers）**：对比同等非嵌入参数量 $ N $ 下 LSTM 与 Transformer 的表现，发现 LSTM 在上下文早期位置的 token 上与 Transformer 相当，但在较后位置的 token 上无法达到 Transformer 的性能。

---

### 4. 刻画无限数据极限与过拟合（4 Charting the Infinite Data Limit and Overfitting）
研究同时改变模型大小 $ N $ 和数据集大小 $ D $ 时的模型表现，以确定在扩大模型规模时需匹配多少数据才能控制过拟合：
* **4.1 提出的 $ L(N,D) $ 公式（Proposed $ L(N,D) $ Equation）**：基于词表/分词重缩放不变性、极限退化一致性以及在 $ D=\infty $ 处关于 $ 1/D $ 的解析展开三条原则，提出联合公式 $ L(N,D) = \left[(N_c/N)^{\alpha_N/\alpha_D} + D_c/D\right]^{\alpha_D} $。
* **4.2 结果（Results）**：在使用 10% dropout 与早停的条件下，用公式 (1.5) 拟合实验数据并给出参数估值（$ \alpha_N = 0.076, \alpha_D = 0.103 $）；同时通过定义过拟合增量 $ \delta L(N,D) \equiv L(N,D)/L(N,\infty) - 1 $，将有限数据集与代表无限数据的完整 WebText2（22B tokens）进行对比。

---

### 5. 模型规模与训练时间的缩放律（5 Scaling Laws with Model Size and Training Time）
刻画测试损失随模型参数量 $ N $ 和训练时间变化的普遍规律：
* **5.1 针对 $ B_{\text{crit}}(L) $ 训练的调整（Adjustment for Training at $ B_{\text{crit}}(L) $）**：引入临界批大小 $ B_{\text{crit}}(L) $ 的概念，说明如何通过公式 (5.4) 和 (5.5) 将固定批大小下的训练步数 $ S $ 与算力 $ C $ 换算为大批量极限下的最小步数 $ S_{\min} $ 与小批量极限下的最小算力 $ C_{\min} $。
* **5.2 $ L(N, S_{\min}) $ 的结果及性能与模型规模、算力的关系（Results for $ L(N, S_{\min}) $ and Performance with Model Size and Compute）**：利用 $ L(N, S_{\min}) = (N_c/N)^{\alpha_N} + (S_c/S_{\min})^{\alpha_S} $ 拟合不同规模模型的训练曲线，并指出训练后期的幂律行为反映了损失函数 Hessian 特征值密度大致与模型规模无关。
* **5.3 早停步数的下界（Lower Bound on Early Stopping Step）**：基于 $ L(N, S_{\min}) $ 推导出数据受限情况下最优早停步数 $ S_{\text{stop}}(N,D) $ 的估计下界公式 (5.7)。

---

### 6. 算力预算的最优分配（6 Optimal Allocation of the Compute Budget）
分析给定总算力预算下如何在模型大小、批大小与训练步数之间做最优分配：
* **实验最优分配规律**：实证发现随着最小算力 $ C_{\min} $ 增加，最优模型规模按 $ N(C_{\min}) \propto C_{\min}^{0.73} $ 快速增长，临界批大小按 $ B_{\text{crit}} \propto C_{\min}^{0.24} $ 增长，而最优串行步数仅以 $ S_{\min} \propto C_{\min}^{0.03} $ 极缓慢增长（甚至接近常数）。
* **6.2 基于 $ L(N, S_{\min}) $ 的预测（Predictions from $ L(N, S_{\min}) $）**：将 $ S_{\min} $ 代入第 5 节的模型后固定算力求极小值，从理论上推导出 $ L(C_{\min}) $ 的指数 $ \alpha_{C}^{\min} \approx 0.054 $ 以及 $ N(C_{\min}) \propto C_{\min}^{0.71} $，与实验测量结果高度一致。同时讨论了算力效率曲线 $ L(C_{\min}) $ 最终会与数据受限下界 $ L(D) $ 相交的问题，以及在接近噪声下限时损失趋于平缓的形式。

---

### 7. 相关工作（7 Related Work）
梳理密度估计、随机森林及深度学习中幂律缩放的相关文献；将本文发现的“数据需求随模型规模亚线性增长”与此前研究中的超线性结论进行对比，并讨论与 EfficientNet 等在架构深度、宽度缩放方面的差异。

---

### 8. 讨论（8 Discussion）
位于目录第 18 页的正文总结讨论部分（当前检索到的原文片段中未包含该节的具体正文细节）。

---

### 附录（Appendices）
* **A 幂律汇总（Summary of Power Laws）**：位于第 20 页（检索片段未包含其正文细节）。
* **B 算力效率前沿的经验模型（Empirical Model of Compute-Efficient Frontier）**：包含基于 $ L(N, S_{\min}) $ 推导算力效率前沿的细节，其中包含 **B.4 次优模型规模（Suboptimal Model Sizes）**，推导出非最优参数量 $ N $ 达到目标损失 $ L $ 所需的算力公式 (B.15)。
* **C 注意事项与局限（Caveats）**：位于第 22 页（检索片段未包含其正文细节）。
* **D 补充图表（Supplemental Figures）**：提供一系列补充实验图表，包括早停下界与过拟合曲线（Fig. 16）、Universal Transformer 对比（Fig. 17）、批大小扫描（Fig. 18）、样本效率对比（Fig. 19），以及 **D.5** 中关于模型性能与上下文位置之间的幂律关系。

---

💡 如果你想深入对比这篇 2020 年论文里的“算力最优分配法则”（如训练大模型但远未收敛即停止）与之后研究或实际训练中的差异，我可以继续为你拆解第 6 节的推导和 Fig. 12–15。

deep research联网搜索论文的所有作者的机构，院系及其合作者和合作机构信息，
第一、共一、通讯作者近年来发表的代表论文，每人至少5篇，最多10篇
