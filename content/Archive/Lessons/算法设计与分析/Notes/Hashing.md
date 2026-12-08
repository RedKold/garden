从查找出发
- Brute force
	- $O(n)$
- Balanced BST
	- $O(log n)$
- Hashing - almost constant time
	- $O(1+\alpha)$

# Hashing: the idea
我们有一个很大的 `key space`, 但是只有一小部分在应用中。所以通过构造一个哈希函数，将 `key space` 映射到 `hash table` 中
关键问题：
- Index distribution 下标如何分配
- Collision handling 如果发生碰撞（映射到同一个位置）如何解决
- 存满了能否动态扩张？

## Closed Address
闭地址空间操作：地址不改变，不管你冲突不冲突。

### 分析
假设采取简单的 hashing 方式：
- For j=0, 1, 2, ..., m-1, the average length of the list `E[j]` is $n/m$
- The average cost for an ==**unsuccessful**== search
	- 所有不在表里的 key，都同等可能的 hash 到 m 个地址中的任意一个。
	- Total cost = $\Theta\left( 1+\frac{n}{m} \right)$ (1 is scan to null, $\frac{n}{m}$ is the average length)


- The average cost for an ==**successful**== search
	- 需要考虑每个元素可能插入到链表的哪个位置了
		- For each `i`, the probability of that `x_i` is searched is $\frac{1}{n}$
		- For a specific `x_i`, the number of elements examined in a successful search is $t+1$, where $t$ is the number of elements inserted into the same list as $x_{i}$，**after $x_{i}$ has been inserted** 
	-  The average cost of a successful search:
		- Define $a=\frac{n}{m}$ as load factor（负载）
		- cost: ($\frac{1}{m}$ 是插入到一个特定 index 的概率，相当于求 expected (average))
$$
\begin{align}
\frac{1}{n} \sum_{i=1} ^{n}\left\{ 1+\sum_{j=i+1}^{n}{\frac{1}{m}} \right\} & =1+\frac{1}{nm}\sum_{i=1}^{n}(n-i) \\
 & =1+\frac{1}{nm}\sum_{i=1}^{n-1}(i)  \\
 & =1+\frac{{n-1}}{2m}=1+\frac{\alpha}{2}-\frac{\alpha}{2n}=\Theta(1+\alpha)
\end{align}
$$

## Open Address
### 分析
- All elements are stored in the hash table
	- No linked list is used
	- The load factor α cannot be larger than 1
- Collision is settled by “rehashing”
	- A function is used to get a new **hashing address** for each collided address （在哈希表中 rehash）
	- The hash table slots are **probed successively（连续的）**, until a valid location is found
	- 
### Probe（探针）
- Each key is equally likely to have any of the $m!$ Permutations of (`1, 2, ..., m`) as its probe sequence
- Note
	- Both **linear** and **quadratic**(二次方的) probing have only $m$ distinct probe sequence, as determined by the first probe.
	- **quadratic** probing: 按 $i^{2}$ 来探索移动探针

### 探测方法（Probing Methods）

开放寻址下，冲突后的探测位置由探测函数决定：

$$p_i = (h(k) + f(i)) \bmod m \qquad (i = 0, 1, 2, \dots)$$

其中 $i$ 是探测次数，$i=0$ 即原始散列位置。

#### 1. 线性探测 Linear Probing

$$f(i) = i,\qquad p_i = (h(k) + i) \bmod m$$

- 逐槽向后找空位，实现最简单，缓存局部性最好。
- 缺点：**一次聚集（primary clustering）**——被占用的槽会连成长串，冲突的键只能排在长串末尾；且探测序列完全由首位置决定，总共只有 $m$ 条。

#### 2. 二次探测 Quadratic Probing

$$f(i) = c_1 i + c_2 i^2 \quad (\text{常用 } p_i = (h(k) + i^2) \bmod m)$$

- 槽位“跳着找”，避免了线性探测的一次聚集。
- 缺点：**二次聚集（secondary clustering）**——首位置相同的键仍走完全相同的探测序列（依然只有 $m$ 条序列）。
- 必须保证能遍历表中所有槽位：通常取表长 $m$ 为素数并合理选择系数，否则可能提前“探测不到空位”。

#### 3. 双重散列 Double Hashing

$$f(i) = i \cdot h_2(k),\qquad p_i = (h_1(k) + i \cdot h_2(k)) \bmod m$$

- 探测步长由**键本身**决定：两个键即使首位置相同，探测序列也不同。
- 共有 $m^2$ 条探测序列，最接近理想的**均匀散列**（uniform hashing：每个键等可能地拥有 $m!$ 种探测序列）。
- 要求 $h_2(k) \neq 0$ 且与 $m$ 互素（表长取素数时自然满足）。

#### 对比

| 方法 | 探测函数 | 探测序列数 | 聚集问题 |
|---|---|---|---|
| 线性探测 | $(h(k)+i) \bmod m$ | $m$ | 一次聚集（严重） |
| 二次探测 | $(h(k)+i^2) \bmod m$ | $m$ | 二次聚集（较轻） |
| 双重散列 | $(h_1(k)+i\cdot h_2(k)) \bmod m$ | $m^2$ | 基本无聚集 |

#### 注意（易错）

- 开放寻址中**删除元素不能直接置空**：空槽会断开探测链，导致后续查找提前失败。要用“墓碑”（tombstone，懒删除）标记。
- 填装系数必须 $\alpha < 1$；$\alpha$ 越接近 1，不成功查找的探测次数按 $1/(1-\alpha)$ 急剧增长，实践中通常 $\alpha$ 到 0.7 左右就扩容。

### 耗费
The average number of probes in an **==unsuccessful search==** is at most $1/(1-α) (α=n/m<1)$
- Assuming uniform hashing（平均分布的 hashing）
- Prob. of
	- 1st probe position being occupied is $\frac{n}{m}$
	- 2nd probe position being occupied is $\frac{{n-1}}{m-1}$
	- $j^{th}$ position being occupied is $\frac{{n-j+1}}{m-j+1}$
- So 连续被占用直到第 i 次的概率将为（也就是 unsuccessful search）
$$
\frac{n}{m}\cdot \frac{{n-1}}{m-1}\cdot \frac{{n-2}}{m-2}\cdot \cdots \cdot \frac{{n-i+2}}{m-i+2}\leq \left( \frac{n}{m} \right)^{i-1}=\alpha^{i-1}
$$
Then the average number of probe is:
$$
\sum_{i=1}^{\infty}\alpha^{i-1}=\sum_{i=0}^{\infty}\alpha^{i}=\frac{1}{1-\alpha}
$$
