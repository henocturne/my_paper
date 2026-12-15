以下严格依据论文中的数学表达，在不引入实际任务背景的前提下，给出完整的**符号定义表**与**公式链推导过程**。

> **说明**：论文正文中明确检索到标号的公式为 **Eq. (1)、(2)、(4)、(6)、(7)、(8)、(9)、(11)、(13)、(14)**，附录中为 **Eq. (15)、(16)、(17)**。**Eq. (3)、(5)、(10)、(12)** 在当前检索文本片段中未直接显示其独立公式行，下文在推导链对应位置以文字过渡并如实注明，不作臆测补充。

---

### 一、 数学模型符号定义表

| 符号 | 数学定义与含义 |
| :--- | :--- |
| \\(P, (x_\mu, y_\mu)_{\mu=1}^P\\) | 样本总数与样本对，其中 \\(x_\mu \in \mathbb{R}^{n_{\text{in}}}\\)，\\(y_\mu \in \mathbb{R}^{n_{\text{out}}}\\)（二分类中 \\(y_\mu \in \{\pm 1\}\\)） |
| \\(N, L, h\\) | 参数总数 \\(N\\)、固定隐藏层数 \\(L \ge 2\\) 及各隐藏层宽度 \\(h\\)（等宽网络满足 \\(N \sim h^2\\)） |
| \\(\theta_k, \theta\\) | 网络的第 \\(k\\) 个参数及参数向量（包含权重与偏置） |
| \\(\rho, a_\alpha(x), b_\alpha(x)\\) | 非线性激活函数 \\(\rho: \mathbb{R} \to \mathbb{R}\\)；神经元 \\(\alpha\\) 的激活输出 \\(a_\alpha(x) = \rho(b_\alpha(x))\\) 及预激活值 \\(b_\alpha(x)\\) |
| \\(v^-(\alpha)\\) | 神经元 \\(\alpha\\) 前一层中含有的 \\(h\\) 个神经元集合 |
| \\(f_N(x; \theta), f_{N,t}(x)\\) | 具有 \\(N\\) 个参数（在演化时间 \\(t\\)）的函数映射；标量情形下 \\(f_N : \mathbb{R}^{n_{\text{in}}} \to \mathbb{R}\\) |
| \\(\bar{f}_N^n, \bar{f}_N\\) | \\(n\\) 次独立随机初始化训练结果的集成平均 \\(\bar{f}_N^n\\)，及其极限 \\(\bar{f}_N = \lim_{n \to \infty} \bar{f}_N^n\\) |
| \\(\delta f_N\\) | 单次运行输出相对于期望输出的随机涨落，\\(\delta f_N = f_N - \bar{f}_N\\) |
| \\(\|f\|_\mu^2\\) | 关于 \\(\mathbb{R}^{n_{\text{in}}}\\) 上测度 \\(\mu\\) 的范数平方，\\(\|f\|_\mu^2 = \int d\mu(x) f(x)^2\\) |
| \\(\langle \cdot \rangle\\) | 对随机函数 \\(f\\) 求数学期望 |
| \\(C(f)\\) | 损失泛函：一般形式 \\(\frac{1}{P}\sum_i c_i(f(x_i))\\)；均方误差 \\(\frac{1}{2P}\sum_i |y_i - f(x_i)|^2\\)；平方铰链损失见 Eq. (1) |
| \\(\epsilon_m, \Delta_\mu, \lambda, \tilde{\epsilon}_m\\) | 间隔参数 \\(\epsilon_m\\)，样本余量 \\(\Delta_\mu \equiv \epsilon_m - y_\mu f(x_\mu; \theta)\\)；函数范数 \\(\lambda = \|f\|_\mu\\) 及有效间隔 \\(\tilde{\epsilon}_m \equiv \epsilon_m / \lambda\\) |
| \\(N^*, N^*(0)\\) | 使损失达到最小可能值的临界参数阈值 \\(N^*\\)；无范数约束时记为 \\(N^*(0)\\) |
| \\(\Theta_{N,t}(x,x'), \Theta_\infty\\) | 参数量为 \\(N\\)、时刻 \\(t\\) 的神经正切核（NTK）及其 \\(N \to \infty\\) 确定性极限核 |
| \\(\|\Theta\|_F\\) | 训练集上 Gram 矩阵的 Frobenius 范数，\\(\|\Theta\|_F = \sqrt{\sum_{ij} \Theta(x_i, x_j)^2}\\) |
| \\(\tilde{\Theta}_{N,t}, \tilde{\Theta}_{N,x,t}\\) | 限制在训练集上的 NTK 矩阵 \\(\tilde{\Theta}_{N,t}\\)，以及点 \\(x\\) 与训练集间的 NTK 向量 \\(\tilde{\Theta}_{N,x,t}\\) |
| \\(y, \tilde{y}_t\\) | 训练集标签向量 \\(y\\) 与时刻 \\(t\\) 时函数在训练集上的输出向量 \\(\tilde{y}_t = (f_{N,t}(x_i))_{i=1,\dots,P}\\) |
| \\(\Sigma(x,x')\\) | \\(N \to \infty\\) 时初始高斯过程 \\(f_{\infty, t=0}\\) 的协方差核 |
| \\(B, \delta(x), \delta_N, \delta_{N,\infty}\\) | 决策边界 \\(\{f(x)=0\}\\)（期望边界记为 \\(B\\)）；边界法向位移 \\(\delta(x)\\)、典型位移 \\(\delta_N\\) 及 \\(\bar{f}_N\\) 与 \\(\bar{f}_\infty\\) 间的位移 \\(\delta_{N,\infty}\\) |
| \\(\epsilon_N, \bar{\epsilon}_N, \epsilon_\infty, \Delta \epsilon\\) | 单次运行误差 \\(\epsilon_N\\)、期望函数误差 \\(\bar{\epsilon}_N\\)、\\(N \to \infty\\) 极限误差 \\(\epsilon_\infty\\) 及误差增量 \\(\Delta \epsilon\\) |

---

### 二、 公式链推导过程

#### 模块 A：目标泛函与误差分解基础

1. **平方铰链损失泛函（Eq. 1）**
   定义训练优化的平方铰链损失为：
   \\[C = \frac{1}{P} \sum_{\mu=1}^P \frac{1}{2} \max(0, \Delta_\mu)^2, \quad \Delta_\mu \equiv \epsilon_m - y_\mu f(x_\mu; \theta) \tag{1}\\]

2. **均方误差下的方差-误差分解（Eq. 2）**
   设目标函数为 \\(f_{\text{true}}\\)，将输出分解为 \\(f_N = \bar{f}_N + \delta f_N\\)。在均方误差测度下，随机涨落 \\(\delta f_N\\) 导致的误差增量为：
   \\[\Delta \epsilon = \|\bar{f}_N + \delta f_N - f_{\text{true}}\|_\mu^2 - \|\bar{f}_N - f_{\text{true}}\|_\mu^2 = \|\delta f_N\|_\mu^2 \tag{2}\\]

3. **分类决策边界的微扰展开（Eq. 4）**
   对于由 \\(\{x : f(x) = 0\}\\) 定义的决策边界，将边界处沿法向的微小位移记为 \\(\delta(x)\\)。在边界 \\(B\\) 上对误差增量 \\(\Delta \epsilon\\) 进行二阶泰勒展开，得：
   \\[\Delta \epsilon = \int_B dx^{n_{\text{in}}-1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta(x) + \frac{1}{2} \frac{\partial^2 \epsilon}{\partial \delta^2(x)} \delta^2(x) + O(\delta^3(x)) \right] \tag{4}\\]
   *(注：此处前后对应的 **Eq. (3)** 与 **Eq. (5)** 在当前检索片段中未直接显示原文。由上下文逻辑可知，由 \\(\langle \delta f(x) \rangle = 0\\) 可得 \\(\langle \delta(x) \rangle = O(\delta f(x)^2)\\)，因此平均误差增量由二阶项 \\(\langle \delta^2 \rangle\\) 主导，并结合梯度近似 \\(\delta \sim \|\delta f\|_\mu / \|\nabla f\|_\mu\\) 建立与 \\(\|\delta f\|_\mu^2\\) 的二次比例关系。)*

---

#### 模块 B：NTK 动力学与初始化涨落传播（含附录 D 推导）

4. **梯度下降的核动力学方程（Eq. 6、Eq. 7）**
   定义参数量为 \\(N\\)、时刻 \\(t\\) 的神经正切核（NTK）为：
   \\[\Theta_{N,t}(x, x') = \sum_{k=1}^N \frac{df_{N,t}(x)}{d\theta_k} \frac{df_{N,t}(x')}{d\theta_k} \tag{6}\\]
   在一般损失泛函 \\(C(f) = \frac{1}{P} \sum_i c_i(f(x_i))\\) 的梯度流动力学下，函数 \\(f_{N,t}(x)\\) 按核梯度演化：
   \\[\partial_t f_{N,t}(x) = -\nabla_{\Theta_{N,t}} C|_{f_{N,t}}(x) = -\frac{1}{P} \sum_i \Theta_{N,t}(x, x_i) c'_i(f_{N,t}(x_i)) \tag{7}\\]

5. **NTK 的神经元求和展开与中心极限定理标度（Eq. 15 \\(\to\\) Eq. 8）**
   将 Eq. (6) 按网络中的神经元 \\(\alpha\\) 改写，得到（附录表达式）：
   \\[\Theta(x, x') = \sum_\alpha \left[ 1 + \frac{1}{h} \sum_{\beta \in v^-(\alpha)} a_\beta(x) a_\beta(x') \right] \left[ \rho'(b_\alpha(x)) \rho'(b_\alpha(x')) \frac{\partial f(x)}{\partial a_\alpha} \frac{\partial f(x')}{\partial a_\alpha} \right] \tag{15}\\]
   其中第一组方括号收敛至确定性的激活核，第二组方括号的随机涨落与其均值同阶（归一化使单层对核贡献为 \\(O(1)\\)，单神经元贡献均值为 \\(O(1/h)\\)）。同一隐藏层内两神经元贡献的协方差以 \\(1/h^3\\) 衰减，因此适用中心极限定理（CLT）标度。对于等宽网络（\\(N \sim h^2\\)），单层贡献的涨落为 \\(O(1/\sqrt{h}) \sim N^{-1/4}\\)，由此得出初始化时刻 NTK 围绕极限核 \\(\Theta_\infty\\) 的涨落量级：
   \\[\|\Theta_N^{t=0} - \Theta_\infty\|_F = O\left(\frac{1}{\sqrt{h}}\right) = O(N^{-1/4}) \tag{8}\\]
   而训练过程中 NTK 自身随时间的演化幅度仅为更高阶小量：\\(\|\Theta_N^{t=0} - \Theta_N^{t=T}\|_F = O(1/h) = O(N^{-1/2})\\)。因此，训练动力学中的主导随机性由初始化 NTK 的 \\(O(N^{-1/4})\\) 涨落决定。

6. **\\(N \to \infty\\) 与有限 \\(N\\) 下的输出函数积分解（Eq. 16、Eq. 17 \\(\to\\) Eq. 9）**
   在均方误差损失 \\(C(f) = \frac{1}{2P}\sum_i |y_i - f(x_i)|^2\\) 下：
   * **无限宽极限（\\(N \to \infty\\)）**：核动力学方程为 \\(\partial_t f_{\infty,t}(x) = \frac{1}{P}\sum_i \Theta_\infty(x, x_i)(y_i - f_{\infty,t}(x_i))\\)。当 \\(\tilde{\Theta}_\infty\\) 正定时，积分至 \\(t \to \infty\\) 得到收敛解（附录 D.1）：
     \\[f_{\infty, t=\infty}(x) = f_{\infty, t=0}(x) - \tilde{\Theta}_{\infty, x} \tilde{\Theta}_\infty^{-1} \tilde{y}_{t=0} + \tilde{\Theta}_{\infty, x} \tilde{\Theta}_\infty^{-1} y \tag{16}\\]
     其中前两项在数据集足够大时几乎相互抵消，有限尺寸的 \\(N\\) 依赖涨落由末项决定。
   * **有限宽度（\\(N < \infty\\)）**：精确积分为 \\(f_{N,t}(x) = f_{N,t=0}(x) + \int_0^\infty \tilde{\Theta}_{N,x,t}(y - \tilde{y}_t) dt\\)。因为 NTK 随时间的变化率为 \\(\Omega(N^{-1/2})\\)，而初始化涨落为 \\(O(N^{-1/4})\\)，可将其近似为（附录 D.2）：
     \\[f_{N,t}(x) = f_{N,t=0}(x) + \tilde{\Theta}_{N,x,t=0} \int_0^\infty (y - \tilde{y}_t) dt + O(N^{-1/2}) \tag{17}\\]
     假设 \\(\tilde{\Theta}_{N,t=0}\\) 可逆，对积分项分解得 \\(\int_0^\infty (y - \tilde{y}_t) dt = \tilde{\Theta}_{N,t=0}^{-1} y - \tilde{\Theta}_{N,t=0}^{-1} \tilde{y}_{t=0} + O(N^{-1/2})\\)，代回 Eq. (17) 得到：
     \\[f_{N,t}(x) = f_{N,t=0}(x) - \tilde{\Theta}_{N,x,t=0}\tilde{\Theta}_{N,t=0}^{-1}\tilde{y}_{t=0} + \tilde{\Theta}_{N,x,t=0}\tilde{\Theta}_{N,t=0}^{-1} y + O(N^{-1/2})\\]
     末项为关于初始 NTK 的核回归解，其随机性直接继承自 Eq. (8) 的 \\(O(N^{-1/4})\\) 涨落。由于收敛时间在 \\(N \to \infty\\) 时趋于常数，该 \\(N^{-1/4}\\) 涨落直接传递至收敛输出函数：
     \\[\langle \|f_{N,t=\infty} - \bar{f}_{N,t=\infty}\|_\mu \rangle - \|f_\infty - \bar{f}_\infty\|_\mu \sim N^{-1/4} \tag{9}\\]
   *(注：正文中的 **Eq. (10)** 在当前检索片段中未直接显示原文，上下文表明其将 Eq. (9) 写为渐近涨落形式 \\(\|f_{N,t=\infty} - \bar{f}_{N,t=\infty}\|_\mu \sim N^{-1/4}\\)。在铰链损失下，训练集收敛点满足约束 \\(\tilde{y}_{i,t=\infty} y_i > 1\\)，其额外随机性相较于 NTK 涨落属于次要贡献。)*

---

#### 模块 C：渐近测试误差的幂律展开（Eq. 11、Eq. 13、Eq. 14）

7. **单次运行相对于期望函数的误差增量（Eq. 11）**
   决策边界的典型波动 \\(\delta_N\\) 近似满足 \\(\delta_N \approx \|f_N - \bar{f}_N\|_\mu / \|\nabla f_N\|_\mu\\)。结合 \\(\|f_N - \bar{f}_N\|_\mu \sim N^{-1/4}\\) 以及梯度范数展开 \\(\|\nabla f_N\|_\mu = C_0 + C_1 N^{-1/4} + \dots\\)，可得边界位移展开 \\(\delta_N = A_0 N^{-1/4} + A_1 N^{-1/2} + o(N^{-1/2})\\)。代入 \\(\epsilon_N - \bar{\epsilon}_N \sim \langle \delta_N^2 \rangle\\)，得到：
   \\[\epsilon_N - \bar{\epsilon}_N = B_0 N^{-1/2} + B_1 N^{-3/4} + o(N^{-3/4}) \tag{11}\\]

8. **期望函数偏差与总误差标度（Eq. 13、Eq. 14）**
   *(注：正文中的 **Eq. (12)** 在当前检索片段中未直接显示原文，上下文指明其为总误差分解式 \\(\epsilon_N - \langle \epsilon_\infty \rangle = (\epsilon_N - \bar{\epsilon}_N) + (\bar{\epsilon}_N - \bar{\epsilon}_\infty) + (\bar{\epsilon}_\infty - \langle \epsilon_\infty \rangle)\\)。)*
   利用 Eq. (4) 对期望函数 \\(\bar{f}_N\\) 与 \\(\bar{f}_\infty\\) 之间的边界位移 \\(\delta_{N,\infty}(x)\\) 展开，得：
   \\[\bar{\epsilon}_N - \bar{\epsilon}_\infty = \int_B dx^{n_{\text{in}}-1} \left[ \frac{\partial \epsilon}{\partial \delta(x)} \delta_{N,\infty}(x) + O(\delta_{N,\infty}^2(x)) \right] \tag{13}\\]
   由于 NTK 随时间的演化及核与输出函数间的非线性关系均为 \\(O(N^{-1/2})\\)，故 \\(\delta_{N,\infty} = O(N^{-1/2})\\)，从而 \\(\bar{\epsilon}_N - \bar{\epsilon}_\infty = O(N^{-1/2})\\)。合并 Eq. (11) 与 Eq. (13) 中的同阶幂次项，最终得到测试误差随参数量 \\(N\\) 的渐近幂律标度公式：
   \\[\epsilon_N - \epsilon_\infty = B_0 N^{-1/2} + B_1 N^{-3/4} \tag{14}\\]

---

#### 模块 D：临界阈值 \\(N^*\\) 处的范数发散推导（无独立标号公式）

9. **临界点奇异性标度（\\(\|f_{N,t}\| \sim (N - N^*)^{-1}\\)）**
   在 Eq. (1) 的铰链损失下，当 \\(N \ge N^*\\) 时存在零损失解，即所有样本满足 \\(y_\mu f(x_\mu) > \epsilon_m\\)。若施加范数约束 \\(\|f\|_\mu = \lambda\\)，则临界阈值 \\(N^*\\) 是有效间隔 \\(\tilde{\epsilon}_m \equiv \epsilon_m / \lambda\\) 的单调递增函数。假设其在 \\(\tilde{\epsilon}_m = 0\\) 处可微，作一阶泰勒展开：
   \\[N^*(\tilde{\epsilon}_m) = N^*(0) + B_0 \tilde{\epsilon}_m + o(\tilde{\epsilon}_m)\\]
   在无范数正则化的训练方案中，设 \\(0 < N / N^*(0) - 1 \ll 1\\) 且初始满足 \\(\|f_{N,t=0}\| = 1\\)（即初始 \\(\tilde{\epsilon}_m = 1\\)）。为使全部样本满足间隔约束且损失归零，网络必须放大输出范数 \\(\|f_{N,t}\|\\) 以将有效间隔压缩至：
   \\[\tilde{\epsilon}_m = \frac{\epsilon_m}{\|f_{N,t}\|} \approx \frac{N - N^*(0)}{B_0}\\]
   解得在临界点 \\(N^* = N^*(0)\\) 右侧邻域内，函数范数按负一次幂律发散：
   \\[\|f_{N,t}\| \sim (N - N^*)^{-1}\\]

---

💡 如果您希望针对其中**附录 D.1 中激活函数光滑性对 \\(f_{\infty, t}(x)\\) 可微性的影响**或**梯度范数 \\(\|\nabla f_N\|_\mu\\) 的次级标度修正项**作进一步拆解，可以继续提出。