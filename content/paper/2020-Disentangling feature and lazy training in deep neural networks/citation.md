# **一、论文研究方向、所属领域与相关研究课题**

分析对象：

**Disentangling Feature and Lazy Training in Deep Neural Networks**

- **作者**：Mario Geiger、Stefano Spigler、Arthur Jacot、Matthieu Wyart
- **发表年份**：2020（论文于 2019 年首次公开，2020 年版本）
- **论文编号**：arXiv:1906.08034
- **研究领域**：深度学习理论（Deep Learning Theory）
- **核心方向**：Lazy Training（惰性训练）与 Feature Learning（特征学习）的区分及其转换机制。

## **1.1 论文研究方向**

这篇论文研究的是：**随着神经网络宽度增加，神经网络究竟是在学习已有特征空间中的函数，还是在训练过程中主动改变特征表示？**

论文围绕两种具有代表性的无限宽度理论展开：

1. **Neural Tangent Kernel（NTK）理论**

   在网络宽度趋于无穷大时，神经网络的训练过程逐渐表现为线性模型。神经切线核（NTK）在训练过程中近似保持不变，网络主要利用初始化时确定的特征进行学习。这种现象称为 Lazy Training。

2. **Mean-Field（均值场）理论**

   从神经元参数分布的角度研究网络训练。训练过程中神经元参数分布持续演化，网络能够调整内部特征表示。这种现象对应 Feature Learning。

3. **Lazy Training 与 Feature Learning 的转换机制**

论文通过改变网络宽度 $ h $ 和输出缩放参数 $ \alpha $，系统研究两种训练机制之间的转换，并发现其分界与 $ \alpha^*\sim h^{-1/2} $ 有关。

4. **训练动力学与泛化性能**

   研究 NTK 随训练时间的变化、初始化随机性引起的输出波动、网络集成效果，以及不同网络架构和数据集对两种训练模式的影响。

## **1.2 所属研究领域**

| 一级研究领域 | 二级研究方向          | 具体研究内容                 |
| ------------ | --------------------- | ---------------------------- |
| 深度学习理论 | 无限宽神经网络        | 网络宽度趋于无穷时的训练行为 |
| 深度学习理论 | Neural Tangent Kernel | 神经网络的核化与线性化       |
| 深度学习理论 | Mean-Field Theory     | 神经元参数分布及其演化       |
| 机器学习理论 | Feature Learning      | 神经网络内部表示的自适应学习 |
| 机器学习理论 | Lazy Training         | 参数变化与线性化训练机制     |
| 优化理论     | Gradient Descent      | 过参数化网络的优化动力学     |
| 统计学习理论 | Generalization        | 网络宽度、初始化与泛化误差   |
| 深度学习架构 | CNN / FC / ResNet     | 不同架构下特征学习机制的差异 |

## **1.3 相关研究课题**

从论文的理论框架和引用文献来看，可以将相关研究组织为以下八个课题：

1. **无限宽神经网络的理论极限**：研究宽度趋于无穷时，神经网络如何转化为高斯过程或核方法。
2. **NTK 理论及其收敛性**：研究神经切线核的确定性极限、训练收敛和泛化性质。
3. **Mean-Field 神经网络理论**：利用概率分布、偏微分方程和最优输运描述网络训练。
4. **Lazy Training 与 Feature Learning 的理论边界**：研究网络初始化尺度、宽度与特征变化之间的关系。
5. **神经网络表示学习与核演化**：研究训练过程中隐藏层特征和 NTK 的变化。
6. **过参数化网络的优化与损失景观**：研究网络宽度、优化动力学、Jamming Transition 和全局收敛。
7. **宽度、初始化随机性与泛化性能**：研究有限宽度效应、Bias-Variance Tradeoff 和 Ensemble Learning。
8. **架构与数据结构对特征学习的影响**：比较 FC、CNN、ResNet 等网络在不同数据集上的表现。

**论文的核心学术定位：** 它不是单纯证明 NTK 收敛或 Mean-Field 极限，而是试图建立两种理论之间的联系，研究有限宽度神经网络在 Lazy Training 与 Feature Learning 之间的转换。

# **二、全部引文逐条介绍及其与本文的关联**

以下按照原论文 References 部分的排列顺序编号，而不是按照年份重新编号。共整理出 **34 篇引文**，逐条说明研究方向、主要研究内容及其与本文的关系。

论文参考文献位于 PDF 第 15—17 页。对于仅标注 arXiv preprint 的文献，以下保留原论文所列出版信息，不将预印本误写为正式期刊论文。

## **2.1 逐条引文分析**

### **1. Advani & Saxe（2017）**

**发表信息：** *High-dimensional dynamics of generalization error in neural networks*，arXiv preprint。

- 研究方向：高维神经网络的泛化误差动力学。
- 研究内容：研究网络维度、模型复杂度和训练过程对泛化误差的影响。
- 与本文关联：本文研究网络宽度增加时泛化性能如何改善，该文提供了宽度与泛化误差关系的理论背景。特别是本文讨论初始化引起的输出波动随宽度增加而减小，与高维泛化动力学研究密切相关。

### **2. Allen-Zhu、Li & Song（2018）**

**发表信息：** *A Convergence Theory for Deep Learning via Over-parameterization*，arXiv preprint。

- 研究方向：过参数化深度神经网络的收敛理论。
- 研究内容：研究网络宽度足够大时，梯度下降能够优化深度神经网络的条件和理论保证。
- 与本文关联：本文讨论 NTK 极限下神经网络训练可以转化为近似线性动力学，该文提供了过参数化网络梯度下降收敛的理论基础。

### **3. Arora 等（2019）**

**发表信息：** *On Exact Computation with an Infinitely Wide Neural Net*，arXiv preprint。

- 研究方向：无限宽神经网络与核方法。
- 研究内容：研究如何利用无限宽神经网络对应的核结构进行计算。
- 与本文关联：本文将 NTK 作为描述无限宽神经网络训练动力学的核心工具，该文进一步说明无限宽网络可以通过核方法实现计算，支持本文关于神经网络核化的理论背景。

### **4. Baity-Jesi 等（2018）**

**发表信息：** *Comparing Dynamics: Deep Neural Networks versus Glassy Systems*，ICML，Proceedings of Machine Learning Research，第 80 卷。

- 研究方向：深度神经网络动力学与玻璃态物理。
- 研究内容：从统计物理角度比较深度神经网络与玻璃态系统的动力学特征。
- 与本文关联：本文作者团队将统计物理方法用于研究神经网络训练过程。该文为理解神经网络损失景观、训练动力学及复杂优化行为提供了物理学视角。

### **5. Bansal 等（2018）**

**发表信息：** *Minnorm Training: An Algorithm for Training Overcomplete Deep Neural Networks*，arXiv preprint。

- 研究方向：过完备深度神经网络的优化算法。
- 研究内容：研究如何训练参数数量超过数据约束需求的深度神经网络。
- 与本文关联：两篇论文均涉及过参数化神经网络。本文进一步研究在不同宽度和初始化尺度下，过参数化网络究竟表现为 Lazy Training 还是 Feature Learning。

### **6. Chizat & Bach（2018）**

**发表信息：** *On the Global Convergence of Gradient Descent for Over-parameterized Models using Optimal Transport*，NeurIPS 2018。

- 研究方向：最优输运与过参数化模型优化。
- 研究内容：利用最优输运理论研究过参数化模型的梯度下降全局收敛性质。
- 与本文关联：该文为本文 Mean-Field 理论部分提供了重要基础。Mean-Field 方法通过研究神经元参数分布的连续演化描述网络训练过程，与最优输运框架具有紧密联系。

### **7. Chizat & Bach（2019）**

**发表信息：** *A Note on Lazy Training in Supervised Differentiable Programming*，Working Paper / Preprint。

- 研究方向：Lazy Training 理论。
- 研究内容：分析可微模型在特定参数化条件下的惰性训练现象，讨论模型训练过程中参数变化较小、网络行为接近线性化的条件。
- 与本文关联：这是本文最重要的理论基础之一。本文直接采用相关思想，通过参数缩放 $ \alpha $ 控制网络训练的线性化程度，并进一步研究 Lazy Training 和 Feature Learning 的转换。

### **8. Chizat、Oyallon & Bach（2019）**

**发表信息：** *On Lazy Training in Differentiable Programming*，NeurIPS 2019。

- 研究方向：可微编程中的 Lazy Training。
- 研究内容：研究参数化模型在惰性训练条件下的优化动力学和线性化行为。
- 与本文关联：该文与第 7 篇共同构成本文研究 Lazy Training 的理论起点。本文进一步将研究扩展到深层网络，通过数值实验分析不同宽度和缩放参数下的训练机制。

### **9. de G. Matthews 等（2018）**

**发表信息：** *Gaussian Process Behaviour in Wide Deep Neural Networks*，ICLR 2018。

- 研究方向：宽深度神经网络与高斯过程。
- 研究内容：研究深层神经网络在宽度增加时的函数分布，并证明其具有高斯过程行为。
- 与本文关联：本文引言讨论了无限宽网络初始化时的高斯过程极限，该文是这一理论背景的重要参考。它解释了宽网络初始化时函数分布的统计规律。

### **10. Du 等（2019）**

**发表信息：** *Gradient Descent Provably Optimizes Over-parameterized Neural Networks*，ICLR 2019。

- 研究方向：过参数化神经网络的梯度下降收敛。
- 研究内容：从理论上证明特定条件下梯度下降能够有效优化过参数化神经网络。
- 与本文关联：本文在介绍 NTK 极限时指出，网络训练可以在与宽度无关的时间尺度内收敛。该文为这一类过参数化网络收敛结论提供理论支持。

### **11. Dyer & Gur-Ari（2019）**

**发表信息：** *Asymptotics of Wide Networks from Feynman Diagrams*，arXiv preprint。

- 研究方向：宽神经网络的渐近理论与统计物理方法。
- 研究内容：利用费曼图研究宽神经网络的渐近展开和统计结构。
- 与本文关联：本文研究网络宽度趋于无穷时的行为，同时还关注有限宽度引起的波动。该文提供了从渐近展开角度理解宽网络及有限宽度修正的理论工具。

### **12. Geiger 等（2018）**

**发表信息：** *The Jamming Transition as a Paradigm to Understand the Loss Landscape of Deep Neural Networks*，arXiv preprint。

- 研究方向：深度学习中的 Jamming Transition（堵塞转变）。
- 研究内容：利用统计物理中的堵塞转变概念研究神经网络从欠参数化到过参数化时的损失景观变化。
- 与本文关联：两篇论文均研究网络宽度与训练行为之间的关系。该文从损失景观和参数化程度解释网络行为，本文则进一步研究宽度和初始化缩放如何决定 Lazy Training 与 Feature Learning。

### **13. Geiger 等（2019）**

**发表信息：** *Scaling Description of Generalization with Number of Parameters in Deep Learning*，arXiv preprint。

- 研究方向：深度学习泛化性能的尺度规律。
- 研究内容：研究神经网络参数数量与泛化误差之间的尺度关系，并分析初始化带来的随机波动。
- 与本文关联：这是本文研究脉络中非常重要的前期工作。本文进一步研究不同训练机制下输出函数的随机波动，发现其随网络宽度增加而减小，并研究通过 Ensemble Averaging 改善泛化性能。

### **14. Jacot、Gabriel & Hongler（2018）**

**发表信息：** *Neural Tangent Kernel: Convergence and Generalization in Neural Networks*，NeurIPS 2018。

- 研究方向：神经切线核理论。
- 研究内容：提出 Neural Tangent Kernel，研究无限宽神经网络训练过程中 NTK 的确定性极限、收敛性质和泛化能力。
- 与本文关联：这是本文最核心的理论引用之一。本文利用 NTK 描述 Lazy Training，研究训练期间核是否保持不变，并以核的变化作为 Feature Learning 的重要判据。

### **15. Jacot、Gabriel & Hongler（2019）**

**发表信息：** *The Asymptotic Spectrum of the Hessian of DNN Throughout Training*，arXiv preprint。

- 研究方向：深度神经网络 Hessian 谱分析。
- 研究内容：研究神经网络训练过程中 Hessian 矩阵特征值分布及其渐近行为。
- 与本文关联：Hessian 描述损失函数局部几何结构。本文关注不同训练模式下网络参数和函数的演化，该文从二阶优化几何角度补充了对训练动力学的理解。

### **16. Kingma & Ba（2015）**

**发表信息：** *Adam: A Method for Stochastic Optimization*，ICLR 2015。

- 研究方向：深度学习优化算法。
- 研究内容：提出 Adam 优化算法，通过梯度一阶矩和二阶矩估计自适应调整参数更新。
- 与本文关联：本文在扩展实验中使用 Adam 训练卷积神经网络，因此该文属于实验优化算法的直接来源，而不是 Lazy Training 理论的核心依据。

### **17. Lee 等（2018）**

**发表信息：** *Deep Neural Networks as Gaussian Processes*，ICLR 2018。

- 研究方向：深度神经网络与高斯过程。
- 研究内容：研究深度神经网络在无限宽度极限下如何对应高斯过程。
- 与本文关联：本文在引言中介绍宽神经网络初始化时的高斯过程行为，该文提供了这一背景的重要理论依据。

### **18. Lee 等（2019）**

**发表信息：** *Wide Neural Networks of Any Depth Evolve as Linear Models under Gradient Descent*，arXiv preprint。

- 研究方向：无限宽网络的线性化训练。
- 研究内容：研究不同深度的宽神经网络在梯度下降下如何演化为线性模型。
- 与本文关联：该文直接对应本文的 Lazy Training 研究主题。本文在此基础上进一步探讨：有限宽度网络在什么条件下仍然接近线性模型，以及何时开始产生显著的特征学习。

### **19. Mei、Montanari & Nguyen（2018）**

**发表信息：** *A Mean Field View of the Landscape of Two-Layers Neural Networks*，arXiv preprint。

- 研究方向：两层神经网络的 Mean-Field 理论。
- 研究内容：通过均值场方法研究两层神经网络的损失景观及训练过程。
- 与本文关联：本文介绍 Mean-Field 极限时的重要理论来源。其核心思想是利用神经元参数的概率分布，而不是逐个研究神经元参数，从而描述大规模网络的训练行为。

### **20. Mei、Misiakiewicz & Montanari（2019）**

**发表信息：** *Mean-Field Theory of Two-Layers Neural Networks: Dimension-Free Bounds and Kernel Limit*，arXiv preprint。

- 研究方向：Mean-Field 神经网络理论与核极限。
- 研究内容：研究两层网络均值场理论中的维度无关界以及与核方法之间的联系。
- 与本文关联：该文非常重要，因为它同时涉及 Mean-Field 和 Kernel Limit 两种理论框架，有助于理解本文试图建立的两种无限宽网络极限之间的联系。

### **21. Neal 等（2019）**

**发表信息：** *A Modern Take on the Bias-Variance Tradeoff in Neural Networks*，OpenReview manuscript。

- 研究方向：神经网络中的偏差—方差权衡。
- 研究内容：重新研究神经网络的偏差、方差及其对泛化能力的影响。
- 与本文关联：本文重点研究初始化不同导致的输出函数波动，以及网络集成对性能的改善。该文为理解随机初始化、模型方差和泛化之间的关系提供补充。

### **22. Neal（1996）**

**发表信息：** *Bayesian Learning for Neural Networks*，Springer。

- 研究方向：贝叶斯神经网络。
- 研究内容：系统研究贝叶斯方法在神经网络中的应用，并讨论神经网络与高斯过程之间的联系。
- 与本文关联：该书是无限宽神经网络高斯过程理论的重要早期基础。本文在介绍宽网络初始化时的高斯过程行为时引用了这一经典研究。

### **23. Neyshabur 等（2017）**

**发表信息：** *Geometry of Optimization and Implicit Regularization in Deep Learning*，arXiv preprint。

- 研究方向：深度学习优化几何与隐式正则化。
- 研究内容：研究深度学习优化过程中产生的隐式正则化，以及参数空间几何对模型学习行为的影响。
- 与本文关联：本文讨论过参数化网络的泛化能力以及训练机制的影响，该文提供了从优化几何和隐式正则化角度理解这些问题的理论背景。

### **24. Nguyen（2019）**

**发表信息：** *Mean Field Limit of the Learning Dynamics of Multilayer Neural Networks*，arXiv preprint。

- 研究方向：多层神经网络的 Mean-Field 极限。
- 研究内容：研究如何将均值场理论推广到多层神经网络，并利用连续动力学描述网络训练。
- 与本文关联：本文不仅研究单隐藏层网络的均值场思想，还将分析扩展到深层网络。该文为理解多层网络中的 Mean-Field 动力学提供直接理论依据。

### **25. Novak 等（2019）**

**发表信息：** *Bayesian Deep Convolutional Networks with Many Channels Are Gaussian Processes*，ICLR 2019。

- 研究方向：卷积神经网络的高斯过程极限。
- 研究内容：研究具有大量通道的深度卷积网络在极限条件下的高斯过程行为。
- 与本文关联：本文研究不同网络架构下的 Lazy Training 和 Feature Learning，并在实验中使用 CNN。该文提供了理解卷积网络宽度极限行为的理论基础。

### **26. Paccolat 等（2020）**

**发表信息：** *Geometric Compression of Invariant Manifolds in Neural Nets*，2020，原论文未注明期刊或会议。

- 研究方向：神经网络中的不变流形与几何压缩。
- 研究内容：研究神经网络内部表示空间的几何结构，以及不变流形的压缩现象。
- 与本文关联：本文结论部分明确引用该研究，指出在 CNN 上改变训练样本数量时，Feature Learning 在泛化误差方面可能优于 Lazy Training。它进一步拓展了本文关于数据结构、样本数量与训练模式关系的讨论。

### **27. Park 等（2019）**

**发表信息：** *The Effect of Network Width on Stochastic Gradient Descent and Generalization: An Empirical Study*，arXiv preprint。

- 研究方向：网络宽度、随机梯度下降与泛化。
- 研究内容：通过实验研究网络宽度对 SGD 优化和模型泛化能力的影响。
- 与本文关联：两篇论文均以网络宽度作为重要研究变量。本文进一步引入缩放参数 $ \alpha $，将宽度效应与 Lazy Training、Feature Learning 两种训练机制联系起来。

### **28. Rotskoff & Vanden-Eijnden（2018）**

**发表信息：** *Neural Networks as Interacting Particle Systems: Asymptotic Convexity of the Loss Landscape and Universal Scaling of the Approximation Error*，arXiv preprint。

- 研究方向：神经网络的相互作用粒子系统理论。
- 研究内容：将神经元视为相互作用的粒子，研究损失景观的渐近凸性及近似误差的尺度规律。
- 与本文关联：这是本文 Mean-Field 理论的重要基础。Mean-Field 模型可以将大量神经元视为连续分布，研究其整体演化。本文利用这一理论解释 Feature Learning 中特征随训练变化的机制。

### **29. Sirignano & Spiliopoulos（2018）**

**发表信息：** *Mean Field Analysis of Neural Networks*，arXiv preprint。

- 研究方向：神经网络的 Mean-Field 分析。
- 研究内容：利用均值场方法研究神经网络训练过程及神经元参数分布的演化。
- 与本文关联：本文第二页介绍 Mean-Field 极限及其参数分布演化方程时引用了这一方向的研究。它为 Feature Learning 的连续动力学描述提供了理论基础。

### **30. Spigler 等（2018）**

**发表信息：** *A Jamming Transition from Under-to Over-Parametrization Affects Loss Landscape and Generalization*，arXiv preprint。

- 研究方向：参数化程度、Jamming Transition 与泛化。
- 研究内容：研究神经网络从欠参数化进入过参数化时，损失景观和泛化能力如何变化。
- 与本文关联：本文关注网络宽度变化所带来的训练机制转变，该文则从参数化程度和损失景观角度解释神经网络行为。两者构成同一研究团队在网络宽度与泛化问题上的连续研究脉络。

### **31. Williams（1997）**

**发表信息：** *Computing with Infinite Networks*，Advances in Neural Information Processing Systems。

- 研究方向：无限宽神经网络的计算理论。
- 研究内容：研究无限网络的统计性质及其与高斯过程和核方法的联系。
- 与本文关联：这是无限宽神经网络理论的早期基础文献。本文介绍网络宽度趋于无穷时的高斯过程行为时，引用了这一经典研究。

### **32. Xiao、Rasul & Vollgraf（2017）**

**发表信息：** *Fashion-MNIST: A Novel Image Dataset for Benchmarking Machine Learning Algorithms*，arXiv preprint。

- 研究方向：机器学习数据集与图像分类基准。
- 研究内容：提出 Fashion-MNIST 数据集，用于评估机器学习算法在服饰图像分类任务中的表现。
- 与本文关联：本文主要实验使用 Fashion-MNIST 数据集，因此该文是实验数据来源引用，而非直接的 Lazy Training 理论来源。

### **33. Yang（2019）**

**发表信息：** *Scaling Limits of Wide Neural Networks with Weight Sharing: Gaussian Process Behavior, Gradient Independence, and Neural Tangent Kernel Derivation*，arXiv preprint。

- 研究方向：权重共享网络的无限宽极限。
- 研究内容：研究具有权重共享结构的宽神经网络，包括高斯过程行为、梯度独立性及 NTK 的推导。
- 与本文关联：本文研究不仅涉及全连接网络，还涉及卷积网络。该文为理解 CNN 等具有权重共享结构的网络在宽度极限下的行为提供了重要理论支持。

### **34. Zagoruyko & Komodakis（2016）**

**发表信息：** *Wide Residual Networks*，BMVC 2016。

- 研究方向：宽残差神经网络架构。
- 研究内容：提出 Wide Residual Networks，通过增加网络通道宽度改善残差网络的表达能力和性能。
- 与本文关联：本文附录中的冻结 NTK 动力学实验使用了 Wide-ResNet 架构，具体分析网络训练前后 NTK Gram 矩阵的变化。该文是实验架构的直接来源。

# **三、引文研究脉络总结**

将 34 篇引文按照研究主题重新归类，可以看到这篇论文实际上建立在几条相互交叉的研究线上。

**研究主线一：无限宽神经网络与核理论**

1996—2019

Neal (1996) → Williams (1997) → Matthews (2018) → Lee (2018) → Jacot (2018) → Lee (2019) → Yang (2019)

研究重点：高斯过程极限、NTK 推导、网络线性化。

**研究主线二：Mean-Field 与 Feature Learning**

2018—2019

Chizat & Bach (2018) → Rotskoff & Vanden-Eijnden (2018) → Mei et al. (2018) → Sirignano & Spiliopoulos (2018) → Nguyen (2019) → Mei et al. (2019)

研究重点：神经元参数分布、连续动力学、特征演化。

**研究主线三：Lazy Training 理论**

2018—2020

Jacot et al. (2018) → Chizat & Bach (2019) → Chizat et al. (2019) → Geiger et al. (2020)

研究重点：参数变化、线性化近似、冻结核与动态核。

**研究主线四：网络宽度与泛化**

2017—2020

Advani & Saxe (2017) → Geiger et al. (2018, 2019) → Park et al. (2019) → Paccolat et al. (2020)

研究重点：宽度尺度规律、初始化波动、集成学习和泛化性能。

## **四、论文在 Lazy Training 与 Feature Learning 研究中的位置**

这篇论文的重要价值在于将过去相对独立的两个研究方向联系起来。

| 比较维度     | Lazy Training    | Feature Learning           |
| ------------ | ---------------- | -------------------------- |
| 理论基础     | NTK              | Mean-Field                 |
| 参数变化     | 较小             | 相对显著                   |
| 特征变化     | 近似固定         | 随训练演化                 |
| NTK          | 近似冻结         | 随训练变化                 |
| 网络行为     | 近似线性模型     | 非线性特征学习             |
| 关键研究变量 | 宽度、初始化尺度 | 宽度、初始化尺度、训练时间 |

论文进一步发现：

$  \alpha^*\sim\frac{1}{\sqrt h}  $

该尺度刻画了两种训练模式之间的转换区域。

因此，这篇论文可以作为研究以下主题的核心阅读文献：

- NTK 与 Mean-Field 理论的联系；
- Lazy Training 的适用条件及其边界；
- Feature Learning 的形成机制；
- 有限宽度神经网络的非线性训练动力学；
- 神经网络宽度与泛化性能的尺度规律。

## **五、引文表格文件**

**论文全部引文整理.xlsx**

34 篇引文 · 按年份升序 · 两个工作表

已生成

下载 Excel：Disentangling Feature and Lazy Training References⁠

文件包含：

1. **引文信息****_****按年份**：年份、期刊/出版来源、标题、作者，按照年份升序排列。
2. **引文关联分析**：在上述信息基础上，增加每篇文献与目标论文的具体关联分析。

整理依据：上传论文 PDF 第 15—17 页的 References，以及正文中的相关研究讨论。 

2020 - Disentangling feature and lazy training in deep neural networks.pdf

对引文输出年份-期刊-标题-作者的表格文件，按照年份升序