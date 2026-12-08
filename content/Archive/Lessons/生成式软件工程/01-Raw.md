## Everything is code
jyy 的 slides 本身提供了一个 “生成式软件工程”的例子
- 文本是 source of truth，你看到的其他模态都是 AIGC

- 讲义上下文 -> 拓展源码、讲义、评注 -> 渲染为网页 slides

- **鼓励多实践**，禁止古法编程

> [!note] Policy
> token **自费**
> “没有 token 的 CS 学生应该立即退学”

## LLM and Agent
LLM (autoregressive): 是一个概率分布 $\mathrm{Pr[token|context]}$

- 这不是一个答案的数据库，而是一个由 context 条件化的模拟器——真正编程的是 `context`


**不止 next token**
- Context 变成可写的状态？
- Diffusion LM?

## 使用 Agents：普通人视角
从“回答问题”到“把事情推进”
- 最小的 Pi
- deepseek Harness

> [!note] 两个原则
> - 现在就开始用
> - 随时问他

## Use Agents: CS Professional View

- CS 的学生，非常清楚的知道*编程*的能力边界


## LLM 时代，失败的定义没有变

$$
失败=软件不满足\text{intent}和\text{constraints}
$$

