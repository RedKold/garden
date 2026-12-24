[ALoDLM](https://alo-dlm.github.io)

## Abstract
- Diffusion language models (DLMs) enables fast generation by predicting multiple tokens in parallel.
	- but quality *gap* relative to autoregressive models
- Existing DLMs, however, apply *uniform* computational depth to every unknown position at each denoising step


## Method
- ALoDLM keeps the parallel denoising of a diffusion language model and *adds* and inner loop to every denoising step
	- computation follows token **difficulty**

difficulty mismatch 是这篇 paper 的主要 motivation

> [! question] how ALoDM manages to identify the difficulty of token?
> It identifies token difficulty **implicitly** through two complementary mechanisms
> - **predictive entropy**
> - learned ExitGate
> 	- trained end-to-end to estimate *how much* additional latent refinement is worth spending


At every recurrent pass $s$, the `LMHead` outputs a vocabulary distribution $p_{i}^{(s)}$ for each unreolved position $i \in U$. 
- use the distribution's **predictive entropy** as a direct, real-time proxy for token difficulty
	- **Easy tokens** produce sharp, confident distributions ($\mathrm{Entropy}(p_{i}^{(s)})\leq \tau$)
		- ->commit immediately
	- **Hard tokens**
		- retain high entropy ($>\tau$)
		- stay in $U$ and carry their continuous hidden states $h_i$ forward for further refinement

- Learned Difficulty Estimation: The `ExitGate`
	- predictive entropy-> whether a token is currently uncertain
		- not whether running another recurrent pass will actually help
		- ->**a lightweight** linear head (`ExitGate`: $\mathbb{R}^{d}\to \mathbb{R}$) in parallel with `LMHead`
	- reads a **stop-gradient** copy of the Coda readout, $\mathrm{sg}(r_{i}^{(s)})$, so its halting gradients do not distort the backbone's language representations
	- Passing the scalar logit through a sigmoid gives the per-pass halting probability $\lambda^{(s)_{i}}_{i}\in(0,1)$ 
		- Easy **tokens**: *high* halting probability
		- hard tokens: *low* halting probability
	- During inference, ALoDLM tracks each unresolved token's cumulative halting probability
		- $a_{i}^{(s)}=a_{i}^{(s-1)}+(1-a_{i}^{(s-1)})\lambda_{i}^{(s)}$
		- **terminates** the inner loop once the mean $a_i$ over remaining unresolved positions reaches threshold $q$
---
不用 lable 的一个办法。是个思路

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20261224151022.png)

- 理解一下 denoising step 的 inner loop
- **第** $s$ **轮迭代结束后，如何决定位置** $i$ **在第** $s+1$ **轮的输入状态** $h_i^{(s)}$。  
- 用一句话概括它的核心机制：**“已经确定的词立刻落地为离散上下文，还没想清楚的词保留连续的潜空间草稿继续算。”**

$$h_i^{(s)} = \begin{cases} \text{Emb}(\widehat{y}_i), & i \in \mathcal{C}^{(s)}, \\ \widetilde{h}_i^{(s)}, & \text{otherwise} \end{cases}$$

- $\widetilde{h}_i^{(s)}$：位置 $i$ 刚经过第 $s$ 轮 Recurrent Core 计算得到的**连续隐状态**（中间推理表征）。  
- $\mathcal{C}^{(s)}$：在第 $s$ 轮中，预测熵已经降到阈值 $\tau$ 以下、刚刚被采样提交（commit）的 token 位置集合。  
- $\text{Emb}(\widehat{y}_i)$：对于刚提交的位置，将采样出的离散 token $\widehat{y}_i$ 映射回标准的**词嵌入向量**。  
- $h_i^{(s)}$：最终反馈回 Recurrent Core、作为下一轮（第 $s+1$ 轮）输入的状态向量。

这两条分支**实际上** 就是 Easy tokens 和 Hard tokens 走出的不同的两条路
> [!question] 为什么 $\widetilde{h}_{i}^{(s)}$ 要加波浪号？
加波浪号是为了区分“刚算完 Core 的状态”**和**“经过 Latent Feedback 决策后、真正送入下一轮的状态”：  
> - $\widetilde{h}_i^{(s)}$**（决策前）**：Recurrent Core 对上一轮状态 $h^{(s-1)}$ 做完一轮 Transformer 计算后的原始输出。它紧接着会被送入 Coda 生成读出特征 $r^{(s)} = \text{Coda}(\widetilde{h}^{(s)})$，供 `LMHead` 预测词分布、`ExitGate` 预测停止概率。  
> - $h_i^{(s)}$**（决策后）**：在当前轮的提交（commit）决策完成后，准备作为第 $s+1$ 轮输入的最终状态：  
> - 如果位置 $i$ 置信度达标、被提交了（$i \in \mathcal{C}^{(s)}$），$\widetilde{h}_i^{(s)}$ 会被丢弃，替换为离散词嵌入 $\text{Emb}(\widehat{y}_i)$。  
> - 否则（`otherwise`），直接原样沿用 $\widetilde{h}_i^{(s)}$，即 $h_i^{(s)} = \widetilde{h}_i^{(s)}$。

---

四条公式环环相扣，逻辑链条是：**变分建模（Eq. 5）→ 嵌入扩散训练框架（Eq. 6）→ 用单条采样轨迹构造可微代理损失（Eq. 7）→ 证明梯度无偏（Eq. 8）**。  
1. EQ. 5：条件变分下界（Conditional NELBO）——定义“算力与精度”的博弈  

$$J(\theta, \phi; \mathbf{x}_t, \mathbf{y}) := \mathbb{E}_{\mathbf{z} \sim q_\phi}\Big[\underbrace{-\sum_{i \in \mathcal{M}_t} \log p_{\theta,i}^{(z_i)}(y_i \mid \mathbf{x}_t; \mathbf{z})}_{\mathcal{L}_{\text{traj}}(\mathbf{z})}\Big] + D_{\text{KL}}(q_\phi \Vert{} \pi) \ge -\log p_\theta(\mathbf{y}_{\mathcal{M}_t} \mid \mathbf{x}_t)$$

  
这里把每个被遮盖位置 $i \in \mathcal{M}_t$ 究竟在第几轮退出（即退出计划 $\mathbf{z}$）当成**离散隐变量**，Exit Gate 参数化了它的分布 $q_\phi$。这个上界由两项互相拉扯的力量构成：  

- **预测损失** $\mathcal{L}_{\text{traj}}(\mathbf{z})$：在给定退出计划 $\mathbf{z}$ 下，所有被遮盖位置在各自退出轮次 $z_i$ 上的负对数似然之和。如果某个 token 很难，多循环几轮能让它的预测损失明显下降，这一项就会推动 $q_\phi$ 给它分配更多轮次。  
- **KL 正则项** $D_{\text{KL}}(q_\phi \Vert{} \pi)$：把学出来的退出分布 $q_\phi$ 拉向一个**截断几何先验分布** $\pi$（参数 $c=0.4$）。几何分布天然偏好“尽早退出”，所以如果一个简单 token 第 1 轮就已经猜得很准了，多算几轮收益极小，KL 项就会惩罚浪费算力的行为，逼它早停。  
- **关键细节**：注意条件概率写成 $p_{\theta,i}^{(z_i)}(y_i \mid \mathbf{x}_t; \mathbf{z})$，它依赖的是**整条序列的退出向量** $\mathbf{z}$ 而不仅仅是 $z_i$。这是因为前面提到的 Latent Feedback 会把早退出的 token 变成离散上下文，直接改变后面轮次其他位置看到的输入，导致各位置高度耦合。

  
2. EQ. 6：完整的扩散训练目标（Training Objective）  

$$\mathcal{L}_{\text{train}}(\theta, \phi) := \mathbb{E}_{\mathbf{y} \sim p_{\text{data}},\, t \sim \text{Unif}[0,1],\, \mathbf{x}_t \sim q_t(\cdot \mid \mathbf{y})} \Big[\frac{1}{t} J(\theta, \phi; \mathbf{x}_t, \mathbf{y})\Big]$$

  
这一步把单步的变分上界 $J$ 套进标准的**掩码扩散语言模型（MDLM）**训练框架里：  

- 从数据分布采样干净序列 $\mathbf{y}$，从 $[0,1]$ 均匀采样加噪比例 $t$，按前向掩码过程 $q_t(\cdot \mid \mathbf{y})$ 生成带 `[MASK]` 的输入 $\mathbf{x}_t$。  
- 前面的 $\frac{1}{t}$ 是连续时间掩码扩散 ELBO 的标准加权系数，用来平衡不同掩码比例下的梯度贡献。

  
3. EQ. 7：单轨迹代理损失（Single-Trajectory Surrogate）——解决“算不动也导不动”  
为什么不能直接优化 Eq. 5 和 Eq. 6？有两个工程与数学障碍：  

4. **组合爆炸**：因为各位置通过 $\mathbf{z}$ 耦合，精确计算 $\mathbb{E}_{\mathbf{z} \sim q_\phi}$ 需要遍历 $K^{\vert{}\mathcal{M}_t\vert{}}$ 种退出组合，完全不可行。  
5. **离散采样不可微**：$\mathbf{z} \sim q_\phi$ 是离散采样，梯度没法直接反向传播给 Exit Gate 参数 $\phi$。

  
Eq. 7 的解法非常经典——**只从** $q_\phi$ **采样一条轨迹** $\mathbf{z}$，结合 **REINFORCE（Score-Function Estimator）** 技巧和 `sg`（stop-gradient，截断梯度），把 $\theta$ 和 $\phi$ 的梯度打包进同一个可微代理损失里：  

$$\widehat{\mathcal{L}}_{\text{sur}}(\mathbf{z}) = \frac{1}{t}\Big\{ \mathcal{L}_{\text{traj}}(\mathbf{z}) + \text{sg}\Big[\mathcal{L}_{\text{traj}}(\mathbf{z}) + \log \frac{q_\phi(\mathbf{z})}{\pi(\mathbf{z})}\Big] \log q_\phi(\mathbf{z}) \Big\}$$

  
反向传播时，括号里的两项分工极其明确：  

- **第一项** $\mathcal{L}_{\text{traj}}(\mathbf{z})$ **负责更新主干模型** $\theta$：因为第二项里被 `sg` 包裹的内容不传梯度，且 $\log q_\phi(\mathbf{z})$ 不依赖 $\theta$，所以对 $\theta$ 求导就是普通交叉熵的反向传播。  
- **第二项负责更新 Exit Gate** $\phi$：对 $\phi$ 求导时，第一项不含 $\phi$（求导为 0），第二项把 $\text{sg}[\cdot]$ 视为常数“代价权重”，得到：

  

$$\Big(\mathcal{L}_{\text{traj}}(\mathbf{z}) + \log \frac{q_\phi(\mathbf{z})}{\pi(\mathbf{z})}\Big) \nabla_\phi \log q_\phi(\mathbf{z})$$

  

- 直觉上和强化学习一模一样：如果采样出的这条退出轨迹 $\mathbf{z}$ 既让预测损失 $\mathcal{L}_{\text{traj}}(\mathbf{z})$ 很低、又没怎么偏离先验 $\pi$（总代价小），就增大 $q_\phi(\mathbf{z})$ 的概率；反之则压低它的概率。

  
**一个很妙的数学细节**：你可能会疑惑，KL 散度 $\mathbb{E}_{q_\phi}[\log q_\phi(\mathbf{z}) - \log \pi(\mathbf{z})]$ 里括号内部也含 $\phi$，怎么被 `sg` 截断后梯度还是对的？因为多出来的那一项是 $\mathbb{E}_{q_\phi}[\nabla_\phi \log q_\phi(\mathbf{z})]$，根据得分函数恒等式，它的期望**恒等于** $0$。所以只靠 `sg` 外的 $\nabla_\phi \log q_\phi(\mathbf{z})$ 就能同时给出预测损失和 KL 散度两部分的精确无偏梯度。  
4. EQ. 8：命题 1（无偏性保证）  

$$\mathbb{E}_{\mathbf{y}, t, \mathbf{x}_t, \mathbf{z}} \big[\nabla_{\theta, \phi} \widehat{\mathcal{L}}_{\text{sur}}(\mathbf{z})\big] = \nabla_{\theta, \phi} \mathcal{L}_{\text{train}}(\theta, \phi)$$

  
这条公式给出了理论背书：尽管训练时每一步只采样了**一条**退出轨迹 $\mathbf{z}$ 来算 Eq. 7，但它在期望意义下的梯度，与那个无法直接计算的真实联合目标 Eq. 6 的梯度**完全相等（无偏）**。因此直接把 $\widehat{\mathcal{L}}_{\text{sur}}(\mathbf{z})$ 丢进 AdamW 做随机梯度下降，就能在单次前向传播的开销下联合学好语言预测和自适应早停。