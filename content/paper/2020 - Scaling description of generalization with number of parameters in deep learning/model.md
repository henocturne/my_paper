### 一、 数学模型符号定义表

| 符号 | 数学定义与含义 |
| :--- | :--- |
| $ P, (x_\mu, y_\mu)_{\mu=1}^P $ | 训练样本总数及样本对，其中输入 $ x_\mu \in \mathbb{R}^{n_{\text{in}}} $，标签 $ y_\mu \in \mathbb{R}^{n_{\text{out}}} $（二分类中 $ y_\mu \in \{\pm 1\} $） |
| $ N, L, h $ | 神经网络总参数量 $ N $、固定隐藏层数 $ L \ge 2 $ 及各隐藏层宽度 $ h $（等宽网络满足 $ N \sim h^2 $） |
| $ \theta \in \mathbb{R}^N $ | 包含网络全部权重与偏置的参数向量 |
| $ \rho, a_\alpha(x), b_\alpha(x) $ | 非线性激活函数 $ \rho: \mathbb{R}\to\mathbb{R} $；神经元 $ \alpha $ 的激活输出 $ a_\alpha(x) = \rho(b_\alpha(x)) $ 及预激活值 $ b_\alpha(x) $ |
| $ v^-(\alpha) $ | 神经元 $ \alpha $ 的前一层中与其相连的 $ h $ 个神经元集合 |
| $ f_N(x; \theta), f_{N,t}(x) $ | 具有 $ N $ 个参数（在训练时间 $ t $）的网络输出函数；二分类中 $ f_N : \mathbb{R}^{n_{\text{in}}} \to \mathbb{R} $ |
| $ \bar{f}_N^n, \bar{f}_N $ | $ n $ 次独立随机初始化训练所得输出的集成平均 $ \bar{f}_N^n $，及其 $ n \to \infty $ 期望极限 $ \bar{f}_N = \lim_{n \to \infty} \bar{f}_N^n $ |
| $ \delta f_N $ | 单次运行输出相对于期望输出的随机涨落，$ \delta f_N = f_N - \bar{f}_N $ |
| $ \|f\|_\mu^2 $ | 关于 $ \mathbb{R}^{n_{\text{in}}} $ 上测度 $ \mu $ 的函数 $ L^2 $ 范数平方，$ \|f\|_\mu^2 = \int d\mu(x) f(x)^2 $ |
| $ \langle \cdot \rangle $ | 对随机函数 $ f $（随机初始化）求数学期望 |
| $ C(f) $ | 损失函数：均方误差 $ C(f)=\frac{1}{2P}\sum_i |y_i - f(x_i)|^2 $ 或铰链损失 $ C=\frac{1}{P}\sum_{\mu=1}^P \max(0, \Delta_\mu) $ |
| $ \epsilon_m, \lambda, \tilde{\epsilon}_m $ | 分类置信间隔 $ \epsilon_m $（满足 $ y_\mu f(x_\mu) > \epsilon_m $）、函数范数尺度 $ \lambda = \|f\|_\mu $ 及有效间隔 $ \tilde{\epsilon}_m \equiv \epsilon_m / \lambda $ |
| $ N^*, N^*(0) $ | 堵塞相变临界参数量 $ N^* $（达到最小可能损失的最小 $ N $）；无范数正则化时记为 $ N^* = N^*(0) $ |
| $ \Theta_{N,t}(x,x'), \Theta_\infty $ | 参数量为 $ N $、时刻 $ t $ 的神经正切核（NTK）及其 $ N \to \infty $ 确定性极限核 |
| $ \tilde{\Theta}_{N,t}, \tilde{\Theta}_{N,x,t} $ | 限制在训练集样本点上的 NTK 矩阵，以及测试点 $ x $ 与训练集间的 NTK 向量 |
| $ y, \tilde{y}_t $ | 训练集真实标签向量与时刻 $ t $ 时网络在训练集上的输出向量 |
| $ \bar{B}, \delta(x), \delta_N $ | 期望决策边界 $ \bar{B} = \{x : \bar{f}(x) = 0\} $；边界 $ \{f_N(x)=0\} $ 相对于 $ \bar{B} $ 的法向位移 $ \delta(x) $ 及典型距离 $ \delta_N $ |
| $ \epsilon_N, \bar{\epsilon}_N, \epsilon_\infty, \Delta \epsilon $ | 单次运行测试误差 $ \epsilon_N $、期望函数测试误差 $ \bar{\epsilon}_N $、$ N\to\infty $ 极限测试误差 $ \epsilon_\infty $ 及超额测试误差 $ \Delta \epsilon $ |

---

### 二、 公式链推导过程

#### 1. NTK 初始化涨落的中心极限定理标度（$ \|\Theta_N^{t=0} - \Theta_\infty\|_F \sim N^{-1/4} $）

由梯度下降动力学定义的 NTK 为：
$ \Theta_{N,t}(x, x') = \sum_{k=1}^N \frac{df_{N,t}(x)}{d\theta_k} \frac{df_{N,t}(x')}{d\theta_k} $

将其按网络神经元 $ \alpha $ 重新改写为求和形式（Eq. 15）：
$ \Theta(x, x') = \sum_\alpha \left[ 1 + \frac{1}{h} \sum_{\beta \in v^-(\alpha)} a_\beta(x) a_\beta(x') \right] \left[ \rho'(b_\alpha(x)) \rho'(b_\alpha(x')) \frac{\partial f(x)}{\partial a_\alpha} \frac{\partial f(x')}{\partial a_\alpha} \right] $

其中第一个方括号收敛于确定性的激活核，第二个方括号的随机涨落与均值同阶（归一化保证每层对核的贡献为 $ O(1) $，单神经元贡献均值为 $ O(1/h) $）。在同一隐藏层中，任意两个神经元贡献之间的协方差为正且以 $ 1/h^3 $ 衰减，因此不影响独立同分布变量下的中心极限定理（CLT）标度。对于等宽网络（$ N \sim h^2 $），单层对核贡献的涨落量级为 $ O(1/\sqrt{h}) \sim N^{-1/4} $，由此得到初始化 NTK 相对于无限宽极限核的涨落（Eq. 8）：
$ \|\Theta_N^{t=0} - \Theta_\infty\|_F = O(1/\sqrt{h}) = O(N^{-1/4}) $

而在训练过程中，NTK 随时间的演化幅度仅为更高阶小量：
$ \|\Theta_N^{t=0} - \Theta_N^{t=T}\|_F = O(1/h) = O(N^{-1/2}) $
因此，训练过程中的主导随机性来源于初始化时刻 NTK 的 $ O(N^{-1/4}) $ 涨落。

---

#### 2. 核涨落向收敛输出函数的传递（$ \|f_{N,t=\infty} - \bar{f}_{N,t=\infty}\|_\mu \sim N^{-1/4} $）

在 $ N \to \infty $ 极限及均方误差损失下，对确定性核梯度动力学积分可得收敛输出函数（Eq. 16）：
$ f_{\infty, t=\infty}(x) = f_{\infty, t=0}(x) - \tilde{\Theta}_{\infty, x} \tilde{\Theta}_\infty^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{\infty, x} \tilde{\Theta}_\infty^{-1} y $
其中前两项在训练集附近相互抵消，仅留下受初始高斯过程随机性影响的残余项（当数据集 $ P $ 足够大时该残余方差可忽略）。

在有限参数量 $ N $ 下，将训练过程中 NTK 随时间的变化归入 $ O(N^{-1/2}) $ 误差项，对动力学积分展开可得：
$ f_{N,t}(x) = f_{N,t=0}(x) - \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N,t=0}^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{N,x,t=0} \tilde{\Theta}_{N,t=0}^{-1} y + O(N^{-1/2}) $
由于收敛时间在 $ N \to \infty $ 时趋于常数，初始 NTK 的 $ O(N^{-1/4}) $ 随机涨落通过第三项（核回归解）直接传递给收敛后的输出函数，从而推导出（Eq. 9 与 Eq. 10）：
$ \langle \|f_{N,t=\infty} - \bar{f}_{N,t=\infty}\|_\mu \rangle - \|f_\infty - \bar{f}_\infty\|_\mu \sim N^{-1/4} \implies \|f_{N,t=\infty} - \bar{f}_{N,t=\infty}\|_\mu \sim N^{-1/4} $
在铰链损失下，训练集收敛输出 $ \tilde{y}_{t=\infty} $ 仅受间隔约束 $ \tilde{y}_{i,t=\infty} y_i > 1 $，但该自由度引起的涨落相对于 NTK 自身的 $ O(N^{-1/4}) $ 涨落仍属次要贡献。同时，输出函数梯度的涨落具有同阶标度：
$ \|\nabla f_N\|_\mu = C_0 + C_1 N^{-1/4} + o(N^{-1/4}) $

---

#### 3. 输出涨落向泛化误差的传递（$ \epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4} $）

* **回归任务（MSE）**：将 $ f_N = \bar{f}_N + \delta f_N $ 直接代入均方误差，利用 $ \langle \delta f_N \rangle = 0 $，得超额泛化误差严格等于输出方差（Eq. 2）：
  $ \Delta \epsilon = \|\bar{f}_N + \delta f_N - f_{\text{true}}\|_\mu^2 - \|\bar{f}_N - f_{\text{true}}\|_\mu^2 = \|\delta f_N\|_\mu^2 $

* **分类任务（决策边界微扰）**：在期望决策边界 $ \bar{B} $ 上，将测试误差增量 $ \Delta \epsilon $ 按边界法向位移 $ \delta(x) $ 进行二阶泰勒展开（Eq. 4）：
  $ \Delta \epsilon = \int_{\bar{B}} dx^{n_{\text{in}}-1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta(x) + \frac{1}{2} \frac{\partial^2 \epsilon}{\partial \delta(x)^2} \delta^2(x) + O(\delta^3(x)) \right] $
  当 $ \bar{f} $ 接近最优边界时，一阶导数项 $ \partial \epsilon / \partial \delta(x) = 0 $ 且 $ \partial^2 \epsilon / \partial \delta(x)^2 \ge 0 $；同时由 $ \langle \delta f(x) \rangle = 0 $ 可得 $ \langle \delta(x) \rangle = O(\delta f(x)^2) $，故平均超额误差由二阶项主导。结合一阶几何近似 $ \delta_N \approx \|\delta f_N\|_\mu / \|\nabla f_N\|_\mu $，得到（Eq. 5）：
  $ \langle \Delta \epsilon \rangle \sim \langle \delta^2 \rangle \sim \frac{\|\delta f\|_\mu^2}{\|\nabla f\|_\mu^2} $

* **有限 $ N $ 渐近展开**：将 $ \|\delta f_N\|_\mu \sim N^{-1/4} $ 与 $ \|\nabla f_N\|_\mu = C_0 + C_1 N^{-1/4} + o(N^{-1/4}) $ 代入比值，得到边界位移展开 $ \delta_N = A_0 N^{-1/4} + A_1 N^{-1/2} + o(N^{-1/2}) $。代入 $ \langle \epsilon_N \rangle - \bar{\epsilon}_N \sim \langle \delta_N^2 \rangle $，得到（Eq. 11）：
  $ \epsilon_N - \bar{\epsilon}_N = B_0 N^{-1/2} + B_1 N^{-3/4} + o(N^{-3/4}) $

* **总测试误差分解**：将总误差偏离分解为三部分（Eq. 12）：
  $ \epsilon_N - \langle \epsilon_\infty \rangle = (\epsilon_N - \bar{\epsilon}_N) + (\bar{\epsilon}_N - \bar{\epsilon}_\infty) + (\bar{\epsilon}_\infty - \langle \epsilon_\infty \rangle) $
  其中 $ \bar{f}_N $ 与 $ \bar{f}_\infty $ 的差异来自 NTK 随时间的演化以及核与收敛函数之间的非线性关系，两者均为 $ O(N^{-1/2}) $，故其边界位移 $ \delta_{N,\infty} = O(N^{-1/2}) $。代入 Eq. 4（即 Eq. 13）得 $ \bar{\epsilon}_N - \bar{\epsilon}_\infty = O(N^{-1/2}) $，而第三项与 $ N $ 无关。合并各阶同幂次项，最终得到测试误差标度式（Eq. 14）：
  $ \epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4} $

---

#### 4. 临界堵塞点 $ N^* $ 处的范数发散（$ \|f_N\| \sim (N - N^*)^{-1} $）

在铰链损失下，当 $ N \ge N^* $ 时网络到达全局零损失最小值，所有样本满足间隔约束 $ y_\mu f(x_\mu) > \epsilon_m $。若施加范数约束 $ \|f\|_\mu = \lambda $，则临界阈值 $ N^* $ 是有效间隔 $ \tilde{\epsilon}_m \equiv \epsilon_m / \lambda $ 的单调递增函数。假设其在 $ \tilde{\epsilon}_m = 0 $ 处可微并做一阶展开：
$ N^*(\tilde{\epsilon}_m) = N^*(0) + B_0 \tilde{\epsilon}_m + o(\tilde{\epsilon}_m) $

在无范数正则化的训练方案中，考虑临界点右侧邻域 $ 0 < N/N^*(0) - 1 \ll 1 $，并设初始输出满足 $ \|f_{N,t=0}\| = 1 $（即初始 $ \tilde{\epsilon}_m = 1 $）。为使全部样本满足约束且损失归零，网络必须放大权重以扩大输出范数 $ \lambda = \|f_{N,t}\| $，从而将有效间隔压缩至：
$ \tilde{\epsilon}_m = \frac{\epsilon_m}{\|f_{N,t}\|} \approx \frac{N - N^*(0)}{B_0} $
由此解得 $ N^* $ 处的幂律发散标度（记 $ N^* = N^*(0) $）：
$ \|f_{N,t}\| \sim (N - N^*)^{-1} $

---

📐 如果需要进一步推导**第 4 节中针对 $ n $ 个模型集成平均（$ \bar{\epsilon}_N^n - \bar{\epsilon}_N \sim 1/n $ 与 $ \delta \sim 1/\sqrt{n} $）的对应公式链**，可以继续展开。