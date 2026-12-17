*(注：在当前论文正文的文本中，各显示公式本身均**未标注独立公式序号** `(1), (2)...`，仅有章节编号与 `Theorem 1`、`Theorem 2` 等定理标号；以下符号表与公式链严格按论文第 2 至第 5 节及定理标号完整列出所有公式，并还原其推导链条。)*

---

### 一、 数学模型符号定义表

#### 1. 网络结构与前向传播（第 2 节）
| 符号 | 数学定义与含义 |
| :--- | :--- |
| $ L $ | 网络总层数，从第 $ 0 $ 层（输入层）到第 $ L $ 层（输出层） |
| $ n_0, \dots, n_L $ | 各层神经元个数（宽度），$ n_0 $ 为输入维度，$ n_L $ 为输出维度 |
| $ \sigma: \mathbb{R} \to \mathbb{R} $ | 逐元素激活函数，假设为 Lipschitz 连续、二阶可微且二阶导数有界（$ \dot{\sigma} $ 表示其导数） |
| $ P $ | 参数空间总维度，$ P = \sum_{\ell=0}^{L-1}(n_\ell + 1)n_{\ell+1} $ |
| $ \theta \in \mathbb{R}^P $ | 网络参数向量，所有分量独立同分布初始化为标准高斯 $ \mathcal{N}(0, 1) $ |
| $ W^{(\ell)}, b^{(\ell)} $ | 第 $ \ell $ 层（$ \ell = 0, \dots, L-1 $）的连接矩阵（$ W^{(\ell)} \in \mathbb{R}^{n_\ell \times n_{\ell+1}} $）与偏置向量（$ b^{(\ell)} \in \mathbb{R}^{n_{\ell+1}} $） |
| $ \beta > 0 $ | 调节偏置项在训练中影响力的标量参数 |
| $ F^{(L)}: \mathbb{R}^P \to \mathcal{F} $ | 神经网络实现函数（realization function），将参数 $ \theta $ 映射为网络函数 $ f_\theta $ |
| $ \tilde{\alpha}^{(\ell)}, \alpha^{(\ell)} $ | 第 $ \ell $ 层的预激活（preactivations）与激活（activations）函数，$ \mathbb{R}^{n_0} \to \mathbb{R}^{n_\ell} $ |
| $ f_\theta(x) $ | 网络输出函数，定义为 $ f_\theta(x) := \tilde{\alpha}^{(L)}(x; \theta) $ |

#### 2. 函数空间与核梯度下降（第 2、3 节）
| 符号 | 数学定义与含义 |
| :--- | :--- |
| $ p^{in} $ | 输入空间 $ \mathbb{R}^{n_0} $ 上的经验分布，在有限数据集 $ x_1, \dots, x_N $ 上为 $ p^{in} = \frac{1}{N}\sum_{i=0}^N \delta_{x_i} $ |
| $ \mathcal{F} $ | 函数空间 $ \{f: \mathbb{R}^{n_0} \to \mathbb{R}^{n_L}\} $ |
| $ \langle f, g \rangle_{p^{in}}, \|\cdot\|_{p^{in}} $ | $ \mathcal{F} $ 上关于 $ p^{in} $ 的双线性型与诱导半范数 |
| $ K(x, x') $ | 多维核函数 $ \mathbb{R}^{n_0} \times \mathbb{R}^{n_0} \to \mathbb{R}^{n_L \times n_L} $，满足对称性 $ K(x, x') = K(x', x)^T $ |
| $ \langle f, g \rangle_K, \|f\|_K $ | 核 $ K $ 在 $ \mathcal{F} $ 上定义的双线性映射与范数 |
| $ \mathcal{F}^* $ | $ \mathcal{F} $ 关于 $ p^{in} $ 的对偶空间，元素形如 $ \mu = \langle d, \cdot \rangle_{p^{in}} $（$ d \in \mathcal{F} $） |
| $ \Phi_K: \mathcal{F}^* \to \mathcal{F} $ | 对偶空间到函数空间的映射，将 $ \mu $ 映为 $ f_\mu = \Phi_K(\mu) $ |
| $ C $ | 仅依赖于 $ f $ 在数据点上取值的代价泛函 |
| $ \partial_f^{in} C|_{f_0}, d|_{f_0} $ | $ C $ 在 $ f_0 $ 处的泛函导数（属于 $ \mathcal{F}^* $）及其在 $ \mathcal{F} $ 中的对偶代表元 |
| $ \nabla_K C|_{f_0} $ | $ C $ 在 $ f_0 $ 处关于核 $ K $ 的核梯度 |

#### 3. 随机线性模型与 NTK（第 3.1、4 节）
| 符号 | 数学定义与含义 |
| :--- | :--- |
| $ f^{(p)}, F^{lin} $ | 第 $ p $ 个独立随机函数及其构成的随机线性参数化 $ F^{lin}: \mathbb{R}^P \to \mathcal{F} $ |
| $ \tilde{K} $ | 随机线性参数化的随机切线核（tangent kernel） |
| $ \Theta^{(L)}(\theta) $ | 神经网络参数为 $ \theta $ 时的神经正切核（NTK） |
| $ \Sigma^{(L)}(x, x') $ | 无限宽极限下初始化时第 $ L $ 层对应的高斯过程协方差核 |
| $ \dot{\Sigma}^{(L+1)}(x, x') $ | 激活函数导数 $ \dot{\sigma} $ 在高斯过程 $ f \sim \mathcal{N}(0, \Sigma^{(L)}) $ 下的协方差期望 |
| $ \Theta_\infty^{(L)}, \text{Id}_{n_L} $ | 无限宽极限下的标量极限 NTK（$ \mathbb{R}^{n_0} \times \mathbb{R}^{n_0} \to \mathbb{R} $）及 $ n_L \times n_L $ 单位阵 |
| $ d_t \in \mathcal{F} $ | 第 4.2 节中的一般训练方向（梯度下降时 $ d_t = -d|_{f_\theta(t)} $） |

#### 4. 最小二乘回归与谱分解（第 5 节）
| 符号 | 数学定义与含义 |
| :--- | :--- |
| $ f^* $ | 最小二乘回归的目标函数 |
| $ \Pi: \mathcal{F} \to \mathcal{F} $ | 核积分线性算子，$ f \mapsto \Phi_K \langle f, \cdot \rangle_{p^{in}} $ |
| $ f^{(i)}, \lambda_i $ | 算子 $ \Pi $ 的第 $ i $ 个特征函数（核主成分）与对应特征值（$ i=1,\dots,Nn_L $） |
| $ \Delta_0 f, \Delta_i f $ | 初始差值 $ f^* - f_0) $ 在 $ \Pi $ 的零空间及各特征子空间上的分量 |
| $ \tilde{K} $（第 5 节） | $ Nn_L \times Nn_L $ 的 Gram 矩阵，$ K_{kk'}(x_i, x_j))_{ik, jk'} $ |
| $ \kappa_{x,k}, y^*, y_0 $ | 长度为 $ Nn_L $ 的核向量、目标值向量与初始输出向量 |

---

### 二、 公式链推导过程（按原文章节与定理标号）

#### 第一步：网络前向传播与函数空间度量（第 2 节）
1. **函数空间半范数**：在经验分布 $ p^{in} = \frac{1}{N}\sum_{i=0}^N \delta_{x_i} $ 下，定义双线性型：
   $ \langle f, g \rangle_{p^{in}} = \mathbb{E}_{x \sim p^{in}}\big[f(x)^T g(x)\big] $
2. **前向递归定义**：从第 $ 0 $ 层到第 $ L $ 层，网络函数 $ f_\theta(x) := \tilde{\alpha}^{(L)}(x; \theta) $ 由以下递归式生成：
   $ \alpha^{(0)}(x; \theta) = x $
   $ \tilde{\alpha}^{(\ell+1)}(x; \theta) = \frac{1}{\sqrt{n_\ell}} W^{(\ell)} \alpha^{(\ell)}(x; \theta) + \beta b^{(\ell)} $
   $ \alpha^{(\ell)}(x; \theta) = \sigma\big(\tilde{\alpha}^{(\ell)}(x; \theta)\big) $

---

#### 第二步：函数空间中的核梯度下降（第 3 节）
1. **核诱导双线性型**：对称核 $ K(x, x') = K(x', x)^T $ 在 $ \mathcal{F} $ 上定义双线性映射：
   $ \langle f, g \rangle_K := \mathbb{E}_{x, x' \sim p^{in}}\big[f(x)^T K(x, x') g(x')\big] $
2. **对偶映射 $ \Phi_K $**：将对偶元素 $ \mu = \langle d, \cdot \rangle_{p^{in}} \in \mathcal{F}^* $ 映射为函数 $ f_\mu = \Phi_K(\mu) \in \mathcal{F} $，其第 $ i $ 个分量为：
   $ f_{\mu, i}(x) = \mu K_{i, \cdot}(x, \cdot) = \langle d, K_{i, \cdot}(x, \cdot) \rangle_{p^{in}} $
3. **泛函导数与核梯度**：将代价 $ C $ 在 $ f_0 $ 处的泛函导数记为 $ \partial_f^{in} C|_{f_0} = \langle d|_{f_0}, \cdot \rangle_{p^{in}} $，定义核梯度 $ \nabla_K C|_{f_0} := \Phi_K(\partial_f^{in} C|_{f_0}) $。结合 $ p^{in} $ 的经验分布形式，展开得核梯度在任意 $ x $ 处的表达式：
   $ \nabla_K C|_{f_0}(x) = \frac{1}{N} \sum_{j=1}^N K(x, x_j) d|_{f_0}(x_j) $
4. **核梯度下降流与代价演化**：若 $ f(t) $ 满足核梯度下降微分方程：
   $ \partial_t f(t) = -\nabla_K C|_{f(t)} $
   则利用 $ \partial_t C|_{f(t)} = \langle d|_{f(t)}, \partial_t f(t) \rangle_{p^{in}} $ 与 $ \Phi_K $ 的定义，可直接推导出代价的衰减速率：
   $ \partial_t C|_{f(t)} = -\langle d|_{f(t)}, \nabla_K C|_{f(t)} \rangle_{p^{in}} = -\|d|_{f(t)}\|_K^2 $

---

#### 第三步：随机线性参数化模型（第 3.1 节）
1. **随机特征采样与线性映射**：独立采样 $ P $ 个满足 $ \mathbb{E}[f_k^{(p)}(x) f_{k'}^{(p)}(x')] = K_{kk'}(x, x') $ 的随机函数 $ f^{(p)} $，构造线性参数化 $ F^{lin}: \mathbb{R}^P \to \mathcal{F} $ 及其偏导数：
   $ \theta \mapsto f_\theta^{lin} = \frac{1}{\sqrt{P}} \sum_{p=1}^P \theta_p f^{(p)}, \qquad \partial_{\theta_p} F^{lin}(\theta) = \frac{1}{\sqrt{P}} f^{(p)} $
2. **参数空间梯度下降**：对复合代价 $ C \circ F^{lin} $ 做梯度下降，由链式法则得参数 ODE：
   $ \partial_t \theta_p(t) = -\partial_{\theta_p}(C \circ F^{lin})(\theta(t)) = -\frac{1}{\sqrt{P}} \partial_f^{in} C|_{f_\theta^{lin}(t)} f^{(p)} = -\frac{1}{\sqrt{P}} \langle d|_{f_\theta^{lin}(t)}, f^{(p)} \rangle_{p^{in}} $
3. **等价的函数空间演化**：将 $ \partial_t \theta_p(t) $ 代入 $ f_\theta^{lin}(t) $ 的时间导数，推导出函数演化方程：
   $ \partial_t f_\theta^{lin}(t) = \frac{1}{\sqrt{P}} \sum_{p=1}^P \partial_t \theta_p(t) f^{(p)} = -\frac{1}{P} \sum_{p=1}^P \langle d|_{f_\theta^{lin}(t)}, f^{(p)} \rangle_{p^{in}} f^{(p)} $
   上式右端恰好等于关于**随机切线核** $ \tilde{K} $ 的负核梯度 $ -\nabla_{\tilde{K}} C $，其中：
   $ \tilde{K} = \sum_{p=1}^P \partial_{\theta_p} F^{lin}(\theta) \otimes \partial_{\theta_p} F^{lin}(\theta) = \frac{1}{P} \sum_{p=1}^P f^{(p)} \otimes f^{(p)}, \qquad \tilde{K}_{ii'}(x, x') = \frac{1}{P} \sum_{p=1}^P f_i^{(p)}(x) f_{i'}^{(p)}(x') $
   当 $ P \to \infty $ 时，由大数定律 $ \tilde{K} \to K $。

---

#### 第四步：神经正切核（NTK）及其无限宽极限（第 4 节）
1. **非线性网络的动力学与 NTK 定义**：将第 3.1 节推广到非线性实现函数 $ F^{(L)} $，梯度下降下网络函数沿负核梯度演化：
   $ \partial_t f_\theta(t) = -\nabla_{\Theta^{(L)}} C|_{f_\theta(t)} $
   其中神经正切核（NTK）定义为：
   $ \Theta^{(L)}(\theta) = \sum_{p=1}^P \partial_{\theta_p} F^{(L)}(\theta) \otimes \partial_{\theta_p} F^{(L)}(\theta) $
2. **初始化高斯过程协方差递归（第 4.1 节）**：在无限宽极限下，初始化网络对应协方差为 $ \Sigma^{(L)} $ 的居中高斯过程，递归式为：
   $ \Sigma^{(1)}(x, x') = \frac{1}{n_0} x^T x' + \beta^2 $
   $ \Sigma^{(L+1)}(x, x') = \mathbb{E}_{f \sim \mathcal{N}(0, \Sigma^{(L)})}\big[\sigma(f(x))\sigma(f(x'))\big] + \beta^2 $
3. **Theorem 1（初始化极限 NTK）**：当 $ n_1, \dots, n_{L-1} \to \infty $ 时，NTK 依概率收敛至确定性极限核：
   $ \Theta^{(L)} \to \Theta_\infty^{(L)} \otimes \text{Id}_{n_L} $
   其中标量核 $ \Theta_\infty^{(L)}: \mathbb{R}^{n_0} \times \mathbb{R}^{n_0} \to \mathbb{R} $ 递归定义为：
   $ \Theta_\infty^{(1)}(x, x') = \Sigma^{(1)}(x, x') $
   $ \Theta_\infty^{(L+1)}(x, x') = \Theta_\infty^{(L)}(x, x') \dot{\Sigma}^{(L+1)}(x, x') + \Sigma^{(L+1)}(x, x') $
   $ \dot{\Sigma}^{(L+1)}(x, x') = \mathbb{E}_{f \sim \mathcal{N}(0, \Sigma^{(L)})}\big[\dot{\sigma}(f(x))\dot{\sigma}(f(x'))\big] $
4. **Theorem 2（训练期间 NTK 不变性，第 4.2 节）**：设参数按一般训练方向 $ d_t \in \mathcal{F} $ 更新：
   $ \partial_t \theta_p(t) = \langle \partial_{\theta_p} F^{(L)}(\theta(t)), d_t \rangle_{p^{in}} $
   若对于给定 $ T $，积分 $ \int_0^T \|d_t\|_{p^{in}} dt $ 在宽度趋于无穷时保持随机有界，则在 $ n_1, \dots, n_{L-1} \to \infty $ 时，对 $ t \in [0, T] $ 一致成立：
   $ \Theta^{(L)}(t) \to \Theta_\infty^{(L)} \otimes \text{Id}_{n_L} $
   由此直接推导出无限宽极限下网络函数的线性微分方程：
   $ \partial_t f_\theta(t) = \Phi_{\Theta_\infty^{(L)} \otimes \text{Id}_{n_L}}\big(\langle d_t, \cdot \rangle_{p^{in}}\big) $

---

#### 第五步：最小二乘回归的显式解与渐近分布（第 5 节）
1. **损失函数与动力学方程**：对于目标函数 $ f^* $，最小二乘回归代价为：
   $ C(f) = \frac{1}{2}\|f - f^*\|_{p^{in}}^2 = \frac{1}{2}\mathbb{E}_{x \sim p^{in}}\big[\|f(x) - f^*(x)\|^2\big] $
   此时训练方向范数 $ \|d(f)\|_{p^{in}} = \|f^* - f\|_{p^{in}} $ 严格递减，满足 Theorem 2 条件。对于一般核 $ K $（特别取 $ K = \Theta_\infty^{(L)} \otimes \text{Id}_{n_L} $），动力学方程为：
   $ \partial_t f_t = \Phi_K\big(\langle f^* - f, \cdot \rangle_{p^{in}}\big) $
2. **算子指数解与有限数据集形式**：引入线性算子 $ \Pi: f \mapsto \Phi_K \langle f, \cdot \rangle_{p^{in}} $，上述线性 ODE 的解为：
   $ f_t = f^* + e^{-t\Pi}(f_0 - f^*), \qquad e^{-t\Pi} = \sum_{k=0}^\infty \frac{(-t)^k}{k!} \Pi^k $
   在大小为 $ N $ 的有限数据集上，算子 $ \Pi $ 的具体形式为：
   $ \Pi(f)_k(x) = \frac{1}{N} \sum_{i=1}^N \sum_{k'=1}^{n_L} f_{k'}(x_i) K_{kk'}(x_i, x) $
3. **谱分解轨迹**：$ \Pi $ 至多有 $ Nn_L $ 个正特征函数 $ f^{(1)}, \dots, f^{(Nn_L)} $（对应特征值 $ \lambda_i $）。将初始差值分解为 $ f^* - f_0) = \Delta_0 f + \Delta_1 f + \dots + \Delta_{Nn_L} f $（其中 $ \Delta_0 f $ 位于 $ \Pi $ 的零空间，$ \Delta_i f \propto f^{(i)} $），代入矩阵指数即得函数演化轨迹：
   $ f_t = f^* + \Delta_0 f + \sum_{i=1}^{Nn_L} e^{-t\lambda_i} \Delta_i f $
4. **$ t \to \infty $ 极限解**：当 $ K $ 在数据上正定（即 $ Nn_L \times Nn_L $ 的 Gram 矩阵 $ \tilde{K} = (K_{kk'}(x_i, x_j))_{ik, jk'} $ 可逆）时，取 $ t \to \infty $ 极限 $ f_\infty = f^* + \Delta_0 f = f_0 - \sum_i \Delta_i f $，可得其第 $ k $ 个分量的显式高斯表达式：
   $ f_{\infty, k}(x) = \kappa_{x,k}^T \tilde{K}^{-1} y^* + \big(f_0(x) - \kappa_{x,k}^T \tilde{K}^{-1} y_0\big) $
   其中 $ Nn_L $ 维向量 $ \kappa_{x,k} $、$ y^* $ 与 $ y_0 $ 分别定义为：
   $ \kappa_{x,k} = \big(K_{kk'}(x, x_i)\big)_{i, k'}, \qquad y^* = \big(f_k^*(x_i)\big)_{i, k}, \qquad y_0 = \big(f_{0,k}(x_i)\big)_{i, k} $

---

🔍 如果你想进一步深挖其中某一步的推导细节（例如从第 2 节前向传播到 `Theorem 1` 中 $ \Theta_\infty^{(L+1)} = \Theta_\infty^{(L)}\dot{\Sigma}^{(L+1)} + \Sigma^{(L+1)} $ 的数学归纳结构），可以随时告诉我。