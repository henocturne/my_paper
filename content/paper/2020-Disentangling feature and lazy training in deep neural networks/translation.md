[第1页，第1段]
深度神经网络中特征训练与惰性训练的解耦

[第1页，第2段]
Mario Geiger, Stefano Spigler, Arthur Jacot and Matthieu Wyart

[第1页，第3段]
2020年10月6日

[第1页，第4段]
摘要

[第1页，第5段]
随着网络宽度 $h \to \infty$，深度学习的两个不同极限已被推导出来，具体取决于最后一层权重如何随 $h$ 缩放。在神经正切核（Neural Tangent Kernel，NTK）极限中，动力学在权重上变为线性的，并由一个冻结的核 $\Theta$（即 NTK）来描述。相比之下，在平均场（Mean-Field）极限中，动力学可以用与神经元相关的参数分布来表示，该分布遵循一个偏微分方程。在本工作中，我们考虑最后一层权重在初始化时按 $\alpha h^{-1/2}$ 缩放的深度网络。通过改变 $\alpha$ 和 $h$，我们探究了这两个极限之间的过渡。我们观察到先前已识别的两种机制：“惰性训练”和“特征训练”。在惰性训练机制中，动力学几乎是线性的，NTK 在初始化后几乎不变。特征训练机制将平均场表述作为一个极限情形包含在内，其特征是一个随时间演化的核，因此学习到了一些特征。我们在 MNIST、Fashion-MNIST、EMNIST 和 CIFAR10 上进行了数值实验，并考虑了多种架构。我们发现：(i) 这两种机制由一个按 $\frac{1}{\sqrt{h}}$ 缩放的 $\alpha^*$ 分隔开。(ii) 网络架构和数据结构在决定哪种机制更优方面起着重要作用：在我们的测试中，全连接网络在惰性训练机制下通常表现更好，而卷积网络则不然。(iii) 在两种机制中，由初始条件在学习函数上引起的波动 $\delta F$ 按 $\delta F \sim 1/\sqrt{h}$ 衰减，从而导致性能随 $h$ 提升。同样的改进也可以通过集成平均若干个独立训练的网络在中等宽度下获得。(iv) 在特征训练机制中，我们识别出一个时间尺度 $t_1 \sim \sqrt{h}\alpha$，使得对于 $t \ll t_1$ 动力学是线性的。在 $t \sim t_1$ 时，输出已增长到量级 $\sqrt{h}$，且正切核的变化 $|\Delta\Theta|$ 变得显著。最终，对于 ReLU 和 Softplus 激活函数，它遵循 $|\Delta\Theta| \sim (\sqrt{h}\alpha)^{-a}$，其中 $a < 2$ 且 $a \to 2$ 随深度增长。我们提供了支持这些发现的标度论证。

[第1页，第6段]
1 引言与相关工作

[第1页，第7段]
深度神经网络在各种任务上取得了成功，然而理解它们为何有效仍然是一个挑战。一个令人惊讶的观察是，在已经能够拟合所有训练数据的过参数化机制中，它们在监督任务上的性能随着宽度 $h$ 的增加而持续提升（Neyshabur et al., 2017; Bansal et al., 2018; Advani and Saxe, 2017; Spigler et al., 2018）。这一事实凸显了在 $h \to \infty$ 极限下描述深度学习的重要性。

[第1页，第8段]
在初始化时，信号通过网络的传播在无限宽度极限下已被很好地理解。如果网络权重被初始化为独立同分布的随机变量，均值为零且方差固定为 $h^{-1/2}$ 量级，则输出函数 $f(x)$ 是一个高斯随机过程，其协方差可以计算得到（Neal, 1996; Williams, 1997; Lee et al., 2018; de G. Matthews et al., 2018; Novak et al., 2019; Yang, 2019）。

[第1页，第9段]
直到最近，关于无限宽网络演化的了解要少得多。事实证明，根据最后一层权重的初始化方式，会出现两个不同的极限。

[第2页，第1段]
平均场极限（Mean Field limit）文献中称为“平均场”的神经网络极限行为已在若干工作中得到研究，这些工作主要关注单隐藏层网络（Mei et al., 2018; Rotskoff and Vanden-Eijnden, 2018; Chizat and Bach, 2018; Sirignano and Spiliopoulos, 2018; Mei et al., 2019; Nguyen, 2019）。在此设定下，具有 $h$ 个隐藏神经元且对应于输入 $x$ 的网络输出函数为

[第2页，第2段]
$$f(w, x) = \frac{1}{h} \sum_{i=1}^{h} c_i \sigma(a_i \cdot x + b_i),$$  \hspace{1cm} (1)

[第2页，第3段]
其中 $\sigma(\cdot)$ 是非线性激活函数，$w_i = (a_i, b_i, c_i)$ 是与某个隐藏神经元相关联的参数。在初始化时，求和中的各项是相互独立的随机变量。我们可以应用大数定律：当 $h$ 很大时，平均值趋于期望值

[第2页，第4段]
$$f(w, x) \to \int \mathrm{d}a \mathrm{d}b \mathrm{d}c \rho(a, b, c) \sigma(a \cdot x + b),$$  \hspace{1cm} (2)

[第2页，第5段]
并且文献中已表明，训练动力学由参数密度 $\rho$ 的微分方程所控制：

[第2页，第6段]
$$\partial_t \rho_t = 2 \nabla \cdot (\rho_t \nabla \Psi(a, b, c; \rho_t)),$$  \hspace{1cm} (3)

[第2页，第7段]
$$\Psi(a, b, c; \rho) = V(a, b, c) + \int \mathrm{d}a' \mathrm{d}b' \mathrm{d}c' \rho(a', b', c') U(a, b, c; a', b', c').$$  \hspace{1cm} (4)

[第2页，第8段]
这里 $\nabla$ 是关于 $(a, b, c)$ 的梯度，$U, V$ 是在（Mei et al., 2018）中定义的势函数。这等价于处于某种外势中的相互作用粒子的流体力学（连续）描述。因此，当 $h \to \infty$ 时，网络的性能预计会在接近该极限时趋于平稳。

[第2页，第9段]
神经正切核极限（NTK limit）当最后一层的权重按 $h^{-1/2}$ 缩放时，可以识别出另一种极限，这与平均场设定中使用的 $h^{-1}$ 缩放不同。该极限同样适用于深度全连接网络及其他架构。在此极限下，学习动力学得以简化（Jacot et al., 2018; Du et al., 2019; Allen-Zhu et al., 2018; Lee et al., 2019; Arora et al., 2019; Park et al., 2019），并且完全由神经正切核（NTK）所描述，其定义为：

[第2页，第10段]
$$\Theta(w, x_1, x_2) = \nabla_w f(w, x_1) \cdot \nabla_w f(w, x_2),$$  \hspace{1cm} (5)

[第2页，第11段]
其中 $x_1, x_2$ 是两个输入，$\nabla_w$ 是关于参数 $w$ 的梯度。核 $\Theta$ 在任意时刻均有定义，并且通常在动力学过程中演化。当 $h \to \infty$ 时，$\Theta(w, x_1, x_2) \to \Theta_\infty(x_1, x_2)$ 在初始化时不发生变化（因此它不依赖于 $w$ 的具体选择），并且不随时间演化：该核是冻结的。动力学保证在独立于 $h$ 的时间内收敛到损失的全局最小值，并且与通常的核学习一样，函数仅在由函数 $\Theta_\infty(x_\mu, x)$ 张成的空间中演化，其中 $\{x_\mu, \mu = 1 \ldots n\}$ 是训练集。

[第2页，第12段]
两种不同极限的存在引发了基础性和实践性的问题。首先，哪一种极限最能刻画实际使用的神经网络，哪一种极限能带来更好的性能？这些问题仍有争议。在（Chizat and Bach, 2019）中，基于教师-学生数值实验，有人论证 NTK 极限不太可能解释神经网络的成功。然而，最近有研究表明，NTK 极限能够在真实数据集上取得良好性能（Arora et al., 2019）（显著优于其他核方法）。此外，NTK 极限的一些预测与实际使用规模的网络中的观测结果一致（Lee et al., 2019）。其次，有人论证在 NTK 极限下，性能随 $h$ 的惊人提升源于 $h^{-1/2}$ 的涨落

[第3页，第1段]
初始化时核的波动，最终会导致学习函数中出现类似的波动，并降低小宽度网络的性能（Geiger et al., 2019）。这些波动可以通过对在不同初始条件下独立训练得到的输出函数进行集成平均来消除，从而在接近欠参数化到过参数化（或阻塞）转变 $h^*$ 时就已经取得优异的性能，超过该转变后所有训练数据都能被正确拟合（Geiger et al., 2018）。这一思路在平均场极限下是否依然成立？

[第3页，第2段]
最后，与 NTK 极限中预激活在训练期间变化非常微弱不同，在平均场极限中会发生特征训练。这等价于说，切核（它总是可以被定义）随时间演化（Rotskoff and Vanden-Eijnden, 2018; Mei et al., 2019; Chizat and Bach, 2019）。这种演化的特征时间尺度和幅度是什么？

[第3页，第3段]
1.1 我们的贡献

[第3页，第4段]
在本工作中，我们通过学习如下形式的模型来从经验上回答这些问题：

[第3页，第5段]
$$F(w, x) \equiv \alpha [f(w, x) - f(w_0, x)],$$  (6)

[第3页，第6段]
其中 $f(w, x)$ 是一个深度网络，$w_0$ 是初始化时的网络参数。该模型受到（Chizat and Bach, 2019）的启发。对于 $\alpha = \mathcal{O}(1)$，它属于 NTK 文献的框架；而对于 $\alpha = \mathcal{O}(h^{-1/2})$，它对应于平均场框架。我们的策略是考虑一个训练快速、简单且在一定程度上理论可处理的特定设置。因此，我们聚焦于具有 Softplus 激活函数和梯度流动力学的全连接（FC）网络。在正文中我们考虑 Fashion-MNIST 数据集，随后在第 7 节中我们将研究扩展到其他数据集、架构（包括 CNN）和动力学，以验证我们结论的普遍性和稳健性。对于每种设置，我们系统地研究 $\alpha$（在 11 个数量级上变化）和宽度 $h$ 的作用，学习由 10 到 20 个网络组成的集成，以便精确量化由初始化引起的波动幅度以及集成平均带来的收益。

[第3页，第7段]
我们的主要发现如下：(i) 在 $(\alpha, h)$ 平面中可以识别出两个不同的区域，由 $\alpha^* = \mathcal{O}(h^{-1/2})$ 分隔，在这两个区域中性能和动力学在性质上有所不同。(ii) 哪个区域能取得更低的泛化误差取决于数据结构和网络架构。我们发现全连接架构通常在惰性训练区域表现更好，而在 CIFAR10 上使用 ADAM 训练的卷积网络在特征训练区域取得更小的误差。(iii) 网络输出的波动 $\delta F$ 在两个区域中都随宽度以 $\delta F = \mathcal{O}(h^{-1/2})$ 衰减，从而导致性能随过参数化程度提高而提升。由于波动的性质，在中等宽度下通过对若干独立训练的网络进行集成平均也可以获得类似的改进。(iv) 在特征训练区域存在一个特征时间尺度 $t_1 \sim \sqrt{h}\alpha$，使得对于 $t \ll t_1$ 动力学是线性的。在 $t \sim t_1$ 时，输出增长一个因子 $\sqrt{h}$，并且切核 $|\Delta\Theta|$ 发生显著变化，不再能被视为近似常数。最终，对于 ReLU 和 Softplus 激活函数，有 $|\Delta\Theta| \sim (\sqrt{h}\alpha)^{-a}$，其中 $a < 2$ 且随着深度增加 $a \to 2$。我们提供了支持这些发现的标度论证。

[第3页，第8段]
我们工作的意义既在于实践层面（就哪些参数和架构能带来性能提升而言），也在于概念层面（量化特征训练的动力学并为这些观察提供非正式的解釋）。更一般地，它表明未来深度学习的实证研究将受益于刻画其所处的区域，因为这极有可能影响其结果。

[第3页，第9段]
本文使用的代码可在线获取，地址为 https://github.com/mariogeiger/feature-lazy/tree/article。

[第4页，第1段]
1.2 相关工作

[第4页，第2段]
我们的工作与 (Chizat and Bach, 2019) 以及与我们同时出现的 (Chizat et al., 2019) 关系最为密切。区分惰性训练与特征学习两种机制的尺度 $\alpha \gg h^{-1/2}$ 已在单隐藏层情形下得到论证，这与我们同样适用于深度网络的发现相一致。作者进一步提出，特征学习机制应当优于惰性训练机制，正如他们在两种不同设置中所观察到的：i) 在来自教师网络的数据上训练的全连接单隐藏层网络；ii) 在 CIFAR10 上以交叉熵损失训练的 VGG-11 深度网络。两种设置在远离惰性训练机制时都取得了更小的泛化误差。我们的实证分析在数据集和所研究的可观测量两方面都更为广泛。它给出了不同的视角，因为对于真实数据，我们发现对于全连接网络，惰性训练往往优于特征学习。

[第4页，第3段]
2 符号与设置

[第4页，第4段]
以下设置用于本文中的所有实证结果，但第 7 节中呈现的结果除外，在那里我们探索了不同的设置。

[第4页，第5段]
我们考虑具有 $L$ 个隐藏层、执行二分类任务的深度网络。我们用 $w$ 表示参数（或权重）集合，用 $f(w, x)$ 表示由 $w$ 参数化的网络对应于输入模式 $x$ 的输出。训练数据集为 $\mathcal{T} = \{(x_\mu, y_\mu), \mu = 1, \ldots, n\}$，其中 $y_\mu = \pm 1$ 是与模式 $x_\mu$ 相关联的标签，$n$ 是训练数据的数量。在下文中，$\hat{a}$ 是我们用来表示变量 $a$ 在训练过程中时间导数的记号。

[第4页，第6段]
**参数 $\alpha$：** 我们不是训练网络 $f(w, x)$，而是训练 $F(w, x) = \alpha(f(w, x) - f(w_0, x))$，即我们使用该量作为我们的预测器，并相应地训练权重 $w$。这里 $w_0$ 是网络在初始化时的参数。在过参数化机制下，这种函数形式确保当 $\alpha \to \infty$ 时，我们进入所谓的惰性训练机制，其中权重的变化很小。事实上，为了获得零损失，$\alpha(f(w, x) - f(w_0, x))$ 必须为 $\mathcal{O}(1)$，因此 $1 \sim \alpha(f(w, x) - f(w_0, x)) \sim \alpha \nabla_w f(w_0, x) \cdot dw$。于是对于较大的 $\alpha$，$|f(w, x) - f(w_0, x)|$ 很小：因此动力学可以被视为线性的 (Chizat and Bach, 2019)，其中 $f(w, x) - f(w_0, x) \approx \nabla_w f(w_0, x) \cdot (w - w_0)$。由于 $f(w_0, x)$ 的梯度不随 $\alpha$ 缩放，这意味着 $\|dw\| \equiv \|w - w_0\| \sim \alpha^{-1}$。

[第4页，第7段]
学习通过最小化损失函数来实现

[第4页，第8段]
$$\mathcal{L}(w) = \frac{1}{\alpha^2 n} \sum_{(x, y) \in \mathcal{T}} \ell(\alpha(f(w, x) - f(w_0, x)), y), \tag{7}$$

[第4页，第9段]
其中 $\ell$ 是每个模式的损失，$\mathcal{T}$ 是训练集，$n = |\mathcal{T}|$。前置因子 $\alpha^{-2}$ 确保当 $\alpha \to \infty$ 时收敛时间不依赖于 $\alpha$，因为对于该选择我们有 $\alpha \hat{f}(w_0) = \mathcal{O}(\alpha^0)$（即对于较大的 $\alpha$ 不随 $\alpha$ 缩放）。

[第4页，第10段]
注意，如果我们直接训练 $\alpha f(w, x)$ 而不去除其在初始化时的值，我们预计对于数量级为一或远小于一的 $\alpha$，与当前设置没有差异。这一论断在附录 I 中得到了数值验证。然而对于 $\alpha \gg 1$，我们通过实验发现学习动力学不收敛。

[第4页，第11段]
**动力学** 由于我们的目标是在实证方法与理论方法之间建立联系，我们关注服从简单微分方程的连续动力学的离散版本。最简单的是原始梯度下降，其形式为 $\dot{w} = -\nabla_w \mathcal{L}$，且不依赖于任何超参数。该动力学是

[第5页，第1段]
以离散形式运行，时间步长在每一步都进行自适应调整，以确保

[第5页，第2段]
$ 
\alpha \max_{x \in T} |f(w_i, x) - f(w_{i+1}, x)| < 0.1, \tag{8}
 $

[第5页，第3段]
$ 
\frac{\|\nabla_w \mathcal{L}_i - \nabla_w \mathcal{L}_{i+1}\|^2}{\|\nabla_w \mathcal{L}_i\| \|\nabla_w \mathcal{L}_{i+1}\|} < \epsilon_{\nabla} = 10^{-4}. \tag{9}
 $

[第5页，第4段]
在附录 G 中，我们验证了当 $ \epsilon_{\nabla} \leq 10^{-4} $ 时，我们的结果与 $ \epsilon_{\nabla} $ 无关。

[第5页，第5段]
**激活函数** Softplus 激活函数定义为 $ sp_{\beta}(x) = \frac{1}{\beta} \ln(1 + e^{\beta x}) $。参数 $ \beta $ 越大，Softplus 越陡峭；当 $ \beta \to \infty $ 时，它趋于 ReLU 激活函数。在我们的实验中取 $ \beta = 5 $。为了使初始化时的预激活具有单位方差，我们还将 Softplus 乘以一个前置因子 $ a \approx 1.404 $。于是我们在所有隐藏神经元上使用的激活函数为

[第5页，第6段]
$ 
\sigma(x) = a \cdot sp_{\beta=5}(x) \tag{10}
 $

[第5页，第7段]
像 ReLU 这样的非光滑激活函数可能引入额外的现象；例如，我们在附录 F 中量化了它对神经正切核（neural tangent kernel）演化的影响。

[第5页，第8段]
**损失函数** 对于每个模式的损失 $ \ell(f, y) $，我们使用软合页损失（soft-hinge loss）$ \ell(f, y) = sp_{\beta}(1 - fy) $，其中 $ sp_{\beta} $ 同样是 Softplus 函数。该函数是合页损失的一个平滑版本，当 $ \beta \to \infty $ 时趋于合页损失。我们取 $ \beta = 20 $，以在平滑性与接近合页损失之间取得折中，见图 1。当所有模式都以足够的间隔被正确分类时，即当对所有 $ \mu = 1, \ldots, n $ 都有 $ \alpha [f(w, x_\mu) - f(w_0, x_\mu)] y_\mu > 1 $ 时，满足终止学习动力学的停止准则。请记住，该准则仅在过参数化阶段才有意义（如下文所述情形），此时网络能够拟合整个训练集 (Spigler et al., 2018)。在最先进的架构中，合页损失产生的性能与常用的交叉熵基本相同，但在本文所考虑的过参数化机制下，它会导致动力学在有限时间内停止，从而无需引入任意的时间截断 (Spigler et al., 2018)。

[第5页，第9段]
**架构** 我们使用基于 (Jacot et al., 2018) 的恒定宽度全连接架构。给定输入模式 $ x \in \mathbb{R}^d $，我们用 $ \tilde{z}^\ell $ 表示每个隐藏层的预激活向量，用 $ z^\ell $ 表示相应的激活。信号通过网络的前向流动可以迭代地写为

[第5页，第10段]
$ 
z^\ell = \sigma(\tilde{z}^\ell), \tag{11}
 $

[第5页，第11段]
$ 
\tilde{z}^1 = d^{-1/2}W^0 x, \tag{12}
 $

[第5页，第12段]
$ 
\tilde{z}^{\ell+1} = h^{-1/2}W^\ell z^\ell, \tag{13}
 $

[第5页，第13段]
$ 
f(w, x) = h^{-1/2}W^L z^L. \tag{14}
 $

[第5页，第14段]
矩阵 $ W^\ell $ 包含第 $ \ell $ 个隐藏层的参数，所有这些矩阵的（向量化）集合此前记为 $ w $。网络的宽度和深度分别为 $ h $ 和 $ L $；在我们的模拟中，我们改变 $ h $，但大多保持深度 $ L = 3 $ 不变。输入模式位于 $ d $ 维空间中。

[第6页，第1段]
图 2 展示了该架构并解释了我们的符号表示。为了使初始化时的预激活值处于 $O(1)$ 量级，所有权重均初始化为标准高斯随机变量，$W_{ij}^\ell \sim \mathcal{N}(0,1)$。注意这里没有偏置，我们在附录 J 中对此进行讨论。

[第6页，第2段]
![图 2：具有 $L = 3$ 个隐藏层的全连接架构。](image)

[第6页，第3段]
**数据集** 我们训练网络对来自 Fashion-MNIST 数据库（Xiao et al., 2017）的 $28 \times 28$ 灰度服装图像进行分类。为简单起见，我们将原始的 10 个类别分成两组，并进行二分类。对于 $(x, y) \in \mathcal{T}$，我们有 $x \in \mathbb{R}^{28 \times 28}$（$d = 784$）且 $y = \pm 1$。输入在球面上归一化，$\sum_i x_i^2 = d$，使得每个分量 $x_i$ 具有单位方差。我们从每个类别中取 1000 张图像（共 10000 张）构成训练集，从每个类别中取 5000 张图像（共 50000 张）构成测试集。训练集比通常更小（10000 而非 50000），以缩短训练时间。

[第6页，第4段]
### 3 根据性能区分特征训练与惰性训练

[第6页，第5段]
为了论证深度神经网络中存在两种不同的机制，我们在 $(\alpha, h)$ 平面上评估它们的性能。我们如何改变参数以探测该平面如图 3 $(a)$ 所示。我们考虑在固定 $h$ 并改变 $\alpha$ 时获得的图（图 3 $(c,d)$），以及在固定 $\sqrt{h}\alpha$ 时获得的图（图 3 $(b)$）。

[第6页，第6段]
图 3 $(b)$ 展示了对于不同的 $\sqrt{h}\alpha$ 值，测试误差作为宽度 $h$ 的函数。对于较大的 $h$，我们观察到随着 $\sqrt{h}\alpha$ 的增大，性能也随之提高，直至收敛到一条极限曲线（在图中为 $\sqrt{h}\alpha \geq 10^3$）。该极限曲线与在初始化时冻结 NTK（神经正切核）所得到的测试误差一致（该情况下我们动力学的描述见附录 A），由黑色实线表示。遵循（Chizat and Bach, 2019），我们将这种极限行为称为惰性训练。

[第6页，第7段]
存在一个 $\alpha$ 值，使得我们离开惰性训练机制并进入一个我们称之为特征训练的非线性机制。为了识别这一机制，在图 3 $(c)$ 中我们展示了对于若干宽度 $h$，测试误差作为 $\alpha$ 的函数，并在图 3 $(d)$ 中展示了重缩放后的测试误差（使其取值介于 0 和 1 之间）作为 $\sqrt{h}\alpha$ 的函数。这些曲线发生坍缩，支持了在 $(\alpha, h)$ 平面中两种机制之间的边界位于尺度 $\alpha^* = O(h^{-1/2})$ 处。这正是平均场（Mean Field）中所使用的缩放。

[第7页，第1段]
图3：(a) 我们所探测参数的示意图：要么固定 $\alpha \sqrt{h}$，要么保持宽度 $h$ 不变并改变 $\alpha$。图中还标出了懒惰训练机制与特征训练机制之间交叉点的位置。(b) 对于图例中所示的不同 $\sqrt{h}\alpha$ 取值，测试误差随网络宽度 $h$ 的变化。黑色实线是初始化时冻结 NTK（神经正切核）的测试误差，该极限在 $\alpha \sqrt{h} \to \infty$ 时恢复。(c) 对于不同宽度 $h$，测试误差随 $\alpha$ 的变化（对 20 次初始化取平均）。(d) 与 (c) 中相同的数据：在对测试误差进行任意仿射变换 $(ax + b)$ 之后，当以 $\sqrt{h}\alpha$ 为横轴作图时，各曲线重合。

[第7页，第2段]
4 输出函数的涨落与集成平均的效果

[第7页，第3段]
如图3所示，性能随 $h$ 增大而提升：增加更多可训练参数会带来更好的可预测性，且深度网络不会过拟合。这一令人惊讶的行为与初始条件引起的输出函数涨落有关，而该涨落被观察到随 $h$ 增大而减小 (Neal et al., 2019; Geiger et al., 2019)。为了量化两种机制下的涨落，我们从不同的初始条件出发，训练由 20 个相同函数 $F(w_i, x) = \alpha [f(w_i, x) - f(w_{i,0}, x)]$ 组成的集成，然后测量集成平均 $\bar{F}(x)$：

[第7页，第4段]
$$\bar{F}(x) \equiv \frac{\alpha}{20} \sum_{i=1}^{20} (f(w_i, x) - f(w_{i,0}, x))$$  (15)

[第7页，第5段]
网络的单个训练实现会在集成平均 $\bar{F}(x)$ 附近涨落，因此

[第7页，第6段]
1在我们的术语中，NTK（神经正切核）极限与平均场极限分别对应于 $h \to \infty$ 极限下的懒惰训练机制与特征训练机制。

[第8页，第1段]
图4：(a) 网络输出的方差 $  v.s.  $ 其宽度 $  h  $，对应不同的 $  \sqrt{h\alpha}  $ 取值。在两种机制下方差均按 $  \text{Var}[\alpha(f - f_0)] \sim h^{-1}  $ 缩放（每个点20次初始化）。仅对于本面板(a)，数据集大小被缩减至 $  10^3  $，因为 $  10^4  $ 需要更高的 $  h  $ 才能观察到渐近行为。关于对数据集大小依赖性的分析，请参见附录H。(b) 网络输出的方差乘以其宽度 $  v.s. \sqrt{h\alpha}  $，对应不同的网络宽度。在惰性训练机制下，需要更大的 $  h  $（或更小的 $  n  $）才能观察到曲线的重合。(c) 测试误差与集成平均测试误差 $  v.s. \sqrt{h\alpha}  $，对应若干宽度 $  h  $（每个点20次初始化）。(d) 在固定的 $  \sqrt{h\alpha}  $ 取值下，测试误差与集成平均测试误差 $  v.s. h  $（每个点20次初始化）。一旦进行集成平均，惰性训练的表现优于特征训练。

[第8页，第2段]
$ 
\delta F(w, x) \equiv F(w, x) - \bar{F}(x) \text{ 是一个随机函数，其涨落由方差来量化：}
 $

[第8页，第3段]
$ 
\text{Var} F(w, x) = \left\langle [F(w_i, x_\mu) - \bar{F}(x_\mu)]^2 \right\rangle_{\mu \in \text{test} \atop i \in \text{ensemble}}, \tag{16}
 $

[第8页，第4段]
其中平均既是对20个输出函数进行的，也是对测试集中所有点 $  x_\mu  $ 进行的。也可以使用其他范数来量化该方差，它们都给出相同的图景。在图4(a-b)中，我们在特征训练机制或惰性训练机制下计算这些涨落。在两种情况下，我们都发现其随网络宽度呈现相同的衰减：

[第8页，第5段]
$ 
\text{Var} \alpha [f(w, x) - f(w_0, x)] \sim h^{-1}. \tag{17}
 $

[第8页，第6段]
在特征训练机制下，这一观察结果与 (Rotskoff and Vanden-Eijnden, 2018) 的预测一致（该预测是针对执行回归的单隐藏层网络得到的）。由于 $  \delta F  $ 是一个期望值为零、方差有限 $  \text{Var} F \sim h^{-1}  $ 的随机函数，我们将写作 $  \delta F \sim h^{-1/2}  $。

[第9页，第1段]
在图4(b)中，在惰性训练（lazy-training）机制下，曲线并不重合。这是一种前渐近效应。在附录H中我们表明，对于较小的数据集规模即可达到渐近幂律。

[第9页，第2段]
（Geiger et al., 2019）中曾指出，在惰性训练机制下，这种标度律仅仅源于初始化时NTK的涨落，其量级为 $\|\delta\Theta\| \sim 1/\sqrt{h}$，并导致 $\delta F$ 中类似的涨落。这些涨落被认为会导致测试误差渐近地按 $1/h$ 下降，这与观测结果一致。有趣的是，同样的涨落标度律在特征训练（feature-training）机制下也成立，这大概反映了当式(1)被替换为积分时，由中心极限定理（CLT）所预期的近似。

[第9页，第3段]
由于这些涨落，对输出函数进行集成平均（ensemble averaging）会在两种机制下都带来性能提升，如图4(c-d)所示。我们指出：

[第9页，第4段]
(i) 在每种机制下，集成平均的测试误差基本上与 $h$ 无关。这意味着性能随 $h$ 的变化仅仅是由于此处所考虑的过参数化情形下涨落的减小（如下文所示，在这些运行中我们总是拟合所有训练数据）。这也支持了我们的观察：集成平均性能的平台值对应于单个网络在 $h \to \infty$ 极限下的性能。

[第9页，第5段]
(ii) 有趣的是，（Geiger et al., 2019）中报告称，对于固定的 $\alpha$，集成平均的最小测试误差在某个超过 $h^*$ 的有限 $h_{\text{min}}$ 处取得，这意味着超过 $h_{\text{min}}$ 后性能随 $h$ 增大而下降。现在这可以简单地解释：在固定 $\alpha$ 下，随着 $h$ 增大，系统从特征训练过渡到惰性训练，因为 $\sqrt{h\alpha}$ 也随之增大并最终必然远大于1，从而导致性能的变化。

[第9页，第6段]
(iii) 对于较小的 $\sqrt{h\alpha}$ 值（小于 $10^{-4}$），方差会急剧增大。我们将这一机制的研究留待未来工作。由于我们观察到在这些 $\sqrt{h\alpha}$ 值下测试误差也大幅增加，因此这一机制不太受关注。

[第9页，第7段]
5 两种机制下的训练动力学不同

[第9页，第8段]
网络在特征训练机制下能够学习特征，而在惰性训练机制下则不能，因为NTK是冻结的。为了量化特征训练，我们测量训练结束时核的总相对变化：$\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\|$，其中核的范数定义为 $\|\Theta(w)\|^2 = \sum_{\mu, \nu \in \text{test set}} \Theta(w, x_\mu, x_\nu)^2$。该量在图5(a, 左)中针对若干宽度 $h$ 绘制为 $\alpha$ 的函数，并在图5(a, 右)中绘制为 $\sqrt{h\alpha}$ 的函数。曲线重合这一事实表明，$\alpha\sqrt{h}$ 是控制特征训练的参量。特别地，交叉点 $\alpha^* \sim h^{-1/2}$ 恰好对应于核的变化与初始化时核的范数同量级的点。此外，在特征训练机制下我们发现：

[第9页，第9段]
$$\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim (\sqrt{h\alpha})^{-a},$$  (18)

[第9页，第10段]
其中指数 $a \approx 1.3$。相比之下，在惰性训练机制下 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim 1/(\sqrt{h\alpha})$，就其对 $h$ 的依赖关系而言这与预期一致（Jacot et al., 2019; Geiger et al., 2019; Lee et al., 2019）。在附录F中，我们表明对于像ReLU这样的非光滑激活函数，还存在第三种中间机制，其中 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim \alpha^{-1/2}$。

[第9页，第11段]
在附录A中，我们在图8中展示了核（由其Gram矩阵表示）演化的一个例子。我们还提出了一个有趣的发现：一旦网络训练完成，使用最终得到的NTK进行核学习（kernel learning）基本上会得到相同的泛化误差。

[第9页，第12段]
最后我们研究学习的时间演化，已知其特征由若干时间尺度刻画（Baity-Jesi et al., 2018）。重标度后的损失 $\alpha^2\mathcal{L}$ 如图5(b)所示。正如预期（Jacot et al., 2018; Chizat and Bach, 2019），在惰性训练机制下 $\alpha^2\mathcal{L}(t)$ 既不依赖于 $\alpha$ 也不依赖于 $h$。然而在特征训练下情况并非如此。我们定义 $t_{\mathcal{L}/2}$ 为损失减半所需的时间。我们的关键发现（在图5(b)中可见）是，在特征训练机制下学习曲线非常陡峭，并且当我们

[第10页，第1段]
图5：(a) 核 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\|$ 相对于 $\alpha$（左）和 $\sqrt{h}\alpha$（右）的相对演化。(b) 对于三种不同的网络宽度以及由色条指示的不同 $\sqrt{h}\alpha$ 值，重标度损失 $\alpha^2\mathcal{L}$ 相对于 $t$（左）和 $t/\sqrt{h}\alpha$（右）的变化。(c) 损失减半所需的时间（除以 $\sqrt{h}\alpha$）相对于 $\alpha$（左）和 $\sqrt{h}\alpha$（右）的变化。注意其在特征训练（feature-training）区域达到平台。对于 (a) 和 (c)，每个点均为 10 次初始化的平均值。

[第10页，第2段]
对时间轴进行适当重标度。图5 (b,c) 表明，在特征训练（feature-training）区域：

[第10页，第3段]
$$t_{\mathcal{L}/2} \sim \sqrt{h}\alpha.$$  (19)

[第10页，第4段]
在第6节中，我们证明存在一个时间 $t_1$，它标志着动力学保持线性的时间尺度上限。在特征训练（feature-training）区域，我们解释 $t_{\mathcal{L}/2}$ 对应于 $t_1$，这是由于非线性使得动力学在 $t_1$ 附近快速演化。

[第11页，第1段]
6 关于核动力学与区域边界的论证

[第11页，第2段]
本节提出的论证并不具有数学证明的地位。它们为缩放关系 $t_1 \sim \alpha \sqrt{h}$ 和 $\alpha^* \sim 1/\sqrt{h}$ 提供了启发式解释，并支持如下观点：在动力学变得高度非线性之前，输出函数会增长一个因子 $\sqrt{h}$。对随后出现的非线性动力学的性质作一个简单假设，即可得到预测 Eq. (18)，其中 $a = 2/(1 + 1/L)$，我们认为这是对我们观测结果的一个良好近似（未必精确）。

[第11页，第3段]
我们的出发点是：对于 NTK 初始化，在 $t = 0$ 时有 $\tilde{z}_\alpha = \mathcal{O}(1)$ 且 $\partial f/\partial \tilde{z}_\alpha = \mathcal{O}(1/\sqrt{h})$，其中 $\tilde{z}_\alpha$ 是某个隐藏神经元的预激活值。第二点可以从最后一个隐藏层开始迭代推导得出。记 $W^0$ 为与输入相连的权重矩阵，$W^\ell$ 为分别连接第 $\ell-1$ 和第 $\ell$ 隐藏层中两个隐藏神经元的权重矩阵，$W^L$ 为与输出相连的权重向量。于是利用链式法则和 $\sigma'(\tilde{z}) = \mathcal{O}(1)$ 可以直接证明（另见 (Arora et al., 2019)）：

[第11页，第4段]
$$\frac{\partial f}{\partial W^0} = \mathcal{O}\left(\frac{1}{\sqrt{h}}\right); \quad \frac{\partial f}{\partial W^\ell} = \mathcal{O}\left(\frac{1}{h}\right); \quad \frac{\partial f}{\partial W^L} = \mathcal{O}\left(\frac{1}{\sqrt{h}}\right). \tag{20}$$

[第11页，第5段]
由此我们推出：

[第11页，第6段]
$$\dot{W}^0 = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right); \quad \dot{W}^\ell = \mathcal{O}\left(\frac{1}{h\alpha}\right); \quad \dot{W}^L = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right) \tag{21}$$

[第11页，第7段]
这是通过使用梯度下降公式（即 $w = -\nabla \mathcal{L}$）得到的。

[第11页，第8段]
接下来，我们考虑神经元的预激活值如何随时间演化。由导数的复合可得 $\dot{\tilde{z}}^{\ell+1} = h^{-1/2}(\dot{W}^\ell \tilde{z}^\ell + W^\ell \tilde{z}^\ell)$。由 Eq. (21) 显然有 $h^{-1/2}\dot{W}^\ell \tilde{z}^\ell = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right)$。关于乘积 $W^\ell \tilde{z}^\ell$，在大宽度极限下可以证明，通过考虑 $W^\ell$ 与 $\tilde{z}^\ell$ 相互独立即可对其进行正确估计 (Dyer and Gur-Ari, 2019)。（这一结果仅仅源于如下事实：某个神经元预激活值的时间导数依赖于其全部 $h$ 个输出权重，因此与其中任何一个权重的相关性都很弱）。由中心极限定理，向量 $W^\ell \tilde{z}^\ell$ 因此具有 $\sqrt{h}\tilde{z}^\ell$ 的量级。从输入到输出递归进行，我们得到：

[第11页，第9段]
$$\dot{\tilde{z}}^\ell = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right). \tag{22}$$

[第11页，第10段]
我们在附录 D 中对 Eq. (22) 进行了数值验证。

[第11页，第11段]
由 Eq. (21) 和 Eq. (22) 我们预期：

[第11页，第12段]
$$\forall t \ll t_1 \equiv \alpha \sqrt{h}, \quad W^L(t) - W^L(0) = o(1); \quad \tilde{z}^\ell(t) - \tilde{z}^\ell(0) = o(1) \tag{23}$$

[第11页，第13段]
因此对于 $t \ll t_1$，我们处于惰性训练（lazy-training）区域，此时预激活值和权重尚未来得及演化，我们预期核的变化很小（相关讨论见 (Mei et al., 2019)）。由于惰性训练区域会找到一个零损失解并在 $\mathcal{O}(1)$ 时间内停止（见第 2 节），因此若 $t_1 = \alpha \sqrt{h} \gg 1$，网络在整个学习过程中都将停留在该区域。于是 $\alpha^* \sim 1/\sqrt{h}$，这与 (Chizat and Bach, 2019) 针对单层所提出的结果一致。

[第11页，第14段]
相反，若 $\alpha \sqrt{h} \ll 1$，则动力学在 $t \sim t_1$ 时刻尚未停止，此时我们有 $W^L(t_1) - W^L(0) = \mathcal{O}(1)$ 且 $\tilde{z}(t_1) - \tilde{z}(0) = \mathcal{O}(1)$：预激活值和最后一层的权重都发生了显著变化，从而导致 $\nabla_w f$ 和 $\Theta$ 发生显著变化。需要注意的是，在 $t \sim t_1$ 时，输出函数的尺度预期会发生变化。事实上，在初始化时，输出函数是在最后一层隐藏神经元上求和得到的 $f(w, x) = \frac{1}{\sqrt{h}} \sum_{i=1}^h W^L\sigma(\tilde{z}^L_i)$，正如将中心极限定理应用于 $h$ 个不相关项所预期的那样，其为 $\mathcal{O}(1)$ (Neal, 1996)。然而，对于 $t \sim t_1$，这种独立性不再成立，

[第12页，第1段]
由于项 $W_t^L \sigma(\hat{z}_t^L)$ 已经演化 $\mathcal{O}(1)$ 以沿特定方向改变函数 $f(w, x)$。因此我们预期这些相关性在 $t \in [0, t_1]$ 内随时间线性累积，并最终在 $t \sim t_1$ 时将输出增大 $\sqrt{h}$ 倍，如附录 C 所证实。注意，这种效应不会出现在网络的中间层，因为由式 (21) 可知，那里的权重演化要慢得多。

[第12页，第2段]
尽管如此，输出的这种增长不足以在特征训练（feature-training）机制深处找到解，因为 $\alpha[f(w(t_1)) - f(w(0))] \sim \alpha \sqrt{h} \ll 1$。我们提出，对于像我们所使用的那些在大自变量处线性增长的激活函数，$t \approx t_1$ 时的动力学近似对应于权重沿方向 $\dot{w}(t_1)$ 的膨胀。具体而言，我们定义放大因子 $\lambda(t) = \|w(t) - w(0)\| / \|w(t_1) - w(0)\|$，并为了简单起见假设该放大在 $L + 1$ 个权重层中的每一层都相同（我们特别忽略了最后一层和第一层可能表现不同这一事实，如 (Arora et al., 2019) 中所讨论的）。根据定义，$\lambda(t_1) = 1$。在训练结束 $t_2$ 时，对于在大自变量处线性增长的激活函数，我们预期有 $\lambda(t_2) \sim [\alpha \sqrt{h}]^{-1/(L+1)}$，以确保 $\alpha[f(w(t_2)) - f(w(0))] = \mathcal{O}(1)$。关于权重的梯度被增大 $\lambda^L$ 倍，导致核（kernel）的整体膨胀：

[第12页，第3段]
$$\Theta(t_2) - \Theta(0) \sim \Theta(t_2) \sim \lambda^{2L} \sim [\alpha \sqrt{h}]^{-\frac{2}{1+L/T}}$$  \hspace{1cm} (24)

[第12页，第4段]
从而得到 $a = 1.66$，与式 (18) 一致。我们已在 $L = 2$ 的浅层网络上成功验证了这一预测，如附录 E 所示。

[第12页，第5段]
### 7 其他实验

[第12页，第6段]
我们现在检验我们的结论是否可推广到其他数据集、架构和学习动力学。特别地，我们考虑在何种情况下特征训练优于惰性训练（lazy training）。表 1 总结了我们的结果。关键观察是，哪种机制效果最好取决于架构和数据。特别地，对于本研究关注的训练集规模 $10^4$（因为它允许在合理时间内研究梯度下降），我们通常发现 FC 在惰性训练机制下表现更好。对于我们研究的 CNN 架构，特征训练往往表现更好。

[第12页，第7段]
**MNIST 和 CIFAR10：** 我们在 MNIST 和 CIFAR10 数据集上训练第 2 节中定义的 FC 网络。CIFAR10 数据集的训练集和测试集包含 $50000 + 10000 \times 32 \times 32$ 张图像，分为 10 类。我们将训练集缩减为 10000 张图像并分为 2 类（5 类合并为 1 类），图像被展平为大小为 1024 的向量。在图 6 中我们展示了结果。其情形在定性上与我们在 Fashion-MNIST 上看到的结果相似。


[第13页，第1段]
图6：在MNIST（a-d）和CIFAR10（e-f）上的二分类，采用第2节中给出的设置。(a) MNIST测试误差（单次运行以及在20个实例上的集成平均）随$ \sqrt{h\alpha} $的变化，针对不同宽度$ h $。(b) MNIST测试误差随宽度$ h $的变化，针对不同的$ \sqrt{h\alpha} $值。黑线是初始化时冻结NTK（神经正切核）的测试误差，即$ \alpha \to \infty $时恢复的极限。集成平均在10个实例上计算。(c) 与(a)相同的数据：将测试误差重新缩放到(0, 1)区间后，曲线在针对$ \sqrt{h\alpha} $作图时重合。(d) 网络宽度乘以输出方差随$ \sqrt{h\alpha} $的变化，针对不同宽度$ h $。该图针对MNIST数据集计算，并在20次初始化上取平均。(e) CIFAR10测试误差（单次运行以及在20个实例上的集成平均）随$ \sqrt{h\alpha} $的变化，针对宽度为$ h = 100 $的网络。(f) 网络宽度乘以输出方差随$ \sqrt{h\alpha} $的变化。该图针对CIFAR10数据集计算，并在20次初始化上取平均。

[第13页，第2段]
MNIST PCA的前十个主成分：作为数据集，我们考虑将MNIST数据集中的手写数字投影到其前10个主成分上，这些主成分通过主成分分析（PCA）获得。该数据集比原始MNIST更难拟合。使用第2节中定义的FC（全连接）网络，我们观察到（见图7(a)），单个网络的测试误差以及集成平均测试误差几乎相同，甚至在特征训练机制下略小于惰性训练机制下的误差，这与在完整MNIST数据集上观察到的情况相反。

[第14页，第1段]
图7：不同设置下的测试误差和集成平均测试误差 $v.s. \sqrt{h\alpha}$。(a) MNIST 降维至前 10 个 PCA 分量，在宽度为 100 的全连接网络（FC）上训练。(b) CIFAR10 在采用 hinge 损失和 ADAM 的卷积神经网络（CNN）上训练。(c) 来自 EMNIST 的字母。(d) Fashion-MNIST 上的两种不同深度。

[第14页，第2段]
**EMNIST：** 再次使用第 2 节中定义的全连接网络（FC），我们考虑 EMNIST 数据集中的手写字母图片。图 7 (c) 表明结果与在 Fashion-MNIST 和 MNIST 上观察到的结果相似。这里比较了两种设置：当前设置（在第 2 节中描述）以及另一种替代设置，其中损失函数的 $\beta = 10$，且 $\tau$ 的取值与时间成正比。

[第14页，第3段]
**用于 CIFAR 10 和 Fashion-MNIST 的卷积神经网络（CNN）：** 我们训练一个具有 4 个隐藏层（带步长和填充）的卷积神经网络（CNN）。它使用 $Softplus$ 激活函数且没有偏置。我们以标准高斯分布初始化卷积网络的参数，使得预激活值处于单位量级。我们的架构有 4 个隐藏层，并在第一层之前以及网络中间使用 $/2$ 的步长。在卷积之后，我们对空间维度取平均，最后一层是一个简单的感知机。代码可在代码仓库中获取。它被训练用于对 CIFAR10 数据集（$32 \times 32$ 图像）的图像进行分类。我们的训练集包含 10000 张图像，分为 2 类。学习通过 ADAM 动力学（Kingma and Ba, 2015）实现。我们观察到，见图 7 (b)，在特征训练机制下，个体性能和集成平均性能都更好。对于 Fashion-MNIST，最优性能出现在一个狭窄的中间 $\alpha$ 范围内。

[第14页，第4段]
**深度的影响：** 在图 7 (d) 中，我们比较了不同深度的网络，$L = 3$ 与 $L = 9$。该设置在第 2 节中定义。我们发现，增加深度并不会定性地改变

[第15页，第1段]
测试误差为 $\sqrt{h}\alpha$。定量而言，深度对集成平均性能的影响非常有限，但确实会降低单个网络的性能——这大概表明深度增加了由随机初始化引起的输出函数的波动。

[第15页，第2段]
8 结论

[第15页，第3段]
我们已经表明，随着初始化时的宽度 $h$ 和输出尺度 $\alpha$ 的变化，根据 $\alpha\sqrt{h}$ 的取值会出现两种机制。在特征训练机制中，特征是学习得到的（即切线核在训练过程中发生演化），而在惰性训练机制中，动力学由冻结的核控制。我们的主要发现是：(i) 在两种机制中，由初始化引起的波动都随 $h$ 增大而减小，这解释了为什么性能随宽度增加而提升。(ii) 在特征训练中，当 $t \ll t_1 \sim \sqrt{h}\alpha$ 时学习动力学是线性的，此时模型输出达到 $\sqrt{h}\alpha$ 的量级。如果 $\sqrt{h}\alpha \ll 1$，为了拟合数据，动力学在 $t \sim t_1$ 时进入非线性机制，这会影响核的大小。

[第15页，第4段]
在处理这些数据集时，我们将类别随机分成两组。未来，在类别具有直观意义的二分类任务上测试性能将会很有趣。我们将这两种学习机制的比较集中在固定的数据集大小 $p$ 上，该大小在数量级上可比但小于完整数据集。在最近的一项工作 (Paccolat et al., 2020) 中，我们在 MNIST 上训练的 CNN 上随 $p$ 变化进行了该比较。在那种情况下，我们发现对于所考虑的所有 $p$，特征学习在泛化误差 $\epsilon$ 方面都优于惰性训练。对于训练曲线 $\epsilon \sim p^{-\beta}$，有 $\beta_{\text{lazy}} = 1/3$ 和 $\beta_{\text{feature}} = 1/2$，表明相对而言，特征学习机制随 $p$ 增长而改善的速度比惰性训练更快。

[第15页，第5段]
在实证方面，我们的工作支持这样的观点：深度学习研究（例如关于正则化作用的研究）应当指明其网络运行在哪种机制中，因为这很可能影响其结果。在理论方面，对于两种机制下性能应当相差多少，目前还缺乏定量理解。我们在第 7 节中给出的结果表明，这既取决于数据的结构，也取决于网络的架构。回答这一点似乎是最终理解深度学习为何有效的必要条件。

[第15页，第6段]
致谢

[第15页，第7段]
我们感谢 Levent Sagun、Clément Hongler、Franck Gabriel、Giulio Biroli、Stéphane d’Ascoli 的有益讨论。我们感谢 Riccardo Ravasio 和 Jonas Paccolat 的校对。本工作部分得到了西蒙斯基金会资助（#454953 Matthieu Wyart）的支持。M.W. 感谢瑞士国家科学基金会在 Grant No. 200021-165509 下的支持。

[第15页，第8段]
参考文献

[第15页，第9段]
Madhu S Advani and Andrew M Saxe. High-dimensional dynamics of generalization error in neural networks. arXiv preprint arXiv:1710.03667, 2017.

[第15页，第10段]
Zeyuan Allen-Zhu, Yuanzhi Li, and Zhao Song. A convergence theory for deep learning via over-parameterization. arXiv preprint arXiv:1811.03962, 2018.

[第15页，第11段]
Sanjeev Arora, Simon S Du, Wei Hu, Zhiyuan Li, Ruslan Salakhutdinov, and Ruosong Wang. On exact computation with an infinitely wide neural net. arXiv preprint arXiv:1904.11955, 2019.

[第16页，第1段]
Marco Baity-Jesi, Levent Sagun, Mario Geiger, Stefano Spigler, Gerard Ben Arous, Chiara Cammarota, Yann LeCun, Matthieu Wyart, and Giulio Biroli. 动力学比较：深度神经网络与玻璃态系统。In Jennifer Dy and Andreas Krause, editors, *第35届国际机器学习会议论文集*, volume 80 of *机器学习研究论文集*, pages 314–323, Stockholmsmässan, Stockholm Sweden, 10–15 Jul 2018. PMLR. URL http://proceedings.mlr.press/v80/baity-jesi18a.html.

[第16页，第2段]
Yamini Bansal, Madhu Advani, David D Cox, and Andrew M Saxe. 最小范数训练：一种训练过完备深度神经网络的算法。*arXiv预印本 arXiv:1806.00730*, 2018.

[第16页，第3段]
Lénaïc Chizat and Francis Bach. 关于使用最优传输的过参数化模型梯度下降的全局收敛性。In *第31届神经信息处理系统进展*, pages 3040–3050. Curran Associates, Inc., 2018.

[第16页，第4段]
Lenaic Chizat and Francis Bach. 关于监督可微编程中惰性训练的注记。工作论文或预印本, February 2019. URL https://hal.inria.fr/hal-01945578.

[第16页，第5段]
Lenaic Chizat, Edouard Oyallon, and Francis Bach. 关于可微编程中的惰性训练。In *NeurIPS 2019 - 第33届神经信息处理系统会议*, Vancouver, Canada, December 2019. URL https://hal.inria.fr/hal-01945578.

[第16页，第6段]
Alexander G. de G. Matthews, Jiri Hron, Mark Rowland, Richard E. Turner, and Zoubin Ghahramani. 宽深度神经网络中的高斯过程行为。In *国际学习表征会议*, 2018. URL https://openreview.net/forum?id=H1-nGgWC-.

[第16页，第7段]
Simon S. Du, Xiyu Zhai, Barnabas Poczos, and Aarti Singh. 梯度下降可证明地优化过参数化神经网络。In *国际学习表征会议*, 2019. URL https://openreview.net/forum?id=S1ek3i09YQ.

[第16页，第8段]
Ethan Dyer and Guy Gur-Ari. 从费曼图看宽网络的渐近性。*arXiv预印本 arXiv:1909.11304*, 2019.

[第16页，第9段]
Mario Geiger, Stefano Spigler, Stéphane d’Ascoli, Levent Sagun, Marco Baity-Jesi, Giulio Biroli, and Matthieu Wyart. 阻塞转变作为理解深度神经网络损失景观的范式。*arXiv预印本 arXiv:1809.09349*, 2018.

[第16页，第10段]
Mario Geiger, Arthur Jacot, Stefano Spigler, Franck Gabriel, Levent Sagun, Stéphane d’Ascoli, Giulio Biroli, Clément Hongler, and Matthieu Wyart. 深度学习中泛化随参数数量的标度描述。*arXiv预印本 arXiv:1901.01608*, 2019.

[第16页，第11段]
Arthur Jacot, Franck Gabriel, and Clément Hongler. 神经正切核：神经网络中的收敛性与泛化。In *第32届国际神经信息处理系统会议论文集*, NIPS’18, pages 8580–8589, USA, 2018. Curran Associates Inc. URL http://dl.acm.org/citation.cfm?id=3327757.3327948.

[第16页，第12段]
Arthur Jacot, Franck Gabriel, and Clément Hongler. 深度神经网络训练过程中海森矩阵的渐近谱。*arXiv预印本 arXiv:1910.02875*, 2019.

[第16页，第13段]
Diederik P Kingma and Jimmy Ba. Adam：一种随机优化方法。*国际学习表征会议*, 2015.

[第16页，第14段]
Jae Hoon Lee, Yasaman Bahri, Roman Novak, Samuel S. Schoenholz, Jeffrey Pennington, and Jascha Sohl-Dickstein. 深度神经网络作为高斯过程。*ICLR*, 2018.

[第17页，第1段]
Jaehoon Lee, Lechao Xiao, Samuel S Schoenholz, Yasaman Bahri, Jascha Sohl-Dickstein, and Jeffrey Pennington. 任意深度的宽神经网络在梯度下降下演化为线性模型. *arXiv preprint arXiv:1902.06720*, 2019.

[第17页，第2段]
Song Mei, Andrea Montanari, and Phan-Minh Nguyen. 两层神经网络景观的平均场视角. *arXiv preprint arXiv:1804.06561*, 2018.

[第17页，第3段]
Song Mei, Theodor Misiakiewicz, and Andrea Montanari. 两层神经网络的平均场理论：无维数界与核极限. *arXiv preprint arXiv:1902.06015*, 2019.

[第17页，第4段]
Brady Neal, Sarthak Mittal, Aristide Baratin, Vinayak Tantia, Matthew Scicluna, Simon Lacoste-Julien, and Ioannis Mitliagkas. 神经网络中偏差-方差权衡的现代视角. 2019. URL https://openreview.net/forum?id=HkgmzhC5F7.

[第17页，第5段]
Radford M. Neal. *神经网络的贝叶斯学习*. Springer-Verlag New York, Inc., Secaucus, NJ, USA, 1996. ISBN 0387947248.

[第17页，第6段]
Behnam Neyshabur, Ryota Tomioka, Ruslan Salakhutdinov, and Nathan Srebro. 深度学习中的优化几何与隐式正则化. *arXiv preprint arXiv:1705.03071*, 2017.

[第17页，第7段]
Phan-Minh Nguyen. 多层神经网络学习动力学的平均场极限. *arXiv preprint arXiv:1902.02880*, 2019.

[第17页，第8段]
Roman Novak, Lechao Xiao, Yasaman Bahri, Jaehoon Lee, Greg Yang, Daniel A. Abolafia, Jeffrey Pennington, and Jascha Sohl-dickstein. 具有多通道的贝叶斯深度卷积网络是高斯过程. In *International Conference on Learning Representations*, 2019. URL https://openreview.net/forum?id=B1g30j0qF7.

[第17页，第9段]
Jonas Paccolat, Leonardo Petrini, Mario Geiger, Kevin Tyloo, and Matthieu Wyart. 神经网络中不变流形的几何压缩, 2020.

[第17页，第10段]
Daniel S Park, Jascha Sohl-Dickstein, Quoc V Le, and Samuel L Smith. 网络宽度对随机梯度下降和泛化的影响：一项实证研究. *arXiv preprint arXiv:1905.03776*, 2019.

[第17页，第11段]
Grant M Rotskoff and Eric Vanden-Eijnden. 神经网络作为相互作用粒子系统：损失景观的渐近凸性与近似误差的普适标度. *arXiv preprint arXiv:1805.00915*, 2018.

[第17页，第12段]
Justin Sirignano and Konstantinos Spiliopoulos. 神经网络的平均场分析. *arXiv preprint arXiv:1805.01053*, 2018.

[第17页，第13段]
Stefano Spigler, Mario Geiger, Stéphane d’Ascoli, Levent Sagun, Giulio Biroli, and Matthieu Wyart. 从欠参数化到过参数化的阻塞转变影响损失景观与泛化. *arXiv preprint arXiv:1810.09665*, 2018.

[第17页，第14段]
Christopher KI Williams. 无限网络的计算. In *Advances in neural information processing systems*, pages 295–301, 1997.

[第17页，第15段]
Han Xiao, Kashif Rasul, and Roland Vollgraf. Fashion-mnist：一个用于基准测试机器学习算法的新型图像数据集, 2017.

[第17页，第16段]
Greg Yang. 具有权重共享的宽神经网络的标度极限：高斯过程行为、梯度独立性与神经正切核推导. *arXiv preprint arXiv:1902.04760*, 2019.

[第17页，第17段]
Sergey Zagoruyko and Nikos Komodakis. 宽残差网络. In *BMVC*, 2016.

[第18页，第1段]
A 冻结 NTK 动力学

[第18页，第2段]
(a) RESNET

[第18页，第3段]
(b) RESNET

[第18页，第4段]
(c) FC relu

[第18页，第5段]
(d) CNN relu

[第18页，第6段]
图 8：在初始化时 $\Theta(w_0, x_\mu, x_\nu)$ (a) 和训练结束时 $\Theta(w, x_\mu, x_\nu)$ (b) 的测试集 Gram 矩阵，针对在 CIFAR10 二分类版本上训练的宽残差网络 28x10 架构（Zagoruyko and Komodakis, 2016）（$L = 25$ 个隐藏层）。索引的前半部分 $\mu = 1 \ldots n/2$ 的标签为 $y = 1$，另一半的标签为 $y = -1$。核在学习过程中以依赖于两个类别的方式膨胀。架构描述见附录 A。(c-d) 常规动力学、初始化时冻结核的动力学以及训练结束时冻结核的动力学下，测试误差与宽度 $h$ 的关系。训练性能由核所刻画。

[第18页，第7段]
让我们考虑模型 $f(w, x)$ 在 $w = w_1$ 附近的一阶近似 $\tilde{f}_{w_1}(w, x)$，

[第18页，第8段]
$$\tilde{f}_{w_1}(w, x) = \nabla_w f(w_1, x) \cdot w.$$  \hspace{1cm} (25)

[第18页，第9段]
例如，$w_1$ 可以是初始化时的值，也可以是另一种动力学结束时的值。然后我们可以保持梯度固定来训练这个线性化模型：

[第18页，第10段]
$$\dot{\tilde{f}}_{w_1}(w) = \nabla_w f(w_1) \cdot \dot{w},$$  \hspace{1cm} (26)

[第18页，第11段]
其中 $\dot{w}$ 取决于梯度下降过程。使用梯度下降，

[第18页，第12段]
$$\dot{\tilde{f}}_{w_1}(w) = -\nabla_w f(w_1) \cdot \frac{1}{n} \sum_{(x, y) \in T} \ell'(\tilde{f}_{w_1}(w, x), y) \nabla_w f(w_1, x)$$  \hspace{1cm} (27)

[第18页，第13段]
通过引入核，我们可以将上述方程改写为

[第18页，第14段]
$$\dot{\tilde{f}}_{w_1}(w) = -\frac{1}{n} \sum_{(x, y) \in T} \ell'(\tilde{f}_{w_1}(w, x), y) \Theta(w_1, x)$$  \hspace{1cm} (28)

[第18页，第15段]
其中 $\Theta$ 是式 (5) 中定义的神经正切核。我们称这些方程为冻结核动力学。

[第18页，第16段]
图 5 中给出的结果表明，网络在训练动力学过程中学习到一个核，并且在惰性训练机制下，当 $\sqrt{h\alpha} \to \infty$ 时，这个学习到的核与冻结核一致。观察核在训练过程中发生变化的另一种方法是绘制所谓冻结核的 Gram 矩阵，即矩阵 $(\Theta(w, x_\mu, x_\nu))_{\mu, \nu \in \text{test set}}$。在图 8 (a-b) 中，我们展示了训练前后评估的神经正切核的 Gram 矩阵，可以清楚地看到存在一种依赖于数据集的涌现结构。

[第19页，第1段]
图 5 中使用的架构是基于 (Zagoruyko and Komodakis, 2016) 的 resnet。我们不使用批归一化，初始化方式与我们的全连接网络相同。描述该架构的代码可在补充材料中获取。

[第19页，第2段]
检验深度网络学习后的性能是否完全封装在其所学到的核中，是一件有趣的事情。我们认为情况确实如此，为了说明这一点，我们按如下步骤进行。在训练过程中的任意时刻 $t$，我们可以按式 (5) 计算瞬时神经正切核 $\Theta(w(t))$；然后，我们使用该瞬时核执行冻结核动力学，并在测试集上评估其性能。在图 8 (c-d) 中，我们绘制了 $\alpha = 1$ 的网络（称为“vanilla”）的测试误差，并将其与冻结核的测试误差进行比较，二者分别在初始化时（$t = 0$）和训练结束时给出。非常显著的是，$\hat{f}_{w(t_2)}$ 达到了 $f$ 的完整性能。

[第19页，第3段]
### B 权重的动力学

[第19页，第4段]
在图 9 中，我们绘制了参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$（左）以及随 $\sqrt{h}\alpha$（右）的重标度演化，表明这些曲线发生坍缩。我们发现：

[第19页，第5段]
$$\frac{\|w - w_0\|}{\|w_0\|} \sim \frac{1}{h\alpha}$$  (29)

[第19页，第6段]
在惰性训练机制下。这可由式 (21) 预期得到，并且该机制下动力学持续时间为 $\mathcal{O}(1)$，二者共同意味着 $\mathcal{O}(h^2)$ 的内部权重以 $\mathcal{O}(1/(h\alpha))$ 的幅度演化。最后

[第19页，第7段]
$$\frac{\|w - w_0\|}{\|w_0\|} \sim \frac{(\sqrt{h}\alpha)^{-b}}{\sqrt{h}}$$  (30)

[第19页，第8段]
在特征训练机制下，其中 $b \approx 0.23$ 与第 6 节提出的 $1/(L+1) \approx 0.17$ 相容。注意分母 $\sqrt{h}$ 也可由第 6 节预期得到，它对应于进入 $\lambda$ 定义中的项 $\|w(t_1) - w(0)\|$。它来自这样一个事实：$\|w(t_1) - w(0)\| \sim \sqrt{h}$，这可由式 (21) 推出，即 $\mathcal{O}(h^2)$ 的内部权重在时间尺度 $t_1$ 上以 $\mathcal{O}(1/\sqrt{h})$ 的幅度演化。

[第19页，第9段]
![图 9：参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$（左）和 $\sqrt{h}\alpha$（右）的相对演化。每个度量均在 10 次初始化上取平均。](image)

[第19页，第10段]
图 9：参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$（左）和 $\sqrt{h}\alpha$（右）的相对演化。每个度量均在 10 次初始化上取平均。

[第20页，第1段]
C 输出函数的动力学

[第20页，第2段]
为了衡量网络 $f$ 输出的幅度，我们如下定义其范数

[第20页，第3段]
$$ \|f(w)\| = \sqrt{\langle f(w, x_\mu)^2 \rangle_{\mu \in \text{test}}} \tag{31} $$

[第20页，第4段]
在第 6 节中我们论证了当 $t \ll t_1 \sim \alpha \sqrt{h}$ 时动力学是线性的。图 10 (a,c,d) 证实，以 $\|f(w_t) - f(w_0)\|$ 为表征的动力学在 $t_1$ 量级的时间尺度上确实是线性的，且与 $\alpha$ 的取值无关（如图 10 (a) 所示），也与 $h$ 的取值无关（如图 10 (c,d) 所示）。

[第20页，第5段]
第 6 节的另一个重要结果是，在线性区结束时，输出增加了约 $\sim \sqrt{h}$ 的相对量。图 10(b) 证实了这一结果，表明在 $t \sim t_1$ 时 $\frac{1}{\sqrt{h}} \|f(w_t)\|$ 与 $h$ 无关。

[第20页，第6段]
这两个事实合在一起意味着：

[第20页，第7段]
$$ \|f(w_t) - f(w_0)\| \sim \frac{t}{t_1} \sqrt{h}, \quad t \ll t_1 \text{ in feature training.} \tag{32} $$

[第20页，第8段]
图 10 (d) 证实了这一预测，图中显示 $\alpha \|f(w_t) - f(w_0)\| \sim t/t_1 (\sqrt{h} \alpha)$，若 $(\sqrt{h} \alpha)$ 保持固定（正如本图的情形），则其必然表现为 $t/t_1$。

[第20页，第9段]
D 预激活的演化

[第20页，第10段]
图 11 显示了初始化时 $\dot{z}$ 的幅度。我们通过应用单步梯度下降的有限差分法对其进行了测量。

[第20页，第11段]
E 浅层网络

[第20页，第12段]
为了验证我们关于量 $\|\Theta - \Theta_0\|$ 和 $\|w - w_0\|$ 对 $\alpha$ 的幂律依赖的启发式预测的深度依赖性，我们用具有 2 个隐藏层（$L = 2$）的全连接网络和 Softplus 重新进行了实验。在表 2 中我们总结了数值上得到的指数，它们与我们的预测相符。


[第20页，第14段]
表 2：对 $\alpha$ 的幂律依赖，指数 $\alpha$ 的测量值与预测值（括号内），其中当 $\alpha \ll 1$ 时 $O \sim \alpha^{-a}$

[第20页，第15段]
F ReLU 激活函数

[第20页，第16段]
图 12 显示了具有 ReLU 激活函数的网络中核随 $\sqrt{h} \alpha$ 的演化。与 Softplus 情形（见图 5 (a)）不同，这里我们观察到存在三个区域，每个区域由不同的幂律表征。斜率为 $-1/2$ 的中间区域在 Softplus 中并不存在，它与以下解释相符。ReLU 函数 $x \mapsto \max(0, x)$ 在 $x = 0$ 处不可微。这意味着 $w \mapsto f(w)$ 不可微。对于有限数据集，$w \mapsto \{f(w, x_\mu)\}_\mu$ 是

[第21页，第1段]
仅在小块区域上可微。正如我们在图 12 中看到的，当 $\alpha$ 足够大时，$w$ 的演化非常小，以至于 $f$ 始终停留在某个可微块内，我们便得到了斜率为 $-1$ 的预测结果。但对于 $\alpha$ 的中间取值，网络改变块区域的次数与 $\alpha^{-1}$ 成正比，并且假设这些块区域变化所诱导的核中的每次变化互不相关，则它们的总和按 $\alpha^{-1/2}$ 缩放。

[第21页，第2段]
### G 梯度流验证

[第21页，第3段]
正如我们在图 13 中看到的，我们对动力学中梯度的相对差异所施加的约束确保了当该约束除以 100 时，输出的相对差异小于 $10^{-3}$。我们还看到，当该约束除以 100 时，收敛时间大约翻倍。

[第21页，第4段]
### H 懒惰训练机制下的方差与数据集规模

[第21页，第5段]
在图 14 中，方差被展示为宽度的函数，对应不同的数据集规模 $n$。(i) 我们看到，当 $n$ 足够小时，方差达到 $h^{-1}$ 的渐近行为。(ii) 数据还表明，方差随训练集规模按 $\sqrt{n}$ 增长。

[第22页，第1段]
图 11：不同层在 $t = 0$ 时的 $\hat{z}$ 与 $h$ 的关系。每个度量均在 5 个网络上取平均。此处使用的网络具有 $L = 5$ 个隐藏层，并采用 Softplus 激活函数。

[第22页，第2段]
$ 
\text{Var} f(w, x) = \left\langle \left[ f(w_i, x_\mu) - \bar{f}(x_\mu) \right]^2 \right\rangle_{\mu \in \text{test} \atop i \in \text{ensemble}}.
 $

[第22页，第3段]
I $f - f_0$ 与 $f$ 的关系

[第22页，第4段]
图 15 展示了模型 $F(w, x) = \alpha f(w, x)$ 与 $F(w, x) = \alpha (f(w, x) - f(w_0, x))$ 之间的差异。注意，去除初始化时输出函数的值，可以显著提升网络在 $\alpha$ 较大时的性能。对于较小的 $\alpha$，泛化误差相同。

[第22页，第5段]
J 偏置的影响

[第22页，第6段]
在图 16 中，我们通过比较有偏置和无偏置网络的测试误差以及输出函数的方差，检验了在隐藏层中引入偏置的有益性。结果表明，在当前设定下偏置的影响可以忽略不计。实验设置在第 2 节中描述。使用偏置的一个可能原因是，无偏置的 ReLU 网络是齐次函数。这意味着两个对齐的数据 $x_\mu, x_\nu$（即满足 $x_\mu = |\lambda| x_\nu$）不能具有不同的标签。这一问题通常可以因两个原因而被忽略：首先，在实践中数据集是归一化的，因此两个点只有完全相同才算对齐；其次，某些数据集中的图像通常具有恒定像素。例如，在 MNIST 中，每张图像的左上角像素都是黑色的。恒定像素实际上起到了任何隐藏神经元中偏置的作用。

[第23页，第1段]
图12：不同高度下 $\frac{\|e - e_0\|}{\|e_0\|}$ 与 $\sqrt{h\alpha}$ 的关系。每个度量值均为3个网络的平均值。此处使用的网络具有 $L = 5$ 个隐藏层，并采用ReLU激活函数。

[第23页，第2段]
图13：(a) 两个不同 $\epsilon_\nabla$ 值下输出相对差异与 $\sqrt{h\alpha}$ 的关系。(b) 两个不同动量 $\tau$ 下输出相对差异与 $\sqrt{h\alpha}$ 的关系。(c) 两个不同 $\epsilon_\nabla$ 值下计算时间与 $\sqrt{h\alpha}$ 的关系。(d) 两个不同动量 $\tau$ 下计算时间与 $\sqrt{h\alpha}$ 的关系。

[第24页，第1段]
图 14：在懒训练机制（$\sqrt{h}\alpha = 10^6$）下，输出的方差随网络宽度 $h$ 的变化关系，针对不同规模的训练集 $n$。我们认为最终所有曲线都会以斜率 -1 渐近。对于较小的 $n$，该渐近线会更早达到。

[第24页，第2段]
图 15：模型 $\alpha F(w, x) = \alpha(f(w) - f(w_0))$ 与 $\alpha F(w, x) = \alpha f(w, x)$ 之间的比较。实验设置见第 2 节。(a) 对于两种宽度的网络以及两个模型，测试误差（虚线为集成平均）随 $\alpha$ 的变化（在 10 次初始化上取平均）。(b) 网络宽度乘以输出方差随 $\alpha$ 的变化（在 10 次初始化上取平均）。在特征机制下，两个模型表现相似，因为与 $f(w)$ 相比 $f(w_0)$ 可以忽略不计。

[第25页，第1段]
[P1/1]
<center>图16：与图3相同，但带有偏置。(a) 测试误差（单次与集成平均）随 $ \sqrt{h}\alpha $ 的变化，网络宽度为 $ h = 100 $，平均基于20次初始化。(d) 我们绘制了输出函数的方差乘以宽度随 $ \sqrt{h}\alpha $ 的变化，平均基于10次初始化。</center>
