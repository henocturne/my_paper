[第1页，第1段]
深度学习泛化性能随参数数量变化的标度描述

[第1页，第2段]
Mario Geiger\textsuperscript{a,1}, Arthur Jacot\textsuperscript{b,1}, Stefano Spigler\textsuperscript{a}, Franck Gabriel\textsuperscript{b}, Levent Sagun\textsuperscript{a}, Stéphane d’Ascoli\textsuperscript{c}, Giulio Biroli\textsuperscript{c}, Clément Hongler\textsuperscript{b,2}, and Matthieu Wyart\textsuperscript{a,2}

[第1页，第3段]
\textsuperscript{a}洛桑联邦理工学院物理研究所，1015 洛桑，瑞士
\textsuperscript{b}洛桑联邦理工学院数学研究所，1015 洛桑，瑞士
\textsuperscript{c}巴黎高等师范学院统计物理实验室，PSL 研究型大学，75005 巴黎，法国

[第1页，第4段]
2019年10月9日

[第1页，第5段]
摘要

[第1页，第6段]
监督深度学习涉及使用大量参数 $N$ 训练神经网络。当 $N$ 足够大时，即处于所谓的过参数化（over-parametrized）区域，人们基本上可以拟合训练数据点。基于稀疏性的论证会表明，当 $N$ 超过某个阈值 $N^*$ 时，泛化误差会增加。然而，实证研究表明，在过参数化区域，泛化误差随 $N$ 增大而持续减小。我们通过一个新框架解决了这一悖论。我们借助所谓的神经正切核（Neural Tangent Kernel），它将大型神经网络与核方法（kernel methods）联系起来，证明了初始化会导致神经网络输出函数 $f_N$ 围绕其期望 $\bar{f}_N$ 产生有限尺寸的随机涨落 $\|f_N - \bar{f}_N\| \sim N^{-1/4}$。这些涨落影响分类的泛化误差 $\epsilon_N$：在自然假设下，它以幂律方式 $\sim N^{-1/2}$ 衰减至平台值 $\epsilon_\infty$。这一描述在所谓的阻塞转变（jamming transition）$N = N^*$ 处失效。在该阈值处，我们论证 $\|f_N\|$ 发散。这一结果为已知发生在 $N^*$ 处的测试误差尖点提供了一个合理的解释。我们的结果得到了在 MNIST 和 CIFAR 图像数据集上大量实证观察的证实。我们的分析最终表明，在给定计算资源包络的情况下，最小的泛化误差可通过使用若干个中等规模（刚好超过 $N^*$）的网络并对其输出取平均来获得。

[第1页，第7段]
引言

[第1页，第8段]
深度神经网络（DNNs）已被证明在非常广泛的任务中非常成功。特别是在监督学习任务中，它们在各种场景中取得了突破，尤其是在图像分类 [1, 2]、语音识别 [3] 和自动翻译 [4] 方面。然而，理解 DNNs 显著成功的理论框架仍有待构建，一些核心问题需要澄清。

[第1页，第9段]
首先，DNN 的监督学习对应于调整 $N$ 个参数，这些参数描述一个输出函数 $f_N : \mathbb{R}^{n_{\text{in}}} \to \mathbb{R}^{n_{\text{out}}}$，以拟合 $P$ 个训练数据点 $(x_i, y_i)_{i=1,\ldots,P}$，其中 $x_i \in \mathbb{R}^{n_{\text{in}}}$，$y_i \in \mathbb{R}^{n_{\text{out}}}$。在实践中，这是通过随机初始化参数并使用一阶方法（例如梯度下降）最小化一个（非凸）损失函数来完成的。因此，DNNs 训练的动力学以及是否达到全局最小值的问题先验上是微妙的，涉及对复杂损失景观（loss landscape）的理解。

[第1页，第10段]
其次，DNNs 在实践中是在所谓的过参数化区域中训练的，其中参数数量 $N$ 远大于数据点数量 $P$。因此，DNNs 被用于其容量非常大的区域（即使所有标签都被随机化，它们仍然可以对数据进行分类）。从传统统计学习理论 [5] 的角度来看，令人惊讶的是，DNNs 在实践中泛化得非常好，甚至没有显式正则化。因此，这提出了一个理解 DNNs 泛化性的适当框架的问题。

[第1页，第11段]
近期工作表明，上述两个问题密切相关。数值和理论研究 [6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17] 表明，在过参数化区域，DNNs 的损失景观并不像最初认为的那样粗糙且具有孤立的最小值 [18, 19]，而是具有连通的水平集，并呈现出许多平坦方向，即使在全局最小值附近也是如此。特别是，近期关于 DNNs 过参数化区域的工作 [20, 21, 22, 23] 表明，典型初始化点周围的景观本质上变为凸的，从而允许在训练期间收敛到全局最小值。

[第1页，第12段]
在 [16, 17] 中，观察到在优化 DNNs（使用所谓的合页损失（hinge loss））时，在某个 $N^*(P)$ 处存在一个尖锐的相变——其位置可能取决于所选择的动力学——使得对于 $N \geq N^*$，动态过程达到损失的全局最小值。特别是，只要 $N > N^*$，训练误差（即训练集上损失的总和）就达到其全局最小值。深度学习的一个反直觉方面是，将 $N$ 增加到 $N^*$ 以上并不会因过拟合数据而破坏预测能力，反而似乎提高了泛化性能（即训练集之外的数据点

[第2页，第1段]
被正确分类）[24, 25, 26, 27]。事实上，随着 $ N \to \infty $，测试误差（对未见数据点进行错误分类的概率）已被观察到以缓慢的幂律方式下降 [17]。相反，当 $ N \to N^* $ 时，测试误差会急剧增大 [27, 28, 17]（这一现象如图 2 中的蓝色曲线所示）。在最小二乘回归的背景下，性能随 $ N $ 的提升已被与训练后观察到的 DNN 函数波动减小联系起来 [29]，这一结果与随 $ N $ 增大而增强的隐式正则化概念相一致 [30, 31]。这引出了一个问题：是什么控制着这些波动，以及它们如何影响分类任务中的测试误差。

[第2页，第2段]
在本工作中，我们在具有固定层数 $ L \geq 2 $ 且隐藏层较宽的全连接 DNN 的分类任务背景下解决这些问题。我们基于 DNN 的 $ N \to \infty $ 极限与核方法 [20] 之间的新联系，开发了一个框架。更准确地说，DNN 的训练可以被重新表述为与所谓的神经正切核（Neural Tangent Kernel，NTK）相关的核梯度下降。在 $ N \to \infty $ 极限下，NTK 变为确定性的且不随时间变化。这一结果解释了为什么泛化性能在 $ N \to \infty $ 时收敛，这一结果此前已通过不同方法针对单隐藏层神经网络获得 [32, 33, 34, 35]。

[第2页，第3段]
我们考虑一个二分类任务；DNN 输出函数 $ f_N : \mathbb{R}^{n_{in}} \to \mathbb{R} $ 用于根据 $ f_N $ 的符号预测数据点是否属于类别 $ \pm 1 $。

[第2页，第4段]
首先，我们引入一个基于 NTK 的框架，来研究由于参数的随机初始化而在训练结束时输出函数 $ f_N $ 的随机波动。我们发现（在过参数化区域中），关键的有限 $ N $ 效应是初始化时的 NTK 在其均值周围具有量级为 $ N^{-1/4} $ 的随机波动，从而导致 $ f_N $ 出现类似的波动。

[第2页，第5段]
其次，我们考虑决策边界（水平集 $ \{f_N(x) = 0\} $）的波动：我们论证 $ f_N $ 的变化 $ \delta f_N $ 会导致测试误差增加 $ \delta \epsilon \sim (\delta f_N)^2 $。我们利用这一渐近结果来预测当 $ n $ 变大时，对函数 $ f_N $ 的 $ n $ 个样本（每个样本分别在不同数据上训练）进行集成平均所带来的泛化性能提升，以及随着 $ N $ 增大所带来的泛化性能提升。

[第2页，第6段]
最后，这一描述在转变点 $ N^* $ 处失效，此时 $ f_N $ 的随机波动似乎以幂律方式发散。我们通过对非线性网络的一个简单论证来研究这种发散，表明 $ \|f_N\| \sim (N - N^*)^{-1} $。

[第2页，第7段]
总体而言，我们的工作引入了一个概念框架，用于描述深度学习中的泛化误差如何随参数数量演化。我们分析的一个实际推论是：对具有独立初始化的（全连接和卷积）DNN 进行集成平均可以显著提升性能：在给定的计算资源范围内，似乎最好使用若干个中等规模 $ N > N^* $ 的网络并对其输出进行平均。

[第2页，第8段]
**相关工作**

[第2页，第9段]
在本工作电子提交之后，继 [17, 36] 之后，已有其他文章研究了泛化误差中“双下降”曲线（图 2）的本质 [37, 38, 39] 以及宽网络的渐近行为 [40, 41, 42, 43]。最近在 [38] 中，利用随机特征模型对简单函数的均方回归获得了双下降曲线的严格推导。尽管此处提出的标度论证并非数学证明，但它们在一个更一般的背景下对双下降曲线提供了定量解释，包括全连接深度网络对经验数据的回归和分类。我们的预测在该背景下得到了实证检验。最后，我们的分析基于初始化时 NTK 波动的标度估计，这一估计最近得到了基于费曼图和路径编号的更详细分析的支持 [40, 41]。

[第2页，第10段]
**1 设定**

[第2页，第11段]
**1.1 DNN 模型与训练**

[第2页，第12段]
我们考虑定义实值输出函数 $ f_N(x; \theta) $ 的 DNN，其中 $ x \in \mathbb{R}^{n_{in}} $，并将参数聚合为 $ \theta \in \mathbb{R}^N $。我们首先考虑具有 $ L $ 层的全连接 DNN，其中每一层由 $ h $ 个神经元组成，如图 1 所示。输出函数 $ f_N $ 递归地构造为

[第2页，第13段]
$ 
f_N(x; \theta) \equiv a^{(L+1)},
 $
$ 
a_{\beta}^{(i)} = \sum_{\alpha} W_{\alpha, \beta}^{(i)} \rho \left( a_{\alpha}^{(i-1)} \right) - B_{\beta}^{(i)},
 $
$ 
a_{\beta}^{(1)} = \sum_{\alpha} W_{\alpha, \beta}^{(1)} x_{\alpha} - B_{\beta}^{(1)}.
 $

[第2页，第14段]
$ W_{\alpha, \beta}^{(i)} $ 是从第 $ i-1) $ 层神经元 $ \alpha $ 到第 $ i) $ 层神经元 $ \beta $ 的突触权重，$ B_{\beta}^{(i)} $ 是第 $ i) $ 层神经元 $ \beta $ 的偏置，如图 1 所示。向量 $ \theta $ 包含所有权重和偏置。$ \rho : \mathbb{R} \to \mathbb{R} $ 是一个非线性激活函数。在实验中我们将使用标准的 ReLU $ \rho(a) = \max(a, 0) $，但也可以使用任何其他常见的非线性函数（例如 softplus 函数）。必须避免多项式函数，因为它们不会导致正定核，参见 [20] 中的讨论。

[第2页，第15段]
DNN 函数用于二分类：我们的目标是找到 $ \theta $，使得对于数据点 $ x_{\mu} $，$ \text{sign} f(x_{\mu}; \theta) $ 能正确预测标签 $ y_{\mu} \in \{\pm 1\} $。为此，我们在数据集 $ x_{\mu}, y_{\mu})_{\mu=1,\ldots,P} $ 上最小化平方合页代价函数

[第2页，第16段]
$ 
C = \frac{1}{P} \sum_{\mu=1}^{P} \frac{1}{2} \max(0, \Delta_{\mu})^2,
 $ (1)

[第2页，第17段]
其中 $ \Delta_{\mu} \equiv \epsilon_{m} - y_{\mu} f(x_{\mu}; \theta) $，$ \epsilon_{m} $ 是所谓的间隔，在我们的数值测试中固定为 1。

[第2页，第18段]
然后使用一阶方法（如梯度下降）对网络进行训练，最大运行时间为 $ t^* $，并在训练损失达到其最低可能值（通常为 0，除非两个相同的数据点具有不同标签）时立即停止。阻塞转变点定义为

[第3页，第1段]
作为我们达到训练结束时最低可能损失的最小 $N$ 值。

[第3页，第2段]
注意，合页损失（hinge loss）得到的结果与依赖更常用的交叉熵损失（cross-entropy loss）[17]的结果非常相似。然而，它的优点在于在过参数化区域 $N > N^*$ 中能在有限时间内停止。

[第3页，第3段]
### 1.2 数值设置

[第3页，第4段]
我们首先考虑在 MNIST 数据库 [44] 上对数字奇偶性进行分类的任务。对于该架构，我们仅考虑图像的前十个 PCA 主成分。随后我们在 CIFAR10 数据集的完整图像上使用 CNN 架构检验我们的发现。

[第3页，第5段]
DNN 使用 $S.I$ 中描述的全批量过程（full-batch procedure，而非随机梯度）进行训练，最大运行时间为 $t^* = 2 \cdot 10^6$ 步。

[第3页，第6段]
### 2 MNIST 上的数值结果

[第3页，第7段]
图 2 展示了上述设置在 MNIST 数据集上的性能：我们发现，在训练结束时，测试误差（即经验泛化误差）在堵塞转变（jamming transition）$N^*$ 附近以尖点状方式达到局部最大值，然后随着 $N$ 增大而缓慢下降。我们用 $\bar{f}_N^n$ 表示在独立初始条件下对函数 $f_N$ 取 $n$ 个样本的平均。值得注意的是，在我们的实验中，$n = 20$ 的系综平均（ensemble-averaging）使得在 $N > N^*$ 时测试误差几乎平坦；这支持了如下假设：泛化性能随 $N$ 的提升源于 $N$ 变大时 $f_N$ 方差的减小，正如最近在均方回归（mean-square regression）[29] 中观察到的那样。除了这一主导的有限尺寸效应外，还可以观察到一种有趣的次主导有限尺寸效应，如第 7 节所讨论。

[第3页，第8段]
### 3 分类任务中方差与泛化之间的关系

[第3页，第9段]
#### 3.1 回归任务

[第3页，第10段]
对于某个目标函数 $f_{\text{true}}$ 的均方回归，由输出函数涨落所导致的均方测试误差增量可以很容易地计算出来。让我们写出 $f_N = \bar{f}_N + \delta f_N$，其中 $\bar{f}_N = \lim_{n \to \infty} \bar{f}_N^n$ 是所学函数在不同初始条件运行上平均后的输出。$\delta f_N$ 是单个输出与该平均值之间的相对距离。于是

[第3页，第11段]
$$\Delta \epsilon = \|\bar{f}_N + \delta f_N - f_{\text{true}}\|_2^2 - \|\bar{f}_N - f_{\text{true}}\|_2^2 = \|\delta f_N\|^2$$  (2)

[第3页，第12段]
是由输出函数涨落对泛化误差的贡献。横线表示在不同运行或初始条件上的平均。对于 $\mathbb{R}^{n_\text{in}}$ 上的测度 $\mu$，我们设 $\|f\|_\mu^2 = \int d\mu(x)f(x)^2$。该测度可以是例如训练集或测试集上的经验测度。

[第3页，第13段]
我们下面的结果直接适用于均方回归。在接下来的段落中，我们将论证，在关于数据的温和假设下，测试误差与涨落之间类似的二次关系对分类也同样成立；因此我们的结果也可推广到该情形。

[第3页，第14段]
#### 3.2 分类任务

[第3页，第15段]
我们现在给出一个启发式论证，将输出函数 $f_N$ 的涨落与泛化性能联系起来。对于随机函数 $f$（例如具有随机初始化的 DNN 函数），我们用 $\langle \cdot \rangle = \langle \cdot \rangle_f$ 表示关于 $f$ 的期望。

[第3页，第16段]
考虑一个期望为 $\bar{f}$ 的随机光滑函数 $f$，并设 $\delta f \equiv f - \bar{f}$。令 $B, \bar{B}$ 表示决策边界 $B = \{f(x) = 0\}, \bar{B} = \{\bar{f}(x) = 0\}$，并考虑一个被 $f$ 和 $\bar{f}$ 分类不同的点 $x_0$，即 $f(x_0)\bar{f}(x_0) < 0$，如下

[第3页，第17段]
1. 在精神上，本节与 [45] 中发展的偏差-方差分解（bias variance decomposition）有一定相似性，区别在于我们考虑的是对初始条件而非训练集的平均，并且我们使用平均输出函数作为预测器，而不是对一组预测应用多数规则。

[第4页，第1段]
图2：(A) 经验测试误差 $  v.s.  $ 参数数量：平均曲线（蓝色，对20次运行取平均）；早停（绿色）；集成平均 $  \bar{f}_N^n  $（橙色），对 $  n = 20  $ 次独立运行取平均。在所有模拟中，我们使用深度为 $  L = 5  $、输入维度为 $  n_{\text{in}} = 10  $ 的全连接网络，训练 $  t = 2 \cdot 10^6  $ 个轮次，以根据奇偶性对 $  P = 10k  $ 张 MNIST 图像进行分类，使用其前10个 PCA 主成分。测试集包含5万张图像。垂直虚线对应于堵塞转变（jamming transition）：在该点处测试误差呈现尖点状的局部最大值。当 $  N  $ 大于 $  N^*  $ 时，集成平均导致本质上恒定的行为。黑色虚线：形式为 $  \epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4}  $ 的渐近预测，其中 $  \epsilon_\infty = 0.054  $、$  B_0 = 6.4  $、$  B_1 = -49  $。(B) 训练误差 $  v.s.  $ 参数数量。

[第4页，第2段]
图3：$  f(x)  $ 和期望函数 $  \bar{f}(x)  $（见第3节）根据其符号对点进行分类。它们在所有地方的分类都一致（图中的 $  \pm  $ 是函数分别为正或分别为负的示例），除了位于两个边界 $  f = 0  $ 和 $  \bar{f} = 0  $ 之间的点。在图中，设 $  x  $ 为这样一个点，$  \delta  $ 是到边界 $  f = 0  $ 的典型距离。在 $  f  $ 和 $  \bar{f}  $ 彼此接近的极限下，$  \delta  $ 与两个边界之间的距离具有相同的量级。

[第4页，第3段]
如图3所示。设想画出穿过 $  x_0  $ 的最短线段，该线段从 $  \bar{B}  $ 中的一点出发并在 $  B  $ 中结束。如果其长度 $  \delta(x_0)  $ 很小，则 $  B  $ 与 $  \bar{B}  $ 之间的有符号距离 $  \delta(x_0)  $ 为 $  \delta(x_0) = \delta f(x_0) / \|\nabla f(x_0)\| + o(\delta f(x_0))  $。注意，对于光滑激活函数，DNN 输出函数的光滑性是有保证的；对于基于 ReLU 的 DNN，输出函数在训练点之外是光滑的（见 S.I.）。我们在 S.I. 的 A 节中展示了对 $  \delta(x)  $ 的直接测量，支持该估计仍然成立，并且随着 $  N \to \infty  $ 变得越来越准确。

[第4页，第4段]
接下来，我们引入沿边界的典型距离 $  \delta  $：

[第4页，第5段]
$ 
\delta \equiv \langle |\delta f(x_0)| / \|\nabla f(x_0)\| \rangle_{x_0}
 $

[第4页，第6段]
其中平均是对所有被 $  f  $ 和 $  \bar{f}  $ 分类不同的测试数据 $  x_0  $ 取的。如 S.I. 中的数值所示，$  \delta  $ 可以由 $  \|\delta f\|_\mu / \|\nabla f\|_\mu  $ 很好地估计，其中 $  \mu  $ 是整个测试集上的均匀测度。

[第4页，第7段]
然后我们用 $  \Delta \epsilon  $ 表示 $  f  $ 的真实测试误差与 $  \bar{f}  $ 的真实测试误差之差。在合理假设 $ ^2 $ 下，可以通过考虑 $  \bar{f}  $ 的决策边界 $  \bar{B}  $ 的小扰动（该边界可能由不连通的部分组成）来展开它：

[第4页，第8段]
$ 
\Delta \epsilon = \int_B dx^{n_{\text{in}} - 1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta(x) + \frac{1}{2} \frac{\partial^2 \epsilon}{\partial^2 \delta(x)} \delta^2(x) + O(\delta^3(x)) \right].
 $

[第4页，第9段]
$  \langle \delta f(x) \rangle = 0  $ 这一事实表明 $  \langle \delta(x) \rangle = O(\delta f(x)^2)  $。这反过来表明，平均而言，真实测试误差随涨落 $  \delta f  $ 的范数呈二次增长：

[第4页，第10段]
$ 
\langle \Delta \epsilon \rangle \sim \langle \delta^2 \rangle \sim \left\langle \frac{\|\delta f\|_\mu^2}{\|\nabla f\|_\mu^2} \right\rangle.
 $

[第4页，第11段]
注意，如果 $  \bar{f}  $ 显示出最小的真实测试误差，则决策边界是最优的：对所有 $  x \in B  $ 有 $  \partial \epsilon / \partial \delta(x) = 0  $ 且 $  \partial^2 \epsilon / \partial^2 \delta(x) \geq 0  $，这意味着式 (5) 中的前因子必须为正 $ ^3 $。如果真实测试误差很小，决策边界将趋于接近理想边界，因此式 (5) 中的前因子仍将为正。$ ^4 $

[第4页，第12段]
式 (5) 是关于真实测试误差的集成平均的结果。然而，我们在图2中的数据支持测试误差是一个自平均量：给定输出函数的测试误差（蓝色点）接近其平均值（蓝色线）。

[第4页，第13段]
4 当 $  n \to \infty  $ 时的渐近泛化

[第4页，第14段]
利用上一节的工具，我们现在可以研究 $  n  $ 个网络的集成平均 $  f_N^n  $ 在 $  n \to \infty  $ 极限下的行为。中心极限定理和大数定律意味着 $  \delta f_N^n \sim 1 / \sqrt{n}  $，而 $  \|\nabla f_N^n\|_\mu  $ 收敛到一个常数。因此 $  \delta \sim 1 / \sqrt{n}  $，并且对于真实测试误差 $  \epsilon_N^n  $ 和

[第4页，第15段]
$ ^2 $我们假设真实测试误差是决策边界的光滑函数。如果找到不同标签数据的概率分布本身是输入的光滑函数，则这一点成立（例如，如果输入数据具有高斯噪声，就是这种情况）。

[第4页，第16段]
$ ^3 $如果最优边界是退化的，前因子可能为零，而如果数据具有例如高斯噪声，这种情况一般不会发生。

[第4页，第17段]
$ ^4 $我们期望对于我们考虑的 MNIST 模型就是这种情况，其测试误差为几个百分点。

[第5页，第1段]
图 4：左图：测试误差增量 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N $ 与 $ n $ 的关系，支持 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N \sim 1/n $。中图：式 (3) 中定义的 $ \delta $ 与平均次数 $ n $ 的关系，支持 $ \delta \sim 1/\sqrt{n} $。右图：测试误差增量 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N $ 作为边界决策变化量 $ \delta $ 的函数，支持预测 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N \sim \delta^2 $。此处 $ n_{\text{in}} = 30 $，$ h = 60 $，$ L = 5 $，$ N = 16k $ 且 $ P = 10k $。数值 $ \bar{\epsilon}_N = 2.148\% $ 由拟合提取得到。

[第5页，第2段]
5 当 $ N \to \infty $ 时的渐近泛化

[第5页，第3段]
我们现在利用 NTK [20] 研究大型网络在整个训练过程中 $ f_{N,t} $ 的涨落。在初始化 $ t = 0 $ 时，$ f_{N,t=0} $ 是一个随机函数，其当 $ N \to \infty $ 时的极限分布为显式高斯分布 [46, 47, 48]。这类涨落不会随 $ N \to \infty $ 而消失：初始化时 $ f_{N,t=0} $ 的方差本质上与 $ N^5 $ 无关。

[第5页，第4段]
然而，在 DNN 训练过程中，$ f_{N,t} $ 的涨落会在训练点附近收缩 [20]。在训练结束时，在训练点之外，由参数随机初始化引起的涨落以两种方式表现出来：一是来自函数空间中初始化点 $ f_{N,t=0} $ 的随机性，二是来自学习动态的随机性。第一种本质上与 $ N $ 无关。因此，为了理解收敛时 $ t \to \infty $ 的函数涨落如何随 $ N $ 减小，我们必须研究训练过程的随机涨落。$ f_{N,t} $ 的梯度下降动态由 NTK $ \Theta_{N,t} $ 描述：

[第5页，第5段]
$ \Theta_{N,t}(x, x') = \sum_{k=1}^{N} \frac{d}{d\theta_k} f_{N,t}(x) \frac{d}{d\theta_k} f_{N,t}(x') $ (6)

[第5页，第6段]
其中 $ \frac{d}{d\theta_k} f_{N,t} $ 是网络输出关于某一参数 $ \theta_k $ 的导数，求和遍历网络的所有参数。对于一般代价 $ C(f) = \frac{1}{P} \sum_i c_i(f(x_i)) $，该函数在训练过程中沿代价的核梯度 $ \nabla_{\Theta_{N,t}} C_{|f_{N,t}} $ 演化

[第5页，第7段]
$ \partial_t f_{N,t}(x) = -\nabla_{\Theta_{N,t}} C_{|f_{N,t}}(x) = -\frac{1}{P} \sum_i \Theta_{N,t}(x, x_i) c_i'(f_{N,t}(x_i)). $ (7)

[第5页，第8段]
NTK 在初始化时是随机的，并在训练过程中变化。然而，当每个隐藏层中的神经元数量 $ h $ 趋于无穷时，NTK 收敛到一个确定性极限 $ \Theta_N^t \to \Theta_\infty $，该极限在整个训练过程中保持恒定 [20]。在此极限下，训练对应于核方法（即输出沿由函数 $ \Theta_\infty(x, x_i) $ 张成的向量空间演化）。训练过程的随机涨落现在本身有两个来源：初始化时 NTK 的随机涨落，以及训练过程中 NTK 的演化。一方面，如 [49] 所提示，训练过程中 NTK 的变化量为 $ 1/\sqrt{N} $ 阶：

[第5页，第9段]
$ \left\| \Theta_N^{t=0} - \Theta_N^{t=T} \right\|_F = \mathcal{O} \left( \frac{1}{h} \right) = \mathcal{O} \left( N^{-1/2} \right). $

[第5页，第10段]
$ \left( \left\| \Theta \right\|_F = \sum_{ij} \Theta(x_i, x_j)^2 \right) $ 是在训练集上计算的 Gram 矩阵的 Frobenius 范数。另一方面，初始化时 NTK 的随机涨落为 $ N^{-1/4} $ 阶

[第5页，第11段]
$ \left\| \Theta_N^{t=0} - \Theta_\infty \right\|_F = \mathcal{O} \left( \frac{1}{\sqrt{h}} \right) = \mathcal{O} \left( N^{-1/4} \right). $ (8)

[第5页，第12段]
式 (8) 可通过将式 (6) 改写为对神经元的求和并利用中心极限定理直接得到，如 S.I. 中所述并在 [49] 中经实验验证。由上述可知，训练过程中随机涨落的主要来源是初始化时 NTK 的随机性，其阶为 $ N^{-1/4} $。

[第5页，第13段]
由于 NTK 描述了训练过程中函数 $ f_{N,t} $ 的行为，且收敛到损失最小值所需的时间在 $ N \to \infty $ 时收敛到一个常数，由式 (7) 我们预期 NTK 的方差会在训练结束时诱导函数产生同阶的方差：这在 S.I. 中针对均方损失的情形得到了证明。因此，核的随机涨落导致 $ f_N^{t=\infty} $ 产生 $ \mathcal{N}^{-1/4} $ 阶的涨落，我们预测：

[第5页，第14段]
$ \left\| f_{N,t=\infty} - \bar{f}_{N,t=\infty} \right\|_H = \left\langle \left\| f_\infty - \bar{f}_\infty \right\|_H \right\rangle \sim N^{-1/4}, $ (9)

[第5页，第15段]
其中残差方差 $ \left\langle \left\| f_\infty - \bar{f}_\infty \right\|_H \right\rangle $ 是由于我们考虑的是有限数据集。在我们的设定中，由于我们的

[第6页，第1段]
图 5：输出方差（在 $  n = 20  $ 个网络上取平均）$  v.s.  $ 参数数量，针对图例中所示的不同度量，显示出在阻塞（jamming）处出现峰值，随后随着 $  N  $ 增大而衰减。此处 $  L = 5  $，$  n_{\text{in}} = 10  $，$  P = 10k  $。

[第6页，第2段]
数据集很大时，该残差项可以忽略，从而得到：

[第6页，第3段]
$ 
\| f_{N,t=\infty} - \bar{f}_{N,t=\infty} \|_{\mu} \sim N^{-1/4}.
 $

[第6页，第4段]
如图 5 所验证。

[第6页，第5段]
我们预期 $  \nabla f_N  $ 的涨落与 $  f_N  $ 的涨落具有相同量级，从而得到 $  \|\nabla f_N \|_{\mu} = C_0 + C_1 N^{-1/4} + o(N^{-1/4})  $。这一结果与我们的观测一致，如图 6.A 所示，其中我们经验性地发现 $  C_1  $ 远大于 $  C_0  $。对于 $  f_N, \bar{f}_N  $ 的真实测试误差 $  \epsilon_N, \bar{\epsilon}_N  $，由决策边界的讨论可得

[第6页，第6段]
$ 
\langle \epsilon_N \rangle - \bar{\epsilon}_N \sim \langle \delta_N^2 \rangle,
 $

[第6页，第7段]
其中 $  \delta_N  $ 表示决策边界 $  \bar{f}_N = 0  $ 与 $  f_N = 0  $ 之间的典型距离，如图 6.B 所支持。决策边界 $  \delta_N  $ 的涨落可以用 $  \| f_N - \bar{f}_N \|_{\mu} \nabla f_N \|_{\mu}  $ 近似，如图 6.C 所支持，从而得到 $  \delta_N = A_0 N^{-1/4} + A_1 N^{-1/2} + o(N^{-1/2})  $。于是我们得到关键预测

[第6页，第8段]
$ 
\epsilon_N - \bar{\epsilon}_N = B_0 N^{-1/2} + B_1 N^{-3/4} + o(N^{-3/4}).
 $

[第6页，第9段]
由于我们独立地测量 $  \epsilon_N  $ 和 $  \bar{\epsilon}_N  $，我们可以在没有任何拟合参数的情况下检验对主导指数的预测，并且确实证实了渐近地 $  \epsilon_N - \bar{\epsilon}_N  $ 为 $  N^{-1/2}  $ 量级，如图 6.D 所示。

[第6页，第10段]
最后我们估计测试误差随 $  N  $ 的演化。我们有：

[第6页，第11段]
$ 
\epsilon_N - \langle \epsilon_\infty \rangle = (\epsilon_N - \bar{\epsilon}_N) + (\bar{\epsilon}_N - \bar{\epsilon}_\infty) + (\bar{\epsilon}_\infty - \langle \epsilon_\infty \rangle),
 $

[第6页，第12段]
其中 $  \epsilon_\infty  $ 表示当 $  N \to \infty  $ 时 $  f_N  $ 的真实测试误差（注意 $  \epsilon_\infty  $ 仍然是随机的，这是由于随机初始化以及我们拥有有限数据集这一事实）。第一项已在上文估计，并且对于大数据集而言它是主导项。最后一项与 $  N  $ 无关，并且在渐近大 $  N  $（在我们的数值计算中无法达到）时抵消第一项。

[第6页，第13段]
我们提供一个标度论证来估计第二项的大小。对于大 $  N  $，我们预期 $  \bar{f}_N  $ 与 $  \bar{f}_\infty  $ 之间的差异源于：(i) 核随时间的演化（对应于学习特征）；以及 (ii) 在无限时间时核与函数之间的关系并非线性，如补充材料（S.I.）式 (17) 中对均方损失所描述的那样。这两种效应均为 $  \mathcal{O}(N^{-1/2})  $，即远小于 $  f_N  $ 围绕其均值的 $  \mathcal{O}(N^{-1/4})  $ 涨落。因此，界面 $  \bar{f}_N = 0  $ 与 $  \bar{f}_\infty = 0  $ 之间的典型距离 $  \delta_{N,\infty}  $ 很小，为 $  \mathcal{O}(N^{-1/2})  $。根据式 (4) 我们得到：

[第6页，第14段]
$ 
\bar{\epsilon}_N - \bar{\epsilon}_\infty = \int_B dx^{n_{\text{in}}-1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta_{N,\infty}(x) + \mathcal{O}(\delta_{N,\infty}^2(x)) \right]
 $

[第6页，第15段]
因此 $  \bar{\epsilon}_N - \bar{\epsilon}_\infty = \mathcal{O}(N^{-1/2})  $ 先验上不能被忽略。总体而言，我们得到：

[第6页，第16段]
$ 
\epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4}
 $

[第6页，第17段]
这一形式确实与观测一致，如图 2 所示。

[第6页，第18段]
对于 MNIST，无论是全连接网络（FC）还是卷积神经网络（CNN）（见下文），我们总是发现 $  B_0 > 0  $，这与有限 $  N  $ 的主导效应是输出涨落增大这一观点一致。

[第6页，第19段]
注意，直接对测试误差 $  vs N  $ 进行拟合会给出一个明显小于 $  1/2  $ 的指数 [17]，这反映出：(i) 当渐近值（此处为 $  \epsilon_\infty  $ 的值）作为拟合参数时，幂律拟合的精度较低；(ii) 为了与理论进行良好比较，需要纳入标度修正（这一事实最终源于图 6.A 所示的 $  \|\nabla f_N \|_{\mu}  $ 的较大标度修正）。

[第6页，第20段]
6 阻塞转变的邻域

[第6页，第21段]
大 $  N  $ 极限下泛化的渐近描述对于 $  N \leq N^*  $ 在定性上并不适用，在此处测试误差中出现尖点。在感知机（perceptron）这一没有隐藏层的最简单网络中，阻塞点处测试误差的尖点也被观测到并得到解析预测 [50, 51, 52, 53, 54, 55]。而在这里，我们论证当不使用正则化时，该尖点是由 $  \| f_N \|_{\mu}  $ 在 $  N^*  $ 处的发散所引起的，如图 7.A 所示（在感知机中不会发生这种发散，因为 $  \| f_N \|_{\mu}  $ 通常是被强制的）。事实上，按照我们在第 3 节的论证，这一效应必然导致决策边界在 $  N^*  $ 处出现奇异涨落，从而暗示真实测试误差具有奇异行为。这一现象与使用均方损失的线性网络中所发生的范数发散有一定相似性，后者中 $  \| f_N \|_{\mu} \sim |N - P|^{-2}  $ [27, 28]。然而，对于更适合分类的损失（如合页损失（hinge loss）），我们论证这种爆炸发生在不同的位置，并具有不同的指数。

[第6页，第22段]
考虑式 (1) 中定义的合页损失。对于 $  N \geq N^*  $，深度神经网络（DNN）能够达到损失的全局最小值，因此所有 $  \Delta_{\mu}  $ 必须为负，即所有模式必须满足 $  y_{\mu} f(x_{\mu}) > \epsilon_m  $。参数 $  \epsilon_m  $ 起到间隔（margin）的作用，超过该间隔我们便对网络的预测有信心。由于我们没有对范数 $  \| f \|_{\mu}  $ 使用正则化，$  \epsilon_m  $ 的具体选择不影响 $  N^*  $。事实上，权重在学习过程中总是可以调整，从而将 $  f  $ 乘以任意标量 $  \lambda  $，有效地将间隔缩小 $  1/\lambda  $ 倍，使数据更容易拟合。相比之下，如果施加正则化以固定 $  \| f \|_{\mu} = \lambda  $（这在实践中可能难以实现），

[第7页，第1段]
那么 $  N^*  $ 必须是 $  \tilde{\epsilon}_m \equiv \epsilon_m / \lambda  $ 的递增函数。我们假设该函数在其自变量零点附近可微，这一事实对于感知机（perceptron）[56, 57] 已知成立，因此 $  N^*(\tilde{\epsilon}_m) = N^*(0) + B_0 \tilde{\epsilon}_m + o(\tilde{\epsilon}_m)  $。现在考虑我们的学习方案（无正则化），针对一个满足 $  0 < N / N^*(0) - 1 \ll 1  $ 的网络，其初始条件使得在学习之前 $  \|f_{N,t=0}\| = 1  $。初始时，有效间隔（effective margin）很大，$  \tilde{\epsilon}_m = 1  $。然而，如果范数增大使得 $  \tilde{\epsilon}_m \approx (N - N^*(0)) / B_0  $，则所有数据都可以被拟合且损失降为零，这对应于 $  \|f_N^t\| \sim (N - N^*)^{-1}  $，其中 $  N^* = N^*(0)  $。在之后的时刻，损失为零且动力学停止。

[第7页，第2段]
这一预测的反比关系在图 7.B 中得到了检验。需要注意的是，正如任何临界点的情况一样，在有限时间内工作会截断真正的奇异性：如图 7.B 所示，$  \|f_{N,t}\|  $ 随着 $  t  $ 的增大而变得越来越奇异。这一效应还导致损失消失处的转变点 $  N^*  $ 发生偏移，该转变点在 $  t \to \infty  $ 的极限下渐近收敛到一个明确定义的值，如 [16] 所记录。因此，当 $  \|f_{N,t}\|  $ 作为 $  N / N^* - 1  $ 的函数呈现幂律时，就定义了 $  N^*  $。

[第7页，第3段]
注意，对于交叉熵（cross-entropy）等其他损失，动力学永远不会完全停止，而是变得极其缓慢 [15]。在这种情况下，我们预期只要 $  N > N^*  $，渐近地就有 $  \|f_{N,t}\| = \infty  $，尽管这种奇异性应当随时间以对数方式缓慢累积。对于有限的学习时间，我们预期奇异性会出现在 $  N^*  $ 附近，但如果 $  t < \infty  $，则会像铰链损失（hinge loss）那样被模糊化。

[第7页，第4段]
7 次领头有限尺寸效应

[第7页，第5段]
对于给定的计算包络，取略大于 $  N^*  $ 的 $  N  $ 值并进行系综平均（ensemble-averaging）以减小方差，似乎更为高效。相当值得注意的是，如图 2 所示，在系综平均之后似乎还出现了另一个效应：取仅略大于 $  N^*  $ 的 $  N  $ 不仅从计算角度更为高效，而且还能产生比 $  N \gg N^*  $ 略好的泛化性能。这对应于方程 13 中的中间项。

[第8页，第1段]
图 7：此处 $L = 5$，$n_{\text{in}} = 10$，$P = 10k$。(A) $\|f\|_{\mu}^2 = \int d\mu(x)f(x)^2$，其中对于 $\mu$，我们取训练集和测试集上的均匀测度。我们展示了不同实现上的均值。恰好在阻塞转变（jamming transition）之后，网络的范数发散。(B) 在图中图例所示的不同学习时间 $t$ 之后计算的同一量，作为距转变距离的函数。可以观察到，有限时间截断了范数的发散。黑线表示斜率为 -2 的幂律，它似乎能令人满意地拟合数据。$N^*$ 已被精细调节以获得直线曲线（幂律行为）。

[第8页，第2段]
这可以被视为支持一种经典直觉：当对不同初始化的网络取平均且网络足够大时，通过控制参数数量来保持模型稀疏是有用的。这种效应在 CNN 架构中似乎更强，如第 8 节所证实。

[第8页，第3段]
这种效应可以用训练过程中 NTK 的演化来解释。它暗示了一种可能性：在有限 $N$ 下，DNN（结合集成）的表现优于其对应的核方法。因此，这似乎既是未来理论研究的一个非常有前景的方向，也具有实际意义。

[第8页，第4段]
8 向卷积网络的扩展

[第8页，第5段]
在本节中，我们检验我们的发现对于用于分类的卷积网络（CNN）的普适性。我们在 CIFAR10 数据集上训练 CNN，该数据集包含 50,000 张训练图像和 10,000 张测试图像，分辨率为 32×32。每张图像被标记为十个可能类别之一。该架构是一个包含 3 个卷积层和 1 个全连接层的普通模型。每个卷积层有 $f$ 个通道，CNN 的输出是一个 10 维向量（更多细节见 S.I.）。损失函数为线性铰链 $C = \frac{1}{P} \sum_{\mu=1}^P \max(0, \Delta_{\mu})$。我们将 $f$ 从 $2^1$ 变化到 $2^{11}$。对于每个 $f$ 值，我们训练 $n = 20$ 个具有独立随机初始条件的模型。对于每个 $f$，整个过程中的学习率固定为 $1/f$。阻塞转变恰好发生在 $f \sim 28$ 之前。转变之后不久，在 $f \sim 40, 48, 64$ 处，平均性能在 $\sim 67 - 72$ 之间。集成平均的性能为 $\sim 80.5 - 80.7$，而最宽模型的平均准确率略低于 $\sim 77.5$。峰值性能通过 $f = 64$ 的集成实现，达到 $\sim 80.7\%$ 的值，而不进行集成的平均性能在 $f = 1280$ 时最低，值为 $\sim 77.5\%$。

[第9页，第1段]
9 结论

[第9页，第2段]
我们描述了固定深度全连接深度神经网络（deep neural networks）的泛化性能随其参数数量 $N$ 的演化。在 $N$ 非常大的渐近区域，我们通过实验发现网络输出的波动减小，满足 $\|f_N - \bar{f}_N\|_\mu \sim N^{-1/4}$。我们论证了这种标度行为可以从神经正切核（Neural Tangent Kernel）的有限 $N$ 波动中预期得到，而已知该核在 $N = \infty$ 时控制着动力学。接下来，我们给出了一个一般性论证，将网络输出函数的波动与泛化性能的下降联系起来，并据此预测测试误差为 $\epsilon_N - \epsilon_\infty = C_0 N^{-1/2} + C_1 N^{-3/4} + \mathcal{O}(N^{-1})$，这与我们在 MNIST 上的观察一致。总体而言，这一方法解释了泛化性能随参数数量增加而持续提升这一令人惊讶的发现。

[第9页，第3段]
随后我们论证了这种描述在 $N = N^*$ 处失效，低于该值时训练集无法被拟合。对于铰链损失（hinge loss），该阻塞转变（jamming transition）类似于一个临界点；在不使用正则化（如早停）的情况下，我们观察到明显的发散 $\|f_N\| \sim (N - N^*)^{-\alpha}$。基于合理的假设，我们论证了 $\alpha = 1$，这与我们的观察一致。这一预测的 $f_N$ 范数爆炸解释了在 $N^*$ 处观察到的误差尖峰。

[第9页，第4段]
我们的分析进一步表明，最优泛化并不需要取 $N$ 远大于 $N^*$：由于泛化性能随 $N$ 的提升源于输出函数方差的减小，通过将 $N$ 固定（例如取为 $N^*$ 的几倍）的网络进行集成平均（ensemble average），即可容易地获得接近最优的泛化性能。平均的有效性在 $N^*$ 附近失效，此时 $f_N$ 的方差过大。这表明，在给定计算资源上限的情况下，从泛化性能的角度来看，最好在略超过阻塞转变点处进行集成。这是一个具有实际重要性的结果，需要在广泛的架构和数据集上进行检验。

[第9页，第5段]
致谢

[第9页，第6段]
我们感谢 Marco Baity-Jesi、Carolina Brito、Chiara Cammarota、Taco S. Cohen、Silvio Franz、Yann LeCun、Florent Krzakala、Riccardo Ravasio、Andrew Saxe、Pierfrancesco Urbani 和 Lenka Zdeborova 的有益讨论。

[第9页，第7段]
本工作部分得到西蒙斯基金会（Simons Foundation）资助（#454935 Giulio Biroli，#454953 Matthieu Wyart）。M.W. 感谢瑞士国家科学基金会（Swiss National Science Foundation）在 Grant No. 200021-165509 下的支持。C.H. 感谢 ERC SG Constanis、NCCR SwissMAP、Blavatnik Family Foundation 和 Latsis Foundation 的支持。我们感谢 KITP 和美国国家科学基金会（National Science Foundation）在 Grant No. NSF PHY-1748958 下的支持，在本手稿撰写期间为我们提供接待。

[第9页，第8段]
参考文献

[第9页，第9段]
[1] Alex Krizhevsky, Ilya Sutskever, and Geoffrey E Hinton. Imagenet classification with deep convolutional neural networks. In *Advances in neural information processing systems*, pages 1097–1105, 2012.

[第9页，第10段]
[2] Yann LeCun, Yoshua Bengio, and Geoffrey Hinton. Deep learning. *Nature*, 521(7553):436, 2015.

[第9页，第11段]
[3] Geoffrey Hinton, Li Deng, Dong Yu, George E Dahl, Abdel-rahman Mohamed, Navdeep Jaitly, Andrew Senior, Vincent Vanhoucke, Patrick Nguyen, Tara N Sainath, et al. Deep neural networks for acoustic modeling in speech recognition: The shared views of four research groups. *IEEE Signal processing magazine*, 29(6):82–97, 2012.

[第9页，第12段]
[4] Ilya Sutskever, Oriol Vinyals, and Quoc V Le. Sequence to sequence learning with neural networks. In Z. Ghahramani, M. Welling, C. Cortes, N. D. Lawrence, and K. Q. Weinberger, editors, *Advances in Neural Information Processing Systems 27*, pages 3104–3112. Curran Associates, Inc., 2014.

[第9页，第13段]
[5] Chiyuan Zhang, Samy Bengio, Moritz Hardt, Benjamin Recht, and Oriol Vinyals. Understanding deep learning requires rethinking generalization. *International Conference on Learning Representations*, 2017.

[第9页，第14段]
[6] C Daniel Freeman and Joan Bruna. Topology and geometry of deep rectified network optimization landscapes. *International Conference on Learning Representations*, 2017.

[第9页，第15段]
[7] Luca Venturi, Afonso Bandeira, and Joan Bruna. Neural networks with finite intrinsic dimension have no spurious valleys. *arXiv preprint arXiv:1802.06384*, 2018.

[第9页，第16段]
[8] Elad Hoffer, Itay Hubara, and Daniel Soudry. Train longer, generalize better: closing the generalization gap in large batch training of neural networks. In *Advances in Neural Information Processing Systems*, pages 1729–1739, 2017.

[第9页，第17段]
[9] Daniel Soudry and Yair Carmon. No bad local minima: Data independent training error guarantees for multilayer neural networks. *arXiv preprint arXiv:1605.08361*, 2016.

[第9页，第18段]
[10] Yaim Cooper. The loss landscape of overparameterized neural networks. *arXiv preprint arXiv:1804.10200*, 2018.

[第9页，第19段]
[11] Levent Sagun, Léon Bottou, and Yann LeCun. Singularity of the hessian in deep learning. *International Conference on Learning Representations*, 2017.

[第9页，第20段]
[12] Levent Sagun, Utku Evci, V. Ugur Güney, Yann Dauphin, and Léon Bottou. Empirical analysis of the hessian of over-parametrized neural networks. *ICLR 2018 Workshop Contribution, arXiv:1706.04454*, 2017.

[第9页，第21段]
[13] Andrew J Ballard, Ritankar Das, Stefano Martiniani, Dhagash Mehta, Levent Sagun, Jacob D Stevenson, and David J Wales. Energy landscapes for machine learning. *Physical Chemistry Chemical Physics*, 2017.

[第10页，第1段]
[14] Zachary C Lipton. 困在什么之中？权重空间中的冒险. *国际学习表征会议*, 2016.

[第10页，第2段]
[15] Marco Baity-Jesi, Levent Sagun, Mario Geiger, Stefano Spigler, Gerard Ben Arous, Chiara Cammarota, Yann LeCun, Matthieu Wyart, and Giulio Biroli. 动力学比较：深度神经网络与玻璃态系统. In Jennifer Dy and Andreas Krause, editors, *第35届国际机器学习会议论文集*, volume 80 of *机器学习研究论文集*, pages 314–323, Stockholmsmassan, Stockholm Sweden, 10–15 Jul 2018. PMLR.

[第10页，第3段]
[16] Mario Geiger, Stefano Spigler, Stéphane d’Ascoli, Levent Sagun, Marco Baity-Jesi, Giulio Biroli, and Matthieu Wyart. 阻塞转变作为理解深度神经网络损失景观的范式. *arXiv预印本 arXiv:1809.09349*, 2018.

[第10页，第4段]
[17] Stefano Spigler, Mario Geiger, Stéphane d’Ascoli, Levent Sagun, Giulio Biroli, and Matthieu Wyart. 从欠参数化到过参数化的阻塞转变影响损失景观与泛化. *arXiv预印本 arXiv:1810.09665*, 2018.

[第10页，第5段]
[18] Yann Dauphin, Razvan Pascanu, Caglar Gulcehre, Kyunghyun Cho, Surya Ganguli, and Yoshua Bengio. 识别并攻克高维非凸优化中的鞍点问题. In *神经信息处理系统进展*, pages 2933–2941, 2014.

[第10页，第6段]
[19] Anna Choromanska, Mikael Henaff, Michael Mathieu, Gérard Ben Arous, and Yann LeCun. 多层网络的损失曲面. In *人工智能与统计学*, pages 192–204, 2015.

[第10页，第7段]
[20] Arthur Jacot, Franck Gabriel, and Clement Hongler. 神经正切核：神经网络中的收敛性与泛化. In *神经信息处理系统进展 31*, pages 8580–8589. 2018.

[第10页，第8段]
[21] Simon S. Du, Xiyu Zhai, Barnabas Pczos, and Aarti Singh. 梯度下降可证明地优化过参数化神经网络. 2019.

[第10页，第9段]
[22] Zeyuan Allen-Zhu, Yuanzhi Li, and Zhao Song. 通过过参数化的深度学习收敛理论. *CoRR*, abs/1811.03962, 2018.

[第10页，第10段]
[23] Sanjeev Arora, Simon S Du, Wei Hu, Zhiyuan Li, Ruslan Salakhutdinov, and Ruosong Wang. 关于无限宽神经网络的精确计算. *arXiv预印本 arXiv:1904.11955*, 2019.

[第10页，第11段]
[24] Behnam Neyshabur, Ryota Tomioka, Ruslan Salakhutdinov, and Nathan Srebro. 深度学习中的优化几何与隐式正则化. *arXiv预印本 arXiv:1705.03071*, 2017.

[第10页，第12段]
[25] Behnam Neyshabur, Zhiyuan Li, Srinadh Bhojanapalli, Yann LeCun, and Nathan Srebro. 理解过参数化在神经网络泛化中的作用. *arXiv预印本 arXiv:1805.12076*, 2018.

[第10页，第13段]
[26] Yamini Bansal, Madhu Advani, David D Cox, and Andrew M Saxe. 最小范数训练：一种训练过参数化深度神经网络的算法. *CoRR*, 2018.

[第10页，第14段]
[27] Madhu S Advani and Andrew M Saxe. 神经网络中泛化误差的高维动力学. *arXiv预印本 arXiv:1710.03667*, 2017.

[第10页，第15段]
[28] Zhenyu Liao and Romain Couillet. 学习的动力学：随机矩阵方法. *arXiv预印本 arXiv:1805.11917*, 2018.

[第10页，第16段]
[29] Brady Neal, Sarthak Mittal, Aristide Baratin, Vinayak Tantia, Matthew Scicluna, Simon Lacoste-Julien, and Ioannis Mitliagkas. 神经网络中偏差-方差权衡的现代视角. *arXiv预印本 arXiv:1810.08591*, 2018.

[第10页，第17段]
[30] Daniel Soudry, Elad Hoffer, Mor Shpigel Nacson, Suriya Gunasekar, and Nathan Srebro. 梯度下降在可分数据上的隐式偏差. *机器学习研究杂志*, 19(70), 2018.

[第10页，第18段]
[31] Tengyuan Liang and Alexander Rakhlin. 只需插值：核无岭回归可以泛化. *arXiv预印本 arXiv:1808.00387*, 2018.

[第10页，第19段]
[32] Lenaic Chizat and Francis Bach. 关于监督可微编程中惰性训练的注记. *arXiv预印本 arXiv:1812.07956*, 2018.

[第10页，第20段]
[33] Grant M Rotskoff and Eric Vanden-Eijnden. 神经网络作为相互作用粒子系统：损失景观的渐近凸性与逼近误差的普适标度. *arXiv预印本 arXiv:1805.00915*, 2018.

[第10页，第21段]
[34] Song Mei, Andrea Montanari, and Phan-Minh Nguyen. 两层神经网络景观的平均场视角. *arXiv预印本 arXiv:1804.06561*, 2018.

[第10页，第22段]
[35] Justin Sirignano and Konstantinos Spiliopoulos. 神经网络的平均场分析. *arXiv预印本 arXiv:1805.01053*, 2018.

[第10页，第23段]
[36] Mikhail Belkin, Daniel Hsu, Siyuan Ma, and Soumik Mandal. 调和现代机器学习实践与经典偏差–方差权衡. *美国国家科学院院刊*, 116(32):15849–15854, 2019.

[第10页，第24段]
[37] Mikhail Belkin, Daniel Hsu, and Ji Xu. 弱特征双重下降的两种模型. *arXiv预印本 arXiv:1903.07571*, 2019.

[第10页，第25段]
[38] Song Mei and Andrea Montanari. 随机特征回归的泛化误差：精确渐近与双重下降曲线. *arXiv预印本 arXiv:1908.05355*, 2019.

[第10页，第26段]
[39] Trevor Hastie, Andrea Montanari, Saharon Rosset, and Ryan J Tibshirani. 高维无岭最小二乘插值中的意外. *arXiv预印本 arXiv:1903.08560*, 2019.

[第11页，第1段]
[40] Boris Hanin and Mihai Nica. 神经正切核的有限深度与宽度修正. *arXiv preprint arXiv:1909.05989*, 2019.

[第11页，第2段]
[41] Ethan Dyer and Guy Gur-Ari. 基于费曼图的宽网络渐近性质. *arXiv preprint arXiv:1909.11304*, 2019.

[第11页，第3段]
[42] Song Mei, Theodor Misiakiewicz, and Andrea Montanari. 两层神经网络的平均场理论：无维数界与核极限. *arXiv preprint arXiv:1902.06015*, 2019.

[第11页，第4段]
[43] Phan-Minh Nguyen. 多层神经网络学习动力学的平均场极限. *arXiv preprint arXiv:1902.02880*, 2019.

[第11页，第5段]
[44] Yann LeCun, Corinna Cortes, and Christopher JC Burges. 手写数字的 mnist 数据库, 1998. *URL http://yann. lecun. com/exdb/mnist*, 10:34, 1998.

[第11页，第6段]
[45] Pedro Domingos. 统一的偏差-方差分解. In *Proceedings of 17th International Conference on Machine Learning*, pages 231–238, 2000.

[第11页，第7段]
[46] Radford M. Neal. *神经网络的贝叶斯学习*. Springer-Verlag New York, Inc., Secaucus, NJ, USA, 1996.

[第11页，第8段]
[47] Youngmin Cho and Lawrence K. Saul. 深度学习的核方法. In *Advances in Neural Information Processing Systems 22*, pages 342–350. Curran Associates, Inc., 2009.

[第11页，第9段]
[48] Jae Hoon Lee, Yasaman Bahri, Roman Novak, Samuel S. Schoenholz, Jeffrey Pennington, and Jascha Sohl-Dickstein. 深度神经网络作为高斯过程. *ICLR*, 2018.

[第11页，第10段]
[49] Jaehoon Lee, Lechao Xiao, Samuel S Schoenholz, Yasaman Bahri, Jascha Sohl-Dickstein, and Jeffrey Pennington. 任意深度的宽神经网络在梯度下降下演化为线性模型. *arXiv preprint arXiv:1902.06720*, 2019.

[第11页，第11段]
[50] David Saad and Sara A Solla. 软委员会机中的在线学习. *Physical Review E*, 52(4):4225, 1995.

[第11页，第12段]
[51] Andreas Engel and Christian Van den Broeck. *学习的统计力学*. Cambridge University Press, 2001.

[第11页，第13段]
[52] Siegfried Bös and Manfred Opper. 训练动力学. In *Advances in Neural Information Processing Systems*, pages 141–147, 1997.

[第11页，第14段]
[53] Yann Le Cun, Ido Kanter, and Sara A Solla. 协方差矩阵的特征值：在神经网络学习中的应用. *Physical Review Letters*, 66(18):2396, 1991.

[第11页，第15段]
[54] Silvio Franz and Giorgio Parisi. 最简单的阻塞模型. *Journal of Physics A: Mathematical and Theoretical*, 49(14):145001, 2016.

[第11页，第16段]
[55] Silvio Franz, Sungmin Hwang, and Pierfrancesco Urbani. 多层监督学习模型中的阻塞. *arXiv preprint arXiv:1809.09945*, 2018.

[第11页，第17段]
[56] Silvio Franz, Giorgio Parisi, Pierfrancesco Urbani, and Francesco Zamponi. 低温玻璃中简正模的普适谱. *Proceedings of the National Academy of Sciences*, 112(47):14539–14544, 2015.

[第11页，第18段]
[57] Silvio Franz, Giorgio Parisi, Maxime Sevelev, Pierfrancesco Urbani, and Francesco Zamponi. 非凸连续约束满足问题中可满足-不可满足（阻塞）阈值的普适性. *SciPost Physics*, 2(3):019, 2017.

[第11页，第19段]
[58] Andrew M Saxe, James L McClelland, and Surya Ganguli. 深度线性神经网络中学习非线性动力学的精确解. *International Conference on Learning Representations*, 2014.

[第11页，第20段]
[59] Diederik P Kingma and Jimmy Ba. Adam：一种随机优化方法. *International Conference on Learning Representations*, 2015.

[第12页，第1段]
A 材料与方法

[第12页，第2段]
以下给出全连接网络所使用的初始化与训练动力学的若干细节。网络权重按照随机正交方案 [58] 初始化，所有偏置初始化为零。网络未使用普通梯度下降进行优化，因为此时学习速度过慢，无法获得适当的统计特性。取而代之，我们使用 ADAM [59]，采用全批量，并将学习率设为 $\min(10^{-1}h^{-1.5}, 10^{-4})$，以便对所有 $h$ 值都获得平滑的动力学。指数 $-1.5$ 是经验选取的，使得收敛所需的步数与 $h$ 无关 [20]。理论与预测之间的极佳吻合支持了我们的结论在一系列学习动力学选择下都是稳健的。

[第12页，第3段]
对于卷积网络，参数采用标准的 Xavier 初始化，训练通过随机梯度下降最小化线性铰链损失，学习率等于 $1/f$——$f$ 为通道数——批大小为 250。未使用动量、权重衰减或数据增强。

[第12页，第4段]
B 边界距离 $\delta(x)$ 估计的稳健性

[第12页，第5段]
图9表明，两个决策边界之间距离 $\delta(x)$ 的线性估计 $\delta(x) = \delta f(x)/\|\nabla f(x)\|$ 对 ReLU 非线性函数成立，并且随着 $N \to \infty$ 而改善。

[第12页，第6段]
图9：输出函数 $f$ 沿其梯度方向从 $x$ 出发的取值。此处展示了 200 条曲线，对应于测试集中位于决策边界 $f_N = 0$ 与 $\bar{f}_N = 0$ 之间的 200 个数据点 $x$——即 $f_N(x)\bar{f}_N(x) < 0$。若线性预测是精确的，则我们期望 $f(x - \delta \frac{\nabla f(x)}{\|\nabla f(x)\|}) = 0$，其中 $\delta = \delta f(x)/\|\nabla f(x)\|$。该预测在 $N$ 较大时变得准确。为定量说明这一点，与零的交点的 25%、50%、75% 分位数用红色刻度标出。即使对于较小的 $N$，刻度之间的区间也很小，因此预测通常是准确的。从左到右 $N = 938, 13623, 6414815$。此处 $n_{\text{in}} = 10$，$L = 5$ 且 $P = 10k$。

[第12页，第7段]
图10说明了正文中给出的两个决策边界之间典型距离的估计 $\delta \sim \|\delta f\|_\mu/\|\nabla f\|_\mu$ 的有效性，其中 $\mu$ 对应于所有测试点上的均匀测度。

[第12页，第8段]
图10：对 $f$ 与 $\bar{f}$ 的决策边界之间距离 $\delta$ 估计的检验。每个点由单个不同规模的系综平均测得。此处 $n_{\text{in}} = 30$，$h = 60$，$L = 5$，$N = 16k$ 且 $P = 10k$。

[第12页，第9段]
C NTK 的中心极限定理

[第12页，第10段]
在本节中，我们给出一个启发式论证，用以说明 NTK 在初始化时所表现出的有限尺寸效应：非正式地说，这是 NTK 渐近结果（可视为大数定律）所对应的中心极限定理。包括训练过程中行为在内的严格推导超出了本文的范围。

[第12页，第11段]
NTK 可以重写为：

[第12页，第12段]
$$\sum_{\alpha} \left[ 1 + \frac{1}{h} \sum_{\beta \in v^{-}(\alpha)} a_{\beta}(x) a_{\beta}(x') \right] \left[ \rho'(b_{\alpha}(x)) \rho'(b_{\alpha}(x')) \frac{\partial f(x)}{\partial a_{\alpha}} \frac{\partial f(x')}{\partial a_{\alpha}} \right]$$ (15)

[第12页，第13段]
其中 $a_{\alpha}(x) = \rho(b_{\alpha}(x))$ 是当数据 $x$ 输入时神经元 $\alpha$ 的活性，而 $b_{\alpha}(x)$ 是其预活性，$v^{-}(\alpha)$ 是 $\alpha$ 之前一层中 $h$ 个神经元的集合。第一个括号收敛到一个由所谓激活核（activation kernel）描述的良定义极限，参见 [46, 47, 20]。第二个括号的涨落大小与其均值相当。归一化的选取使得每一层对核的贡献为有限量，因此均值为 $1/h$ 量级。对于给定的隐藏层，可以证明两个神经元的贡献具有正协方差，且按 $1/h^3$ 衰减，因此不会影响由不相关变量的中心极限定理所预期的标度。对于矩形网络（即所有隐藏层具有相同规模），这表明与某一层对核的贡献相关的涨落为 $1/\sqrt{h} \sim N^{-1/4}$ 量级。

[第12页，第14段]
D 均方误差损失下输出函数的涨落

[第12页，第15段]
在本节中，我们讨论均方误差损失 $C(f) = \frac{1}{2P} \sum_i |y_i - f(x_i)|^2$ 下训练后输出函数的涨落。我们首先研究 $N \to \infty$ 极限下 $f_{N,t}$ 的方差，然后解释由有限尺寸效应引起的偏差，最后讨论高损失情形。

[第12页，第16段]
D.1 无限宽度

[第12页，第17段]
让我们首先研究 $N \to \infty$ 极限下 $f_{N,t}$ 的方差。在此极限下，初始化时的函数 $f_{\infty,t=0}$ 是一个中心化的

[第13页，第1段]
由协方差核 $\Sigma$ 描述的高斯过程。在训练过程中，$f_{\infty,t}$ 的动力学由确定性核（大极限 NTK）$\Theta_{\infty}$ 描述：

[第13页，第2段]
$$\partial_t f_{\infty,t}(x) = \frac{1}{P} \sum_i \Theta_{\infty}(x, x_i) (y_i - f_{\infty,t}(x_i)).$$

[第13页，第3段]
如果 NTK 是正定的（当输入全部位于单位圆上且非线性函数不是多项式函数时可证），则网络在训练结束时 $t \to \infty$ 达到全局最小值。特别地，函数在训练集上的取值是确定性的：$f_{\infty,t=\infty}(x_i) = y_i$。函数在训练集之外的取值可以利用 $f_{\infty,t}$ 在训练集上的取值向量 $\tilde{y}_t = (f_{\infty,t}(x_i))_{i=1,\ldots,P}$ 来研究。记经验 Gram 矩阵为 $\tilde{\Theta}_{\infty} = (\Theta_{\infty}(x_i, x_j))_{ij}$：

[第13页，第4段]
$$y = \tilde{y}_{t=\infty} = \tilde{y}_{t=0} + \frac{1}{P} \int_0^\infty \tilde{\Theta}_{\infty}(y - \tilde{y}_t) dt,$$

[第13页，第5段]
因此

[第13页，第6段]
$$\frac{1}{P} \int_0^\infty (y - \tilde{y}_t) dt = \tilde{\Theta}_{\infty}^{-1} (y - \tilde{y}_{t=0}) = \tilde{\Theta}_{\infty}^{-1} y - \tilde{\Theta}_{\infty}^{-1} \tilde{y}_{t=0}.$$

[第13页，第7段]
这两项体现了网络需要学习标签 $y$ 并遗忘随机初始化这一事实。因此，我们可以利用向量 $\tilde{\Theta}_{\infty,x} = (\Theta_{\infty}(x, x_i))_{i=1,\ldots,P}$ 给出训练集之外取值的公式：

[第13页，第8段]
$$f_{\infty,t}(x) = f_{\infty,t=0}(x) + \tilde{\Theta}_{\infty,x} \frac{1}{P} \int_0^\infty (y - \tilde{y}_t) dt = f_{\infty,t=0}(x) - \tilde{\Theta}_{\infty,x} \tilde{\Theta}_{\infty}^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{\infty,x} \tilde{\Theta}_{\infty}^{-1} y. \tag{16}$$

[第13页，第9段]
前两项是随机的，但它们部分相互抵消，其和是一个中心化高斯分布，在训练集上方差为零，而在靠近训练集的点上方差较小：所使用的训练数据点越多，初始化时的方差就越低。最后一项等于关于 NTK 对 $y$ 的核回归，它不是随机的。

[第13页，第10段]
这表明即使在无限宽度极限下，$f_{\infty,t=\infty}$ 仍具有一定的方差，该方差源于初始化时 $f_{\infty,t=0}$ 的方差。然而，在数据点数量足够大的设定下，由初始化引起的方差在训练过程中几乎消失，而由 $N$ 的有限尺寸效应引起的方差缩放将出现在最后一项中。

[第13页，第11段]
最后，注意本补充材料（S.M.）的式 16 意味着：若 $\Theta_{\infty}(x, x')$ 与 $f_{\infty,t=0}(x)$ 均为 $x$ 的光滑函数，则 $f_{\infty,t}(x)$ 是光滑的（该蕴含对其他损失函数的选择同样成立）。若激活函数光滑 [20]，则 $\Theta_{\infty}(x, x')$ 光滑，$f_{\infty,t=0}(x)$ 亦然，此时它是具有光滑协方差 $\Sigma(x, x')$ 的高斯函数。对于 Relu 神经元，$\Theta_{\infty}(x, x')$ 在 $x = x'$ 处呈现尖点，而 $\Sigma(x, x')$ 是光滑的，因此 $f_{\infty,t}(x)$ 除训练集外是光滑的，本补充材料的图 1 支持了这一点。

[第13页，第12段]
### D.2 有限宽度

[第13页，第13段]
对于有限宽度 $N$，训练同样由 NTK $\Theta_{N,t}$ 描述，它在初始化时是随机的，并在训练过程中因其依赖于参数而变化。积分公式变为

[第13页，第14段]
$$f_{N,t}(x) = f_{N,t=0}(x) + \int_0^\infty \tilde{\Theta}_{N,x,t}(y - \tilde{y}_t) dt$$

[第13页，第15段]
然而初始化时的噪声为 $N^{-1/4}$ 量级，而变化率仅为 $\Omega(N^{-1/2})$ 量级。因此我们可以作如下近似

[第13页，第16段]
$$f_{N,t}(x) = f_{N,t=0}(x) + \tilde{\Theta}_{N,x,t=0} \int_0^\infty (y - \tilde{y}_t) dt + \mathcal{O}(N^{-1/2}).$$

[第13页，第17段]
假设参数足够多使得 Gram 矩阵 $\tilde{\Theta}_{N,t=0}$ 可逆，我们同样可以将积分分解为两项：

[第13页，第18段]
$$\int_0^\infty (y - \tilde{y}_t) dt = \tilde{\Theta}_{N}^{-1} y - \tilde{\Theta}_{N}^{-1} \tilde{y}_{t=0} + \mathcal{O}(N^{-1/2}),$$

[第13页，第19段]
从而得到

[第13页，第20段]
$$f_{N,t}(x) = f_{N,t=0}(x) - \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N}^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N}^{-1} y + \mathcal{O}(N^{-1/2}). \tag{17}$$

[第13页，第21段]
这里同样地，前两项几乎相互抵消，但第三项由于 NTK 的随机性而是随机的，其量级为 $\mathcal{O}(N^{-1/4})$，符合所需。

[第13页，第22段]
### D.3 合页损失

[第13页，第23段]
对于合页损失设定，我们不像回归那样对函数 $f_{N,t=\infty}$ 在训练集上的取值 $\tilde{y}_{t=\infty}$ 有如此强的约束，但我们仍知道它们必须满足间隔约束

[第13页，第24段]
$$\tilde{y}_{t=\infty} y_i > 1.$$

[第13页，第25段]
因此，由于 $f_{N,t=0}$ 的随机初始化以及 NTK 的涨落，向量 $\tilde{y}_{t=\infty}$ 对于合页损失而言是随机的。同样自然地假设第一类涨落是次要的，而第二类涨落为 $\mathcal{O}(N^{-1/4})$ 量级。
