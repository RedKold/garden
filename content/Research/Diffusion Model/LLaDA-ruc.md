## Abstract
- not only autoregressive models (ARMs) can do LLM
- introduce a diffusion model.
- **LLaDA** employs a forward data masking process and a reverse generation process, parameterized by a *Transformer* to predict masked tokens

---
- LLMs 的目标都是找“最好的”分布，无论使用最大似然估计，还是用等价的最小化 KL divergence
- 作者认为，LLM 的根本目标就是用一个带参数的模型分布 $p_{\theta}$ 去逼近真实语言数据的分布 $p_{data}$ 做法是**极大似然估计（MLE）**，它等价于最小化两个分布之间的 KL 散度：

$$
\max_\theta \mathbb{E}_{p_{\text{data}}(x)} \bigl[\log p_\theta(x)\bigr] \iff \min_\theta D_{\text{KL}}\bigl(p_{\text{data}}(x) \parallel p_\theta(x)\bigr)
$$
- **自回归**: next-token prediction
$$
p_{\theta}(x)=p_{\theta}(x^{1})\prod_{i=2}^{L}p_{\theta}(x^{i}|x^{1},\dots,x^{i-1})
$$

- 本文认为：从根本上支撑LLMs本质属性的，是生成建模原则（即式（1）），而非自回归表述（即式（2））本身


while ARMs can be interpreted as a *lossless* data compressor, any sufficiently expressive probabilistic model can achieve similar capabilities

**LLaDA**: leverages a masked diffusion model.
- 该模型包含前向数据掩码过程，并训练一个掩码预测器来近似其逆向过程。这一设计使 LLaDA 能够构建具有双向依赖关系的模型分布，并优化其对数似然的变分下界 (*log-likelihood*)，从而为上述 LLMs 的核心能力提供一种具有原则性且此前未被探索的视角


## Approach
LLaDA:
- defines a model distribution $p_{\theta}(x_{0})$ through a *forward process* and a *reverse process*
- *forward process*
	- **mask** tokens independently in $x_0$ until the sequence is fully masked at $t=1$
	- 在 $t\in(0,1)$，这个序列 $x_{t}$ 是 partially masked. 被 mask 的概率为 $t$, 继续保持 unmasked 的概率为 $(1-t)$
- *reverse process*
	- recovers the data distribution by iteratively predicting masked tokens as $t$ moves from 1 to 0

**核心 Core**：*mask predictor*
- 一个参数化的模型 (parametric model) $p_{\theta}(\cdot|x_{t})$
	- takes $x_t$ as input and predicts all masked tokens (denoted as $M$) simultaneously
- 用仅在 masked tokens 上计算的交叉熵损失来训练

$$
\mathcal{L}(\theta) \triangleq -\mathbb{E}_{t,x_0,x_t} \left[ \frac{1}{t} \sum_{i=1}^{L} \mathbf{1}[x_t^i = \mathbf{M}] \log p_\theta(x_0^i | x_t) \right],
$$
- $x_{0}$ is a training sample
- $t$ is a continuous random variable drawn uniformly from $[0,1]$
- $L$ is the sequence length
- indicator function $\mathbf{1}[\cdot]$ ensures that the loss is computed only for masked tokens

---
**值得注意的是**：BERT 用的是 fixed ratio 来 MASK，LLaDA 用的是随机的 $[0,1]$。


### Pre-training
mask predictor: 用的是一个 Transformer
- 不使用因果掩码 (causal mask)，可以看到在 prediction 阶段看到完整输入


- 4096 token 的固定序列长度
- 总计算成本为 0.13 million H800 GPU hour


### Supervised Fine-Tuning
监督微调（SFT）

LLaDA 的监督微调（SFT）核心思路非常简洁，本质上是**把预训练的“无条件生成”改成“给定 Prompt 条件生成 Response”**。具体做了以下 4 件事：

- The simplest and most basic post-training method for LLMs:
	- paried data $(p_{0},r_{0})$

---

#### 1. 只对回答加 Mask，Prompt 保持完整
SFT 数据由成对的 `(prompt, response)` 组成，记作 $(p_0, r_0)$：
- **预训练**时：对整句话随机加 Mask，建模 $p_\theta(x_0)$。
- **SFT** 时：**保持用户提示词 $p_0$ 完全不动（不加 Mask）**，只对模型回答 $r_0$ 按随机比例 $t \in (0, 1]$ 遮盖得到 $r_t$，然后让模型结合完整的 $p_0$ 和部分被遮盖的 $r_t$ 去预测被遮盖的词。

对应的损失函数几乎和预训练一模一样：

$$\mathcal{L}_{\text{SFT}}(\theta) = -\mathbb{E}_{t, p_0, r_0, r_t} \left[ \frac{1}{t} \sum_{i=1}^{L'} \mathbf{1}[r_t^i = \mathbf{M}] \log p_\theta(r_0^i \mid p_0, r_t) \right]$$

其中 $L'$ 是回答 $r_0$ 的长度。也就是说，模型只学习建模**条件分布 $p_\theta(r_0 \mid p_0)$**。

---

#### 2. 用 `|EOS|` 解决“变长输出”问题
扩散模型天生需要预先指定一个生成长度（比如先铺多少个 `[MASK]`），这在对话里很麻烦。LLaDA 的做法非常巧妙：
- 训练时，如果一个 mini-batch 里不同样本长度不一致，就在**较短样本的末尾补上 `|EOS|` token**，把它们补齐到同一长度；
- 训练时把 `|EOS|` 当成普通 token 一起参与加 Mask 和预测；
- 推理采样时，模型会**自己决定在合适的位置输出 `|EOS|`**，采样结束后把 `|EOS|` 去掉即可。这样模型就学会了**自动控制回答长度**。

---

#### 3. 数据规模与领域覆盖
- 使用了约 **450 万（4.5M）** 条 `(prompt, response)` 配对数据；
- 涵盖**代码、数学、通用指令遵循**等多个领域；
- **重要发现**：SFT 之后得到的 LLaDA-8B Instruct，在指令遵循和多轮对话上表现很强，甚至不需要额外的 RLHF（论文指出未来工作可以再引入 RL/偏好对齐，SFT 本身已足够展示能力）。

---

#### 4. 和自回归 SFT 的直观对比

| 维度 | 自回归（如 LLaMA-3 SFT） | LLaDA SFT |
| --- | --- | --- |
| Prompt 处理 | 不算 loss，只作上文 | **不加 Mask、不算 loss**，只作完整条件 |
| Response 处理 | 逐个 token 预测下一个词 | 随机比例 $t$ 加 Mask，并行预测被遮盖词 |
| 长度控制 | 预测到 `<EOS>` 立即停止 | 预测中学会在末尾填 ` |EOS| `，采样后去除 |
| 理论形式 | 精确条件 MLE：$-\log p_\theta(r_0 \mid p_0)$ | 条件 MLE 的变分上界（依然与预训练完全统一） |

一句话总结：LLaDA 的 SFT **没有发明花哨的新模块**，而是直接把预训练的 Masked Diffusion 公式套在条件分布 $(r_0 \mid p_0)$ 上，再用 `|EOS|` 填充解决变长生成，就非常自然地训练出了能多轮对话、会写代码做数学的 Instruct 模型。



### Inference
> As a generative model, LLaDA can sample new text and evaluate the likelihood of candidate text *in a diffusion manner* instead of the *left-to-right* autoregression fashion

#### ** Low-confidence Remasking（低置信度重遮盖）**

最朴素的扩散采样是每一步预测完所有 `[MASK]` 后，**随机**挑一部分重新遮盖回 `[MASK]` 再去噪。LLaDA 发现这样容易把猜错的词固定下来、把猜对的词盖掉。

它的改进是借鉴图像生成（MaskGIT）的思路：

- 每一步预测出所有 `[MASK]` 位置的词和对应的置信度（softmax 概率）；
- **保留模型最有把握的词，把置信度最低的那批词重新盖回 `[MASK]`**，留到下一步结合更多已确定上下文重新预测。
- 这相当于给生成过程加了“自我纠错”机制，比随机重遮盖稳定得多

借鉴了 annealing tricks of sampling in LLMs.
- $\frac{s}{t}$ of predicted tokens with the lowest confidence are remarked based on the prediction.

提出了一个更稳健的优化式。