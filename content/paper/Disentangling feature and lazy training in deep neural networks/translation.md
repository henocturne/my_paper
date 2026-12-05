[第1页，第1段]
深度神经网络中特征训练与惰性训练的解耦

[第1页，第2段]
Mario Geiger, Stefano Spigler, Arthur Jacot 和 Matthieu Wyart

[第1页，第3段]
2020年10月6日

[第1页，第4段]
摘要

[第1页，第5段]
当网络宽度 $h \to \infty$ 时，深度学习的两个不同极限已被推导出来，这取决于最后一层权重如何随 $h$ 缩放。在神经正切核（NTK）极限中，动力学在权重上变为线性，并由一个冻结的核 $\Theta$（即NTK）描述。相比之下，在平均场极限中，动力学可以用与神经元相关的参数分布来表示，该分布遵循一个偏微分方程。在这项工作中，我们考虑深度网络，其中最后一层的权重在初始化时按 $\alpha h^{-1/2}$ 缩放。通过改变 $\alpha$ 和 $h$，我们探究了两个极限之间的交叉。我们观察到了先前确定的“惰性训练”和“特征训练”两种机制。在惰性训练机制中，动力学几乎是线性的，NTK在初始化后几乎不变。特征训练机制将平均场表述作为极限情况包含在内，其特征是核随时间演化，从而学习到一些特征。我们在MNIST、Fashion-MNIST、EMNIST和CIFAR10上进行了数值实验，并考虑了各种架构。我们发现：(i) 两种机制被一个按 $\frac{1}{\sqrt{h}}$ 缩放的 $\alpha^*$ 分隔开。(ii) 网络架构和数据结构在决定哪种机制更好方面起着重要作用：在我们的测试中，全连接网络通常在惰性训练机制中表现更好，而卷积网络则不然。(iii) 在两种机制中，初始条件在学习函数上引起的波动 $\delta F$ 按 $\delta F \sim 1/\sqrt{h}$ 衰减，导致性能随 $h$ 增加而提高。同样的改进也可以通过集成平均几个独立训练的网络在中间宽度下获得。(iv) 在特征训练机制中，我们确定了一个时间尺度 $t_1 \sim \sqrt{h}\alpha$，使得对于 $t \ll t_1$，动力学是线性的。在 $t \sim t_1$ 时，输出已增长了 $\sqrt{h}$ 的量级，并且正切核的变化 $|\Delta\Theta|$ 变得显著。最终，对于ReLU和Softplus激活函数，有 $|\Delta\Theta| \sim (\sqrt{h}\alpha)^{-a}$，其中 $a < 2$ 且随着深度增加 $a \to 2$。我们提供了支持这些发现的标度论证。

[第1页，第6段]
1 引言与相关工作

[第1页，第7段]
深度神经网络在各种任务中都很成功，然而理解它们为何有效仍然是一个挑战。一个令人惊讶的观察是，在已经拟合了所有训练数据的过参数化区域中，它们在监督任务上的性能随着宽度 $h$ 的增加而持续提高（Neyshabur et al., 2017; Bansal et al., 2018; Advani and Saxe, 2017; Spigler et al., 2018）。这一事实强调了在 $h \to \infty$ 极限下描述深度学习的重要性。

[第1页，第8段]
在初始化时，信号通过无限宽度极限下网络的传输已被很好地理解。如果网络权重被初始化为独立同分布的随机变量，均值为零，方差固定为 $h^{-1/2}$ 量级，则输出函数 $f(x)$ 是一个高斯随机过程，其协方差可以计算（Neal, 1996; Williams, 1997; Lee et al., 2018; de G. Matthews et al., 2018; Novak et al., 2019; Yang, 2019）。

[第1页，第9段]
直到最近，关于无限宽网络演化的了解要少得多。结果表明，根据最后一层权重的初始化方式，会出现两个不同的极限。

[第2页，第1段]
平均场极限（Mean Field limit）在文献中被称为“平均场”的神经网络极限行为，已在多项研究中得到探讨，这些研究主要集中于单隐藏层网络（Mei et al., 2018; Rotskoff and Vanden-Eijnden, 2018; Chizat and Bach, 2018; Sirignano and Spiliopoulos, 2018; Mei et al., 2019; Nguyen, 2019）。在此设定下，具有 $h$ 个隐藏神经元且对应输入 $x$ 的网络输出函数为

[第2页，第2段]
$$f(w, x) = \frac{1}{h} \sum_{i=1}^{h} c_i \sigma(a_i \cdot x + b_i),$$  \hspace{1cm} (1)

[第2页，第3段]
其中 $\sigma(\cdot)$ 是非线性激活函数，$w_i = (a_i, b_i, c_i)$ 是与隐藏神经元相关的参数。在初始化时，求和中的各项是独立随机变量。我们可以援引大数定律：对于较大的 $h$，平均值趋于期望值

[第2页，第4段]
$$f(w, x) \to \int \mathrm{d}a \mathrm{d}b \mathrm{d}c \rho(a, b, c) \sigma(a \cdot x + b),$$  \hspace{1cm} (2)

[第2页，第5段]
并且文献中已表明，训练动力学由参数密度 $\rho$ 的微分方程控制：

[第2页，第6段]
$$\partial_t \rho_t = 2 \nabla \cdot (\rho_t \nabla \Psi(a, b, c; \rho_t)),$$  \hspace{1cm} (3)

[第2页，第7段]
$$\Psi(a, b, c; \rho) = V(a, b, c) + \int \mathrm{d}a' \mathrm{d}b' \mathrm{d}c' \rho(a', b', c') U(a, b, c; a', b', c').$$  \hspace{1cm} (4)

[第2页，第8段]
这里 $\nabla$ 是关于 $(a, b, c)$ 的梯度，$U, V$ 是在（Mei et al., 2018）中定义的势函数。这等价于相互作用粒子在外势中的流体动力学（连续）描述。当 $h \to \infty$ 时，网络的性能预期在接近此极限时趋于平稳。

[第2页，第9段]
NTK 极限（NTK limit）当最后一层的权重按 $h^{-1/2}$ 缩放时，可识别出另一种极限，这与平均场设定中使用的 $h^{-1}$ 缩放不同。此极限也适用于深度全连接网络和其他架构。在此极限下，学习动力学得以简化（Jacot et al., 2018; Du et al., 2019; Allen-Zhu et al., 2018; Lee et al., 2019; Arora et al., 2019; Park et al., 2019），并且完全由定义为以下形式的神经正切核（NTK）描述：

[第2页，第10段]
$$\Theta(w, x_1, x_2) = \nabla_w f(w, x_1) \cdot \nabla_w f(w, x_2),$$  \hspace{1cm} (5)

[第2页，第11段]
其中 $x_1, x_2$ 是两个输入，$\nabla_w$ 是关于参数 $w$ 的梯度。核 $\Theta$ 在任意时刻均有定义，并且通常在动力学过程中演化。当 $h \to \infty$ 时，$\Theta(w, x_1, x_2) \to \Theta_\infty(x_1, x_2)$ 在初始化时不变化（因此不依赖于 $w$ 的具体选择）且不随时间演化：核被冻结。动力学保证在与 $h$ 无关的时间内收敛到损失的全局最小值，并且如同通常的核学习，函数仅在由函数 $\Theta_\infty(x_\mu, x)$ 张成的空间中演化，其中 $\{x_\mu, \mu = 1 \ldots n\}$ 是训练集。

[第2页，第12段]
两个不同极限的存在引发了基础和实际问题。首先，哪个极限最能表征实际使用的神经网络，哪个能带来更好的性能？这些问题仍在争论中。在（Chizat and Bach, 2019）中，基于教师-学生数值实验，有人认为 NTK 极限不太可能解释神经网络的成功。然而，最近表明 NTK 极限能够在真实数据集上取得良好性能（Arora et al., 2019）（显著优于替代核方法）。此外，NTK 极限的一些预测与实际使用规模的网络中的观察结果一致（Lee et al., 2019）。其次，有人认为在 NTK 极限中，性能随 $h$ 的惊人提升源于 $h^{-1/2}$ 的波动

[第3页，第1段]
在初始化时，核的波动最终会导致学习函数中出现类似的波动，并降低小宽度网络的性能（Geiger et al., 2019）。这些波动可以通过对不同初始条件独立训练得到的输出函数进行集成平均来消除，从而在接近欠参数化到过参数化（或阻塞）转变 $h^*$ 之前就已经表现出优异的性能，超过该转变点后所有训练数据都能被正确拟合（Geiger et al., 2018）。这一思路在平均场极限下是否仍然成立？

[第3页，第2段]
最后，与 NTK 极限下预激活在训练过程中变化非常微弱不同，在平均场极限下会发生特征训练。这等价于说切核（tangent kernel，总是可以被定义的）随时间演化（Rotskoff and Vanden-Eijnden, 2018; Mei et al., 2019; Chizat and Bach, 2019）。这种演化的特征时间尺度和幅度是什么？

[第3页，第3段]
1.1 我们的贡献

[第3页，第4段]
在本工作中，我们通过经验学习以下形式的模型来回答这些问题：

[第3页，第5段]
$$F(w, x) \equiv \alpha [f(w, x) - f(w_0, x)],$$  (6)

[第3页，第6段]
其中 $f(w, x)$ 是一个深度网络，$w_0$ 是初始化时的网络参数。该模型受（Chizat and Bach, 2019）启发。对于 $\alpha = \mathcal{O}(1)$，它属于 NTK 文献的框架；而对于 $\alpha = \mathcal{O}(h^{-1/2})$，它对应于平均场框架。我们的策略是考虑一个训练快速、简单且在一定程度上理论可处理的特定设置。因此，我们聚焦于具有 Softplus 激活函数和梯度流动力学的全连接（FC）网络。在本文主体部分，我们考虑 Fashion-MNIST 数据集，随后在第 7 节中将研究扩展到其他数据集、架构（包括 CNN）和动力学，以验证我们主张的普遍性和鲁棒性。对于每种设置，我们系统地研究 $\alpha$（在 11 个数量级上变化）和宽度 $h$ 的作用，学习 10 到 20 个网络的集成，以便精确量化由初始化引起的波动幅度以及集成平均的收益。

[第3页，第7段]
我们的主要发现如下：(i) 在 $(\alpha, h)$ 平面中可以识别出两个不同的区域，由 $\alpha^* = \mathcal{O}(h^{-1/2})$ 分隔，在这两个区域中性能和动力学在性质上不同。(ii) 哪个区域获得更低的泛化误差取决于数据结构和网络架构。我们发现全连接架构通常在惰性训练区域表现更好，而在 CIFAR10 上用 ADAM 训练的卷积网络在特征训练区域获得更小的误差。(iii) 网络输出的波动 $\delta F$ 在两个区域中都随宽度以 $\delta F = \mathcal{O}(h^{-1/2})$ 衰减，导致性能随过参数化程度增加而提高。由于波动的性质，通过在中间宽度处对多个独立训练的网络进行集成平均也可以获得类似的改进。(iv) 在特征训练区域存在一个特征时间尺度 $t_1 \sim \sqrt{h}\alpha$，使得对于 $t \ll t_1$ 动力学是线性的。在 $t \sim t_1$ 时，输出增长 $\sqrt{h}$ 倍，切核 $|\Delta\Theta|$ 显著变化，不再能被近似视为常数。最终，对于 ReLU 和 Softplus 激活函数，有 $|\Delta\Theta| \sim (\sqrt{h}\alpha)^{-a}$，其中 $a < 2$ 且 $a \to 2$ 随深度增长。我们提供了支持这些发现的标度论证。

[第3页，第8段]
我们工作的意义既在于实践层面（就哪些参数和架构能带来性能提升而言），也在于概念层面（量化特征训练的动力学并为这些观察提供非正式的解釋）。更一般地说，它表明未来深度学习的实证研究将受益于刻画其所运行的区域，因为这很可能影响他们的结果。

[第3页，第9段]
本文使用的代码可在 https://github.com/mariogeiger/feature-lazy/tree/article 在线获取。

[第4页，第1段]
1.2 相关工作

[第4页，第2段]
我们的工作与 (Chizat and Bach, 2019) 以及与我们同时出现的 (Chizat et al., 2019) 最为相关。区分惰性训练（lazy training）和特征学习（feature learning）两种机制的尺度 $\alpha \gg h^{-1/2}$ 在单隐藏层情形下得到了论证，这与我们同样适用于深度网络的发现一致。作者进一步提出特征学习机制应当优于惰性训练，正如他们在两种不同设置中观察到的：i) 在全连接单隐藏层网络上使用教师网络生成的数据进行训练；ii) 在 CIFAR10 上使用交叉熵损失训练 VGG-11 深度网络。两种设置均在远离惰性训练机制时获得了更小的泛化误差。我们的实证分析在数据集和所研究的可观测量方面都更为广泛。它给出了不同的观点，因为对于真实数据，我们发现对于全连接网络，惰性训练往往优于特征学习。

[第4页，第3段]
2 符号与设置

[第4页，第4段]
以下设置用于本文中所有实证结果，除非第 7 节中呈现的结果，我们在那里探索了不同的设置。

[第4页，第5段]
我们考虑具有 $L$ 个隐藏层、执行二分类任务的深度网络。我们用 $w$ 表示参数（或权重）集合，用 $f(w, x)$ 表示由 $w$ 参数化的网络对应于输入模式 $x$ 的输出。训练数据集为 $\mathcal{T} = \{(x_\mu, y_\mu), \mu = 1, \ldots, n\}$，其中 $y_\mu = \pm 1$ 是与模式 $x_\mu$ 相关联的标签，$n$ 是训练数据的数量。在下文中，$\hat{a}$ 是我们用来表示变量 $a$ 在训练期间的时间导数的记号。

[第4页，第6段]
**参数 $\alpha$：** 我们不是直接训练网络 $f(w, x)$，而是训练 $F(w, x) = \alpha(f(w, x) - f(w_0, x))$，即我们使用该量作为预测器并相应地训练权重 $w$。这里 $w_0$ 是网络在初始化时的参数。在过参数化（over-parametrized）机制下，这种函数形式确保当 $\alpha \to \infty$ 时，我们进入所谓的惰性训练机制，其中权重的变化很小。确实，为了获得零损失，$\alpha(f(w, x) - f(w_0, x))$ 必须为 $\mathcal{O}(1)$，因此 $1 \sim \alpha(f(w, x) - f(w_0, x)) \sim \alpha \nabla_w f(w_0, x) \cdot dw$。对于大的 $\alpha$，$|f(w, x) - f(w_0, x)|$ 很小：因此动力学可以被视为线性的 (Chizat and Bach, 2019)，其中 $f(w, x) - f(w_0, x) \approx \nabla_w f(w_0, x) \cdot (w - w_0)$。由于 $f(w_0, x)$ 的梯度不随 $\alpha$ 缩放，这意味着 $\|dw\| \equiv \|w - w_0\| \sim \alpha^{-1}$。

[第4页，第7段]
学习通过最小化损失函数来实现

[第4页，第8段]
$$\mathcal{L}(w) = \frac{1}{\alpha^2 n} \sum_{(x, y) \in \mathcal{T}} \ell(\alpha(f(w, x) - f(w_0, x)), y), \tag{7}$$

[第4页，第9段]
其中 $\ell$ 是每个模式的损失，$\mathcal{T}$ 是训练集，$n = |\mathcal{T}|$。前置因子 $\alpha^{-2}$ 确保收敛时间不依赖于 $\alpha$（当 $\alpha \to \infty$ 时），因为对于该选择我们有 $\alpha \hat{f}(w_0) = \mathcal{O}(\alpha^0)$（即对于大的 $\alpha$ 不随 $\alpha$ 缩放）。

[第4页，第10段]
注意，如果我们直接训练 $\alpha f(w, x)$ 而不减去其在初始化时的值，对于 $\alpha$ 为 1 阶或更小的情况，我们预计与当前设置没有差异。这一说法在附录 I 中得到了数值验证。然而对于 $\alpha \gg 1$，我们通过实验发现学习动力学不收敛。

[第4页，第11段]
**动力学** 由于我们的目标是在实证方法和理论方法之间建立联系，我们关注服从简单微分方程的连续动力学的离散版本。最简单的是普通梯度下降（vanilla gradient descent），其形式为 $\dot{w} = -\nabla_w \mathcal{L}$，不依赖于任何超参数。该动力学是

[第5页，第1段]
以离散形式运行，时间步长在每一步自适应调整，以确保

[第5页，第2段]
$ 
\alpha \max_{x \in T} |f(w_i, x) - f(w_{i+1}, x)| < 0.1, \tag{8}
 $

[第5页，第3段]
$ 
\frac{\|\nabla_w \mathcal{L}_i - \nabla_w \mathcal{L}_{i+1}\|^2}{\|\nabla_w \mathcal{L}_i\| \|\nabla_w \mathcal{L}_{i+1}\|} < \epsilon_{\nabla} = 10^{-4}. \tag{9}
 $

[第5页，第4段]
在附录G中，我们验证了对于 $ \epsilon_{\nabla} \leq 10^{-4} $，我们的结果与 $ \epsilon_{\nabla} $ 无关。

[第5页，第5段]
**激活函数** Softplus激活函数定义为 $ sp_{\beta}(x) = \frac{1}{\beta} \ln(1 + e^{\beta x}) $。参数 $ \beta $ 越大，Softplus越尖锐，当 $ \beta \to \infty $ 时它趋向于ReLU激活函数。在我们的实验中，我们取 $ \beta = 5 $。为了在初始化时使预激活具有单位方差，我们还将Softplus乘以一个前置因子 $ a \approx 1.404 $。我们在所有隐藏神经元上使用的激活函数为

[第5页，第6段]
$ 
\sigma(x) = a \cdot sp_{\beta=5}(x) \tag{10}
 $

[第5页，第7段]
非平滑激活函数（如ReLU）可能引入额外现象；例如，我们在附录F中量化了其对神经正切核演化的影响。

[第5页，第8段]
**损失函数** 对于每个模式的损失 $ \ell(f, y) $，我们使用软铰链损失 $ \ell(f, y) = sp_{\beta}(1 - fy) $，其中 $ sp_{\beta} $ 同样是Softplus函数。该函数是铰链损失的平滑版本，当 $ \beta \to \infty $ 时趋向于铰链损失。我们取 $ \beta = 20 $ 作为平滑性与类似铰链损失之间的折中，见图1。结束学习动力学的停止准则在所有模式都以足够裕度被分类时满足，即当对于所有 $ \mu = 1, \ldots, n $，有 $ \alpha [f(w, x_\mu) - f(w_0, x_\mu)] y_\mu > 1 $。请记住，该准则仅在过参数化阶段有意义（如下文所述），此时网络能够拟合所有训练集（Spigler et al., 2018）。铰链损失在先进架构中产生与常用交叉熵基本相同的性能，但导致在此考虑的过参数化区域中动力学在有限时间内停止，从而无需引入任意的时间截断（Spigler et al., 2018）。

[第5页，第9段]
**架构** 我们使用基于（Jacot et al., 2018）的恒定宽度全连接架构。给定输入模式 $ x \in \mathbb{R}^d $，我们用 $ \tilde{z}^\ell $ 表示每个隐藏层的预激活向量，用 $ z^\ell $ 表示相应的激活。信号通过网络流动可以迭代地写为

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
矩阵 $ W^\ell $ 包含第 $ \ell $ 个隐藏层的参数，所有这些矩阵的（向量化）集合之前记为 $ w $。网络的宽度和深度分别为 $ h $ 和 $ L $；在我们的模拟中，我们改变 $ h $，但大多保持深度 $ L = 3 $ 不变。输入模式位于 $ d $ 维空间中。

[第6页，第1段]
图2展示了架构并解释了我们的符号表示。为了在初始化时使预激活值达到$O(1)$量级，所有权重均初始化为标准高斯随机变量，$W_{ij}^\ell \sim \mathcal{N}(0,1)$。注意此处没有偏置项，我们在附录J中对此进行讨论。

[第6页，第2段]
![图2：具有$L = 3$个隐藏层的全连接架构。](image)

[第6页，第3段]
**数据集** 我们训练网络对来自Fashion-MNIST数据库（Xiao et al., 2017）的$28 \times 28$灰度服装图像进行分类。为简单起见，我们将原始的10个类别分为两组，执行二分类任务。对于$(x, y) \in \mathcal{T}$，有$x \in \mathbb{R}^{28 \times 28}$（$d = 784$）且$y = \pm 1$。输入在球面上归一化，$\sum_i x_i^2 = d$，使得每个分量$x_i$具有单位方差。我们从每个类别中取1000张图像（共10000张）构成训练集，从每个类别中取5000张图像（共50000张）构成测试集。训练集比通常更小（10000而非50000），以缩短训练时间。

[第6页，第4段]
### 3 根据性能区分特征训练与惰性训练

[第6页，第5段]
为了论证深度神经网络中存在两种不同的机制，我们在$(\alpha, h)$平面上评估它们的性能。我们如何变化参数来探测该平面如图3$(a)$所示。我们考虑了在固定$h$下变化$\alpha$得到的图（图3$(c,d)$），以及在固定$\sqrt{h}\alpha$下得到的图（图3$(b)$）。

[第6页，第6段]
图3$(b)$展示了测试误差作为宽度$h$的函数，对应不同的$\sqrt{h}\alpha$值。对于较大的$h$，我们观察到随着$\sqrt{h}\alpha$的增大，性能也随之提升，直至收敛到一条极限曲线（在图中对应$\sqrt{h}\alpha \geq 10^3$的情况）。该极限曲线与在初始化时冻结NTK（神经正切核）所得到的测试误差一致（该情况下动力学的描述见附录A），由黑色实线表示。参照（Chizat and Bach, 2019），我们将这种极限行为称为惰性训练（lazy training）。

[第6页，第7段]
存在一个$\alpha$值，使得我们离开惰性训练机制，进入我们称之为特征训练（feature training）的非线性机制。为了识别这一机制，在图3$(c)$中我们展示了测试误差作为$\alpha$的函数（对应多个宽度$h$），并在图3$(d)$中展示了重缩放的测试误差（使其取值在0到1之间）作为$\sqrt{h}\alpha$的函数。曲线发生坍缩，这支持了在$(\alpha, h)$平面中两种机制之间的边界位于尺度$\alpha^* = O(h^{-1/2})$处。这正是平均场（Mean Field）中所使用的标度。

[第7页，第1段]
图3：(a) 我们所探究参数的示意图：要么固定$\alpha \sqrt{h}$，要么保持宽度$h$不变并改变$\alpha$。同时标出了懒惰训练与特征训练机制之间的交叉点位置。(b) 测试误差与网络宽度$h$的关系，针对图例中所示不同$\sqrt{h}\alpha$值。黑色实线为初始化时冻结NTK的测试误差，当$\alpha \sqrt{h} \to \infty$时恢复该极限。(c) 测试误差与$\alpha$的关系，针对不同宽度$h$（对20次初始化取平均）。(d) 与(c)相同的数据：对测试误差进行任意仿射变换$(ax + b)$后，曲线在绘制为$\sqrt{h}\alpha$的函数时重合。

[第7页，第2段]
4 输出函数的波动与集成平均的效果

[第7页，第3段]
如图3所示，性能随$h$增加而提升：增加更多可训练参数带来更好的可预测性，且深度网络不会过拟合。这一令人惊讶的行为与初始条件引起的输出函数波动有关，观察到波动随$h$增加而减小(Neal et al., 2019; Geiger et al., 2019)。为了量化两种机制下的波动，我们从不同初始条件出发训练一个由20个相同函数$F(w_i, x) = \alpha [f(w_i, x) - f(w_{i,0}, x)]$组成的集成，然后测量集成平均$\bar{F}(x)$：

[第7页，第4段]
$$\bar{F}(x) \equiv \frac{\alpha}{20} \sum_{i=1}^{20} (f(w_i, x) - f(w_{i,0}, x))$$  (15)

[第7页，第5段]
网络的单个训练实现围绕集成平均$\bar{F}(x)$波动，因此

[第7页，第6段]
1在我们的用语中，NTK极限和平均场极限分别对应于$h \to \infty$极限下的懒惰训练和特征训练机制。

[第8页，第1段]
图4：(a) 网络输出的方差 $  v.s.  $ 其宽度 $  h  $，针对不同的 $  \sqrt{h\alpha}  $ 值。在两种机制下，方差均按 $  \text{Var}[\alpha(f - f_0)] \sim h^{-1}  $ 缩放（每个点20次初始化）。仅对于此面板(a)，数据集大小被缩减至 $  10^3  $，因为 $  10^4  $ 需要更高的 $  h  $ 才能观察到渐近行为。关于数据集大小依赖性的分析见附录H。(b) 网络输出的方差乘以其宽度 $  v.s. \sqrt{h\alpha}  $，针对不同的网络宽度。在懒惰训练机制下，需要更大的 $  h  $（或更小的 $  n  $）才能观察到曲线的重叠。(c) 测试误差和集成平均测试误差 $  v.s. \sqrt{h\alpha}  $，针对多个宽度 $  h  $（每个点20次初始化）。(d) 在固定 $  \sqrt{h\alpha}  $ 值下，测试误差和集成平均测试误差 $  v.s. h  $（每个点20次初始化）。一旦进行集成平均，懒惰训练的表现优于特征训练。

[第8页，第2段]
$  \delta F(w, x) \equiv F(w, x) - \bar{F}(x)  $ 是一个随机函数，其波动通过方差来量化：

[第8页，第3段]
$  \text{Var} F(w, x) = \left\langle [F(w_i, x_\mu) - \bar{F}(x_\mu)]^2 \right\rangle_{\mu \in \text{test}, i \in \text{ensemble}},  $ (16)

[第8页，第4段]
其中平均值既对20个输出函数取平均，也对测试集中的所有点 $  x_\mu  $ 取平均。其他范数也可用于量化此方差，均给出相同的结果。在图4(a-b)中，我们分别在特征训练或懒惰训练机制下计算这些波动。在两种情况下，我们都发现相同的随网络宽度的衰减：

[第8页，第5段]
$  \text{Var} \alpha [f(w, x) - f(w_0, x)] \sim h^{-1}.  $ (17)

[第8页，第6段]
在特征训练机制下，这一观察与(Rotskoff and Vanden-Eijnden, 2018)的预测（针对执行回归的单隐藏层获得）一致。由于 $  \delta F  $ 是一个期望值为零、方差有限 $  \text{Var} F \sim h^{-1}  $ 的随机函数，我们将写作 $  \delta F \sim h^{-1/2}  $。

[第9页，第1段]
在图4(b)中，在惰性训练机制下，曲线并不重叠。这是一种预渐近效应。在附录H中，我们展示了对于较小的数据集规模，可以达到渐近幂律。

[第9页，第2段]
(Geiger et al., 2019) 中指出，在惰性训练机制下，这种标度关系仅仅源于初始化时 NTK 的涨落，其涨落幅度为 $\|\delta\Theta\| \sim 1/\sqrt{h}$，并导致 $\delta F$ 中类似的涨落。这些涨落被认为会导致测试误差渐近地以 $1/h$ 的速度下降，这与观察结果一致。有趣的是，在特征训练机制下，涨落也遵循相同的标度关系，这大概反映了当公式(1)被替换为积分时，由中心极限定理 (CLT) 所预期的近似。

[第9页，第3段]
由于这些涨落，对输出函数进行集成平均可以在两种机制下都带来性能提升，如图4(c-d)所示。我们注意到：

[第9页，第4段]
(i) 在每种机制下，集成平均的测试误差基本上与 $h$ 无关。这意味着性能随 $h$ 的变化仅仅是此处所考虑的过参数化情况下涨落减小的结果（如下文所示，在这些运行中我们总是拟合所有训练数据）。这也支持了我们观察到的集成平均性能的平台值对应于单个网络在 $h \to \infty$ 极限下的性能。

[第9页，第5段]
(ii) 有趣的是，(Geiger et al., 2019) 报告称，对于固定的 $\alpha$，集成平均的最小测试误差在某个超过 $h^*$ 的有限 $h_{\text{min}}$ 处获得，这意味着超过 $h_{\text{min}}$ 后，性能随着 $h$ 的增长而下降。这现在可以简单地解释：在固定 $\alpha$ 的情况下，随着 $h$ 的增加，训练从特征训练转变为惰性训练，因为 $\sqrt{h\alpha}$ 也增加，并且最终必须变得远大于1，从而导致性能的变化。

[第9页，第6段]
(iii) 对于较小的 $\sqrt{h\alpha}$ 值（小于 $10^{-4}$），方差会急剧增大。我们将此机制的研究留待未来的工作。由于我们观察到对于这些 $\sqrt{h\alpha}$ 值，测试误差也大大增加，因此这种机制不太令人感兴趣。

[第9页，第7段]
5 两种机制下的训练动力学不同

[第9页，第8段]
网络能够在特征训练机制下学习特征，而在惰性训练机制下则不能，因为 NTK 是冻结的。为了量化特征训练，我们测量训练结束时核的总相对变化：$\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\|$，其中核的范数定义为 $\|\Theta(w)\|^2 = \sum_{\mu, \nu \in \text{test set}} \Theta(w, x_\mu, x_\nu)^2$。该量在图5(a, 左)中针对几个宽度 $h$ 相对于 $\alpha$ 绘制，并在图5(a, 右)中相对于 $\sqrt{h\alpha}$ 绘制。曲线坍缩的事实表明 $\alpha\sqrt{h}$ 是控制特征训练的参数。特别地，交叉点 $\alpha^* \sim h^{-1/2}$ 恰好对应于核的变化量级与初始化时核的范数相当的点。此外，在特征训练机制下我们发现：

[第9页，第9段]
$$\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim (\sqrt{h\alpha})^{-a},$$  (18)

[第9页，第10段]
其指数 $a \approx 1.3$。相比之下，在惰性训练机制下 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim 1/(\sqrt{h\alpha})$，这与关于 $h$ 依赖性的预期相符 (Jacot et al., 2019; Geiger et al., 2019; Lee et al., 2019)。在附录F中，我们展示了对于像 ReLU 这样的非光滑激活函数，存在第三个中间机制，其中 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\| \sim \alpha^{-1/2}$。

[第9页，第11段]
在附录A中，我们在图8展示了核（由其 Gram 矩阵表示）演化的一个例子。我们还提出了一个有趣的发现：一旦网络训练完成，使用最终获得的 NTK 执行核学习基本上会导致相同的泛化误差。

[第9页，第12段]
我们最后研究了学习的时间演化，已知其特征由几个时间尺度来表征 (Baity-Jesi et al., 2018)。重新标度的损失 $\alpha^2\mathcal{L}$ 显示在图5(b)中。正如预期的那样 (Jacot et al., 2018; Chizat and Bach, 2019)，在惰性训练机制下，$\alpha^2\mathcal{L}(t)$ 既不依赖于 $\alpha$ 也不依赖于 $h$。然而，在特征训练中情况并非如此。我们将 $t_{\mathcal{L}/2}$ 定义为损失减半所需的时间。我们的关键发现，在图5(b)中可见，是在特征训练机制下学习曲线非常陡峭，并且当我们将

[第10页，第1段]
图5：(a) 核 $\|\Theta(w) - \Theta(w_0)\|/\|\Theta(w_0)\|$ 相对于 $\alpha$（左）和 $\sqrt{h}\alpha$（右）的相对演化。(b) 重新缩放的损失 $\alpha^2\mathcal{L}$ 相对于 $t$（左）和 $t/\sqrt{h}\alpha$（右），针对三种不同的网络宽度以及由颜色条指示的不同 $\sqrt{h}\alpha$ 值。(c) 损失减半所需的时间（除以 $\sqrt{h}\alpha$）相对于 $\alpha$（左）和 $\sqrt{h}\alpha$（右）。注意在特征训练（feature-training）区域它达到一个平台。对于 (a) 和 (c)，每个点是对10次初始化取平均。

[第10页，第2段]
适当地重新缩放时间轴。图5 (b,c) 表明在特征训练（feature-training）区域：

[第10页，第3段]
$$t_{\mathcal{L}/2} \sim \sqrt{h}\alpha.$$  (19)

[第10页，第4段]
在第6节中我们表明存在一个时间 $t_1$，它标志着动力学保持线性的时间尺度。在特征训练（feature-training）区域，我们解释 $t_{\mathcal{L}/2}$ 对应于 $t_1$，这是由于非线性使得动力学在 $t_1$ 附近快速演化。

[第11页，第1段]
6 关于核动力学与区域边界的论证

[第11页，第2段]
本节提出的论证不具有数学证明的地位。它们为标度关系 $t_1 \sim \alpha \sqrt{h}$ 和 $\alpha^* \sim 1/\sqrt{h}$ 提供了启发式解释，并支持输出函数在动力学变得高度非线性之前以因子 $\sqrt{h}$ 增长。对随后非线性动力学性质的一个简单假设导出了预测 Eq. (18)，其中 $a = 2/(1 + 1/L)$，我们将其视为对观测的良好近似（不一定是精确的）。

[第11页，第3段]
我们的出发点是，对于 NTK 初始化，在 $t = 0$ 时有 $\tilde{z}_\alpha = \mathcal{O}(1)$ 和 $\partial f/\partial \tilde{z}_\alpha = \mathcal{O}(1/\sqrt{h})$，其中 $\tilde{z}_\alpha$ 是隐藏神经元的预激活。第二点可以从最后一个隐藏层开始迭代推导。记 $W^0$ 为连接到输入的权重矩阵，$W^\ell$ 为分别连接 $\ell-1$ 和 $\ell$ 隐藏层中两个隐藏神经元的权重矩阵，$W^L$ 为连接到输出的权重向量。那么使用链式法则和 $\sigma'(\tilde{z}) = \mathcal{O}(1)$ 可以直接证明（另见 (Arora et al., 2019)）：

[第11页，第4段]
$$\frac{\partial f}{\partial W^0} = \mathcal{O}\left(\frac{1}{\sqrt{h}}\right); \quad \frac{\partial f}{\partial W^\ell} = \mathcal{O}\left(\frac{1}{h}\right); \quad \frac{\partial f}{\partial W^L} = \mathcal{O}\left(\frac{1}{\sqrt{h}}\right). \tag{20}$$

[第11页，第5段]
由此我们推断：

[第11页，第6段]
$$\dot{W}^0 = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right); \quad \dot{W}^\ell = \mathcal{O}\left(\frac{1}{h\alpha}\right); \quad \dot{W}^L = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right) \tag{21}$$

[第11页，第7段]
通过使用梯度下降公式（即 $\dot{w} = -\nabla \mathcal{L}$）。

[第11页，第8段]
接下来，我们考虑神经元的预激活如何随时间演化。由导数的复合，可得 $\dot{\tilde{z}}^{\ell+1} = h^{-1/2}(\dot{W}^\ell \tilde{z}^\ell + W^\ell \tilde{z}^\ell)$。从 Eq. (21) 可以清楚地看出 $h^{-1/2}\dot{W}^\ell \tilde{z}^\ell = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right)$。关于乘积 $W^\ell \tilde{z}^\ell$，在大宽度极限下可以证明，通过考虑 $W^\ell$ 和 $\tilde{z}^\ell$ 是独立的，可以正确地估计该乘积 (Dyer and Gur-Ari, 2019)。（这一结果仅仅源于以下事实：一个神经元的预激活的时间导数依赖于其所有 $h$ 个输出权重，因此与其中任何一个都弱相关）。根据中心极限定理，向量 $W^\ell \tilde{z}^\ell$ 因此是 $\sqrt{h}\tilde{z}^\ell$ 阶的。从输入到输出递归进行，我们得到：

[第11页，第9段]
$$\dot{\tilde{z}}^\ell = \mathcal{O}\left(\frac{1}{\sqrt{h}\alpha}\right). \tag{22}$$

[第11页，第10段]
我们在附录 D 中对 Eq. (22) 进行了数值验证。

[第11页，第11段]
从 Eq. (21) 和 Eq. (22) 我们预期：

[第11页，第12段]
$$\forall t \ll t_1 \equiv \alpha \sqrt{h}, \quad W^L(t) - W^L(0) = o(1); \quad \tilde{z}^\ell(t) - \tilde{z}^\ell(0) = o(1) \tag{23}$$

[第11页，第13段]
因此对于 $t \ll t_1$，我们处于惰性训练区域，其中预激活和权重没有时间演化，我们预期核的变化很小（相关讨论见 (Mei et al., 2019)）。由于惰性训练区域找到零损失解并在 $\mathcal{O}(1)$ 时间内停止（见第 2 节），如果 $t_1 = \alpha \sqrt{h} \gg 1$，网络在整个学习过程中保持在该区域。因此 $\alpha^* \sim 1/\sqrt{h}$，正如 (Chizat and Bach, 2019) 中对单层所提出的。

[第11页，第14段]
相反，如果 $\alpha \sqrt{h} \ll 1$，动力学在 $t \sim t_1$ 时尚未停止，此时我们有 $W^L(t_1) - W^L(0) = \mathcal{O}(1)$ 和 $\tilde{z}(t_1) - \tilde{z}(0) = \mathcal{O}(1)$：预激活和最后一层的权重都发生了显著变化，导致 $\nabla_w f$ 和 $\Theta$ 的显著变化。需要注意的是，在 $t \sim t_1$ 时，输出函数的尺度预计会发生变化。事实上，在初始化时，输出函数是在最后一层隐藏神经元上求和得到的 $f(w, x) = \frac{1}{\sqrt{h}} \sum_{i=1}^h W^L\sigma(\tilde{z}^L_i)$，根据应用于 $h$ 个不相关项的中心极限定理，它是 $\mathcal{O}(1)$ 的 (Neal, 1996)。然而，对于 $t \sim t_1$，这种独立性不再成立，

[第12页，第1段]
由于项 $W_t^L \sigma(\hat{z}_t^L)$ 已经演化 $\mathcal{O}(1)$ 以在特定方向上改变函数 $f(w, x)$。因此我们预期这些相关性在 $t \in [0, t_1]$ 内随时间线性增长，并最终在 $t \sim t_1$ 时将输出增加 $\sqrt{h}$ 倍，如附录 C 所证实。注意，这种效应不会出现在网络的中间层，因为根据式 (21)，那里的权重演化要慢得多。

[第12页，第2段]
尽管如此，输出的这种增加不足以在特征训练（feature training）机制的深处找到解，因为 $\alpha[f(w(t_1)) - f(w(0))] \sim \alpha \sqrt{h} \ll 1$。我们提出，对于我们所使用的、在大参数处线性增长的激活函数，$t \approx t_1$ 附近的动力学近似对应于权重沿方向 $\dot{w}(t_1)$ 的膨胀。具体而言，我们定义放大因子 $\lambda(t) = \|w(t) - w(0)\| / \|w(t_1) - w(0)\|$，并为了简单起见假设该放大在 $L + 1$ 层权重中的每一层都相同（我们特别忽略了最后一层和第一层可能表现不同这一事实，如 (Arora et al., 2019) 中所讨论的）。根据定义，$\lambda(t_1) = 1$。在训练结束 $t_2$ 时，对于在大参数处线性增长的激活函数，我们预期有 $\lambda(t_2) \sim [\alpha \sqrt{h}]^{-1/(L+1)}$，以确保 $\alpha[f(w(t_2)) - f(w(0))] = \mathcal{O}(1)$。关于权重的梯度增加了 $\lambda^L$ 倍，导致核的整体膨胀：

[第12页，第3段]
$$\Theta(t_2) - \Theta(0) \sim \Theta(t_2) \sim \lambda^{2L} \sim [\alpha \sqrt{h}]^{-\frac{2}{1+L/T}}$$  \hspace{1cm} (24)

[第12页，第4段]
从而得到 $a = 1.66$，与式 (18) 一致。我们已在 $L = 2$ 的浅层网络上成功验证了这一预测，如附录 E 所示。

[第12页，第5段]
### 7 其他实验

[第12页，第6段]
我们现在验证我们的结论是否适用于其他数据集、架构和学习动力学。特别地，我们考虑在何种情况下特征训练优于惰性训练（lazy training）。表 1 总结了我们的结果。关键观察是，哪种机制效果最好取决于架构和数据。特别地，对于本研究关注的训练集大小 $10^4$（因为它允许在合理时间内研究梯度下降），我们通常发现 FC 在惰性训练机制下表现更好。对于我们研究的 CNN 架构，特征训练往往表现更好。

[第12页，第7段]
**MNIST 和 CIFAR10：** 我们在 MNIST 和 CIFAR10 数据集上训练第 2 节中定义的 FC 网络。CIFAR10 数据集的训练集和测试集包含 $50000 + 10000 \times 32 \times 32$ 张图像，分为 10 个类别。我们将训练集缩减为 10000 张图像并分为 2 个类别（5 个类别合并为 1 个），图像被展平为大小为 1024 的向量。在图 6 中我们展示了结果。该图与我们在 Fashion-MNIST 上看到的情况在定性上相似。


[第13页，第1段]
图6：在MNIST（a-d）和CIFAR10（e-f）上的二分类，采用第2节中提出的设置。(a) MNIST测试误差（单次运行和20个实例的集成平均）与$ \sqrt{h\alpha} $的关系，针对不同宽度$ h $。(b) MNIST测试误差与宽度$ h $的关系，针对不同$ \sqrt{h\alpha} $值。黑线是初始化时冻结NTK的测试误差，即当$ \alpha \to \infty $时恢复的极限。集成平均是在10个实例上计算的。(c) 与(a)相同的数据：在将测试误差重新缩放到(0, 1)范围内后，当针对$ \sqrt{h\alpha} $绘制时曲线重合。(d) 网络宽度乘以输出方差与$ \sqrt{h\alpha} $的关系，针对不同宽度$ h $。此图针对MNIST数据集计算，并在20次初始化上平均。(e) CIFAR10测试误差（单次运行和20个实例的集成平均）与$ \sqrt{h\alpha} $的关系，针对宽度为$ h = 100 $的网络。(f) 网络宽度乘以输出方差与$ \sqrt{h\alpha} $的关系。此图针对CIFAR10数据集计算，并在20次初始化上平均。

[第13页，第2段]
MNIST PCA的前十个主成分：作为数据集，我们考虑将MNIST数据集中的手写数字投影到其前10个主成分上，这些主成分通过主成分分析（PCA）获得。该数据集比原始MNIST更难拟合。使用第2节中定义的FC网络，我们观察到（见图7(a)），单个网络的测试误差以及集成平均的测试误差几乎相同，甚至在特征训练机制下略小于懒惰训练机制，这与在完整MNIST数据集上观察到的情况相反。

[第14页，第1段]
图7：不同设置下的测试误差和集成平均测试误差$v.s. \sqrt{h\alpha}$。(a) MNIST降维至其前10个PCA分量，在宽度为100的FC上训练。(b) CIFAR10在带有hinge损失和ADAM的CNN上训练。(c) 来自EMNIST的字母。(d) Fashion-MNIST上的两种不同深度。

[第14页，第2段]
**EMNIST：** 再次使用第2节中定义的FC网络，我们考虑EMNIST数据集中的手写字母图片。图7(c)显示结果与Fashion-MNIST和MNIST上观察到的相似。这里比较了两种设置，当前设置（在第2节中描述）以及另一种设置，其中损失函数的$\beta = 10$，且$\tau$的值与时间成正比。

[第14页，第3段]
**用于CIFAR 10和Fashion-MNIST的CNN：** 我们训练一个具有4个隐藏层的卷积神经网络（CNN）（带有步长和填充）。它具有$Softplus$激活函数且无偏置。我们以标准高斯分布初始化卷积网络的参数，使得预激活值处于单位量级。我们的架构有4个隐藏层，我们在第一层之前和网络中间使用$/2$的步长。在卷积之后，我们对空间维度取平均，最后一层是一个简单的感知机。代码可在代码库中获取。它被训练用于对CIFAR10数据集（$32 \times 32$图像）的图像进行分类。我们的训练集包含10000张图像，分为2类。学习通过ADAM动力学（Kingma and Ba, 2015）实现。我们观察到，见图7(b)，在特征训练区域中，个体和集成平均性能都更好。对于Fashion-MNIST，最佳性能出现在一个狭窄的中间$\alpha$范围内。

[第14页，第4段]
**深度的影响：** 在图7(d)中，我们比较了不同深度的网络，$L = 3$与$L = 9$。设置在第2节中定义。我们发现增加深度不会定性地改变

[第15页，第1段]
用 $\sqrt{h}\alpha$ 表示的测试误差。定量地说，深度对集成平均性能的影响非常有限，但确实会降低单个网络的性能——这大概表明深度增加了由随机初始化引起的输出函数的波动。

[第15页，第2段]
8 结论

[第15页，第3段]
我们已经证明，随着初始化时的宽度 $h$ 和输出尺度 $\alpha$ 的变化，根据 $\alpha\sqrt{h}$ 的值会出现两种机制。在特征训练（feature-training）机制中，特征被学习（即切核（tangent kernel）在训练过程中演化），而在惰性训练（lazy-training）机制中，动力学由冻结的核控制。我们的主要发现是：(i) 在两种机制中，由初始化引起的波动都随 $h$ 减小，这解释了为什么性能随宽度增加而提高。(ii) 在特征训练中，当 $t \ll t_1 \sim \sqrt{h}\alpha$ 时学习动力学是线性的，此时模型的输出达到 $\sqrt{h}\alpha$ 的量级。如果 $\sqrt{h}\alpha \ll 1$，为了拟合数据，动力学在 $t \sim t_1$ 时进入非线性区域，这会影响核的大小。

[第15页，第4段]
在处理这些数据集时，我们将类别随机分成两组。未来，测试类别在直觉上有意义的二分类（binary classification）性能将会很有趣。我们将这两种学习机制之间的比较集中在一个固定的数据集大小 $p$ 上，其数量级相当但小于完整数据集。在最近的一项工作（Paccolat et al., 2020）中，我们对在 MNIST 上训练的 CNN 随 $p$ 变化进行了比较。在那种情况下，我们发现对于所考虑的所有 $p$，特征学习在泛化误差 $\epsilon$ 方面都优于惰性训练。对于训练曲线 $\epsilon \sim p^{-\beta}$，其中 $\beta_{\text{lazy}} = 1/3$ 且 $\beta_{\text{feature}} = 1/2$，表明特征学习机制随 $p$ 增长在相对意义上比惰性训练改进得更快。

[第15页，第5段]
在实证方面，我们的工作支持深度学习研究（例如关于正则化作用的研究）应该指明其网络运行在哪种机制中，因为这很可能影响其结果。在理论方面，对于两种机制下性能应该有多大差异，目前还缺乏定量理解。我们在第 7 节中展示的结果表明，这取决于数据的结构和网络的架构。回答这一点似乎是最终理解深度学习为何有效的必要条件。

[第15页，第6段]
致谢

[第15页，第7段]
我们感谢 Levent Sagun、Clément Hongler、Franck Gabriel、Giulio Biroli、Stéphane d'Ascoli 的有益讨论。我们感谢 Riccardo Ravasio 和 Jonas Paccolat 的校对。本工作部分得到了西蒙斯基金会（Simons Foundation）资助（#454953 Matthieu Wyart）的支持。M.W. 感谢瑞士国家科学基金会（Swiss National Science Foundation）在 Grant No. 200021-165509 下的支持。

[第15页，第8段]
参考文献

[第15页，第9段]
Madhu S Advani and Andrew M Saxe. High-dimensional dynamics of generalization error in neural networks. arXiv preprint arXiv:1710.03667, 2017.

[第15页，第10段]
Zeyuan Allen-Zhu, Yuanzhi Li, and Zhao Song. A convergence theory for deep learning via over-parameterization. arXiv preprint arXiv:1811.03962, 2018.

[第15页，第11段]
Sanjeev Arora, Simon S Du, Wei Hu, Zhiyuan Li, Ruslan Salakhutdinov, and Ruosong Wang. On exact computation with an infinitely wide neural net. arXiv preprint arXiv:1904.11955, 2019.

[第16页，第1段]
Marco Baity-Jesi, Levent Sagun, Mario Geiger, Stefano Spigler, Gerard Ben Arous, Chiara Cammarota, Yann LeCun, Matthieu Wyart, 和 Giulio Biroli。比较动力学：深度神经网络与玻璃态系统。载于 Jennifer Dy 和 Andreas Krause 编辑，*第35届国际机器学习会议论文集*，*机器学习研究论文集*第80卷，第314–323页，斯德哥尔摩国际会展中心，瑞典斯德哥尔摩，2018年7月10–15日。PMLR。网址 http://proceedings.mlr.press/v80/baity-jesi18a.html。

[第16页，第2段]
Yamini Bansal, Madhu Advani, David D Cox, 和 Andrew M Saxe。最小范数训练：一种训练过完备深度神经网络的算法。*arXiv预印本 arXiv:1806.00730*，2018年。

[第16页，第3段]
Lénaïc Chizat 和 Francis Bach。关于使用最优传输的过参数化模型梯度下降的全局收敛性。载于 *神经信息处理系统进展31*，第3040–3050页。Curran Associates, Inc.，2018年。

[第16页，第4段]
Lenaic Chizat 和 Francis Bach。关于监督可微编程中惰性训练的注记。工作论文或预印本，2019年2月。网址 https://hal.inria.fr/hal-01945578。

[第16页，第5段]
Lenaic Chizat, Edouard Oyallon, 和 Francis Bach。关于可微编程中的惰性训练。载于 *NeurIPS 2019 - 第33届神经信息处理系统会议*，加拿大温哥华，2019年12月。网址 https://hal.inria.fr/hal-01945578。

[第16页，第6段]
Alexander G. de G. Matthews, Jiri Hron, Mark Rowland, Richard E. Turner, 和 Zoubin Ghahramani。宽深度神经网络中的高斯过程行为。载于 *学习表示国际会议*，2018年。网址 https://openreview.net/forum?id=H1-nGgWC-。

[第16页，第7段]
Simon S. Du, Xiyu Zhai, Barnabas Poczos, 和 Aarti Singh。梯度下降可证明地优化过参数化神经网络。载于 *学习表示国际会议*，2019年。网址 https://openreview.net/forum?id=S1ek3i09YQ。

[第16页，第8段]
Ethan Dyer 和 Guy Gur-Ari。从费曼图看宽网络的渐近性。*arXiv预印本 arXiv:1909.11304*，2019年。

[第16页，第9段]
Mario Geiger, Stefano Spigler, Stéphane d’Ascoli, Levent Sagun, Marco Baity-Jesi, Giulio Biroli, 和 Matthieu Wyart。阻塞转变作为理解深度神经网络损失景观的范式。*arXiv预印本 arXiv:1809.09349*，2018年。

[第16页，第10段]
Mario Geiger, Arthur Jacot, Stefano Spigler, Franck Gabriel, Levent Sagun, Stéphane d’Ascoli, Giulio Biroli, Clément Hongler, 和 Matthieu Wyart。深度学习中泛化随参数数量的缩放描述。*arXiv预印本 arXiv:1901.01608*，2019年。

[第16页，第11段]
Arthur Jacot, Franck Gabriel, 和 Clément Hongler。神经正切核：神经网络中的收敛与泛化。载于 *第32届神经信息处理系统国际会议论文集*，NIPS’18，第8580–8589页，美国，2018年。Curran Associates Inc. 网址 http://dl.acm.org/citation.cfm?id=3327757.3327948。

[第16页，第12段]
Arthur Jacot, Franck Gabriel, 和 Clément Hongler。DNN训练过程中Hessian的渐近谱。*arXiv预印本 arXiv:1910.02875*，2019年。

[第16页，第13段]
Diederik P Kingma 和 Jimmy Ba。Adam：一种随机优化方法。*学习表示国际会议*，2015年。

[第16页，第14段]
Jae Hoon Lee, Yasaman Bahri, Roman Novak, Samuel S. Schoenholz, Jeffrey Pennington, 和 Jascha Sohl-Dickstein。深度神经网络作为高斯过程。*ICLR*，2018年。

[第17页，第1段]
Jaehoon Lee, Lechao Xiao, Samuel S Schoenholz, Yasaman Bahri, Jascha Sohl-Dickstein, and Jeffrey Pennington. 任意深度的宽神经网络在梯度下降下演化为线性模型. *arXiv预印本 arXiv:1902.06720*, 2019.

[第17页，第2段]
Song Mei, Andrea Montanari, and Phan-Minh Nguyen. 两层神经网络景观的平均场视角. *arXiv预印本 arXiv:1804.06561*, 2018.

[第17页，第3段]
Song Mei, Theodor Misiakiewicz, and Andrea Montanari. 两层神经网络的平均场理论：无维数界与核极限. *arXiv预印本 arXiv:1902.06015*, 2019.

[第17页，第4段]
Brady Neal, Sarthak Mittal, Aristide Baratin, Vinayak Tantia, Matthew Scicluna, Simon Lacoste-Julien, and Ioannis Mitliagkas. 神经网络中偏差-方差权衡的现代视角. 2019. URL https://openreview.net/forum?id=HkgmzhC5F7.

[第17页，第5段]
Radford M. Neal. *神经网络的贝叶斯学习*. Springer-Verlag New York, Inc., Secaucus, NJ, USA, 1996. ISBN 0387947248.

[第17页，第6段]
Behnam Neyshabur, Ryota Tomioka, Ruslan Salakhutdinov, and Nathan Srebro. 深度学习中优化的几何与隐式正则化. *arXiv预印本 arXiv:1705.03071*, 2017.

[第17页，第7段]
Phan-Minh Nguyen. 多层神经网络学习动力学的平均场极限. *arXiv预印本 arXiv:1902.02880*, 2019.

[第17页，第8段]
Roman Novak, Lechao Xiao, Yasaman Bahri, Jaehoon Lee, Greg Yang, Daniel A. Abolafia, Jeffrey Pennington, and Jascha Sohl-dickstein. 具有多通道的贝叶斯深度卷积网络是高斯过程. In *国际学习表征会议*, 2019. URL https://openreview.net/forum?id=B1g30j0qF7.

[第17页，第9段]
Jonas Paccolat, Leonardo Petrini, Mario Geiger, Kevin Tyloo, and Matthieu Wyart. 神经网络中不变流形的几何压缩, 2020.

[第17页，第10段]
Daniel S Park, Jascha Sohl-Dickstein, Quoc V Le, and Samuel L Smith. 网络宽度对随机梯度下降和泛化的影响：一项实证研究. *arXiv预印本 arXiv:1905.03776*, 2019.

[第17页，第11段]
Grant M Rotskoff and Eric Vanden-Eijnden. 神经网络作为相互作用粒子系统：损失景观的渐近凸性与近似误差的普适缩放. *arXiv预印本 arXiv:1805.00915*, 2018.

[第17页，第12段]
Justin Sirignano and Konstantinos Spiliopoulos. 神经网络的平均场分析. *arXiv预印本 arXiv:1805.01053*, 2018.

[第17页，第13段]
Stefano Spigler, Mario Geiger, Stéphane d’Ascoli, Levent Sagun, Giulio Biroli, and Matthieu Wyart. 从欠参数化到过参数化的阻塞转变影响损失景观与泛化. *arXiv预印本 arXiv:1810.09665*, 2018.

[第17页，第14段]
Christopher KI Williams. 无限网络的计算. In *神经信息处理系统进展*, pages 295–301, 1997.

[第17页，第15段]
Han Xiao, Kashif Rasul, and Roland Vollgraf. Fashion-mnist：一种用于基准测试机器学习算法的新型图像数据集, 2017.

[第17页，第16段]
Greg Yang. 具有权重共享的宽神经网络的缩放极限：高斯过程行为、梯度独立性与神经正切核推导. *arXiv预印本 arXiv:1902.04760*, 2019.

[第17页，第17段]
Sergey Zagoruyko and Nikos Komodakis. 宽残差网络. In *BMVC*, 2016.

[第18页，第1段]
A 冻结的 NTK 动力学

[第18页，第2段]
(a) RESNET

[第18页，第3段]
(b) RESNET

[第18页，第4段]
(c) FC relu

[第18页，第5段]
(d) CNN relu

[第18页，第6段]
图 8：在初始化时 $\Theta(w_0, x_\mu, x_\nu)$ (a) 和训练结束时 $\Theta(w, x_\mu, x_\nu)$ (b) 的测试集 Gram 矩阵，针对在 CIFAR10 的二分类版本上训练的宽残差网络 28x10 架构 (Zagoruyko and Komodakis, 2016)（$L = 25$ 个隐藏层）。索引的前半部分 $\mu = 1 \ldots n/2$ 的标签为 $y = 1$，另一半的标签为 $y = -1$。核在学习过程中以依赖于两个类别的方式膨胀。架构描述见附录 A。(c-d) 测试误差与宽度 $h$ 的关系，分别对应常规动力学、初始化时冻结核的动力学以及训练结束时冻结核的动力学。训练性能由核捕获。

[第18页，第7段]
让我们考虑模型 $f(w, x)$ 在 $w = w_1$ 附近的一阶近似 $\tilde{f}_{w_1}(w, x)$，

[第18页，第8段]
$$\tilde{f}_{w_1}(w, x) = \nabla_w f(w_1, x) \cdot w.$$  \hspace{1cm} (25)

[第18页，第9段]
例如，$w_1$ 可以是初始化时的值，也可以是另一个动力学结束时的值。然后我们可以训练这个线性化模型，保持梯度固定：

[第18页，第10段]
$$\dot{\tilde{f}}_{w_1}(w) = \nabla_w f(w_1) \cdot \dot{w},$$  \hspace{1cm} (26)

[第18页，第11段]
其中 $\dot{w}$ 取决于梯度下降过程。使用梯度下降，

[第18页，第12段]
$$\dot{\tilde{f}}_{w_1}(w) = -\nabla_w f(w_1) \cdot \frac{1}{n} \sum_{(x, y) \in T} \ell'(\tilde{f}_{w_1}(w, x), y) \nabla_w f(w_1, x)$$  \hspace{1cm} (27)

[第18页，第13段]
通过引入核，我们可以将前一个方程重写为

[第18页，第14段]
$$\dot{\tilde{f}}_{w_1}(w) = -\frac{1}{n} \sum_{(x, y) \in T} \ell'(\tilde{f}_{w_1}(w, x), y) \Theta(w_1, x)$$  \hspace{1cm} (28)

[第18页，第15段]
其中 $\Theta$ 是公式 (5) 中定义的神经正切核。我们将这些方程称为冻结核动力学。

[第18页，第16段]
图 5 中呈现的结果表明，网络在训练动力学过程中学习到一个核，并且这个学习到的核在 $\sqrt{h\alpha} \to \infty$ 的惰性训练机制下与冻结核一致。观察核在训练过程中发生变化的另一种方法是绘制所谓的冻结核的 Gram 矩阵，即矩阵 $(\Theta(w, x_\mu, x_\nu))_{\mu, \nu \in \text{test set}}$。在图 8 (a-b) 中，我们展示了训练前后评估的神经正切核的 Gram 矩阵，可以清楚地看到存在依赖于数据集的涌现结构。

[第19页，第1段]
图 5 中使用的架构是基于 (Zagoruyko and Komodakis, 2016) 的 resnet（残差网络）。我们不使用批归一化（batch normalization），初始化方式与我们的全连接网络相同。描述该架构的代码可在补充材料中获取。

[第19页，第2段]
测试深度网络在学习后的性能是否完全封装在其所学到的核（kernel）中，是一件有趣的事情。我们认为情况确实如此，为了证明我们的观点，我们按如下步骤进行。在训练过程中的任意时刻 $t$，我们可以按照式 (5) 计算瞬时神经正切核（neural tangent kernel）$\Theta(w(t))$；然后，我们使用该瞬时核执行冻结核动力学（frozen kernel dynamics），并在测试集上评估其性能。在图 8 (c-d) 中，我们绘制了 $\alpha = 1$ 的网络（称为“vanilla”）的测试误差，并将其与冻结核的测试误差进行比较，两者均在初始化时（$t = 0$）和训练结束时进行。非常显著的是，$\hat{f}_{w(t_2)}$ 达到了 $f$ 的完整性能。

[第19页，第3段]
### B 权重的动力学

[第19页，第4段]
在图 9 中，我们绘制了参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$ 变化（左）和随 $\sqrt{h}\alpha$ 变化（右）的重新缩放演化，表明曲线发生坍缩。我们发现：

[第19页，第5段]
$$\frac{\|w - w_0\|}{\|w_0\|} \sim \frac{1}{h\alpha}$$  \hspace{1cm} (29)

[第19页，第6段]
在惰性训练（lazy-training）机制中。这可以从式 (21) 预期得到，并且该机制中动力学持续 $\mathcal{O}(1)$ 时间，这两者共同意味着 $\mathcal{O}(h^2)$ 的内部权重以 $\mathcal{O}(1/(h\alpha))$ 演化。最后

[第19页，第7段]
$$\frac{\|w - w_0\|}{\|w_0\|} \sim \frac{(\sqrt{h}\alpha)^{-b}}{\sqrt{h}}$$  \hspace{1cm} (30)

[第19页，第8段]
在特征训练（feature-training）机制中，其中 $b \approx 0.23$ 与第 6 节提出的 $1/(L+1) \approx 0.17$ 相符。注意，分母 $\sqrt{h}$ 也可以从第 6 节预期得到，其中它对应于进入 $\lambda$ 定义中的项 $\|w(t_1) - w(0)\|$。这源于 $\|w(t_1) - w(0)\| \sim \sqrt{h}$，这可以从式 (21) 推导得出，即 $\mathcal{O}(h^2)$ 的内部权重在时间尺度 $t_1$ 上以 $\mathcal{O}(1/\sqrt{h})$ 演化。

[第19页，第9段]
![图 9：参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$ 变化（左）和随 $\sqrt{h}\alpha$ 变化（右）的相对演化。每个测量值在 10 次初始化上取平均。](image)

[第19页，第10段]
图 9：参数 $\sqrt{h}\|w - w_0\|/\|w_0\|$ 随 $\alpha$ 变化（左）和随 $\sqrt{h}\alpha$ 变化（右）的相对演化。每个测量值在 10 次初始化上取平均。

[第20页，第1段]
C 输出函数的动力学

[第20页，第2段]
为了衡量网络 $f$ 输出的幅度，我们如下定义其范数

[第20页，第3段]
$$ \|f(w)\| = \sqrt{\langle f(w, x_\mu)^2 \rangle_{\mu \in \text{test}}} \tag{31} $$

[第20页，第4段]
在第6节中我们论证了当 $t \ll t_1 \sim \alpha \sqrt{h}$ 时动力学是线性的。图10 (a,c,d) 证实了以 $\|f(w_t) - f(w_0)\|$ 为表征的动力学在 $t_1$ 量级的时间尺度上确实是线性的，且与 $\alpha$ 的取值无关（如图10 (a) 所示）或与 $h$ 的取值无关（如图10 (c,d) 所示）。

[第20页，第5段]
第6节的另一个重要结果是，在线性区域结束时，输出增加了约 $\sim \sqrt{h}$ 的相对量。这一结果在图10(b) 中得到证实，表明对于 $t \sim t_1$，$\frac{1}{\sqrt{h}} \|f(w_t)\|$ 与 $h$ 无关。

[第20页，第6段]
将这两个事实结合起来意味着：

[第20页，第7段]
$$ \|f(w_t) - f(w_0)\| \sim \frac{t}{t_1} \sqrt{h}, \quad t \ll t_1 \text{ 在特征训练中.} \tag{32} $$

[第20页，第8段]
这一预测在图10 (d) 中得到证实，显示 $\alpha \|f(w_t) - f(w_0)\| \sim t/t_1 (\sqrt{h} \alpha)$，若 $(\sqrt{h} \alpha)$ 保持固定（如图中所示的情况），则其行为必然为 $t/t_1$。

[第20页，第9段]
D 预激活演化

[第20页，第10段]
图11显示了初始化时 $\dot{z}$ 的幅度。我们通过应用单步梯度下降的有限差分法来测量它。

[第20页，第11段]
E 浅层网络

[第20页，第12段]
为了验证我们关于量 $\|\Theta - \Theta_0\|$ 和 $\|w - w_0\|$ 在 $\alpha$ 中的幂律的启发式预测的深度依赖性，我们用具有2个隐藏层（$L = 2$）的全连接网络和Softplus重新运行了实验。在表2中我们总结了数值上发现的指数，它们与我们的预测相符。


[第20页，第14段]
表2：在 $\alpha \ll 1$ 时 $O \sim \alpha^{-a}$ 的指数 $\alpha$ 对 $\alpha$ 的幂律依赖性，测量值与预测值（括号中）

[第20页，第15段]
F ReLU 激活函数

[第20页，第16段]
图12显示了具有ReLU激活函数的网络的核随 $\sqrt{h} \alpha$ 的演化。与Softplus情形（见图5 (a)）不同，这里我们观察到存在三个区域，每个区域具有不同的幂律。斜率为 $-1/2$ 的中间区域在Softplus中不存在，它与以下解释相符。ReLU函数 $x \mapsto \max(0, x)$ 在 $x = 0$ 处不可微。这意味着 $w \mapsto f(w)$ 不可微。对于有限数据集，$w \mapsto \{f(w, x_\mu)\}_\mu$ 是

[第21页，第1段]
仅在小块区域上可微。正如我们在图12中看到的，对于足够大的$\alpha$，$w$的演化非常小，以至于$f$保持在一个可微块内，我们得到预测的斜率$-1$。但对于中等值的$\alpha$，网络变化的块次数与$\alpha^{-1}$成正比，假设由这些块变化引起的核内每次变化不相关，它们的和按$\alpha^{-1/2}$缩放。

[第21页，第2段]
G 梯度流验证

[第21页，第3段]
正如我们在图13中看到的，我们对动力学梯度的相对差异施加的约束确保了当约束除以100时，输出的相对差异小于$10^{-3}$。我们还看到，当约束除以100时，收敛时间大约翻倍。

[第21页，第4段]
H 懒惰训练机制下的方差与数据集大小

[第21页，第5段]
在图14中，方差显示为宽度的函数，针对不同大小的数据集$n$。(i) 我们看到当$n$足够小时，方差达到$h^{-1}$的渐近行为。(ii) 数据还表明，方差随训练集大小按$\sqrt{n}$增长。

[第22页，第1段]
图 11：不同层在 $t = 0$ 时的 $\hat{z}$ 与 $h$ 的关系。每个度量是对 5 个网络取平均。此处使用的网络有 $L = 5$ 个隐藏层，并使用 Softplus 激活函数。

[第22页，第2段]
$ 
\text{Var} f(w, x) = \left\langle \left[ f(w_i, x_\mu) - \bar{f}(x_\mu) \right]^2 \right\rangle_{\mu \in \text{test} \atop i \in \text{ensemble}}.
 $

[第22页，第3段]
I $f - f_0$ 与 $f$ 的关系

[第22页，第4段]
图 15 展示了模型 $F(w, x) = \alpha f(w, x)$ 与 $F(w, x) = \alpha (f(w, x) - f(w_0, x))$ 之间的差异。注意，去除初始化时输出函数的值，可以显著提高网络在 $\alpha$ 较大时的性能。对于较小的 $\alpha$，泛化误差相同。

[第22页，第5段]
J 偏置的影响

[第22页，第6段]
在图 16 中，我们通过比较有偏置和无偏置网络的测试误差以及输出函数的方差，测试了在隐藏层中引入偏置的有用性。结果表明，在当前设置下偏置可以忽略不计。设置在第 2 节中描述。使用偏置的一个可能原因是，没有偏置的 ReLU 网络是齐次函数。这意味着两个对齐的数据 $x_\mu, x_\nu$（即 $x_\mu = |\lambda| x_\nu$）不能有不同的标签。这个问题通常可以因两个原因而被忽略：首先，在实践中数据集是归一化的，因此两个点只有完全相同才算对齐；其次，某些数据集中的图像通常具有恒定像素。例如，在 MNIST 中，每张图片的左上角像素是黑色的。恒定像素在任何隐藏神经元中实际上都起到了偏置的作用。

[第23页，第1段]
图12：不同高度下$\frac{\|e - e_0\|}{\|e_0\|}$与$\sqrt{h\alpha}$的关系。每个度量值均对3个网络取平均。此处使用的网络具有$L = 5$个隐藏层，并采用ReLU激活函数。

[第23页，第2段]
图13：(a) 两种不同$\epsilon_\nabla$值下输出的相对差异与$\sqrt{h\alpha}$的关系。(b) 两种不同动量$\tau$下输出的相对差异与$\sqrt{h\alpha}$的关系。(c) 两种不同$\epsilon_\nabla$值下计算时间与$\sqrt{h\alpha}$的关系。(d) 两种不同动量$\tau$下计算时间与$\sqrt{h\alpha}$的关系。

[第24页，第1段]
图14：在懒训练（lazy-training）机制下（$\sqrt{h}\alpha = 10^6$），输出的方差与网络宽度$h$的关系，针对不同规模的训练集$n$。我们相信最终所有曲线都会以斜率-1渐近。对于较小的$n$，该渐近线会更早达到。

[第24页，第2段]
图15：模型$\alpha F(w, x) = \alpha(f(w) - f(w_0))$与$\alpha F(w, x) = \alpha f(w, x)$之间的比较。设置在第2节中描述。(a) 测试误差（虚线为集成平均）与$\alpha$的关系，针对两种宽度的网络和两个模型。（对10次初始化取平均）(b) 网络宽度乘以输出方差与$\alpha$的关系。（对10次初始化取平均）。在特征（feature）机制下，两个模型表现相似，因为$f(w_0)$与$f(w)$相比可以忽略不计。

[第25页，第1段]
[P1/1]
<center>图 16：与图 3 相同，但带有偏置。(a) 测试误差（单次和集成平均）与 $ \sqrt{h}\alpha $ 的关系，网络宽度为 $ h = 100 $，平均值取自 20 次初始化。(d) 我们绘制输出函数方差乘以宽度与 $ \sqrt{h}\alpha $ 的关系，平均值取自 10 次初始化。</center>
