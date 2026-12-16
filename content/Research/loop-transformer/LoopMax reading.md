- core idea:
	- to reuse the target model's pre-trained weights and final loop prefix KV cache to draft *multiple* token
	- speculative verification across recurrent depths

- Three core factors for aggressive speculative decoding:
	- a fast and inexpensive drafter
	- close alignment between the drafter and the target for high acceptance rates
	- amortizing each full-depth verification over as many tokens as possible
		- *全深度验证分摊*
- looped transformer 天生提供这样的特点
	- reusing pre-trained weights
	- shallow recurrent can serve as a fast *drafter*
		- 浅层循环起草
	- final-loop prefix KV cache can be reused for subsequent drafting, providing deeply processed context that helps align proposals

What LoopMax did:
- can draft *multiple* tokens in parallel at shallow depth


**Related work**
- DFlash predicts masked blocks in one pass.

**LoopMax**: combines block diffusion drafting with a frozen shared backbone, training **only copied attention projections** for bidirectional block prediction.


**Speculative Decoding**
- modified rejection sampling
	- $q_{i}$: the distribution that proposed $y_i$ 
	-  $p_i$ the **target distribution** given the prefix and $y_{<i}$, after any temperature or nucleus filtering
- Accept $y_i\sim q_{i}$ with probability $\min\{ 1,p_{i}(y_{i})/q_{i}(y_{i}) \}$
	- Both $q_{i}$ and $p_i$ are probability distributions over the entire vocabulary (i.e., a vector of probabilities
	- summing to 1 over all possible tokens) for the i-th draft position:

At the first rejection, discard the remaining draft and draw a replacement from
$$
r_{i}(v)=\frac{[p_{i}(v)-q_{i}(v)]_{+}}{\sum_{u}[p_{i}(u)-q_{i}(u)_{}]_{+}},\;[a]_{+}=\max(a,0)
$$
- this is a *normalization*. now $r_i (v)$ is a valid *probability distribution*
	- *Acceptance*: $\min\{ p_{i}(v),q_{i}(v) \}$
	- *Replacement*: the remainder
	- so we recover $p_i (v)$ at every step
- $r_{i}$ 其实是一个修正后的 replacement 分布（好像更多叫 residual distribution）
	- 在投机解码中，负责当 rejection 发生时，再抽一个 token
- **注意**：这里我们没有使用 Greedy 策略（Greedy 只会选概率最高的 token）


---