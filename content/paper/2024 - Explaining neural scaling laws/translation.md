[第1页，第1段]
解释神经缩放定律

[第1页，第2段]
Yasaman Bahri\textsuperscript{a,1,2}, Ethan Dyer\textsuperscript{a,1}, Jared Kaplan\textsuperscript{b,1,3}, Jaehoon Lee\textsuperscript{a,1} 和 Utkarsh Sharma\textsuperscript{b,1}

[第1页，第3段]
由 Yuhai Tu 编辑，International Business Machines Corp，纽约州约克敦海茨；2023年8月25日收到；2024年3月5日接受，由编委会成员 Herbert Levine 负责

[第1页，第4段]
训练后的深度神经网络（deep neural networks）的总体损失（population loss）通常与训练数据集的大小或网络中的参数数量遵循精确的幂律缩放关系。我们提出了一种理论，用以解释这些缩放定律的起源并将它们联系起来。我们针对数据集大小和模型大小分别识别出方差受限（variance-limited）和分辨率受限（resolution-limited）的缩放行为，共计四种缩放机制。方差受限缩放直接源于存在行为良好的无限数据或无限宽度极限，而分辨率受限机制则可以通过假设模型有效地解析一个平滑的数据流形（data manifold）来解释。在大宽度极限下，这可以等价地从某些核（kernel）的谱中获得，并且我们提供了证据表明大宽度和大数据集的分辨率受限缩放指数通过一种对偶性（duality）相关联。我们在大型随机特征（random feature）模型和预训练模型的受控环境中展示了全部四种缩放机制，并在多种标准架构和数据集上对预测进行了实证检验。我们还观察到了在任务和架构纵横比（aspect ratio）修改下数据集与缩放指数之间的若干实证关系。我们的工作提供了一种用于分类不同缩放机制的分类法，强调了驱动损失改善的机制可能各不相同，并有助于深入理解缩放指数的微观起源及其相互关系。

[第1页，第5段]
深度神经网络 | 机器学习 | 统计物理

[第1页，第6段]
对于各种各样的模型和数据集，经验上已观察到神经网络性能随模型大小和数据集大小呈幂律缩放 (1–4)。这些指数决定了以总体损失衡量的性能随更多数据和更大模型而改善的速度。我们希望理解这些幂律为何会出现。例如，数据和模型的哪些特征决定了幂律指数的值？缩放机制背后是否存在一种分类法，其中不同机制由不同的潜在机制所支配？数据集大小和模型大小的缩放指数之间是否存在某种关联？最后，缩放行为的哪些方面可能表现出普适特征，哪些方面则强烈依赖于问题的“微观”层面？对这些问题的理论和实证理解，可以为大模型和大数据训练时代的机器学习提供指导。

[第1页，第7段]
在本工作中，我们提出了一个用于理解训练后深度神经网络中缩放定律的理论框架。我们针对模型参数数量 $P$ 和数据集大小 $D$ 识别出四种相关的缩放机制。对于 $D, P$ 中的每一个，我们分别定义了“方差受限”机制和“分辨率受限”机制。

[第1页，第8段]
1. 深度神经网络的缩放定律

[第1页，第9段]
1.1. 方差受限机制。在无限数据或任意宽模型的极限下，神经网络训练的某些方面会简化。具体而言，如果我们固定 $D, P$ 中的一个，并研究相对于另一个参数在任意增大时的缩放，那么有限测试损失与其极限值之间的差异按 $1/x$ 缩放，即以指数为 1 的幂律缩放，其中在深度网络中 $x = D$ 或 $\sqrt{P}$ $\propto$ 宽度，在线性模型中 $x = D$ 或 $P$。

[第1页，第10段]
1.2. 分辨率受限机制。在该机制中，$D$ 或 $P$ 中的一个是有效无限的，我们研究随着另一个参数增大时的缩放。在这种情况下，多项工作已在经验上观察到幂律缩放 $1/x^\alpha$，通常对于 $x = P$ 或 $D$ 均有 $0 < \alpha < 1$。我们在随机特征模型的设定中精确推导了该机制下的指数（参见下一节）。在经验上，我们发现我们关于指数的理论预测在预训练、微调模型中成立，尽管这些模型超出了我们的理论设定范围。

[第1页，第11段]
意义

[第1页，第12段]
经验上已观察到，训练后的深度神经网络的总体损失在多种大型模型和数据集中按幂律改善。我们研究了此类“缩放定律”背后的起源，并为不同的缩放机制提供了一种分类法。我们的发现基于线性随机特征模型中的推导——该模型除了是一个简单而富有成效的模型之外，还描述了深度神经网络的宽网络极限。我们进一步基于插值数据流形的平滑性来构建并验证缩放的各个方面。我们在现实设定中用实证结果支持我们的理论。我们的工作为缩放定律提供了洞见，并弥合了现代深度学习中理论与实验之间的巨大鸿沟。

[第1页，第13段]
作者单位：\textsuperscript{a}Google DeepMind，加利福尼亚州山景城 94043；以及 \textsuperscript{b}约翰斯·霍普金斯大学物理与天文学系，马里兰州巴尔的摩 21218

[第1页，第14段]
作者贡献：Y.B.、E.D.、J.K.、J.L. 和 U.S. 设计了研究；完成了研究的理论与计算方面；并撰写了论文。

[第1页，第15段]
作者声明无竞争性利益。

[第1页，第16段]
本文为 PNAS Direct Submission。Y.T. 是由编委会邀请的客座编辑。

[第1页，第17段]
版权所有 © 2024 作者。由 PNAS 出版。本文为开放获取文章，依据 Creative Commons Attribution-NonCommercial-NoDerivatives License 4.0 (CC BY-NC-ND) 分发。

[第1页，第18段]
1Y.B.、E.D.、J.K.、J.L. 和 U.S. 对本工作贡献相同。

[第1页，第19段]
2通讯作者。电子邮件：yasamanbahri@gmail.com。

[第1页，第20段]
3现地址：Anthropic，加利福尼亚州旧金山 94104。

[第1页，第21段]
本文包含在线支持信息，见 https://www.pnas.org/lookup/suppl/doi:10.1073/pnas.2311878121/-/DCSupplemental。

[第1页，第22段]
发布于 2024年6月24日。

[第2页，第1段]
对于更一般的非线性模型，我们提出通过渐近成立的展开式将朴素界精化为估计。这些估计依赖于这样一个思想：额外数据（在无限模型规模极限下）或增加的模型参数（在无限数据极限下）被模型用来将数据流形分割成更小的分量。对于光滑流形、损失和网络，测试损失将取决于子区域的线性尺寸，而与 $P$ 或 $D$ 成反比缩放的是 $d$ 维子区域的体积，从而产生 $\alpha \propto 1/d$。为了在实验上检验这一点，我们测量了神经网络中受分辨率限制的指数以及数据流形的内在维度，如图 1B 所示。

[第2页，第2段]
1.3. 显式推导。我们在随机特征教师-学生模型的设定下显式推导了这四种机制的缩放律，该设定同样适用于大宽度极限下的神经网络。这一设定使我们能够直接以特征协方差（核）的形式求解测试误差。测试损失的缩放随后由协方差矩阵谱的渐近衰减得出。对于 $d$ 维流形上的一般连续核，我们可以进一步将其与数据流形的维度联系起来。

[第2页，第3段]
1.4. 贡献总结。

[第2页，第4段]
1. 我们为神经网络提出了四种缩放机制。方差受限机制和分辨率受限机制源于不同的机理，我们对这些机理进行了识别。据我们所知，这种分类此前尚未被展示过。我们在标准数据集上的深度网络中为全部四种机制提供了经验支持。

[第2页，第5段]
2. 我们在简单而一般的假设下推导了方差受限机制（定理 1）。

[第2页，第6段]
3. 我们通过对朴素界的精化，为一般非线性模型提出了分辨率受限缩放的假设（定理 2 和定理 3）。我们在标准数据集上的深度网络中，通过实验检验了这些估计对数据流形内在维度的依赖关系（图 1B）。

[第2页，第7段]
4. 在随机特征教师-学生网络的设定下，我们精确推导了方差受限和分辨率受限两种缩放指数。在后一种情形中，我们将其与核的谱衰减联系起来。我们识别出模型规模缩放与数据集规模缩放之间存在的一种对偶性。

[第2页，第8段]
5. 我们在标准数据集上的预训练、微调模型中，通过实验研究了随机特征设定下的预测，发现它们具有极好的一致性。

[第2页，第9段]
6. 我们研究了缩放指数对架构和数据变化的依赖关系，发现：i) 通过切换数据集来改变输入分布，以及 ii) 添加噪声，都会对指数产生强烈影响，而 iii) 通过超类划分来改变目标任务则不会。

[第2页，第10段]
1.5. 相关工作。近期已有大量工作展示了深度神经网络中的经验缩放律（1–5），包括关于模型规模、数据集规模、计算量以及其他可观测量（如互信息）的缩放律。

[第3页，第1段]
以及剪枝。一些先驱性工作 (6, 7) 可以在早期文献中找到。最近，缩放定律 (scaling laws) 在推动迄今已开发的最大模型的研究方面也发挥了重要作用 (8, 9)。

[第3页，第2段]
相比之下，关于能够匹配并解释通用深度神经网络 (deep neural networks) 中经验发现的理论思想 (10, 11) 的研究相对较少。在大宽度 (large width) 的特定情形下，深度神经网络表现为随机特征模型 (random feature models) (12–17)，并且关于核方法 (kernel methods) 损失缩放的已知结果可以应用 (18, 19)。尽管不在原始版本中，(19) 在后续版本中分析了幂律谱 (power-law spectra) 下受分辨率限制的数据集大小缩放。在某些设定下岭回归 (ridge regression) 中测试误差的衰减已在先前工作中被研究，包括文献 20–22。

[第3页，第3段]
在本工作完成期间，Hutter (23) 提出了一个特定的可解学习模型，对幂律 (Zipf) 分布特征展现出非平凡的幂律缩放。这与本工作所研究的设定没有直接关系，也没有给出超越我们结果的界。与我们的工作同时，Bisla 等人 (11) 提出了随数据集大小变化的受分辨率限制缩放的推导，同样源于数据流形上的最近邻距离缩放。然而，他们没有讨论对模型大小与数据集大小的要求，也没有讨论这种缩放行为如何融入其他渐近缩放机制。在本手稿完成后出现的少数近期工作也研究了相关设定下测试误差的缩放。Cui 等人 (24) 研究了高斯设计下高维极限中核回归测试误差随数据集大小的衰减。Maloney 等人 (25) 进一步考察了类似于我们的师生框架 (teacher-student framework)，使用随机矩阵理论 (random matrix theory) 的技术推导联合缩放定律。最后，Wei 等人 (26) 通过经典统计估计量和随机矩阵理论从理论上考察了核回归。

[第3页，第4段]
在方差受限机制 (variance-limited regime) 中，已有研究考察了随机特征模型 (27–29)、深度线性模型 (deep linear models) (30, 31)、单隐藏层网络 (32–34) 以及被视为高斯过程或在 NTK 机制下训练的宽神经网络 (16, 17, 35, 36) 背景下的缩放定律。特别是，文献 2 利用这种行为来启发一个关于数据与模型大小同时缩放的特定拟设 (ansatz)。受分辨率限制的分析或许可以被视为对文献 37 中理想世界泛化误差进行量化的一种尝试。

[第3页，第5段]
本工作利用了将光滑核的谱与其所定义其上的几何联系起来的经典结果 (38–41)，以及关于光滑流形的迭代精化近似缩放的结果 (42–44)。

[第3页，第6段]
2. 四种缩放机制

[第3页，第7段]
在本工作中，我们关注平均测试损失 $L(D, P)$ 如何依赖于数据集大小 $D$ 和模型参数数量 $P$。除非另有说明，$L$ 表示在参数初始化以及大小为 $D$ 的训练集抽样上平均的测试损失。我们的一些结果仅直接适用于宽度 $w \propto \sqrt{P}$ 的缩放，但我们期望许多直觉更普遍地适用。我们使用记号 $\alpha_D$、$\alpha_P$ 和 $\alpha_W$ 来表示关于数据集大小、参数数量和宽度的缩放指数。所有证明见 SI Appendix。

[第3页，第8段]
2.1. 方差受限指数。在大 $D$ 极限下，经过适当训练的网络输出趋近于一个极限形式，其修正按 $D^{-1}$ 缩放。类似地，近期工作表明宽网络具有光滑的大 $P$ 极限 (15)，其中涨落按 $1/\sqrt{P}$ 缩放。如果损失足够光滑，则其值将趋近于渐近损失，修正与方差（$1/D$ 或 $1/\sqrt{P}$）成正比。在定理 1 中，我们给出了损失上的充分条件以确保这种方差主导的缩放。我们注意到，均方误差和交叉熵损失满足这些条件，尽管我们猜想该结果在更一般情形下也成立。

[第3页，第9段]
定理 1。设 $\ell(f)$ 为作为网络输出函数的测试损失，$L = \mathbb{E}[\ell(f)]$，并设 $f_T$ 为经过 $T$ 个训练步后的网络输出，将其视为在权重初始化、训练数据集抽样和优化种子上的随机变量。进一步设 $f_T$ 集中，满足 $\mathbb{E}[(f_T - \mathbb{E}[f_T])^k] = \mathcal{O}(\epsilon) \forall k \geq 2$。如果 $\ell$ 是有限次多项式，或具有有界的二阶导数，或是 2-Hölder 的，则 $\mathbb{E}[\ell(f_T)] - \ell(\mathbb{E}[f_T]) = \mathcal{O}(\epsilon)$。

[第3页，第10段]
2.1.1. 数据集缩放。考虑一个神经网络及其相关的训练损失 $L_{\text{train}}(\theta)$。对于权重的每一个取值，训练损失（视为在大小为 $D$ 的训练集抽样上的随机变量）集中在总体损失附近，其方差按 $\mathcal{O}(D^{-1})$ 缩放。这是因为如果优化过程足够光滑，训练后的权重、网络输出以及更高阶矩将趋近其无限 $D$ 的值，$\mathbb{E}_D\left[(f_T - \mathbb{E}_D[f_T])^k\right] = \mathcal{O}(D^{-1})$。这里，期望上的下标 $D$ 表示在训练集抽样上的平均。这一缩放与定理 1 一起给出了损失随数据集大小的方差受限缩放。

[第3页，第11段]
这种关于数据集大小的集中结果已在线性模型中出现于文献 27，并在具有高维输入数据的单隐藏层网络中出现于文献 32–34。在 SI Appendix 中，我们对多项式损失下的 GD 和 SGD 证明了这一点，并更一般地给出了非正式论证。此外，我们给出了违反光滑性假设并表现出不同缩放的例子。

[第3页，第12段]
2.1.2. 大宽度缩放。我们可以在 $w \to \infty$ 极限下做出非常类似的论证。已有研究表明，无限宽网络的预测，无论是在贝叶斯推断 (12, 13) 下，还是通过梯度下降训练时 (15, 16)，在大宽度下都趋近于一个等价于具有随机特征的线性模型的极限分布。此外，对无限宽行为的修正由完整模型围绕线性模型预测的方差所控制。该方差（以及更高阶矩）已被证明按 $1/w$ 缩放 (17, 35, 45)，$\mathbb{E}_w\left[(f_T - \mathbb{E}_w[f_T])^k\right] = \mathcal{O}(w^{-1})$。于是定理 1 意味着损失将与其 $w = \infty$ 极限相差一个与 $1/w$ 成正比的项。

[第3页，第13段]
我们注意到，也有工作研究了大深度与大宽度的联合极限，其中文献 46 在随机初始化的深度神经网络中发现了具有受控涨落的明确定义的无限尺寸极限。在任何训练模型预测集中的此类情境中，我们期望损失随模型输出的方差缩放。在下面研究的线性模型情形中，方差为 $\mathcal{O}(P^{-1})$ 而非 $\mathcal{O}(\sqrt{P})$，并且我们在这种情况下看到了相关的方差缩放。

[第3页，第14段]
2.2. 受分辨率限制指数。在本节中，我们考虑从紧致 $d$ 维流形 $x \in \mathcal{M}_d$ 上均匀抽取的训练和测试数据，以及由该流形上某个光滑函数 $y = \mathcal{F}(x)$ 给出的目标。

[第3页，第15段]
2.2.1. 过参数化数据集缩放。考虑具有大训练集大小的过参数化模型的双重极限，$P \gg D \gg 1$。我们进一步考虑训练良好的模型，即对所有训练数据进行插值的模型。目标是理解 $L(D)$。如果我们假设学习到的模型 $f$ 是

[第4页，第1段]
如果足够平滑，那么损失对 $D$ 的依赖可以用数据流形 $\mathcal{M}_d$ 的维度来界定。

[第4页，第2段]
非正式地说，如果我们的训练数据和测试数据是从同一流形上独立同分布地抽取的，那么随着我们添加越来越多的训练数据点，测试点到最近训练数据点的距离会减小。特别地，该距离按 $\mathcal{O}(D^{-1/d})$ 缩放 (47)。此外，如果 $f, \mathcal{F}$ 都足够平滑，它们在该距离上的差异不会太大。如果再加上损失函数 $L$ 是一个在 $f = \mathcal{F}$ 时消失的平滑函数，我们有 $L = \mathcal{O}(D^{-1/d})$。这总结在以下定理中。

[第4页，第3段]
**定理 2.** 设 $L(f), f$ 和 $\mathcal{F}$ 是 Lipschitz 的，常数分别为 $K_L, K_f$ 和 $K_{\mathcal{F}}$。进一步设 $\mathcal{D}$ 是大小为 $D$ 的训练数据集，从 $\mathcal{M}_d$ 独立同分布采样，且 $f(x) = \mathcal{F}(x), \forall x \in \mathcal{D}$，则 $L(D) = \mathcal{O}(K_L \max(K_f, K_{\mathcal{F}})D^{-1/d})$。

[第4页，第4段]
**2.2.2. 欠参数化参数缩放。** 我们将再次假设 $\mathcal{F}$ 在底层的紧致 $d$ 维流形 $\mathcal{M}_d$ 上平滑变化。如果我们设想 $f$ 以大约 $P$ 个区域的分段函数来近似 $\mathcal{F}$（见参考文献 10），我们可以得到 $L(P)$ 的界。在这里，我们改为利用上文过参数化、分辨率受限机制中的论证。如果我们通过从（任意大的）训练集中随机选取的 $P$ 个点之间进行插值，构造 $\mathcal{F}$ 的一个足够平滑的估计量，那么根据上述论证，损失将被 $\mathcal{O}(P^{-1/d})$ 所界定。

[第4页，第5段]
**定理 3.** 设 $L(f), f$ 和 $\mathcal{F}$ 是 Lipschitz 的，常数分别为 $K_L, K_f$ 和 $K_{\mathcal{F}}$。进一步设 $f(x) = \mathcal{F}(x)$ 对从 $\mathcal{M}_d$ 独立同分布采样的 $P$ 个点成立，则 $L(P) = \mathcal{O}(K_L \max(K_f, K_{\mathcal{F}})P^{-1/d})$。

[第4页，第6段]
**2.2.3. 从界到估计。** 定理 2 和定理 3 表述为界，但我们期望更强的陈述，即这些界通常也可作为估计，因此，例如 $L(D) = \Omega(D^{-c/d})$ 对 $c \geq 2$ 成立，参数缩放同理。如果我们假设 $\mathcal{F}$ 和 $f$ 是 $\mathcal{M}_d$ 上的解析函数，且损失函数 $L(f, \mathcal{F})$ 关于 $f - \mathcal{F}$ 是解析的并在 $f = \mathcal{F}$ 处取最小值，那么在给定测试输入 $x_{\text{test}}$ 处的损失可以在最近的训练点 $\hat{x}_{\text{train}}$ 附近展开，$L(x_{\text{test}}) = \sum_{m=n \geq 2} a_m(\hat{x}_{\text{train}})(x_{\text{test}} - \hat{x}_{\text{train}})^m$，其中第一项具有有限阶 $n \geq 2$，因为损失在训练点处消失。由于在 $d$ 维流形上最近邻点之间的典型距离按 $D^{-1/d}$ 缩放（参考文献 18 也作了这一观察），在大 $D$ 时损失将由主导项 $L \propto D^{-n/d}$ 支配。注意，如果模型提供了准确的分段线性近似，我们通常会得到 $n \geq 4$。

[第4页，第7段]
**2.3. 线性随机特征模型中的显式实现。** 在前面的章节中，我们推测了模型测试损失的典型情况缩放关系。我们还给出了这种行为的直观论证，这些论证依赖于对损失和训练过程的平滑性假设。在本节中，我们在由随机特征构造的线性模型的背景下，提供了所有四种缩放机制的具体实现。特别令人感兴趣的是分辨率受限机制，其中损失的缩放是线性模型核谱的结果——过参数化模型随数据集大小的缩放以及欠参数化模型随参数数量的缩放，是经典结果的推论，该结果最初由参考文献 38 提出，用核函数所作用流形的维度来界定足够平滑的核函数的谱。

[第4页，第8段]
线性预测器可作为学习的模型系统。当更具表达力的模型不必要或不可行时，此类模型在实践中经常被使用 (48–50)，并且也可作为研究训练动态的有启发性的试验平台 (28, 31, 51)。此外，在大宽度极限下，深度神经网络表现为高斯过程 (12–14, 52–54)，而在梯度下降优化的低学习率机制中 (16, 55, 56)，深度神经网络表现为一类特定的线性模型 (15, 16, 57)。因此，由随机特征构造的线性预测器在大宽度极限下提供了对深度神经网络的准确描述。

[第4页，第9段]
在这里，我们以一般性术语讨论线性模型，尽管这些结果立即适用于宽而深的神经网络这一特殊情况。我们关注教师-学生模型，其中教师生成样本，学生模型从中学习。我们将假设学生权重初始化为零，并以均方误差（MSE）损失训练至其全局最优。

[第4页，第10段]
我们考虑一个线性教师 $F$ 和学生 $f$，

[第4页，第11段]
$$F(x) = \sum_{M=1}^{S} \omega_M F_M(x) \quad f(x) = \sum_{\mu=1}^{P} \theta_\mu f_\mu(x). \quad [1]$$

[第4页，第12段]
这里 $\{F_M\}$ 是一个（可能无限的）特征集合。教师权重 $\omega_M$ 从正态分布 $\omega \sim \mathcal{N}(0, 1/S)$ 中采样，并在测试损失中取平均。学生具有可学习参数 $\{\theta_\mu\}$，并由教师特征的一个子集构建。为了改变这个简单模型中的参数数量，我们通过引入到教师特征的 $P$ 维子空间上的投影算子 $\mathcal{P}$ 来构造 $P$ 个特征 $f_{\mu=1,\ldots,P}$，$f_\mu = \sum_M \mathcal{P}_M F_M$。我们通过采样大小为 $D$ 的训练集并最小化 MSE 损失 $L_{\text{train}} = \frac{1}{2D} \sum_{a=1}^{D} (f(x_a) - F(x_a))^2$ 来进行训练。我们感兴趣的是对教师权重和训练数据集抽取取平均后的测试损失。

[第4页，第13段]
无限数据测试损失 $L(P) := \lim_{D \to \infty} L(D, P)$ 具有以下形式，

[第4页，第14段]
$$L(P) = \frac{1}{2S} \text{Tr} \left[ C - C \mathcal{P}^T \left( \mathcal{P} C \mathcal{P}^T \right)^{-1} \mathcal{P} C \right]. \quad [2]$$

[第4页，第15段]
这里，我们引入了特征-特征二阶矩矩阵 $C = \mathbb{E}_x [F(x) F^T(x)]$。如果教师特征和学生特征具有相同的张成空间，该损失将消失，但由于不匹配，损失非零。

[第4页，第16段]
另一方面，如果我们保持有限数量的训练点，但允许学生使用所有教师特征，测试损失 $L(D) := \lim_{P \to S} L(D, P)$ 具有以下形式，

[第4页，第17段]
$$L(D) = \frac{1}{2} \mathbb{E}_x \left[ K(x, x) - \tilde{K}(x) \tilde{K}^{-1} \tilde{K}(x) \right]. \quad [3]$$

[第4页，第18段]
这里，$K(x, x')$ 是数据-数据二阶矩矩阵，$\tilde{K}$ 表示将一个参数限制到 $D$ 个训练点上，而 $\tilde{K}$ 表示将两个参数都限制。当训练点数量变为无穷时，该测试损失消失，但对于有限训练规模是非零的。

[第4页，第19段]
我们在 SI Appendix 中给出了这些表达式的完整推导。在本节的其余部分，我们探讨测试损失随数据集和模型大小的缩放。

[第4页，第20段]
**2.3.1. 方差受限缩放。** 为了推导损失的极限表达式式 2 和式 3，我们利用了这样一个事实：二阶矩矩阵在有限数据集上的样本期望，以及有限特征集，都接近完整协方差，$\frac{1}{D} \sum_{a=1}^{D} F(x_a) F^T(x_a) = C + \delta C, \frac{1}{D} f^T(x) f(x') = K + \delta K$，

[第5页，第1段]
其中涨落满足 $\mathbb{E}_D[\delta C^2] = \mathcal{O}(D^{-1})$ 和 $\mathbb{E}_P[\delta K^2] = \mathcal{O}(P^{-1})$，这里的期望是对大小为 $D$ 的数据集抽样以及对特征集取的。利用这些展开式可得到方差受限的标度关系：在欠参数化和过参数化情形下分别有 $L(D, P) - L(P) = \mathcal{O}(D^{-1})$、$L(D, P) - L(D) = \mathcal{O}(P^{-1})$。

[第5页，第2段]
在图 2A 中，我们看到了这些标度关系的证据，所用特征由随机初始化的 ReLU 深度神经网络构建，数据集为通过对图像做局部平均得到的粗粒化 MNIST 数据集。我们看到，在方差受限区域，标度指数与对训练数据的修改无关。在 $SI$ 附录中，我们给出了该行为的深入推导，以及 $L(D, P) - L(P)$ 和 $L(D, P) - L(D)$ 主导贡献项的表达式。

[第5页，第3段]
### 2.3.2. 分辨率受限标度

[第5页，第4段]
现在我们想分析线性模型在分辨率受限区域的标度行为，即当 $1 \ll P \ll D$ 时关于 $P$ 的标度，以及当 $1 \ll D \ll P$ 时关于 $D$ 的标度。在这些情形下，标度由 $C$ 或 $K$ 的共享谱控制。该谱通常可以用幂律很好地描述，其中特征值 $\lambda_i$ 满足 $\lambda_i = \frac{1}{j^{1+\alpha_K}}$。关于池化 MNIST 上的示例谱，见图 2B。

[第5页，第5段]
在这种情况下，我们将论证损失也服从幂律标度，其指数由谱衰减因子 $1 + \alpha_K$ 控制，

[第5页，第6段]
$$L(D) \propto D^{-\alpha_K}, \quad L(P) \propto P^{-\alpha_K}. \quad [4]$$

[第5页，第7段]
换言之，在此设定下 $\alpha_P = \alpha_D = \alpha_K$。图 2B 在经验上支持了这一点。关于核回归中数据集标度的其他推导，见文献 18 和 19。我们随后论证，当核函数 $K$ 在 $d$ 维流形上足够光滑时，$\alpha_K \propto d^{-1}$，从而实现了上文所述的更一般的分辨率受限图景。

[第5页，第8段]
### 2.3.3. 从谱到损失的标度律

[第5页，第9段]
具体而言，让我们关注过参数化损失。若用 $e_i$ 表示 $C$ 的特征向量，用 $\tilde{e}_i$ 表示 $\frac{1}{D} \sum_{d=1}^D F(x_d)F^T(x_d)$ 的特征向量，则损失变为，

[第5页，第10段]
$$L(D) = \frac{1}{2} \sum_{i=1}^S \lambda_i (1 - \sum_{j=1}^D (e_i \cdot \tilde{e}_j)^2). \quad [5]$$

[第5页，第11段]
在讨论式 5 的一般渐近行为之前，我们可以通过考虑大 $\alpha_K$ 的情形获得一些直观认识。在这种情况下，$\tilde{e}_j \approx e_j$（例如见文献 58），我们可以将式 5 简化为，

[第5页，第12段]
$$L(D) \propto \sum_{i=D+1}^\infty \frac{1}{j^{1+\alpha_K}} = \alpha_K D^{-\alpha_K} + \mathcal{O}(D^{-\alpha_K-1}). \quad [6]$$

[第5页，第13段]
更一般地，在 $SI$ 附录中，我们遵循文献 19 和 59，使用复制理论方法推导出 $L(D) \propto D^{-\alpha_K}$ 和 $L(P) \propto P^{-\alpha_K}$，而无需大 $\alpha_K$ 极限。

[第5页，第14段]
### 2.3.4. 数据流形与核

[第5页，第15段]
在第 2.2 节中，我们讨论了一个简单的论证：分辨率受限指数 $\alpha \propto 1/d$，其中 $d$ 是数据流形的维数。我们现在的目标是解释这与上文讨论的线性化模型和核如何联系起来：核的特征值谱与数据流形的维数有何关系？

[第5页，第16段]
关键在于，足够光滑的核必须具有尾部有界的特征值谱。具体而言，$d$ 维空间上的 $C^t$ 核必须具有特征值 $\lambda_n \lesssim \frac{1}{n^{1+t/d}}$（40）。在一般情形下，我们所讨论的协方差矩阵可被解释为流形上的核，且其谱达到该界，此时线性化模型将继承由流形维数给出的标度指数。

[第5页，第17段]
作为一个简单的例子，考虑一个 $d$-环面。在这种情况下，我们可以研究傅里叶级数分解并考察

[第6页，第1段]
[P1/1]
**图 2.** (A) 随机特征模型展现出全部四种标度机制。此处，我们考虑使用随机特征、以 MSE 损失训练至收敛的线性师生模型。我们既观察到方差受限标度（左上和右下），也观察到分辨率受限标度（右上和左下）。数据通过按指定池化大小对 MNIST 进行下采样来变化。(B) 随机特征模型中的对偶性与谱。此处，我们展示了核谱衰减 $\alpha_K$ 与损失随数据点数量的标度 $\alpha_P$ 以及随参数数量的标度 $\alpha_P$ 之间的关系。（上）在池化 MNIST 上由随机全连接深度神经网络导出的核的谱（下）似乎可以很好地用幂律衰减来描述。理论关系 $\alpha_P = \alpha_K$ 由黑色虚线给出。

[第7页，第1段]
对于核 $K(x - y)$ 的情形。它必须具有形式 $K = \sum_{n_l} [a_{n_l} \sin(n_l \cdot (x - y)) + b_{n_l} \cos(n_l \cdot (x - y))]$，其中 $n_l = (n_1, \dots, n_d)$ 为整数指标，$a_{n_l}$、$b_{n_l}$ 为整体傅里叶系数（Fourier coefficients）。为保证 $K$ 是 $C^t$ 函数，必须有 $a_{n_l}, b_{n_l} \leq \frac{1}{n^{d+t}}$，其中 $n^d = N$ 按递减顺序对 $a_{n_l}$ 的个数进行编号。但这意味着，在这一简单情形下，当 $N \to \infty$ 时，核的尾部特征值必须以 $\frac{1}{N^{1+t/d}}$ 为界。

[第7页，第2段]
2.4. 对偶性（Duality）。我们在上文论证了，对于具有纯幂律谱（pure power-law spectra）的核，欠参数化损失（underparameterized loss）关于模型规模的渐近标度与过参数化损失（overparameterized loss）关于数据集规模的渐近标度共享同一指数。在当前所讨论的线性设定中，欠参数化的参数依赖性与过参数化的数据集依赖性之间的关系甚至更强。欠参数化损失与过参数化损失通过将投影到随机特征（random features）与投影到随机训练点相互交换而直接关联。注意，文献 51 中观察到的逐样本双下降（sample-wise double descent）正是这种对偶性在简单数据分布下的具体体现。在 SI Appendix 中，我们给出了在渐近区间之外展现损失对模型规模与数据集规模依赖之对偶性的示例。

[第7页，第3段]
3. 实验

[第7页，第4段]
3.1. 深度师生模型（Deep Teacher-Student Models）。我们的理论可以在师生框架（teacher-student framework）中非常直接地得到检验，其中教师深度神经网络生成用于训练学生网络的合成数据。在此，可以生成无限的训练样本，并且关键在于，可以可控地调节数据流形（data manifold）的维度。我们通过扫描教师输入的维度来实现后者。我们发现，当同时扫描模型规模和数据集规模时，插值指数（interpolation exponents）与 $4/d$ 的预测高度吻合。数据集规模标度如图 1 所示，而模型规模标度实验见 SI Appendix，此前也已在文献 10 中观察到。

[第7页，第5段]
3.2. 真实场景中的方差受限标度（Variance-Limited Scaling in the Wild）。方差受限标度（第 2.1 节）可以在真实数据集中普遍观察到。图 1A（左上与右下）测量了方差受限的数据集标度指数 $\alpha_D$ 和宽度标度指数 $\alpha_W$。在两种情形下，我们都发现其与理论预测值 $\alpha_D, \alpha_W = 1$ 高度一致，且这一致性跨越多种数据集、神经网络架构、随机梯度下降中的批大小（batch size）以及损失类型。我们的测试平台包括具有 ReLU 或 Erf 非线性以及 MSE 或交叉熵损失的深度全连接网络和卷积网络。实验细节见 SI Appendix。

[第7页，第6段]
3.3. 真实场景中的分辨率受限标度（Resolution-Limited Scaling in the Wild）。除师生模型外，我们还在标准分类数据集的背景下探索了分辨率受限的标度行为。宽残差网络（Wide ResNet, WRN）模型（60）以余弦衰减（cosine decay）训练固定步数。在图 1B 中，我们还纳入了 SI Appendix 中详述的四隐藏层卷积神经网络（CNN）的数据。如上文详述，我们在这一背景下发现了依赖于数据集的标度行为。

[第7页，第7段]
我们进一步通过调节目标类别数和输入噪声，研究了数据分布对分辨率受限指数 $\alpha_D$ 的影响（图 3）。为探究类别数的影响，我们通过将类别归入更宽泛的语义类别，构造了源自 CIFAR-100 的任务。我们发现性能依赖于类别数，但 $\alpha_D$ 对该数目不敏感。相比之下，加入高斯噪声对 $\alpha_D$ 的影响更为显著。这提示了一种图景：神经网络学习对输入数据流形建模，而与分类任务无关，这与文献 61 和 62 中的观察一致。

[第7页，第8段]
我们还探究了纵横比（aspect ratio）对数据集标度的影响，发现指数幅度随宽度增大而增大，直至某一临界宽度，而对深度的依赖则较为温和（SI Appendix）。

[第7页，第9段]
4. 讨论

[第7页，第10段]
我们提出了一个用于对神经网络标度律（scaling laws）进行分类的框架，并给出了有助于解释其起源的推导。关键在于，我们的预测与在那些通常难以用理论处理的设定——真实数据集上的深度神经网络——中的经验发现相一致。方差标度区间（variance-scaling regime）对于光滑测试损失给出了普适预测：$\alpha_D = 1$（当 $D \gg P$ 时）和 $\alpha_W = 1$（当 $w \gg D$ 时）。分辨率受限区间给出的指数其数值可变，且依赖于数据和模型。

[第8页，第1段]
未来工作有许多引人入胜的方向。数据集缩放指数对超类划分的不变性（图3）表明，深度网络可能主要在习得输入数据流形的性质——类似于无监督学习——而非显著的任务特定结构，这可能有助于揭示所学深度网络表征在不同下游任务中的通用性。未来研究的另一个方向是在理论中更明确地推导“特征学习”的影响。虽然我们所讨论的随机特征线性模型在大宽度极限下与深度神经网络精确对应，并已在各种问题中成为有用的理论试验台，但与有限深度和有限宽度网络相关的核在训练过程中会动态演化。

[第8页，第2段]
4.1. 局限性。一个局限是我们的理论结果是渐近的，而实验是在有限模型和数据集上进行的。这在需要层级结构（$D \gg P$ 或 $P \gg D$）的分辨率受限区域中很明显。在图1A和2A（右上和左下）中，我们看到当 $D$（$P$）变大且层级结构丧失时，预测的缩放行为出现失效。此外，在深度网络的分辨率受限区域中，我们的理论工具依赖于假设数据流形的存在。然而，数据流形缺乏精确定义，迫使我们使用不完美的代理指标，例如来自训练网络的最终嵌入层的最近邻距离。

[第8页，第3段]
5. 展望

[第8页，第4段]
在大数据集、大模型和强大算力时代，现代深度学习往往通过大量实验和试错取得进展。一种植根于实验、力求弥合一方面数学严谨理论与另一方面现实设定之间差距的深度学习理论理解，对于指导该领域可能具有科学重要性。我们在本工作中对神经缩放律的处理触及了学习理论中泛化的经典方面，但通过现实的数据假设以及识别和推导缩放区域的分类法来得出结果。我们的方法以理论简洁性、现实建模和实验验证为指导，这正是物理学理论构建的特征；我们还在推导中利用了深度学习统计物理学方法的结果。

[第8页，第5段]
展望更远处，一个有趣的问题是：在丰富数据集上训练的大型神经模型中是否会涌现出质上全新的行为，还是此类模型只是小规模模型的自然延伸。对基于神经的语言模型中所谓涌现能力的探索是一个活跃的研究领域。通过物理学理论方法和科学途径——呼吁对数据和神经表征进行现实建模——对这些问题的进一步研究，可能有助于加深我们对深度神经网络中学习的理解。

[第8页，第6段]
数据、材料和软件可用性。所有研究数据均包含在本文和/或SI附录中。

[第8页，第7段]
致谢。我们感谢Guy Gur-Ari、Boris Hanin、Tom Henighan、Danny Hernandez、Aitor Lewkowycz、Sam McCandlish、Preetum Nakkiran、Behnam Neyshabur、Jeffrey Pennington、Vinay Ramasesh、Dan Roberts、Jonathan Rosenfeld、Jascha Sohl-Dickstein和Lechao Xiao在本工作完成期间的讨论。U.S.在Google实习期间完成了本工作的一部分。J.K.和U.S.部分得到Open Philanthropy的支持。

[第8页，第8段]
1. J. Hestness et al., Deep learning scaling is predictable, empirically. arXiv [Preprint] (2017). https://doi.org/10.48550/arXiv.1712.00409 (Accessed 1 January 2021).
2. J. Kaplan et al., Scaling laws for neural language models. arXiv [Preprint] (2020). https://doi.org/10.48550/arXiv.2001.08361 (Accessed 1 January 2021).
3. J. S. Rosenfeld, A. Rosenfeld, Y. Belinkov, N. Shavit, “A constructive prediction of the generalization error across scales” in International Conference on Learning Representations (2020).
4. T. Henighan et al., Scaling laws for autoregressive generative modeling. arXiv [Preprint] (2020). https://doi.org/10.48550/arXiv.2010.14701 (Accessed 1 January 2021).
5. J. S. Rosenfeld, J. Frankle, M. Carbin, N. Shavit, “On the predictability of pruning across scales” in International Conference on Machine Learning (PMLR, 2021), pp. 9075–9083.
6. S. Ahmad, G. Tesauro, “Scaling and generalization in neural networks: A case study” in Advances in Neural Information Processing Systems (1989), pp. 160–168.
7. D. Cohn, G. Tesauro, “Can neural networks do better than the Vapnik–Chervonenkis bounds?” in Advances in Neural Information Processing Systems (1991), pp. 911–917.
8. T. B. Brown et al., Language models are few-shot learners. arXiv [Preprint] (2020). https://doi.org/10.48550/arXiv.2010.14701 (Accessed 1 January 2021).
9. J. Hoffmann et al., An empirical analysis of compute-optimal large language model training. Adv. Neural Inf. Process. Syst. 35, 30016–30030 (2022).
10. U. Sharma, J. Kaplan, Scaling laws from the data manifold dimension. J. Mach. Learn. Res. 23, 1–34 (2022).
11. D. Bsila, A. N. Saridena, A. Choromanska, A theoretical-empirical approach to estimating sample complexity of DNNs. arXiv [Preprint] (2021). https://doi.org/10.48550/arXiv.2105.01867 (Accessed 1 January 2021).
12. R. M. Neal, “Bayesian learning for neural networks,” PhD thesis, Department of Computer Science, University of Toronto, Toronto, ON, Canada (1994).
13. J. Lee et al., “Deep neural networks as Gaussian processes” in International Conference on Learning Representations (2018).
14. A. Matthews, J. Hron, M. Rowland, R. E. Turner, Z. Ghahramani, “Gaussian process behaviour in wide deep neural networks” in International Conference on Learning Representations (2018).
15. A. Jacot, F. Gabriel, C. Hongler, “Neural Tangent Kernel: Convergence and generalization in neural networks” in Advances in Neural Information Processing Systems (2018).
16. J. Lee et al., “Wide neural networks of any depth evolve as linear models under gradient descent” in Advances in Neural Information Processing Systems (2019).
17. E. Dyer, G. Gur-Ari, “Asymptotics of wide networks from Feynman diagrams” in International Conference on Learning Representations (2020).
18. S. Spigler, M. Geiger, M. Wyart, Asymptotic learning curves of kernel methods: Empirical data versus teacher-student paradigm. J. Stat. Mech.: Theory Exp. 2020, 124001 (2020).

[第8页，第9段]
19. B. Bordelon, A. Canatar, C. Pehlevan, “Spectrum dependent learning curves in kernel regression and wide neural networks” in International Conference on Machine Learning (PMLR, 2020), pp. 1024–1034.
20. A. Caponnetto, E. De Vito, Optimal rates for the regularized least-squares algorithm. Found. Comput. Math. 7, 331–368 (2007).
21. I. Steinwart et al., “Optimal rates for regularized least squares regression” in COLT (2009), pp. 79–93.
22. S. Fischer, I. Steinwart, Sobolev norm learning rates for regularized least-squares algorithms. J. Mach. Learn. Res. 21, 8464–8501 (2020).
23. M. Hutter, Learning curve theory. arXiv [Preprint] (2021). https://doi.org/10.48550/arXiv.2102.04074 (Accessed 10 February 2021).
24. H. Cui, B. Loureiro, F. Krzakala, L. Zdeborová, Generalization error rates in kernel regression: The crossover from the noiseless to noisy regime. Adv. Neural Inf. Process. Syst. 34, 10131–10143 (2021).
25. A. Maloney, D. A. Roberts, J. Sully, A solvable model of neural scaling laws. arXiv [Preprint] (2022). https://doi.org/10.48550/arXiv.2210.16859 (Accessed 1 November 2022).
26. A. Wei, W. Hu, J. Steinhardt, “More than a toy: Random matrix models predict how real-world neural representations generalize” in International Conference on Machine Learning (PMLR, 2022), pp. 23549–23588.
27. A. Rahimi, B. Recht, Weighted sums of random kitchen sinks: Replacing minimization with randomization in learning. Adv. Neural Inf. Process. Syst. 21, 1313–1320 (2008).
28. T. Hastie, A. Montanari, S. Rosset, R. J. Tibshirani, Surprises in high-dimensional ridgeless least squares interpolation. arXiv [Preprint] (2019). https://doi.org/10.48550/arXiv.1903.08560 (Accessed 1 January 2021).
29. S. d’Ascoli, M. Refinetti, G. Biroli, F. Krzakala, “Double trouble in double descent: Bias and variance(s) in the lazy regime” in International Conference on Machine Learning (PMLR, 2020), pp. 2280–2290.
30. M. S. Advani, A. M. Saxe, High-dimensional dynamics of generalization error in neural networks. arXiv [Preprint] (2017). https://doi.org/10.48550/arXiv.1710.03667 (Accessed 1 January 2021).
31. M. S. Advani, A. M. Saxe, H. Sompolinsky, High-dimensional dynamics of generalization error in neural networks. Neural Networks 132, 428–446 (2020).
32. S. Mei, A. Montanari, The generalization error of random features regression: Precise asymptotics and double descent curve. arXiv [Preprint] (2019). https://doi.org/10.48550/arXiv.1908.05355 (Accessed 1 January 2021).
33. B. Adlam, J. Pennington, “The Neural Tangent Kernel in high dimensions: Triple descent and a multi-scale theory of generalization” in International Conference on Machine Learning (PMLR, 2020), pp. 74–84.

[第9页，第1段]
34. B. Adlam, J. Pennington，理解双下降需要细粒度的偏差-方差分解。*Adv. Neural Inf. Process. Syst.* **33**, 11022–11032 (2020)。

[第9页，第2段]
35. A. Andreassen, E. Dyer，宽卷积神经网络（convolutional neural networks）的渐近性。*arxiv* [预印本] (2020)。https://doi.org/10.48550/arXiv.2008.08675（访问日期：2021年1月1日）。

[第9页，第3段]
36. M. Geiger 等，深度学习中泛化随参数数量的标度描述。*J. Stat. Mech.: Theory Exp.* **2020**, 023401 (2020)。

[第9页，第4段]
37. P. Nakkiran, B. Neyshabur, H. Sedghi，“深度自举框架（deep bootstrap framework）：好的在线学习器是好的离线泛化器”，载于 *International Conference on Learning Representations* (2021)。

[第9页，第5段]
38. H. Weyl，线性偏微分方程特征值的渐近分布律（及其在空腔辐射理论中的应用）。*Math. Ann.* **71**, 441–479 (1912)。

[第9页，第6段]
39. J. Reade，正定核（positive definite kernels）的特征值。*SIAM J. Math. Anal.* **14**, 152–157 (1983)。

[第9页，第7段]
40. T. Kühn，具有光滑正定核的积分算子的特征值。*Arch. Math. Appl.* **5**, 525–534 (1987)。

[第9页，第8段]
41. J. Ferreira, V. Menegatto，由光滑正定核定义的积分算子的特征值。*Int. Eq. Oper. Theory* **64**, 61–81 (2009)。

[第9页，第9段]
42. M. L. Stein，*Interpolation of Spatial Data: Some Theory for Kriging*（Springer Science & Business Media，1999）。

[第9页，第10段]
43. P. J. Bickel 等，“未知流形上的局部多项式回归”，载于 *Complex Datasets and Inverse Problems*（Institute of Mathematical Statistics，2007），第 177–186 页。

[第9页，第11段]
44. D. de Laat，“用网格逼近流形：高余维中的渐近界”，学位论文，格罗宁根大学，荷兰格罗宁根 (2011)。

[第9页，第12段]
45. S. Yaida，“有限宽度下的非高斯过程与神经网络”，载于 *Mathematical and Scientific Machine Learning Conference* (2020)。

[第9页，第13段]
46. B. Hanin, M. Nica，“对神经切线的有限深度与宽度修正”，载于 *International Conference on Learning Representations* (2020)。

[第9页，第14段]
47. E. Levina, P. J. Bickel，“内在维数的最大似然估计”，载于 *Advances in Neural Information Processing Systems* (2005)，第 777–784 页。

[第9页，第15段]
48. P. McCullagh, J. A. Nelder，*Generalized Linear Models*（CRC Press，1989），第 37 卷。

[第9页，第16段]
49. R. M. Rifkin, R. A. Lippert，“关于正则化最小二乘的注记”（技术报告 MIT-CSAIL-TR-2007-025，麻省理工学院计算机科学与人工智能实验室，马萨诸塞州，2007）。

[第9页，第17段]
50. T. Hastie, R. Tibshirani, J. Friedman，*The Elements of Statistical Learning: Data Mining, Inference, and Prediction*（Springer Science & Business Media，2009）。

[第9页，第18段]
51. P. Nakkiran，对线性回归而言更多数据可能有害：逐样本双下降。*arXiv* [预印本] (2019)。https://doi.org/10.48550/arXiv.1912.07242（访问日期：2021年1月1日）。

[第9页，第19段]
52. R. Novak 等，“具有多通道的贝叶斯深度卷积网络是高斯过程”，载于 *International Conference on Learning Representations* (2019)。

[第9页，第20段]
53. A. Garriga-Alonso, L. Aitchison, C. E. Rasmussen，“深度卷积网络作为浅层高斯过程”，载于 *International Conference on Learning Representations* (2019)。

[第9页，第21段]
54. G. Yang，具有权重共享的宽神经网络的标度极限：高斯过程行为、梯度独立性与神经切线核（neural tangent kernel）推导。*arXiv* [预印本] (2019)。https://doi.org/10.48550/arXiv.1902.04760（访问日期：2021年1月1日）。

[第9页，第22段]
55. A. Lewkowycz, Y. Bahri, E. Dyer, J. Sohl-Dickstein, G. Gur-Ari，深度学习的大学习率阶段：弹射机制。*arXiv* [预印本] (2020)。https://doi.org/10.48550/arXiv.2003.02218（访问日期：2021年1月1日）。

[第9页，第23段]
56. W. Huang, W. Du, R. Y. Da Xu, C. Liu，大学习率阶段深度线性网络的隐式偏差。*arXiv* [预印本] (2020)。https://doi.org/10.48550/arXiv.2011.12547（访问日期：2021年1月1日）。

[第9页，第24段]
57. L. Chizat, E. Oyallon, F. Bach，“关于可微编程中的惰性训练”，载于 *Advances in Neural Information Processing Systems* (2019)，第 2937–2947 页。

[第9页，第25段]
58. A. Loukas，“样本协方差矩阵与实际协方差矩阵的特征向量有多接近？”，载于 *International Conference on Machine Learning*（PMLR，2017），第 2228–2237 页。

[第9页，第26段]
59. A. Canatar, B. Bordelon, C. Pehlevan，谱偏差与任务-模型对齐解释了核回归与无限宽神经网络中的泛化。*Nat. Commun.* **12**, 1–12 (2021)。

[第9页，第27段]
60. S. Zagoruyko, N. Komodakis，“宽残差网络”，载于 *British Machine Vision Conference* (2016)。

[第9页，第28段]
61. P. Nakkiran, Y. Bansal，分布泛化：一种新的泛化类型。*arXiv* [预印本] (2020)。https://doi.org/10.48550/arXiv.2009.08092（访问日期：2021年1月1日）。

[第9页，第29段]
62. W. Grathwohl 等，“你的分类器暗中是一个基于能量的模型，你应当把它当作这样的模型来对待”，载于 *International Conference on Learning Representations* (2020)。
