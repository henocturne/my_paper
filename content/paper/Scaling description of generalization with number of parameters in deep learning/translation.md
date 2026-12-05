[第1页，第1段]
深度学习中使用参数数量对泛化能力的标度描述

[第1页，第2段]
Mario Geiger\textsuperscript{a,1}, Arthur Jacot\textsuperscript{b,1}, Stefano Spigler\textsuperscript{a}, Franck Gabriel\textsuperscript{b}, Levent Sagun\textsuperscript{a}, Stéphane d’Ascoli\textsuperscript{c}, Giulio Biroli\textsuperscript{c}, Clément Hongler\textsuperscript{b,2}, 和 Matthieu Wyart\textsuperscript{a,2}

[第1页，第3段]
\textsuperscript{a}洛桑联邦理工学院物理研究所，1015 洛桑，瑞士
\textsuperscript{b}洛桑联邦理工学院数学研究所，1015 洛桑，瑞士
\textsuperscript{c}巴黎高等师范学院统计物理实验室，PSL 研究大学，75005 巴黎，法国

[第1页，第4段]
2019年10月9日

[第1页，第5段]
摘要

[第1页，第6段]
监督式深度学习涉及使用大量参数 $N$ 训练神经网络。当 $N$ 足够大时，在所谓的过参数化（over-parametrized）区域，基本上可以拟合训练数据点。基于稀疏性的论据会表明，当 $N$ 超过某个阈值 $N^*$ 后，泛化误差会增加。然而，实证研究表明，在过参数化区域，泛化误差随着 $N$ 的增加而持续减小。我们通过一个新框架解决了这一悖论。我们依赖于所谓的神经正切核（Neural Tangent Kernel），它将大型神经网络与核方法联系起来，以表明初始化会导致神经网络输出函数 $f_N$ 在其期望 $\bar{f}_N$ 周围产生有限大小的随机波动 $\|f_N - \bar{f}_N\| \sim N^{-1/4}$。这些波动影响分类的泛化误差 $\epsilon_N$：在自然假设下，它以幂律方式 $\sim N^{-1/2}$ 衰减至平台值 $\epsilon_\infty$。这种描述在所谓的阻塞转变（jamming transition）$N = N^*$ 处失效。在该阈值处，我们认为 $\|f_N\|$ 发散。这一结果为由已知在 $N^*$ 处出现的测试误差尖点提供了一个合理的解释。我们的结果得到了在 MNIST 和 CIFAR 图像数据集上的大量实证观察的证实。我们的分析最终表明，在给定计算资源包络的情况下，最小的泛化误差是通过使用几个中等规模的网络（刚好超过 $N^*$）并对其输出进行平均来获得的。

[第1页，第7段]
引言

[第1页，第8段]
深度神经网络（DNNs）已被证明在非常广泛的任务中非常成功。特别是在监督学习任务中，它们在各种背景下取得了突破，尤其是在图像分类 [1, 2]、语音识别 [3] 和自动翻译 [4] 方面。然而，理解 DNNs 显著成功的理论框架仍有待构建，核心问题需要澄清。

[第1页，第9段]
首先，DNN 的监督学习对应于调整 $N$ 个参数，这些参数描述一个输出函数 $f_N : \mathbb{R}^{n_\text{in}} \to \mathbb{R}^{n_\text{out}}$，以拟合 $P$ 个训练数据点 $(x_i, y_i)_{i=1,\ldots,P}$，其中 $x_i \in \mathbb{R}^{n_\text{in}}$，$y_i \in \mathbb{R}^{n_\text{out}}$。在实践中，这是通过随机初始化参数并使用一阶方法（例如梯度下降）最小化一个（非凸）损失函数来完成的。因此，DNNs 训练的动力学以及是否达到全局最小值的问题先验上是微妙的，涉及对复杂损失景观的理解。

[第1页，第10段]
其次，DNNs 在实践中是在所谓的过参数化区域训练的，其中参数数量 $N$ 远大于数据点数量 $P$。因此，DNNs 在其容量非常大的区域中使用（即使所有标签都被随机化，它们仍然可以对数据进行分类）。从传统统计学习理论 [5] 的角度来看，令人惊讶的是，DNNs 在实践中泛化得非常好，即使没有显式正则化。因此，这提出了一个理解 DNNs 泛化的适当框架的问题。

[第1页，第11段]
最近的工作表明，上述两个问题密切相关。数值和理论研究 [6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17] 表明，在过参数化区域，DNNs 的损失景观并不像最初认为的那样 [18, 19] 粗糙且具有孤立的最小值，而是具有连通的水平集并呈现许多平坦方向，甚至在其全局最小值附近也是如此。特别是，最近关于 DNNs 过参数化区域的工作 [20, 21, 22, 23] 表明，典型初始化点周围的景观基本上变得凸，允许在训练期间收敛到全局最小值。

[第1页，第12段]
在 [16, 17] 中观察到，当优化 DNNs（使用所谓的合页损失（hinge loss））时，存在一个急剧的相变——其位置可能取决于所选择的动力学——在某个 $N^*(P)$ 处，使得对于 $N \geq N^*$，动态过程达到损失的全局最小值。特别是当 $N > N^*$ 时，训练误差（即训练集上的总损失）达到其全局最小值。深度学习的一个反直觉方面是，将 $N$ 增加到 $N^*$ 以上并不会通过过拟合数据破坏预测能力，反而似乎提高了泛化性能（即训练集之外的数据点

[第2页，第1段]
被正确分类）[24, 25, 26, 27]。事实上，已观察到测试误差（对未见数据点分类错误的概率）随着 $ N \to \infty $ 以缓慢的幂律方式下降[17]。相反，当 $ N \to N^* $ 时，测试误差急剧增大[27, 28, 17]（这一现象如图2中蓝色曲线所示）。在最小二乘回归的背景下，性能随 $ N $ 的提升已被关联到训练后DNN函数波动的减弱[29]，这一结果与随 $ N $ 增大隐式正则化更强的观点一致[30, 31]。这引出了一个问题：是什么控制着这些波动，以及它们如何影响分类任务中的测试误差。

[第2页，第2段]
在本工作中，我们在具有固定层数 $ L \geq 2 $ 且隐藏层较宽的全连接DNN分类任务背景下解决这些问题。我们基于DNN的 $ N \to \infty $ 极限与核方法之间的新联系[20]开发了一个框架。更准确地说，DNN的训练可以被重新表述为与所谓神经正切核（Neural Tangent Kernel, NTK）相关的核梯度下降。在 $ N \to \infty $ 极限下，NTK变为确定性的且不随时间变化。这一结果解释了为什么泛化性能在 $ N \to \infty $ 时收敛，这一结果此前已通过不同方法在单隐藏层神经网络中获得[32, 33, 34, 35]。

[第2页，第3段]
我们考虑一个二分类任务；DNN输出函数 $ f_N : \mathbb{R}^{n_{in}} \to \mathbb{R} $ 用于根据 $ f_N $ 的符号预测数据点是否属于类别 $ \pm 1 $。

[第2页，第4段]
首先，我们引入一个基于NTK的框架来研究训练结束时输出函数 $ f_N $ 由于参数随机初始化而产生的随机波动。我们发现（在过参数化区域）关键的有限-$ N $ 效应是初始化时的NTK在其均值周围具有 $ N^{-1/4} $ 量级的随机波动，从而导致 $ f_N $ 出现类似的波动。

[第2页，第5段]
其次，我们考虑决策边界（水平集 $ \{f_N(x) = 0\} $）的波动：我们论证 $ f_N $ 的变分 $ \delta f_N $ 会导致测试误差增加 $ \delta \epsilon \sim (\delta f_N)^2 $。我们利用这一渐近结果来预测当 $ n $ 变大时对函数 $ f_N $ 的 $ n $ 个样本（每个样本分别在不同数据上训练）进行集成平均所带来的泛化性能提升，以及随着 $ N $ 增大泛化性能的提升。

[第2页，第6段]
最后，这一描述在转变点 $ N^* $ 处失效，此时 $ f_N $ 的随机波动似乎以幂律方式发散。我们通过对非线性网络的一个简单论证来研究这种发散，表明 $ \|f_N\| \sim (N - N^*)^{-1} $。

[第2页，第7段]
总体而言，我们的工作引入了一个概念框架来描述深度学习中的泛化误差如何随参数数量演化。我们分析的一个实际推论是，对具有独立初始化的（全连接和卷积）DNN进行集成平均可以显著提升性能：在给定的计算资源范围内，似乎最好使用几个中等规模 $ N > N^* $ 的网络并对其输出进行平均。

[第2页，第8段]
**相关工作**

[第2页，第9段]
在本工作电子提交之后，继[17, 36]之后，其他文章研究了泛化误差中“双下降”曲线（图2）的本质[37, 38, 39]以及宽网络的渐近行为[40, 41, 42, 43]。最近在[38]中，使用随机特征模型对简单函数的均方回归获得了双下降曲线的严格推导。尽管此处提出的标度论证并非数学证明，但它们在一个更一般的设置中对双下降曲线提供了定量解释，包括全连接深度网络对经验数据的回归和分类。我们的预测在该设置中得到了经验验证。最后，我们的分析基于初始化时NTK波动的标度估计，最近得到了基于费曼图和路径编号的更详细分析的支持[40, 41]。

[第2页，第10段]
**1 设置**

[第2页，第11段]
**1.1 DNN模型与训练**

[第2页，第12段]
我们考虑定义实值输出函数 $ f_N(x; \theta) $ 的DNN，其中 $ x \in \mathbb{R}^{n_{in}} $，我们将参数聚合为 $ \theta \in \mathbb{R}^N $。我们首先考虑由 $ L $ 层组成的全连接DNN，每层由 $ h $ 个神经元组成，如图1所示。输出函数 $ f_N $ 递归地构造为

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
$ W_{\alpha, \beta}^{(i)} $ 是从第 $ i-1) $ 层神经元 $ \alpha $ 到第 $ i) $ 层神经元 $ \beta $ 的突触权重，$ B_{\beta}^{(i)} $ 是第 $ i) $ 层神经元 $ \beta $ 的偏置，如图1所示。向量 $ \theta $ 包含所有权重和偏置。$ \rho : \mathbb{R} \to \mathbb{R} $ 是非线性激活函数。在实验中我们将使用标准ReLU $ \rho(a) = \max(a, 0) $，但也可以使用任何其他常见的非线性函数（例如softplus函数）。必须避免多项式函数，因为它们不会导致正定核，参见[20]中的讨论。

[第2页，第15段]
DNN函数用于二分类：我们的目标是找到 $ \theta $，使得对于数据点 $ x_{\mu} $，$ \text{sign} f(x_{\mu}; \theta) $ 正确预测标签 $ y_{\mu} \in \{\pm 1\} $。为此，我们在数据集 $ x_{\mu}, y_{\mu})_{\mu=1,\ldots,P} $ 上最小化平方合页代价函数

[第2页，第16段]
$ 
C = \frac{1}{P} \sum_{\mu=1}^{P} \frac{1}{2} \max(0, \Delta_{\mu})^2,
 $ (1)

[第2页，第17段]
其中 $ \Delta_{\mu} \equiv \epsilon_{m} - y_{\mu} f(x_{\mu}; \theta) $，$ \epsilon_{m} $ 是所谓的间隔，在我们的数值测试中固定为1。

[第2页，第18段]
然后使用一阶方法（如梯度下降）对网络进行训练，最大运行时间为 $ t^* $，并在训练损失达到其最低可能值（通常为0，除非两个相同的数据点具有不同标签）时立即停止。阻塞转变点定义为

[第3页，第1段]
作为我们在训练结束时达到最低可能损失的最小 $N$ 值。

[第3页，第2段]
注意，合页损失（hinge loss）导致的结果与依赖更常用的交叉熵损失（cross-entropy loss）[17]的结果非常相似。然而，它的优点是在过参数化区域 $N > N^*$ 中能在有限时间内停止。

[第3页，第3段]
### 1.2 数值设置

[第3页，第4段]
我们首先考虑在 MNIST 数据库 [44] 上对数字奇偶性进行分类的任务。对于此架构，我们仅考虑图像的前十个 PCA 成分。然后我们在 CIFAR10 数据集上使用 CNN 架构对完整图像测试我们的发现。

[第3页，第5段]
DNN 使用 $S.I$ 中描述的完整批次过程（full-batch procedure）（而非随机梯度）进行训练，最大运行时间为 $t^* = 2 \cdot 10^6$ 步。

[第3页，第6段]
### 2 MNIST 上的数值结果

[第3页，第7段]
图 2 展示了上述设置对 MNIST 数据集的性能：我们发现，在训练结束时，测试误差（即经验泛化误差）在阻塞转变（jamming transition）$N^*$ 附近以尖点状方式达到局部最大值，然后随着 $N$ 变大而缓慢下降。我们用 $\bar{f}_N^n$ 表示在独立初始条件下对函数 $f_N$ 取 $n$ 个样本的平均值。值得注意的是，在我们的实验中，使用 $n = 20$ 的集成平均导致 $N > N^*$ 时测试误差几乎平坦；这支持了以下假设：随着 $N$ 变大，泛化性能的改善源于 $f_N$ 方差的减小，正如最近在均方回归（mean-square regression）[29]中观察到的那样。除了这种主要的有限尺寸效应外，还可以观察到一种有趣的次主导有限尺寸效应，如第 7 节所讨论。

[第3页，第8段]
### 3 分类任务中方差与泛化之间的关系

[第3页，第9段]
#### 3.1 回归任务

[第3页，第10段]
对于某个目标函数 $f_{\text{true}}$ 的均方回归，由输出函数波动所隐含的均方测试误差的增加可以很容易地计算出来。让我们写出 $f_N = \bar{f}_N + \delta f_N$，其中 $\bar{f}_N = \lim_{n \to \infty} \bar{f}_N^n$ 是学习到的函数的输出，在不同初始条件的运行上取平均。$\delta f_N$ 是单个输出与此平均值之间的相对距离。那么

[第3页，第11段]
$$\Delta \epsilon = \|\bar{f}_N + \delta f_N - f_{\text{true}}\|_2^2 - \|\bar{f}_N - f_{\text{true}}\|_2^2 = \|\delta f_N\|^2$$  \hspace{1cm} (2)$$

[第3页，第12段]
是由于输出函数波动而对泛化误差的贡献。横线表示在不同运行或初始条件上的平均值。对于 $\mathbb{R}^{n_\text{in}}$ 上的测度 $\mu$，我们设 $\|f\|_2^2 = \int d\mu(x)f(x)^2$。该测度可以是例如训练集或测试集上的经验测度。

[第3页，第13段]
我们下面的结果直接适用于均方回归。在接下来的段落中，我们将论证在数据上的温和假设下，测试误差与波动之间的类似二次关系也适用于分类；因此我们的结果也扩展到这种情况。

[第3页，第14段]
#### 3.2 分类任务

[第3页，第15段]
我们现在提供一个启发式论证，将输出函数 $f_N$ 的波动与泛化性能联系起来。对于随机函数 $f$（例如具有随机初始化的 DNN 函数），我们用 $\langle \cdot \rangle = \langle \cdot \rangle_f$ 表示关于 $f$ 的期望。

[第3页，第16段]
考虑一个具有期望 $\bar{f}$ 的随机光滑函数 $f$，并设 $\delta f \equiv f - \bar{f}$。令 $B, \bar{B}$ 表示决策边界（decision boundaries）$B = \{f(x) = 0\}, \bar{B} = \{\bar{f}(x) = 0\}$，并考虑一个被 $f$ 和 $\bar{f}$ 分类不同的点 $x_0$，即 $f(x_0)\bar{f}(x_0) < 0$，如

[第4页，第1段]
图2：(A) 经验测试误差 $  v.s.  $ 参数数量：平均曲线（蓝色，对20次运行取平均）；早停（绿色）；集成平均 $  \bar{f}_N^n  $（橙色）在 $  n = 20  $ 次独立运行上的结果。在所有模拟中，我们使用深度为 $  L = 5  $、输入维度为 $  n_{\text{in}} = 10  $ 的全连接网络，训练 $  t = 2 \cdot 10^6  $ 个epoch，根据奇偶性对 $  P = 10k  $ 张MNIST图像进行分类，使用其前10个PCA分量。测试集包含50k张图像。垂直虚线对应于阻塞转变（jamming transition）：在该点测试误差显示出尖点状的局部最大值。当 $  N  $ 大于 $  N^*  $ 时，集成平均导致基本上恒定的行为。黑色虚线：形式为 $  \epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4}  $ 的渐近预测，其中 $  \epsilon_\infty = 0.054  $，$  B_0 = 6.4  $，$  B_1 = -49  $。(B) 训练误差 $  v.s.  $ 参数数量。

[第4页，第2段]
图3：$  f(x)  $ 和期望函数 $  \bar{f}(x)  $（见第3节）根据符号对点进行分类。它们在所有地方的分类都一致（图中的 $  \pm  $ 是函数分别为正或分别为负的示例），除了位于两个边界 $  f = 0  $ 和 $  \bar{f} = 0  $ 之间的点。在图中，设 $  x  $ 为这样一个点，$  \delta  $ 是到边界 $  f = 0  $ 的典型距离。在 $  f  $ 和 $  \bar{f}  $ 彼此接近的极限下，$  \delta  $ 与两个边界之间的距离具有相同的量级。

[第4页，第3段]
如图3所示。想象绘制穿过 $  x_0  $ 的最短线段，该线段从 $  \bar{B}  $ 中的一点开始并在 $  B  $ 中结束。如果其长度 $  \delta(x_0)  $ 很小，则 $  B  $ 与 $  \bar{B}  $ 之间的有符号距离 $  \delta(x_0)  $ 为 $  \delta(x_0) = \delta f(x_0) / \|\nabla f(x_0)\| + o(\delta f(x_0))  $。注意，对于光滑激活函数，DNN输出函数的光滑性是有保证的；对于基于ReLU的DNN，输出函数在训练点之外是光滑的（见S.I.）。我们在S.I.的A节中展示了 $  \delta(x)  $ 的直接测量，支持该估计仍然成立，并且随着 $  N \to \infty  $ 变得越来越精确。

[第4页，第4段]
接下来，我们引入沿边界的典型距离 $  \delta  $：

[第4页，第5段]
$ 
\delta \equiv \langle |\delta f(x_0)| / \|\nabla f(x_0)\| \rangle_{x_0}
 $

[第4页，第6段]
其中平均值取自所有被 $  f  $ 和 $  \bar{f}  $ 分类不同的测试数据 $  x_0  $。如S.I.中的数值所示，$  \delta  $ 可以由 $  \|\delta f\|_{\mu} / \|\nabla f\|_{\mu}  $ 很好地估计，其中 $  \mu  $ 是所有测试集上的均匀测度。

[第4页，第7段]
然后我们用 $  \Delta \epsilon  $ 表示 $  f  $ 的真实测试误差与 $  \bar{f}  $ 的真实测试误差之间的差。在合理假设 $ ^2 $ 下，可以通过考虑 $  \bar{f}  $ 的决策边界 $  \bar{B}  $ 的小扰动（该边界可能由不连通的部分组成）来展开：

[第4页，第8段]
$ 
\Delta \epsilon = \int_B dx^{n_{\text{in}} - 1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta(x) + \frac{1}{2} \frac{\partial^2 \epsilon}{\partial^2 \delta(x)} \delta^2(x) + O(\delta^3(x)) \right].
 $

[第4页，第9段]
$  \langle \delta f(x) \rangle = 0  $ 这一事实表明 $  \langle \delta(x) \rangle = O(\delta f(x)^2)  $。这反过来表明，平均而言，真实测试误差随波动 $  \delta f  $ 的范数呈二次增长：

[第4页，第10段]
$ 
\langle \Delta \epsilon \rangle \sim \langle \delta^2 \rangle \sim \left\langle \frac{\|\delta f\|_{\mu}^2}{\|\nabla f\|_{\mu}^2} \right\rangle.
 $

[第4页，第11段]
注意，如果 $  \bar{f}  $ 显示出最小的真实测试误差，则决策边界是最优的：对于所有 $  x \in B  $，$  \partial \epsilon / \partial \delta(x) = 0  $ 且 $  \partial^2 \epsilon / \partial^2 \delta(x) \geq 0  $，这意味着式(5)中的前因子必须为正 $ ^3 $。如果真实测试误差很小，决策边界将趋向于接近理想边界，因此式(5)中的前因子仍将为正。$ ^4 $

[第4页，第12段]
式(5)是关于真实测试误差的集成平均的结果。然而，我们在图2中的数据支持测试误差是一个自平均量：给定输出函数的测试误差（蓝色点）接近其平均值（蓝色线）。

[第4页，第13段]
4 当 $  n \to \infty  $ 时的渐近泛化

[第4页，第14段]
使用上一节的工具，我们现在可以研究 $  n  $ 个网络的集成平均 $  f_N^n  $ 在 $  n \to \infty  $ 极限下的行为。中心极限定理和大数定律意味着 $  \delta f_N^n \sim 1 / \sqrt{n}  $，而 $  \|\nabla f_N^n\|_{\mu}  $ 收敛到一个常数。因此 $  \delta \sim 1 / \sqrt{n}  $，对于真实测试误差 $  \epsilon_N^n  $ 和

[第4页，第15段]
$ ^2 $ 我们假设真实测试误差是决策边界的光滑函数。如果找到不同标签数据的概率分布本身是输入的光滑函数（例如，如果输入数据具有高斯噪声，就是这种情况），则该假设成立。

[第4页，第16段]
$ ^3 $ 如果最优边界是退化的，前因子可能为零，但如果数据具有例如高斯噪声，这种情况一般不会发生。

[第4页，第17段]
$ ^4 $ 我们预期对于我们考虑的MNIST模型就是这种情况，其测试误差为几个百分点。

[第5页，第1段]
图4：左：测试误差增量 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N $ 与 $ n $ 的关系，支持 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N \sim 1/n $。中：式(3)定义的 $ \delta $ 与平均次数 $ n $ 的关系，支持 $ \delta \sim 1/\sqrt{n} $。右：测试误差增量 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N $ 作为边界决策变化量 $ \delta $ 的函数，支持预测 $ \bar{\epsilon}_N^n - \bar{\epsilon}_N \sim \delta^2 $。此处 $ n_{\text{in}} = 30 $，$ h = 60 $，$ L = 5 $，$ N = 16k $，$ P = 10k $。值 $ \bar{\epsilon}_N = 2.148\% $ 由拟合提取。

[第5页，第2段]
5 当 $ N \to \infty $ 时的渐近泛化

[第5页，第3段]
我们现在使用 NTK（神经正切核）[20] 研究大型网络在整个训练过程中 $ f_{N,t} $ 的波动。在初始化 $ t = 0 $ 时，$ f_{N,t=0} $ 是一个随机函数，其当 $ N \to \infty $ 时的极限分布是一个显式高斯分布 [46, 47, 48]。这类波动不会随着 $ N \to \infty $ 而消失：初始化时 $ f_{N,t=0} $ 的方差在 $ N^5 $ 中基本保持不变。

[第5页，第4段]
然而，在 DNN（深度神经网络）训练过程中，$ f_{N,t} $ 的波动会在训练点周围收缩 [20]。在训练结束时，在训练点之外，由参数随机初始化引起的波动以两种方式表现出来：来自函数空间中初始化点 $ f_{N,t=0} $ 的随机性，以及来自学习动态的随机性。第一种基本上与 $ N $ 无关。因此，为了理解收敛时 $ t \to \infty $ 函数的波动如何随 $ N $ 减小，我们必须研究训练过程的随机波动。$ f_{N,t} $ 的梯度下降动态由 NTK（神经正切核）$ \Theta_{N,t} $ 描述：

[第5页，第5段]
$ \Theta_{N,t}(x, x') = \sum_{k=1}^{N} \frac{d}{d\theta_k} f_{N,t}(x) \frac{d}{d\theta_k} f_{N,t}(x') $ (6)

[第5页，第6段]
其中 $ \frac{d}{d\theta_k} f_{N,t} $ 是网络输出关于一个参数 $ \theta_k $ 的导数，求和遍历网络的所有参数。对于一般代价 $ C(f) = \frac{1}{P} \sum_i c_i(f(x_i)) $，该函数在训练期间遵循代价的核梯度 $ \nabla_{\Theta_{N,t}} C_{|f_{N,t}} $

[第5页，第7段]
$ \partial_t f_{N,t}(x) = -\nabla_{\Theta_{N,t}} C_{|f_{N,t}}(x) = -\frac{1}{P} \sum_i \Theta_{N,t}(x, x_i) c_i'(f_{N,t}(x_i)). $ (7)

[第5页，第8段]
NTK（神经正切核）在初始化时是随机的，并在训练期间变化。然而，当每个隐藏层中的神经元数量 $ h $ 趋于无穷大时，NTK 收敛到一个确定性极限 $ \Theta_N^t \to \Theta_\infty $，该极限在整个训练过程中保持恒定 [20]。在此极限下，训练对应于核方法（即输出沿函数 $ \Theta_\infty(x, x_i) $ 张成的向量空间演化）。训练过程的随机波动现在本身有两个来源：初始化时 NTK 的随机波动，以及训练期间 NTK 的演化。一方面，我们有训练期间 NTK 的变化量为 $ 1/\sqrt{N} $ 阶，正如 [49] 所建议的：

[第5页，第9段]
$ \left\| \Theta_N^{t=0} - \Theta_N^{t=T} \right\|_F = \mathcal{O} \left( \frac{1}{h} \right) = \mathcal{O} \left( N^{-1/2} \right). $

[第5页，第10段]
$ \left( \left\| \Theta \right\|_F = \sum_{ij} \Theta(x_i, x_j)^2 \right) $ 是在训练集上计算的 Gram 矩阵的 Frobenius 范数。另一方面，初始化时 NTK 的随机波动为 $ N^{-1/4} $ 阶

[第5页，第11段]
$ \left\| \Theta_N^{t=0} - \Theta_\infty \right\|_F = \mathcal{O} \left( \frac{1}{\sqrt{h}} \right) = \mathcal{O} \left( N^{-1/4} \right). $ (8)

[第5页，第12段]
式(8)可以通过将式(6)重写为对神经元的求和并利用中心极限定理容易地得到，如 S.I.（补充信息）中概述并在 [49] 中经验测试的那样。从上述内容可以看出，训练期间随机波动的主要来源是由于初始化时 NTK 的随机性，其阶为 $ N^{-1/4} $。

[第5页，第13段]
因为 NTK 描述了训练期间函数 $ f_{N,t} $ 的行为，并且因为收敛到损失最小值的时间随着 $ N \to \infty $ 收敛到一个常数，从式(7)我们预期 NTK 的方差会在训练结束时诱导函数产生相同阶的方差：这在 S.I. 中的均方损失情况下得到了证明。因此，核的随机波动导致 $ f_N^{t=\infty} $ 的波动为 $ \mathcal{N}^{-1/4} $ 阶，我们预测：

[第5页，第14段]
$ \left\| f_{N,t=\infty} - \bar{f}_{N,t=\infty} \right\|_H - \left\langle \left\| f_\infty - \bar{f}_\infty \right\|_H \right\rangle \sim N^{-1/4}, $ (9)

[第5页，第15段]
其中残差方差 $ \left\langle \left\| f_\infty - \bar{f}_\infty \right\|_H \right\rangle $ 是由于我们考虑的是有限数据集。在我们的设置中，由于我们的

[第6页，第1段]
图5：输出方差（在$  n = 20  $个网络上平均）与参数数量的关系，图例中指示了不同的度量，显示在堵塞点出现峰值，随后随着$  N  $的增长而衰减。此处$  L = 5  $，$  n_{\text{in}} = 10  $，$  P = 10k  $。

[第6页，第2段]
数据集较大时，该残差项可忽略不计，从而得到：

[第6页，第3段]
$ 
\| f_{N,t=\infty} - \bar{f}_{N,t=\infty} \|_{\mu} \sim N^{-1/4}.
 $

[第6页，第4段]
如图5所验证。

[第6页，第5段]
我们预期$  \nabla f_N  $的涨落与$  f_N  $的涨落具有相同的量级，从而得到$  \|\nabla f_N \|_{\mu} = C_0 + C_1 N^{-1/4} + o(N^{-1/4})  $。这一结果与我们的观察一致，如图6.A所示，其中我们通过实验发现$  C_1  $远大于$  C_0  $。对于$  f_N, \bar{f}_N  $的真实测试误差$  \epsilon_N, \bar{\epsilon}_N  $，根据决策边界的讨论，我们得到

[第6页，第6段]
$ 
\langle \epsilon_N \rangle - \bar{\epsilon}_N \sim \langle \delta_N^2 \rangle,
 $

[第6页，第7段]
其中$  \delta_N  $表示决策边界$  \bar{f}_N = 0  $与$  f_N = 0  $之间的典型距离，如图6.B所支持。决策边界$  \delta_N  $的涨落可以近似为$  \| f_N - \bar{f}_N \|_{\mu} \nabla f_N \|_{\mu}  $，如图6.C所支持，从而得到$  \delta_N = A_0 N^{-1/4} + A_1 N^{-1/2} + o(N^{-1/2})  $。我们由此获得关键预测

[第6页，第8段]
$ 
\epsilon_N - \bar{\epsilon}_N = B_0 N^{-1/2} + B_1 N^{-3/4} + o(N^{-3/4}).
 $

[第6页，第9段]
由于我们独立测量了$  \epsilon_N  $和$  \bar{\epsilon}_N  $，我们可以在没有任何拟合参数的情况下检验关于主导指数的预测，并确实确认了渐近情况下$  \epsilon_N - \bar{\epsilon}_N  $的量级为$  N^{-1/2}  $，如图6.D所示。

[第6页，第10段]
最后我们估计测试误差随$  N  $的演化。我们有：

[第6页，第11段]
$ 
\epsilon_N - \langle \epsilon_\infty \rangle = (\epsilon_N - \bar{\epsilon}_N) + (\bar{\epsilon}_N - \bar{\epsilon}_\infty) + (\bar{\epsilon}_\infty - \langle \epsilon_\infty \rangle),
 $

[第6页，第12段]
其中$  \epsilon_\infty  $表示当$  N \to \infty  $时$  f_N  $的真实测试误差（注意$  \epsilon_\infty  $仍然是随机的，这是由于随机初始化以及我们拥有有限数据集的事实）。第一项已在上文估计，结果表明对于大型数据集它是主导项。最后一项与$  N  $无关，并且在渐近大的$  N  $（在我们的数值计算中无法达到）下会抵消第一项。

[第6页，第13段]
我们提供一个标度论证来估计第二项的大小。对于大的$  N  $，我们预期$  \bar{f}_N  $与$  \bar{f}_\infty  $之间的差异源于：(i) 核随时间演化（对应于学习特征）；以及 (ii) 在无限时间处核与函数之间的关系并非线性，如S.I.中公式(17)对均方损失所描述的那样。这两种效应均为$  \mathcal{O}(N^{-1/2})  $，即远小于$  f_N  $围绕其均值的$  \mathcal{O}(N^{-1/4})  $涨落。因此界面$  \bar{f}_N = 0  $与$  \bar{f}_\infty = 0  $之间的典型距离$  \delta_{N,\infty}  $很小，为$  \mathcal{O}(N^{-1/2})  $。根据公式(4)我们得到：

[第6页，第14段]
$ 
\bar{\epsilon}_N - \bar{\epsilon}_\infty = \int_B dx^{n_{\text{in}}-1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta_{N,\infty}(x) + \mathcal{O}(\delta_{N,\infty}^2(x)) \right]
 $

[第6页，第15段]
因此$  \bar{\epsilon}_N - \bar{\epsilon}_\infty = \mathcal{O}(N^{-1/2})  $先验上不可忽略。总体而言，我们得到：

[第6页，第16段]
$ 
\epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4}
 $

[第6页，第17段]
这一形式确实与观察一致，如图2所示。

[第6页，第18段]
对于MNIST，无论是FC还是CNN（见下文），我们始终发现$  B_0 > 0  $，这与有限$  N  $的主导效应是输出涨落增加这一概念一致。

[第6页，第19段]
注意，直接对测试误差与$  N  $的关系进行拟合会给出一个小于$  1/2  $的表观指数[17]，这反映了：(i) 当渐近值（此处为$  \epsilon_\infty  $的值）作为拟合参数时，幂律拟合不够精确；(ii) 为了与理论进行良好比较，需要纳入标度修正（这一事实最终源于图6.A所示的$  \|\nabla f_N \|_{\mu}  $的大标度修正）。

[第6页，第20段]
6 堵塞转变的邻域

[第6页，第21段]
对于$  N \leq N^*  $的情况，大$  N  $极限下泛化的渐近描述在定性上并不适用，此时测试误差中出现尖点。在感知机（没有隐藏层的最简单网络）中，堵塞点处测试误差的尖点也被观察到并得到了分析预测[50, 51, 52, 53, 54, 55]。而在此处，我们认为该尖点是由未使用正则化时$  \| f_N \|_{\mu}  $在$  N^*  $处的发散所引起的，如图7.A所示（在感知机中不会发生这种发散，因为$  \| f_N \|_{\mu}  $通常是被约束的）。确实，根据我们在第3节的论证，这一效应必然导致决策边界在$  N^*  $处出现奇异涨落，暗示真实测试误差具有奇异行为。这一现象与线性网络在均方损失下发生的范数发散有一定的相似性，后者中$  \| f_N \|_{\mu} \sim |N - P|^{-2}  $ [27, 28]。然而，对于更适合分类的损失函数（如合页损失），我们认为这种爆炸发生在不同的位置，且具有不同的指数。

[第6页，第22段]
考虑公式(1)中定义的合页损失。对于$  N \geq N^*  $，DNN能够达到损失的全局最小值，因此所有$  \Delta_{\mu}  $必须为负，即所有模式必须满足$  y_{\mu} f(x_{\mu}) > \epsilon_m  $。参数$  \epsilon_m  $充当一个间隔，超过该间隔我们对网络的预测有信心。由于我们没有对范数$  \| f \|_{\mu}  $使用正则化，$  \epsilon_m  $的精确选择不影响$  N^*  $。确实，权重在学习过程中总是可以调整，从而将$  f  $乘以任意标量$  \lambda  $，有效地将间隔缩小$  1/\lambda  $倍，使数据更容易拟合。相比之下，如果施加正则化以固定$  \| f \|_{\mu} = \lambda  $（这在实践中可能难以实现），

[第7页，第1段]
那么 $  N^*  $ 必须是 $  \tilde{\epsilon}_m \equiv \epsilon_m / \lambda  $ 的递增函数。我们假设该函数在其参数接近零处可微，这一事实对于感知机（perceptron）[56, 57] 是已知成立的，因此 $  N^*(\tilde{\epsilon}_m) = N^*(0) + B_0 \tilde{\epsilon}_m + o(\tilde{\epsilon}_m)  $。现在考虑我们的学习方案（无正则化），针对一个满足 $  0 < N / N^*(0) - 1 \ll 1  $ 的网络，其初始条件使得在学习之前 $  \|f_{N,t=0}\| = 1  $。初始时，有效间隔（effective margin）很大，$  \tilde{\epsilon}_m = 1  $。然而，如果范数增大使得 $  \tilde{\epsilon}_m \approx (N - N^*(0)) / B_0  $，则所有数据都可以被拟合且损失降为零，这对应于 $  \|f_N^t\| \sim (N - N^*)^{-1}  $，其中 $  N^* = N^*(0)  $。在之后的时刻，损失为零且动力学停止。

[第7页，第2段]
这种预测的逆关系在图 7.B 中得到了检验。需要注意的是，正如任何临界点的情况一样，在有限时间下工作会截断真正的奇异性：如图 7.B 所示，随着 $  t  $ 增大，$  \|f_{N,t}\|  $ 变得越来越奇异。这一效应还导致损失消失处的转变点 $  N^*  $ 发生偏移，该偏移在 $  t \to \infty  $ 极限下渐近收敛到一个明确定义的值，如 [16] 中所记录。因此，$  N^*  $ 是在 $  \|f_{N,t}\|  $ 作为 $  N / N^* - 1  $ 的函数呈现幂律时定义的。

[第7页，第3段]
注意，对于其他损失函数如交叉熵（cross-entropy），动力学永远不会完全停止，而是变得极其缓慢 [15]。在这种情况下，我们预期只要 $  N > N^*  $，渐近地有 $  \|f_{N,t}\| = \infty  $，尽管这种奇异性应该以对数缓慢地在时间上积累。对于有限的学习时间，我们预期奇异性将出现在 $  N^*  $ 附近，但如果 $  t < \infty  $，则会像铰链损失（hinge loss）那样被模糊化。

[第7页，第4段]
7 次主导有限尺寸效应（Subleading Finite-Size Effect）

[第7页，第5段]
对于给定的计算包络（computational envelope），取略大于 $  N^*  $ 的 $  N  $ 值并进行系综平均（ensemble-averaging）以减小方差似乎更为高效。非常值得注意的是，如图 2 所示，在系综平均之后似乎出现了额外的效应：取仅略大于 $  N^*  $ 的 $  N  $ 不仅从计算角度更为高效，而且还能产生比 $  N \gg N^*  $ 略好的泛化性能。这对应于方程 13 中的中间项。

[第8页，第1段]
图7：此处 $L = 5$，$n_{\text{in}} = 10$，$P = 10k$。(A) $\|f\|_{\mu}^2 = \int d\mu(x)f(x)^2$，其中 $\mu$ 取为训练集和测试集上的均匀测度。我们展示了不同实现下的均值。在阻塞转变（jamming transition）之后，网络的范数立即发散。(B) 在图中图例所示的不同学习时间 $t$ 后计算的同一量，作为距转变距离的函数。可以观察到，有限时间截断了范数的发散。黑线表示斜率为 -2 的幂律，似乎能令人满意地拟合数据。$N^*$ 已被微调以获得直线曲线（幂律行为）。

[第8页，第2段]
这可以被视为支持经典直觉，即当人们对不同初始化的网络取平均且网络足够大时，通过控制参数数量来保持模型稀疏是有用的。这种效应在 CNN 架构中似乎更强，如第8节所证实。

[第8页，第3段]
这种效应可以通过训练过程中 NTK 的演化来解释。它暗示了（通过集成）有限 $N$ 下的 DNN 可能比其核方法对应物表现更好的可能性。因此，这似乎既是未来理论研究的一个非常有前途的方向，也具有实际意义。

[第8页，第4段]
8 扩展到卷积网络

[第8页，第5段]
在本节中，我们测试了我们的发现对于用于分类的卷积网络（CNN）的普适性。我们在 CIFAR10 数据集上训练 CNN，该数据集由 50,000 张训练图像和 10,000 张测试图像组成，分辨率为 32×32。每张图像被标记为十个可能类别之一。该架构是一个具有 3 个卷积层和 1 个全连接层的普通模型。每个卷积层有 $f$ 个通道，CNN 的输出是一个 10 维向量（更多细节见 S.I.）。损失函数为线性铰链 $C = \frac{1}{P} \sum_{\mu=1}^P \max(0, \Delta_{\mu})$。我们将 $f$ 从 $2^1$ 变化到 $2^{11}$。对于每个 $f$ 值，我们训练 $n = 20$ 个具有独立随机初始条件的模型。对于每个 $f$，整个过程中的学习率固定为 $1/f$。阻塞转变（jamming transition）恰好发生在 $f \sim 28$ 之前。转变后不久，在 $f \sim 40, 48, 64$ 时，平均性能在 $\sim 67 - 72$ 之间。集成平均的性能为 $\sim 80.5 - 80.7$，最宽模型的平均准确率略低于 $\sim 77.5$。峰值性能通过 $f = 64$ 的集成实现，值为 $\sim 80.7\%$，而不集成的平均性能在 $f = 1280$ 时最低，值为 $\sim 77.5\%$。

[第9页，第1段]
我们描述了固定深度全连接深度神经网络的泛化性能随其参数数量 $N$ 变化的演化过程。在 $N$ 非常大的渐近区域，我们通过实验发现网络输出的波动减小，满足 $\|f_N - \bar{f}_N\|_\mu \sim N^{-1/4}$。我们论证了这种标度行为可以从神经正切核（Neural Tangent Kernel）的有限 $N$ 波动中预期得到，而该核已知在 $N = \infty$ 时控制动力学。接下来，我们提供了一个将网络输出函数的波动与泛化性能下降联系起来的通用论证，由此预测测试误差为 $\epsilon_N - \epsilon_\infty = C_0 N^{-1/2} + C_1 N^{-3/4} + \mathcal{O}(N^{-1})$，这与我们在 MNIST 上的观察一致。总体而言，这一方法解释了泛化性能随参数数量持续提升这一令人惊讶的发现。

[第9页，第2段]
我们随后论证了这种描述在 $N = N^*$ 处失效，低于该值时训练集无法被拟合。对于 hinge 损失（hinge loss），其中这种阻塞转变（jamming transition）类似于临界点，并且在使用无正则化（如早停）的情况下，我们观察到明显的发散 $\|f_N\| \sim (N - N^*)^{-\alpha}$。我们基于合理的假设论证了 $\alpha = 1$，这与我们的观察一致。这一对 $f_N$ 范数爆炸的预测解释了在 $N^*$ 处观察到的误差尖峰。

[第9页，第3段]
我们的分析进一步表明，最优泛化并不需要取 $N$ 远大于 $N^*$：由于泛化性能随 $N$ 的提升源于输出函数方差的减小，接近最优的泛化可以通过对固定 $N$（例如取为 $N^*$ 的几倍）的网络进行集成平均来轻松获得。平均的有效性在 $N^*$ 附近失效，此时 $f_N$ 的方差过大。这表明，在给定计算资源包络的情况下，从泛化性能的角度来看，最好在略超过阻塞转变点处进行集成。这是一个具有实际重要性的结果，需要在广泛的架构和数据集上进行检验。

[第9页，第4段]
**致谢**

[第9页，第5段]
我们感谢 Marco Baity-Jesi、Carolina Brito、Chiara Cammarota、Taco S. Cohen、Silvio Franz、Yann LeCun、Florent Krzakala、Riccardo Ravasio、Andrew Saxe、Pierfrancesco Urbani 和 Lenka Zdeborova 的有益讨论。

[第9页，第6段]
本工作部分得到了西蒙斯基金会（Simons Foundation）资助（#454935 Giulio Biroli，#454953 Matthieu Wyart）。M.W. 感谢瑞士国家科学基金会（Swiss National Science Foundation）在 Grant No. 200021-165509 下的支持。C.H. 感谢 ERC SG Constanis、NCCR SwissMAP、Blavatnik Family Foundation 和 Latsis Foundation 的支持。我们感谢 KITP 和美国国家科学基金会（National Science Foundation）在 Grant No. NSF PHY-1748958 下的资助，在本手稿撰写期间为我们提供接待。

[第9页，第7段]
**参考文献**

[第9页，第8段]
[1] Alex Krizhevsky, Ilya Sutskever, and Geoffrey E Hinton. Imagenet classification with deep convolutional neural networks. In *Advances in neural information processing systems*, pages 1097–1105, 2012.

[第9页，第9段]
[2] Yann LeCun, Yoshua Bengio, and Geoffrey Hinton. Deep learning. *Nature*, 521(7553):436, 2015.

[第9页，第10段]
[3] Geoffrey Hinton, Li Deng, Dong Yu, George E Dahl, Abdel-rahman Mohamed, Navdeep Jaitly, Andrew Senior, Vincent Vanhoucke, Patrick Nguyen, Tara N Sainath, et al. Deep neural networks for acoustic modeling in speech recognition: The shared views of four research groups. *IEEE Signal processing magazine*, 29(6):82–97, 2012.

[第9页，第11段]
[4] Ilya Sutskever, Oriol Vinyals, and Quoc V Le. Sequence to sequence learning with neural networks. In Z. Ghahramani, M. Welling, C. Cortes, N. D. Lawrence, and K. Q. Weinberger, editors, *Advances in Neural Information Processing Systems 27*, pages 3104–3112. Curran Associates, Inc., 2014.

[第9页，第12段]
[5] Chiyuan Zhang, Samy Bengio, Moritz Hardt, Benjamin Recht, and Oriol Vinyals. Understanding deep learning requires rethinking generalization. *International Conference on Learning Representations*, 2017.

[第9页，第13段]
[6] C Daniel Freeman and Joan Bruna. Topology and geometry of deep rectified network optimization landscapes. *International Conference on Learning Representations*, 2017.

[第9页，第14段]
[7] Luca Venturi, Afonso Bandeira, and Joan Bruna. Neural networks with finite intrinsic dimension have no spurious valleys. *arXiv preprint arXiv:1802.06384*, 2018.

[第9页，第15段]
[8] Elad Hoffer, Itay Hubara, and Daniel Soudry. Train longer, generalize better: closing the generalization gap in large batch training of neural networks. In *Advances in Neural Information Processing Systems*, pages 1729–1739, 2017.

[第9页，第16段]
[9] Daniel Soudry and Yair Carmon. No bad local minima: Data independent training error guarantees for multilayer neural networks. *arXiv preprint arXiv:1605.08361*, 2016.

[第9页，第17段]
[10] Yaim Cooper. The loss landscape of overparameterized neural networks. *arXiv preprint arXiv:1804.10200*, 2018.

[第9页，第18段]
[11] Levent Sagun, Léon Bottou, and Yann LeCun. Singularity of the hessian in deep learning. *International Conference on Learning Representations*, 2017.

[第9页，第19段]
[12] Levent Sagun, Utku Evci, V. Ugur Güney, Yann Dauphin, and Léon Bottou. Empirical analysis of the hessian of over-parametrized neural networks. *ICLR 2018 Workshop Contribution, arXiv:1706.04454*, 2017.

[第9页，第20段]
[13] Andrew J Ballard, Ritankar Das, Stefano Martiniani, Dhagash Mehta, Levent Sagun, Jacob D Stevenson, and David J Wales. Energy landscapes for machine learning. *Physical Chemistry Chemical Physics*, 2017.

[第10页，第1段]
[14] Zachary C Lipton. 困在什么之中？权重空间中的冒险。*国际学习表征会议*，2016。

[第10页，第2段]
[15] Marco Baity-Jesi, Levent Sagun, Mario Geiger, Stefano Spigler, Gerard Ben Arous, Chiara Cammarota, Yann LeCun, Matthieu Wyart, and Giulio Biroli. 比较动力学：深度神经网络与玻璃系统。In Jennifer Dy and Andreas Krause, editors, *第35届国际机器学习会议论文集*，*机器学习研究论文集*第80卷，pages 314–323, Stockholmsmassan, Stockholm Sweden, 10–15 Jul 2018. PMLR。

[第10页，第3段]
[16] Mario Geiger, Stefano Spigler, Stéphane d’Ascoli, Levent Sagun, Marco Baity-Jesi, Giulio Biroli, and Matthieu Wyart. 阻塞转变作为理解深度神经网络损失景观的范式。*arXiv预印本 arXiv:1809.09349*，2018。

[第10页，第4段]
[17] Stefano Spigler, Mario Geiger, Stéphane d’Ascoli, Levent Sagun, Giulio Biroli, and Matthieu Wyart. 从欠参数化到过参数化的阻塞转变影响损失景观与泛化。*arXiv预印本 arXiv:1810.09665*，2018。

[第10页，第5段]
[18] Yann Dauphin, Razvan Pascanu, Caglar Gulcehre, Kyunghyun Cho, Surya Ganguli, and Yoshua Bengio. 识别与攻击高维非凸优化中的鞍点问题。In *神经信息处理系统进展*，pages 2933–2941, 2014。

[第10页，第6段]
[19] Anna Choromanska, Mikael Henaff, Michael Mathieu, Gérard Ben Arous, and Yann LeCun. 多层网络的损失曲面。In *人工智能与统计学*，pages 192–204, 2015。

[第10页，第7段]
[20] Arthur Jacot, Franck Gabriel, and Clement Hongler. 神经正切核（Neural tangent kernel）：神经网络中的收敛与泛化。In *神经信息处理系统进展 31*，pages 8580–8589. 2018。

[第10页，第8段]
[21] Simon S. Du, Xiyu Zhai, Barnabas Pczos, and Aarti Singh. 梯度下降可证明地优化过参数化神经网络。2019。

[第10页，第9段]
[22] Zeyuan Allen-Zhu, Yuanzhi Li, and Zhao Song. 通过过参数化的深度学习收敛理论。*CoRR*，abs/1811.03962，2018。

[第10页，第10段]
[23] Sanjeev Arora, Simon S Du, Wei Hu, Zhiyuan Li, Ruslan Salakhutdinov, and Ruosong Wang. 关于无限宽神经网络的精确计算。*arXiv预印本 arXiv:1904.11955*，2019。

[第10页，第11段]
[24] Behnam Neyshabur, Ryota Tomioka, Ruslan Salakhutdinov, and Nathan Srebro. 深度学习中的优化几何与隐式正则化。*arXiv预印本 arXiv:1705.03071*，2017。

[第10页，第12段]
[25] Behnam Neyshabur, Zhiyuan Li, Srinadh Bhojanapalli, Yann LeCun, and Nathan Srebro. 理解过参数化在神经网络泛化中的作用。*arXiv预印本 arXiv:1805.12076*，2018。

[第10页，第13段]
[26] Yamini Bansal, Madhu Advani, David D Cox, and Andrew M Saxe. 最小范数训练：一种训练过参数化深度神经网络的算法。*CoRR*，2018。

[第10页，第14段]
[27] Madhu S Advani and Andrew M Saxe. 神经网络中泛化误差的高维动力学。*arXiv预印本 arXiv:1710.03667*，2017。

[第10页，第15段]
[28] Zhenyu Liao and Romain Couillet. 学习动力学：随机矩阵方法。*arXiv预印本 arXiv:1805.11917*，2018。

[第10页，第16段]
[29] Brady Neal, Sarthak Mittal, Aristide Baratin, Vinayak Tantia, Matthew Scicluna, Simon Lacoste-Julien, and Ioannis Mitliagkas. 神经网络中偏差-方差权衡的现代视角。*arXiv预印本 arXiv:1810.08591*，2018。

[第10页，第17段]
[30] Daniel Soudry, Elad Hoffer, Mor Shpigel Nacson, Suriya Gunasekar, and Nathan Srebro. 梯度下降在可分数据上的隐式偏差。*机器学习研究杂志*，19(70)，2018。

[第10页，第18段]
[31] Tengyuan Liang and Alexander Rakhlin. 只需插值：核‘无岭’回归可以泛化。*arXiv预印本 arXiv:1808.00387*，2018。

[第10页，第19段]
[32] Lenaic Chizat and Francis Bach. 关于监督可微编程中惰性训练的注记。*arXiv预印本 arXiv:1812.07956*，2018。

[第10页，第20段]
[33] Grant M Rotskoff and Eric Vanden-Eijnden. 神经网络作为相互作用粒子系统：损失景观的渐近凸性与近似误差的普适标度。*arXiv预印本 arXiv:1805.00915*，2018。

[第10页，第21段]
[34] Song Mei, Andrea Montanari, and Phan-Minh Nguyen. 两层神经网络景观的平均场视角。*arXiv预印本 arXiv:1804.06561*，2018。

[第10页，第22段]
[35] Justin Sirignano and Konstantinos Spiliopoulos. 神经网络的平均场分析。*arXiv预印本 arXiv:1805.01053*，2018。

[第10页，第23段]
[36] Mikhail Belkin, Daniel Hsu, Siyuan Ma, and Soumik Mandal. 调和现代机器学习实践与经典偏差–方差权衡。*美国国家科学院院刊*，116(32):15849–15854，2019。

[第10页，第24段]
[37] Mikhail Belkin, Daniel Hsu, and Ji Xu. 弱特征下双下降的两种模型。*arXiv预印本 arXiv:1903.07571*，2019。

[第10页，第25段]
[38] Song Mei and Andrea Montanari. 随机特征回归的泛化误差：精确渐近与双下降曲线。*arXiv预印本 arXiv:1908.05355*，2019。

[第10页，第26段]
[39] Trevor Hastie, Andrea Montanari, Saharon Rosset, and Ryan J Tibshirani. 高维无岭最小二乘插值中的惊喜。*arXiv预印本 arXiv:1903.08560*，2019。

[第11页，第1段]
[40] Boris Hanin 和 Mihai Nica。对神经正切核的有限深度和宽度修正。*arXiv预印本 arXiv:1909.05989*，2019。

[第11页，第2段]
[41] Ethan Dyer 和 Guy Gur-Ari。从费曼图看宽网络的渐近性。*arXiv预印本 arXiv:1909.11304*，2019。

[第11页，第3段]
[42] Song Mei、Theodor Misiakiewicz 和 Andrea Montanari。两层神经网络的均场理论：无维度界限与核极限。*arXiv预印本 arXiv:1902.06015*，2019。

[第11页，第4段]
[43] Phan-Minh Nguyen。多层神经网络学习动力学的均场极限。*arXiv预印本 arXiv:1902.02880*，2019。

[第11页，第5段]
[44] Yann LeCun、Corinna Cortes 和 Christopher JC Burges。手写数字的 mnist 数据库，1998。*网址 http://yann. lecun. com/exdb/mnist*，10:34，1998。

[第11页，第6段]
[45] Pedro Domingos。统一的偏差-方差分解。载于 *第17届国际机器学习会议论文集*，第231–238页，2000。

[第11页，第7段]
[46] Radford M. Neal。*神经网络的贝叶斯学习*。Springer-Verlag New York, Inc.，美国新泽西州Secaucus，1996。

[第11页，第8段]
[47] Youngmin Cho 和 Lawrence K. Saul。深度学习的核方法。载于 *神经信息处理系统进展 22*，第342–350页。Curran Associates, Inc.，2009。

[第11页，第9段]
[48] Jae Hoon Lee、Yasaman Bahri、Roman Novak、Samuel S. Schoenholz、Jeffrey Pennington 和 Jascha Sohl-Dickstein。深度神经网络作为高斯过程。*ICLR*，2018。

[第11页，第10段]
[49] Jaehoon Lee、Lechao Xiao、Samuel S Schoenholz、Yasaman Bahri、Jascha Sohl-Dickstein 和 Jeffrey Pennington。任意深度的宽神经网络在梯度下降下演化为线性模型。*arXiv预印本 arXiv:1902.06720*，2019。

[第11页，第11段]
[50] David Saad 和 Sara A Solla。软委员会机中的在线学习。*物理评论 E*，52(4):4225，1995。

[第11页，第12段]
[51] Andreas Engel 和 Christian Van den Broeck。*学习的统计力学*。剑桥大学出版社，2001。

[第11页，第13段]
[52] Siegfried Bös 和 Manfred Opper。训练动力学。载于 *神经信息处理系统进展*，第141–147页，1997。

[第11页，第14段]
[53] Yann Le Cun、Ido Kanter 和 Sara A Solla。协方差矩阵的特征值：在神经网络学习中的应用。*物理评论快报*，66(18):2396，1991。

[第11页，第15段]
[54] Silvio Franz 和 Giorgio Parisi。最简单的阻塞模型。*物理学A：数学与理论杂志*，49(14):145001，2016。

[第11页，第16段]
[55] Silvio Franz、Sungmin Hwang 和 Pierfrancesco Urbani。多层监督学习模型中的阻塞。*arXiv预印本 arXiv:1809.09945*，2018。

[第11页，第17段]
[56] Silvio Franz、Giorgio Parisi、Pierfrancesco Urbani 和 Francesco Zamponi。低温玻璃中简正模式的普适谱。*美国国家科学院院刊*，112(47):14539–14544，2015。

[第11页，第18段]
[57] Silvio Franz、Giorgio Parisi、Maxime Sevelev、Pierfrancesco Urbani 和 Francesco Zamponi。非凸连续约束满足问题中可满足-不可满足（阻塞）阈值的普适性。*SciPost Physics*，2(3):019，2017。

[第11页，第19段]
[58] Andrew M Saxe、James L McClelland 和 Surya Ganguli。深度线性神经网络中学习非线性动力学的精确解。*国际学习表征会议*，2014。

[第11页，第20段]
[59] Diederik P Kingma 和 Jimmy Ba。Adam：一种随机优化方法。*国际学习表征会议*，2015。

[第12页，第1段]
A 材料与方法

[第12页，第2段]
以下给出全连接网络初始化与训练动力学的部分细节。网络权重按照随机正交方案 [58] 初始化，所有偏置初始化为零。网络未使用普通梯度下降进行优化，因为此时学习速度过慢，无法获得适当的统计量。相反，我们使用 ADAM [59]，采用全批量，学习率设为 $\min(10^{-1}h^{-1.5}, 10^{-4})$，以便对所有 $h$ 值都具有平滑的动力学。指数 $-1.5$ 是经验选择的，使得收敛所需的步数与 $h$ 无关 [20]。理论与预测之间的极好匹配支持了我们的结论在一系列学习动力学选择下具有鲁棒性。

[第12页，第3段]
对于卷积网络，参数使用标准 Xavier 初始化，训练通过随机梯度下降最小化线性铰链损失，学习率等于 $1/f$——$f$ 为通道数——批大小为 250。未使用动量、权重衰减或数据增强。

[第12页，第4段]
B 边界距离 $\delta(x)$ 估计的鲁棒性

[第12页，第5段]
图9表明，两个决策边界之间距离 $\delta(x)$ 的线性估计 $\delta(x) = \delta f(x)/\|\nabla f(x)\|$ 对 ReLU 非线性函数成立，并随着 $N \to \infty$ 而改善。

[第12页，第6段]
图9：输出函数 $f$ 沿其梯度方向从 $x$ 开始的值。此处展示了200条曲线，对应于测试集中位于决策边界 $f_N = 0$ 和 $\bar{f}_N = 0$ 之间的200个数据点 $x$——即 $f_N(x)\bar{f}_N(x) < 0$。如果线性预测是精确的，那么我们期望 $f(x - \delta \frac{\nabla f(x)}{\|\nabla f(x)\|}) = 0$，其中 $\delta = \delta f(x)/\|\nabla f(x)\|$。该预测在大 $N$ 时变得准确。为使这一陈述定量化，与零的交点的25%、50%、75%分位数用红色刻度线标出。即使对于小 $N$，刻度线之间的区间也很小，因此预测通常是准确的。从左到右 $N = 938, 13623, 6414815$。此处 $n_{\text{in}} = 10$，$L = 5$ 且 $P = 10k$。

[第12页，第7段]
图10说明了正文中提出的两个边界决策之间典型距离估计 $\delta \sim \|\delta f\|_\mu/\|\nabla f\|_\mu$ 的有效性，其中 $\mu$ 对应于所有测试点上的均匀测度。

[第12页，第8段]
图10：对 $f$ 与 $\bar{f}$ 的边界决策之间距离 $\delta$ 估计的检验。每个点由不同大小的单个系综平均测量得到。此处 $n_{\text{in}} = 30$，$h = 60$，$L = 5$，$N = 16k$ 且 $P = 10k$。

[第12页，第9段]
C NTK 的中心极限定理

[第12页，第10段]
在本节中，我们给出 NTK 在初始化时表现出的有限尺寸效应的启发式说明：非正式地说，这是 NTK 渐近结果（可视为大数定律）的中心极限定理对应物。包括训练期间行为在内的严格推导超出了本文的范围。

[第12页，第11段]
NTK 可以重写为：

[第12页，第12段]
$$\sum_{\alpha} \left[ 1 + \frac{1}{h} \sum_{\beta \in v^{-}(\alpha)} a_{\beta}(x) a_{\beta}(x') \right] \left[ \rho'(b_{\alpha}(x)) \rho'(b_{\alpha}(x')) \frac{\partial f(x)}{\partial a_{\alpha}} \frac{\partial f(x')}{\partial a_{\alpha}} \right]$$ (15)

[第12页，第13段]
其中 $a_{\alpha}(x) = \rho(b_{\alpha}(x))$ 是当数据 $x$ 被展示时神经元 $\alpha$ 的激活值，而 $b_{\alpha}(x)$ 是其预激活值，$v^{-}(\alpha)$ 是 $\alpha$ 之前层中 $h$ 个神经元的集合。第一个括号收敛到由所谓激活核描述的良好定义的极限，参见 [46, 47, 20]。第二个括号具有与其均值大小相当的涨落。归一化的选择使得每一层对核贡献有限量，因此均值为 $1/h$ 量级。对于给定的隐藏层，可以证明两个神经元的贡献具有正协方差并以 $1/h^3$ 衰减，因此不影响由不相关变量的中心极限定理所预期的标度。对于矩形网络（即所有隐藏层具有相同大小），这表明与一层对核的贡献相关的涨落为 $1/\sqrt{h} \sim N^{-1/4}$ 量级。

[第12页，第14段]
D 均方误差损失下输出函数的涨落

[第12页，第15段]
在本节中，我们讨论均方误差损失 $C(f) = \frac{1}{2P} \sum_i |y_i - f(x_i)|^2$ 下训练后输出函数的涨落。我们首先研究 $f_{N,t}$ 在 $N \to \infty$ 极限下的方差，然后解释由有限尺寸效应引起的偏差，最后讨论高损失情形。

[第12页，第16段]
D.1 无限宽度

[第12页，第17段]
让我们首先研究 $f_{N,t}$ 在 $N \to \infty$ 极限下的方差。在此极限下，初始化时的函数 $f_{\infty,t=0}$ 是一个中心化的

[第13页，第1段]
由协方差核 $\Sigma$ 描述的高斯过程。在训练过程中，$f_{\infty,t}$ 的动力学由确定性核（大极限 NTK）$\Theta_{\infty}$ 描述：

[第13页，第2段]
$$\partial_t f_{\infty,t}(x) = \frac{1}{P} \sum_i \Theta_{\infty}(x, x_i) (y_i - f_{\infty,t}(x_i)).$$

[第13页，第3段]
如果 NTK 是正定的（当输入全部位于单位圆上且非线性函数不是多项式函数时已被证明），网络在训练结束时 $t \to \infty$ 达到全局最小值。特别地，函数在训练集上的值是确定性的：$f_{\infty,t=\infty}(x_i) = y_i$。函数在训练集之外的值可以通过 $f_{\infty,t}$ 在训练集上的值向量 $\tilde{y}_t = (f_{\infty,t}(x_i))_{i=1,\ldots,P}$ 来研究。记 $\tilde{\Theta}_{\infty} = (\Theta_{\infty}(x_i, x_j))_{ij}$ 为经验 Gram 矩阵：

[第13页，第4段]
$$y = \tilde{y}_{t=\infty} = \tilde{y}_{t=0} + \frac{1}{P} \int_0^\infty \tilde{\Theta}_{\infty}(y - \tilde{y}_t) dt,$$

[第13页，第5段]
因此

[第13页，第6段]
$$\frac{1}{P} \int_0^\infty (y - \tilde{y}_t) dt = \tilde{\Theta}_{\infty}^{-1} (y - \tilde{y}_{t=0}) = \tilde{\Theta}_{\infty}^{-1} y - \tilde{\Theta}_{\infty}^{-1} \tilde{y}_{t=0}.$$

[第13页，第7段]
这两项分别代表了网络需要学习标签 $y$ 并遗忘随机初始化的效果。因此，我们可以利用向量 $\tilde{\Theta}_{\infty,x} = (\Theta_{\infty}(x, x_i))_{i=1,\ldots,P}$ 给出训练集之外值的公式：

[第13页，第8段]
$$f_{\infty,t}(x) = f_{\infty,t=0}(x) + \tilde{\Theta}_{\infty,x} \frac{1}{P} \int_0^\infty (y - \tilde{y}_t) dt = f_{\infty,t=0}(x) - \tilde{\Theta}_{\infty,x} \tilde{\Theta}_{\infty}^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{\infty,x} \tilde{\Theta}_{\infty}^{-1} y. \tag{16}$$

[第13页，第9段]
前两项是随机的，但它们部分相互抵消，其和是一个中心化高斯分布，在训练集上方差为零，对于靠近训练集的点方差很小：使用的训练数据点越多，初始化时的方差越低。最后一项等于关于 NTK 对 $y$ 的核回归，它不是随机的。

[第13页，第10段]
这表明即使在无限宽度极限下，$f_{\infty,t=\infty}$ 仍具有一定的方差，这源于初始化时 $f_{\infty,t=0}$ 的方差。然而，在数据点数量足够大的设置下，初始化引起的方差在训练过程中几乎消失，而由 $N$ 的有限尺寸效应引起的方差缩放将出现在最后一项中。

[第13页，第11段]
最后，注意本补充材料中的 Eq.16 意味着如果 $\Theta_{\infty}(x, x')$ 和 $f_{\infty,t=0}(x)$ 都是 $x$ 的光滑函数，则 $f_{\infty,t}(x)$ 是光滑的（这一推论对其他损失函数的选择也成立）。如果激活函数是光滑的 [20]，则 $\Theta_{\infty}(x, x')$ 是光滑的，$f_{\infty,t=0}(x)$ 也是如此，此时它是具有光滑协方差 $\Sigma(x, x')$ 的高斯函数。对于 Relu 神经元，$\Theta_{\infty}(x, x')$ 在 $x = x'$ 处呈现尖点，而 $\Sigma(x, x')$ 是光滑的，因此 $f_{\infty,t}(x)$ 除训练集外是光滑的，这得到了本补充材料图 1 的支持。

[第13页，第12段]
### D.2 有限宽度

[第13页，第13段]
对于有限宽度 $N$，训练同样由 NTK $\Theta_{N,t}$ 描述，该核在初始化时是随机的，并在训练过程中因依赖于参数而变化。积分公式变为

[第13页，第14段]
$$f_{N,t}(x) = f_{N,t=0}(x) + \int_0^\infty \tilde{\Theta}_{N,x,t}(y - \tilde{y}_t) dt$$

[第13页，第15段]
然而初始化时的噪声量级为 $N^{-1/4}$，而变化率仅为 $\Omega(N^{-1/2})$ 量级。因此我们可以做如下近似

[第13页，第16段]
$$f_{N,t}(x) = f_{N,t=0}(x) + \tilde{\Theta}_{N,x,t=0} \int_0^\infty (y - \tilde{y}_t) dt + \mathcal{O}(N^{-1/2}).$$

[第13页，第17段]
假设参数足够多使得 Gram 矩阵 $\tilde{\Theta}_{N,t=0}$ 可逆，我们可以再次将积分分解为两项：

[第13页，第18段]
$$\int_0^\infty (y - \tilde{y}_t) dt = \tilde{\Theta}_{N}^{-1} y - \tilde{\Theta}_{N}^{-1} \tilde{y}_{t=0} + \mathcal{O}(N^{-1/2}),$$

[第13页，第19段]
从而得到

[第13页，第20段]
$$f_{N,t}(x) = f_{N,t=0}(x) - \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N}^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N}^{-1} y + \mathcal{O}(N^{-1/2}). \tag{17}$$

[第13页，第21段]
同样地，前两项几乎相互抵消，但第三项由于 NTK 的随机性而是随机的，其量级为 $\mathcal{O}(N^{-1/4})$，符合需要。

[第13页，第22段]
### D.3 铰链损失

[第13页，第23段]
对于铰链损失设置，我们对于函数 $f_{N,t=\infty}$ 在训练集上的值 $\tilde{y}_{t=\infty}$ 没有像回归那样强的约束，但我们仍然知道它们必须满足间隔约束

[第13页，第24段]
$$\tilde{y}_{t=\infty} y_i > 1.$$

[第13页，第25段]
因此，由于 $f_{N,t=0}$ 的随机初始化和 NTK 的涨落，向量 $\tilde{y}_{t=\infty}$ 对于铰链损失是随机的。同样自然地假设第一类涨落是次要的，而第二类涨落的量级为 $\mathcal{O}(N^{-1/4})$。
