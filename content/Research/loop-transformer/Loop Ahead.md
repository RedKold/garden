
Pipelined Speculative Decoding

**Idea**:
- early-loop predictions often agree with full-depth outputs, motivating us to draft future tokens early and use deeper-loop feedback to guide their execution.


- greedy decoding, the native prediction supplies an anchor at position $t$.
$$
a_{t}=\arg\;\max_{v\in \mathcal{V}_{tgt}}[W_{out}h_{t}^{(r)}]_{v}
$$

- $W_{out}$ is the frozen target *vocabulary* projection and $\mathcal{V}_{tgt}$ is the target *vocabulary*

