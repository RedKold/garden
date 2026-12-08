### 货币系统 [P5020 [NOIP 2018 提高组] 货币系统 - 洛谷](https://www.luogu.com.cn/problem/solution/P5020)

这道题起源于学弟问我的一道题：
![4382833951acffc44bb8c0ddb5af0837.jpg|400](https://kold.oss-cn-shanghai.aliyuncs.com/4382833951acffc44bb8c0ddb5af0837.jpg)
```cpp
int solve_binary(int n)
{
    // 计算用二进制表示法需要多少种面值的硬币
    int value = 1;  // 当前位的面值：1, 2, 4, 8...
   	int ans=0; 
    while(n) {
        if(n & 1) {  // 如果当前位是1
			ans += value *
        }
        n = n >> 1;  // 右移一位
        value <<= 1;  // 面值翻倍
    }
    return ans;
}
```

感觉还是挺有趣的. 洛谷这道题其实是这道题的强化


这里最重要一个 **insight** 就是： 你有一个货币系统，面值用数组给出 `int a[]`
怎么证明可以去掉其中的某些金额，从而化简呢？


- **首先**，可以粗略想一下：我们应该尽可能和第一个货币系统 $(n,a)$ 保持一致。勿增实体。我们猜测 $B=(m,b)$ 是 $A=(n,a)$ 货币系统的一个子集，即 $B\subset A$ 或者 $B=A$ 
- 引理 1：即 $B\subset A$ 或者 $B=A$ 
	- 证明：
		- **反证法**。如果 $x \in B,x\not\in A$ （这里指的是数组中的元素），则一定有 $A$ 中的某些元素 $a_{1},a_{2},\dots ,a_{i}$ 可以组成 $x$（因为 $A$ 和 $B$ 货币系统等价的假设 ）
		- 则这些元素，$B$ 一定都可以表示（同样是货币系统等价的假设）
		- 则去掉 $x$，$B$ 能表示的货币一定仍然和 $A$ 等价，去掉 $x$ 将使得 $B$ 元素更少，故原来的 $B$ 不是最优的，矛盾。
- 引理 2：最优的 $B$ 中的元素不可以互相表示。
	- **显然**，可以用其他元素表示的元素必然可以去掉而不影响张成的**货币集合**
- **最终解**：
	- 既然 $B$ 是 $A$ 的一个子集，且 $B$ 中的元素不可以互相表示，那么我们只需要删除 $A$ 中的可以互相表示的元素，剩下的元素个数就是我们要的结果了。
	- **互相表示**：
		- **可以看做一个完全背包问题**
		- 金额 $j$ 能被表示记录为 $f[j]$，则 $f[j]=true,\text{if } f[j-a[i]],\exists i$ 
		- 真正更新的时候，我们可以从小到大遍历金额。（因为大金额能被小金额组成，这需要一个排序），然后每轮更新，更新金额 $f[j]$ 能否被表示的信息。
		- 记得对 $ans$ 做更新。

#### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAX_A 105
#define MAX_AI 25005
int solve(int n, int a[]);
int main()
{
	int T;
	scanf("%d", &T);
	for(int i=0;i<T;i++){
		int n=0;
		scanf("%d", &n);
		int a[MAX_A];
		memset(a,0,sizeof(a));
		for(int j=1;j<=n;j++){
			scanf("%d", &a[j]);
		}

		int ans=solve(n,a);
		printf("%d\n",ans);
	}
}

int solve(int n, int a[])
{
	int f[MAX_AI];
	memset(f,0,sizeof(f));

	// not set, f[0] could be 1
	f[0]=1;
	// sort the a, from low to high. because one can only be composited by smaller ones
	sort(a+1, a+n+1);
	
	int ans=n; // we found the one who can be compose by lower ones, and delete it;	
	for(int i=1; i<=n; i++){
		if(f[a[i]])	{
			ans--;
			// already know, jump
			continue;
		}
		// update the f[a[i]],
		// f[a[i]] could be composed by smaller coins + a[i]coin, itdepends on f[j-a[i]];
		for(int j=a[i]; j<= a[n]; j++){
			// if f[j]==0, but some f[j-a[i]] could be composed, then it can be composed
			// OR is needed, for if f[j]=1, we don't want to change that;
			f[j]=f[j] || f[j-a[i]];
		}
	}
	return ans;
}
```



### 数学题：学数电学魔怔之后的卡诺图和格雷码闲谈
[1611. 使整数变为 0 的最少操作次数](https://leetcode.cn/problems/minimum-one-bit-operations-to-make-integers-zero/)

给你一个整数 `n`，你需要重复执行多次下述操作将其转换为 `0` ：
- 翻转 `n` 的二进制表示中最右侧位（第 `0` 位）。
- 如果第 `(i-1)` 位为 `1` 且从第 `(i-2)` 位到第 `0` 位都为 `0`，则翻转 `n` 的二进制表示中的第 `i` 位。
返回将 `n` 转换为 `0` 的最小操作次数。
---
**逆向思维**：
从 `0` 出发，我们的操作在干什么？
- `0000 -> 0001`
	- 反转无意义，用第二类操作
- `0001 -> 0011`
- `0011 -> 0010`
- `0010 -> 0110`
- `0110 -> 0111`
- `0101 -> 0100`
- `0100 -> 1100`
- ....


- look familiar? **这就是格雷码序列**
- 阅读[[格雷码]]即可解决这道题，代码简单到难以置信

```cpp
class Solution {
public:
    int minimumOneBitOperations(int n) {
        // to get grey code
        // reverse thinking
        int ans=0;
        while(n){
           ans^=n; 
           n>>=1;
        } 
        return ans;
    }
};
```


## 单调栈
###  [3542. 将所有元素变为 0 的最少操作次数](https://leetcode.cn/problems/minimum-operations-to-convert-all-elements-to-zero/)
#### 分析
> [!Note] 将所有元素变为 `0` 的最少操作次数
> 给你一个大小为 `n` 的 **非负** 整数数组 `nums` 。你的任务是对该数组执行若干次（可能为 0 次）操作，使得 **所有** 元素都变为 0。
> 在一次操作中，你可以选择一个子数组 `[i, j]`（其中 `0 <= i <= j < n`），将该子数组中所有 **最小的非负整数** 的设为 0。
> 返回使整个数组变为 0 所需的**最少**操作次数。
> 一个 **子数组** 是数组中的一段连续元素。

**这里需要有一个洞察**：
- 每次我们应该能尽可能把一段子序列的所有最小的非负整数都设为 0，即先把所有最小变为 0，再把所有次小变为 0
	- 推论：单调增长的序列中，该序列中任意一个元素，不和其他元素在**同一次**操作被变为 `0`, 都要算一次
	- **推论**：如果两个数之间有一个**更小的数**隔开，则需要额外的一次操作。

**因此我们可以维护一个单调栈**。如果进栈数 `a` 其 `<` 栈顶，则说明其把栈顶和其他元素隔开。那我们需要弹出栈顶并把次数 `++`。

遍历结束后，栈中就是单调的，每个元素需要一个次数，所以把结果加上栈的大小。

> [!Note] 如果还不清楚
> 有另一个思路：假如你构成了这样一个序列 `12345 2`, 这个 `2` 的加入意味着前面序列的 `2345` 可可以和 `2` 构成一个闭的子序列，对 `23452` 做分治的操作，合并到全序列一定是最优的。
> **在分治的意义**上，我们 `pop` 了 `2345` 并记录次数，实际是完成了这个子序列的计算（新加入的 `2` 先不算，我们可以留到最后一次算）
> 所以，我们维护单调栈的过程，就是不停的完成分治计算每一小块的过程。

#### 代码

```cpp
class Solution {
public:
    int minOperations(vector<int>& nums) {
        vector<int> st;
        int ans = 0;
        for (int a : nums) {
            while (!st.empty() && st.back() > a) {
                ans++;
                st.pop_back();
            }
            if (a == 0) continue;
            if (st.empty() || st.back() < a) {
                st.push_back(a);
            }
        }
        return ans+st.size();
    }
};

```


## LogTrick
[知乎-LogTrick](https://zhuanlan.zhihu.com/p/1933215367158830792z)

这是一个利用特殊性质化简迭代的问题大类。

### [蓝桥杯 2622 和与乘积 ](https://www.dotcpp.com/oj/problem2622.html)
#### 题面
给定一个数列` A = (a1, a2, · · · , an)`，问有多少个区间 `[L, R]` 满足区间内元素的乘积等于他们的和，即` aL · aL+1 · · · aR = aL + aL+1 + · · · + aR `。

##### 输入格式

输入第一行包含一个整数 `n`，表示数列的长度。  
第二行包含 `n` 个整数，依次表示数列中的数 `a1, a2, · · · , an`。  

##### 输出格式

输出仅一行，包含一个整数表示满足如上条件的区间的个数。

#### 思路

如果元素都是 `>1` 的，容易知道乘法的增长速度远大于加法。
> [!Note] 解读
> 可严格证明：如果 `[L, R]` 满足 `sum_lr < product_lr`, 则 `[L, R+k], for some k`, 都 `sum_lk < product_lk`


> 但是本题有 `1` 元素，我们单独处理。把 `>1` 的元素单挑出来。记录其下标。这样可以减少溢出


> [!Question] 怎么处理 `1` 元素呢？
> `1` 元素有个有趣的性质：在序列和 `sum_ij`、序列乘积 `product_ij` 中，**有且仅有** `1` 元素加入序列， `sum_ij` 可以单调增加 `1` 而 `product_ij` 不变。
> 这给了一个 `insight`，我们可以计算 `int dis = product_ij - sum_ij`, 即 `product` 高于 `sum` 的部分，并提前计算好每个非 `1` 的元素，**向左**有多少连续的 `1` (`L1_Count)`，**向右**则是 `R1_Count`
> - 计算连续的 `1` 的数量可以考虑用**动态规划**，在 `O(n)` 内完成。
> - 如果左右两边的 `1` 的总数不够弥补 `dis`，则可以直接 `break`，因为此段以 `i` 开头的序列无法通过左右 `+1` 来构成答案。
> - 如果可以，则利用**滑动窗口**确定滑动的边界。右边的 `1` 最多用 `r = min(rones, dis)` 个，左边的最多用 `l=min(lones, dis)` 个，总体来说方案数是滑动的，`l + r - dis +1` 个
> 	- 代码中用的是一个更严谨的方法。通过左边用多少个 ：`k`，来构造不等式来说的。道理是一样的。



```cpp
#include <iostream>
#include <vector>
#include <numeric>
#include <algorithm>
#include <cmath>
#include <cstring> // For memset, though std::vector is preferred
#define endl "\n"

using namespace std;

// N 应该略大于最大可能的元素数量
const int N_MAX = 200005;

// a 数组为原始数据数组
int a[N_MAX];
// sum 数组记录前缀和数组 (使用 long long 防止溢出，尽管元素值较小)
long long sum[N_MAX];

// b 数组为 a 中值不为 1 的元素所构成的数组
int b[N_MAX];
// id[i] 表示在 b 数组中下标为 i 的元素原始下标 (在 a 数组中的下标)
int id[N_MAX];

// L1[i] 存储紧邻 i 左侧的连续 '1' 的数量
int L1_count[N_MAX];
// R1[i] 存储紧邻 i 右侧的连续 '1' 的数量
int R1_count[N_MAX];

int n;
long long ans = 0;
int blen = 0;

void solve() {
    // 1. 输入和预处理前缀和
    if (!(cin >> n)) return;
    ans += n; // 每个单独元素 (i=j) 都是一个答案 (因为 a[i] == a[i])

    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        sum[i] = sum[i - 1] + a[i];

        if (a[i] != 1) {
            // 把不为 1 的元素放到 b 数组中去
            b[++blen] = a[i];
            id[blen] = i; // 记录原始的下标
        }
    }
    
    // 2. 预处理 L1_count 和 R1_count
    // L1_count[i]: 紧邻 a[i] 左侧连续 '1' 的数量
    for (int i = 1; i <= n; i++) {
        if (a[i] == 1) {
            // 如果 a[i] 是 1, 它的左边连续 1 的数量是它左边那个元素的数量 + 1
            L1_count[i] = L1_count[i - 1] + 1;
        } else {
            // 如果 a[i] 不是 1, 紧邻其左侧的 1 数量为 0
            L1_count[i] = 0;
        }
    }
    
    // R1_count[i]: 紧邻 a[i] 右侧连续 '1' 的数量
    for (int i = n; i >= 1; i--) {
        if (a[i] == 1) {
            // 如果 a[i] 是 1, 它的右边连续 1 的数量是它右边那个元素的数量 + 1
            R1_count[i] = R1_count[i + 1] + 1;
        } else {
            // 如果 a[i] 不是 1, 紧邻其右侧的 1 数量为 0
            R1_count[i] = 0;
        }
    }

    // 3. 遍历由非 '1' 元素构成的子数组 B[i...j]
    for (int i = 1; i <= blen; i++) {
        long long current_multi = 1;
        int idx1 = id[i]; // 左起点的原始下标

        for (int j = i; j <= blen; j++) {
            // 计算 B[i...j] 的乘积
            current_multi *= b[j];

            // 剪枝: 乘积增长过快，直接大于所有元素的最大和，后续不可能再相等
            if (current_multi > sum[n]) {
                break;
            }
            
            // 跳过 i=j (单独一个元素的子数组已在 ans+=n 中计算)
            if (i == j) continue;

            int idx2 = id[j]; // 右边界限点的原始下标

            // 计算 A[idx1...idx2] 的实际和
            long long current_sum = sum[idx2] - sum[idx1 - 1];

            // dis 是我们需要通过两侧 '1' 元素弥补的差值
            long long dis = current_multi - current_sum;

            if (dis < 0) {
                // 和大于乘积，且数组元素都 >= 1，随着 j 增大，乘积会增长更快，dis 可能会变大
                continue;
            }

            // 计算方案数
            // 需要 Dis 个 '1'，左侧有 X 个可用，右侧有 Y 个可用

            // 注意：我们取的是 idx1 左边紧邻的 1 块，和 idx2 右边紧邻的 1 块
            long long X = L1_count[idx1 - 1]; // idx1 左边紧邻的 1 块数量
            long long Y = R1_count[idx2 + 1]; // idx2 右边紧邻的 1 块数量
            
            if (X + Y < dis) {
                // 两侧 '1' 的总数不够所需差值，条件不可能成立
                continue;
            } else {
                // 有足够的 '1' 来弥补差值 Dis
                
                // k 是从左侧 X 个 '1' 中选取的数量
                /[2536. 子矩阵元素加 1](https://leetcode.cn/problems/increment-submatrices-by-one/)/ k 必须满足:
                // 1. 0 <= k <= X
                // 2. 0 <= Dis - k <= Y  => Dis - Y <= k <= Dis
                
                // k 的下限 (L_bound)
                long long L_bound = max(0LL, dis - Y);
                // k 的上限 (R_bound)
                long long R_bound = min(X, dis);
                // 实际是一个滑动窗口
                
                // 方案数 = R_bound - L_bound + 1
                // 必须保证 R_bound >= L_bound
                if (R_bound >= L_bound) {
                    ans += R_bound - L_bound + 1;
                }
            }
        }
    }

    cout << ans << endl;
}

int main() {
    // 提高 I/O 效率
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    solve();
    return 0;
}
```

## 前缀和+Trie（反向插入）

### [820. 单词的压缩编码](https://leetcode.cn/problems/short-encoding-of-words/)

#### 题面

给定一个单词列表，将这个列表压缩到一个**索引字符串** `S` 中，每个单词以 `#` 结尾。例如 `["time", "me", "bell"]` 可以压缩为 `"time#bell#"`（`me` 是 `time` 的后缀，不需要重复编码）。返回 `S` 的最小长度。

#### 思路

**核心洞察**：如果一个单词是另一个单词的**后缀**，则它不需要被编码（已被覆盖）。

将每个单词**反转**后插入 Trie，则后缀匹配转化为**前缀匹配**。

- 插入时，Trie 节点的 `count` 记录有多少字符"经过"了该节点（即有多少个单词以该节点为前缀）
- 插入完成后，检查每个单词的**末尾节点**：
  - `count == 0`：没有其他单词经过该节点 → 该单词不是任何单词的后缀 → 需要编码
  - `count > 0`：有其他单词经过该节点 → 该单词是某个更长单词的后缀 → 不需要编码

> **为什么要反转？** 后缀匹配在 Trie 中不好直接做（Trie 擅长前缀匹配），反转后就变成前缀匹配了。

#### Code

```cpp
class TrieNode{
    TrieNode* children[26];
public:
    int count;  // 经过该节点的字符数
    TrieNode(){
        for(int i = 0;i<26;i++){
            children[i] = NULL;
            count=0;
        }
    }

    TrieNode* get(char c){
        if(!children[c-'a']){
            children[c-'a'] = new TrieNode();
        }
        count++;  // 有字符经过此节点
        return children[c-'a'];
    }
};

class Solution {
public:
    int minimumLengthEncoding(vector<string>& words) {
        TrieNode* root = new TrieNode();
        int n = words.size();
        unordered_map<TrieNode*, int> Hash;

        for(int i=0;i<n;i++){
            string& word = words[i];
            TrieNode* cur = root;
            // 反转插入
            for(int j=word.size()-1; j>=0; j--){
                cur = cur->get(word[j]);
            }
            Hash[cur] = i;  // 记录单词末尾节点
        }

        int ans=0;
        for(auto&[node, i]: Hash){
            // count == 0: 没有其他单词经过 → 不是后缀 → 需要编码
            if(node->count == 0){
               ans += words[i].size() + 1;  // +1 是 '#'
            }
        }
        return ans;
    }
};
```

#### 关键细节

- 末尾节点的 `count` 永远为 0（因为 `get()` 是在**当前节点**上自增，然后返回**子节点**，末尾节点从未被调用 `get()`）
- 如果一个单词是另一个单词的后缀，反转后它会在 Trie 中"中途"结束，其末尾节点的 `count > 0`
- 时间复杂度 $O(\sum |word|)$，空间复杂度 $O(\sum |word| \cdot \Sigma)$

---

## 前缀和+差分数组
一对苦命鸳鸯（逆运算）

### [2536. 子矩阵元素加 1](https://leetcode.cn/problems/increment-submatrices-by-one/)


### [3381. 长度可被 K 整除的子数组的最大元素和](https://leetcode.cn/problems/maximum-subarray-sum-with-length-divisible-by-k/)
这题有一个很有意思的见解

所谓长度可被 K 整除，想到就是前缀和的下标满足模 `k` 同余即可。
为了维护之前前缀和的最大值
#### Code
```cpp
class Solution {
public:
    long long maxSubarraySum(vector<int>& nums, int k) {
        long long ans =  LONG_LONG_MIN;
        int n = nums.size();

        // index from 0
        // kSum[i]: the minimum sum from all 0 to j, where j % k == i
        vector<long long> kSum(k, LONG_LONG_MAX/2);
        // it means the j%k==0; so the minimum should be init as 0;
        // i%k==0, i ranging from 1 to n. 
        // Note edge: if you select elements from 0 to i, then you select is preSum[i+1] - kSum[0]; so kSum means select nothing at first. you should init it as 0
        kSum[0]=0;

        vector<long long > preSum(n+1);
        for(int i=1;i<=n;i++){
            // preSum[i] : sum of 0 to i-1, len is i
            preSum[i] = preSum[i-1] + nums[i-1];
            ans = max(ans,preSum[i] - kSum[(i)%k]);
            // printf("at %d round, preSum is %d,  kSum is %ld, ans is %d\n",i,preSum[i], kSum[i%k],ans);
            kSum[(i)%k] = min(kSum[(i)%k], preSum[i]);
        }


        return ans;
    }
};
```

## Sliding Window
### [3652. 按策略买卖股票的最佳时机](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-using-strategy/)
给你两个整数数组 `prices` 和 `strategy`，其中：

- `prices[i]` 表示第 `i` 天某股票的价格。
- `strategy[i]` 表示第 `i` 天的交易策略，其中：
    - `-1` 表示买入一单位股票。
    - `0` 表示持有股票。
    - `1` 表示卖出一单位股票。

同时给你一个 **偶数** 整数 `k`，你可以对 `strategy` 进行 **最多一次** 修改。一次修改包括：

- 选择 `strategy` 中恰好 `k` 个 **连续** 元素。
- 将前 `k / 2` 个元素设为 `0`（持有）。
- 将后 `k / 2` 个元素设为 `1`（卖出）。

**利润** 定义为所有天数中 `strategy[i] * prices[i]` 的 **总和** 。

返回你可以获得的 **最大** 可能利润。

**注意：** 没有预算或股票持有数量的限制，因此所有买入和卖出操作均可行，无需考虑过去的操作。

**注意**： `k` 都是偶数

#### 思路
做这个题的时候，由于 k 是连续的一个区间，容易想到用滑动窗口。
我们可以在这个窗口里统计：我们的修改策略的增益值 `new_ans`, 同时维护一个所有窗口中增益值的最大值 `max_diff`
由于这个滑动窗口在移动的时候，只需要增加最右侧新的增益值，在窗口满的时候，需要去掉左侧增益值。由于窗口移动，`k/2` 也会改变，我们还需要把 `mid = (new_l + new_r)/2` 处的增益值做一个修改，具体来说是 `stragegy : 1 -> 0`, 即差了一个 `prices[mid]`

滑动窗口的更新相当简单，可以退化成一个 `l，r` 下标来维护。

最后判断，如果增益值为正，即返回增益值+不作修改时候的答案 `max_diff + ans`
否则，返回原答案。

时间复杂度为 $O(n)$, 一次遍历。


#### Code
```cpp
class Solution {
public:
    long long maxProfit(vector<int>& prices, vector<int>& strategy, int k) {
        int n=prices.size();
        deque<int> q;

        long long ans = 0;
        long long new_ans =0;
        long long max_diff=0;
        int l=0;
        int r=k-1;
        for(int i=0;i<n;i++){
            ans+=prices[i] * strategy[i];
            // maintain a sliding window by index
            if(i<=(l+r)/2){
                new_ans+= prices[i] * (0-strategy[i]);
            }
            else if(i<=r){
                new_ans+=prices[i] * (1-strategy[i]);
                max_diff=max(new_ans,max_diff);
            }
            // i>r
            else{
                int old_l = l;
                l++;
                r++;
                new_ans-=prices[old_l] * (0-strategy[old_l]);
                new_ans+=prices[r] * (1-strategy[r]);
                // update mid;
                int mid=(l+r)/2;
                new_ans-=prices[mid];
                max_diff=max(new_ans,max_diff);
            }
        }
        max_diff = max(max_diff, new_ans);
        return max_diff>0? max_diff+ans : ans;
    }
};
```
### 贪心
https://leetcode.cn/problems/maximum-running-time-of-n-computers/solutions/1214304/er-fen-da-an-de-checkhan-shu-de-si-kao-f-g8no/
- 二分题。
- 


## 树上动态规划

### [3562. 折扣价交易股票的最大利润](https://leetcode.cn/problems/maximum-profit-from-trading-stocks-with-discounts/)

## 记忆化搜索和动态规划
### [188. Best Time to Buy and Sell Stock IV](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-iv/)
#### 思路

#### Code

**如果用记忆化搜索**：

这里要注意边界情况：
- 如果 `j<0`，即不合法的购买，我们直接返回不合法的值，用 `INT_MIN` 即 `-inf`
- 如果是不合法的天 `i<0`，不可能 hold，但是不持有股票的话，是可以看作合法的边界转移的

```cpp
class Solution {
public:
    int maxProfit(int k, vector<int>& prices) {
        int n=prices.size();
        vector memo(n, vector<array<int,2>>(k+1, {-1,-1}));
        auto dfs=[&](this auto&&dfs, int i, int j, bool hold) ->int {
            if(j<0){
                // not valid
                return INT_MIN/2;
            }
            if(i<0){
                return hold? INT_MIN /2 :0;
            }

            int&res=memo[i][j][hold];
            if(res!=-1){
                return res;
            }

            // buy one, and sell one, is a traction
            if(hold){
                // j-1 in buy
                res = max(dfs(i-1, j-1,false)-prices[i], dfs(i-1, j,true));
                return res;
            }
            else{
                res = max({dfs(i-1, j, false), dfs(i-1, j, true)+prices[i]});
            }

            return res;
        };

        return dfs(n-1, k, false);
    }
};
```

**格外注意一个细节**：我们只需要在卖出或者买入的时候，**记录交易次数的变化**，即 `j-1`。重复记录是不合乎题意的。

1:1转化为递推：

```cpp
class Solution {
public:
    int maxProfit(int k, vector<int>& prices) {
        int n=prices.size();
        vector dp(n+1, vector<array<int,2>>(k+2, {INT_MIN/2 ,INT_MIN/2}));
        // init: -1 th day, cannot hold
        for(int j=1;j<=k+1;j++){
            dp[0][j][0]=0;
        }

        for(int i=0;i<n;i++){
            for(int j=1;j<=k+1;j++){
                // j: times we sell
                dp[i+1][j][0] =
                    max(dp[i][j][0], dp[i][j-1][1]+prices[i]);
                dp[i+1][j][1] =
                    // only one need to decline the j
                    max(dp[i][j][0]-prices[i], dp[i][j][1]);
            }
        }
        return dp[n][k+1][0];

    }
};
```
这里我们仅在买入的时候记录交易次数。


#### 2054. 两个最好的不重叠活动

```cpp
/*
 * @lc app=leetcode.cn id=2054 lang=cpp
 *
 * [2054] 两个最好的不重叠活动
 */

// @lc code=start
#include <algorithm>
#include <vector>


// 注意卡常问题：排序用引用更快
using namespace std;
class Solution {
public:
    int maxTwoEvents(vector<vector<int>>& events) {
        int n=events.size();    
        // sort this events:
        // first startTime increasing, second decreasing the value
        sort(events.begin(), events.end(), [&](vector<int>& a, vector<int>& b){
            return a[1]<b[1];
        });

        // Greedy:
        int res=0;
        // 0-1 bag
        // dp[i]
        std::vector<int> dp(n+1);

        for(int i=1;i<=n;i++){
            vector<int> E=events[i-1];
            int l = E[0];
            int r = E[1];
            int v = E[2];

            auto it = std::lower_bound(events.begin(), events.begin()+i-1, l,
            // const & is more quickly
            [&](const vector<int>& E, int start){
                // 二分搜索之前的结束时间更早的一个
                return E[1] < start;
            });
            // 维护，需要找到之前的结束时间最晚的

            int idx = it - events.begin();
            // update
            // update this
            dp[i] = max(dp[i-1], v);
            res = max(res, dp[idx] + v);
        }

        return res;
    }
};
// @lc code=end


```

### 带状态压缩的动态规划 [1411. 给 N x 3 网格图涂色的方案数](https://leetcode.cn/problems/number-of-ways-to-paint-n-3-grid/)

这题我们状态很多，怎么有效的进行快速检查呢？这里可用一个二进制小 trick: 将状态拼接成 key 保存。


```cpp
/*
 * @lc app=leetcode.cn id=1411 lang=cpp
 *
 * [1411] 给 N x 3 网格图涂色的方案数
 */

// @lc code=start
#include <bits/stdc++.h>
#include <unordered_map>
using namespace std;

unordered_map<int, int> memo;
const int MOD=1'000'000'000+7;

#define COLOR_PARSE(row, pos) (((row) >> ((pos) * 2)) & 3)

int dfs(int i, int j, int preRow, int curRow, int n) {
    if (i == 0) return 1;
    if (j == 3) return dfs(i - 1, 0, curRow, 0, n);

    int key = (i << 14) | (j << 12) | (preRow << 6) | curRow;
    if (memo.count(key)) return memo[key];

    long long res = 0;
    for (int color = 0; color < 3; color++) {
        // 关键：判断是否与【上一行同列】冲突 (i < n 表示上面有行)
        bool conflict_up = (i < n) && (COLOR_PARSE(preRow, j) == color);
        // 关键：判断是否与【左侧同排】冲突
        bool conflict_left = (j > 0) && (COLOR_PARSE(curRow, j - 1) == color);

        if (conflict_up || conflict_left) continue;

        res = (res + dfs(i, j + 1, preRow, curRow | (color << (j * 2)), n)) % MOD;
    }
    return memo[key] = (int)res;
}



class Solution {
public:
    int numOfWays(int n) {
        return dfs(n, 0, 0, 0, n);
    }
};
// @lc code=end


```

### 最长公共子序列的衍生版: [712. 两个字符串的最小ASCII删除和](https://leetcode.cn/problems/minimum-ascii-delete-sum-for-two-strings/)

#### 思路
本题要求两个字符串的最小 ASCII 删除和，删除某些字符之后，让这两个字符串相等，且删掉的字符 ASCII 加和最小。

两个字符串的总字符 ASCII 加和是一个定值，问题等价为求 ASCII 和最大的公共子序列

即转化为求和最大的公共子序列问题。典型的动态规划。

本题 `s1.length, s2.length` 都控制在 1000 以内，小写字符 ASCII 控制在 200 以内，不会爆 int。

做动态规划就好了。

用 $dp[i,j]$ 表示 $s_{1}[i, \dots]$ 和 $s_{2}[j, \dots]$ 的最大公共子序列和，则转移方程：
$$
dp[i,j]=\begin{cases}
dp[i+1,j+1]+s_{1}[i],s_{1}[i]=s_{2}[j] \\
\min\left\{ dp[i+1,j],dp[i,j+1] \right\} 
\end{cases}
$$
#### Code
```cpp
/*
 * @lc app=leetcode.cn id=712 lang=cpp
 *
 * [712] 两个字符串的最小ASCII删除和
 */

// @lc code=start
#include<bits/stdc++.h>
using namespace std;
class Solution {
public:
    int minimumDeleteSum(string s1, string s2) {
        int n = s1.size();
        int m = s2.size();
        
        // dp[i][j] 表示 s1[i...] 和 s2[j...] 的最大公共 ASCII 子序列和
        // 多开一行一列处理空字符串的情况（初始化为0）
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

        // 从后往前倒序遍历
        for (int i = n - 1; i >= 0; i--) {
            for (int j = m - 1; j >= 0; j--) {
                if (s1[i] == s2[j]) {
                    // 字符匹配，保留该字符
                    dp[i][j] = s1[i] + dp[i + 1][j + 1];
                } else {
                    // 字符不匹配，取删除其中一个后的最大值
                    dp[i][j] = max(dp[i + 1][j], dp[i][j + 1]);
                }
            }
        }

        // 计算所有字符的总 ASCII 和
        int totalSum = 0;
        for (char c : s1) totalSum += c;
        for (char c : s2) totalSum += c;

        // 最终结果 = 总和 - 2 * 最大公共 ASCII 和
        return totalSum - 2 * dp[0][0];
    }
};
// @lc code=end
```

别忘了边界情况。这里用 $(n+1,m+1)$ 的 $dp$ 数组更方便。边界可以由空字符串转移过来。
## 二分+BFS

### [1970. 你能穿过矩阵的最后一天](https://leetcode.cn/problems/last-day-where-you-can-still-cross/)

#### 题面

给你一个下标从 **1** 开始的二进制矩阵，其中 `0` 表示陆地，`1` 表示水域。同时给你 `row` 和 `col` 分别表示矩阵中行和列的数目。

一开始在第 `0` 天，**整个** 矩阵都是 **陆地** 。但每一天都会有一块新陆地被 **水** 淹没变成水域。给你一个下标从 **1** 开始的二维数组 `cells` ，其中 `cells[i] = [ri, ci]` 表示在第 `i` 天，第 `ri` 行 `ci` 列（下标都是从 **1** 开始）的陆地会变成 **水域** （也就是 `0` 变成 `1` ）。

你想知道从矩阵最 **上面** 一行走到最 **下面** 一行，且只经过陆地格子的 **最后一天** 是哪一天。你可以从最上面一行的 **任意** 格子出发，到达最下面一行的 **任意** 格子。你只能沿着 **四个** 基本方向移动（也就是上下左右）。

请返回只经过陆地格子能从最 **上面** 一行走到最 **下面** 一行的 **最后一天** 。

**示例 1：**

![](https://assets.leetcode.com/uploads/2021/07/27/1.png)

```
输入：row = 2, col = 2, cells = [[1,1],[2,1],[1,2],[2,2]]
输出：2
解释：上图描述了矩阵从第 0 天开始是如何变化的。
可以从最上面一行到最下面一行的最后一天是第 2 天。
```

**示例 2：**

![](https://assets.leetcode.com/uploads/2021/07/27/2.png)

```
输入：row = 2, col = 2, cells = [[1,1],[1,2],[2,1],[2,2]]
输出：1
解释：上图描述了矩阵从第 0 天开始是如何变化的。
可以从最上面一行到最下面一行的最后一天是第 1 天。
```

**示例 3：**

![](https://assets.leetcode.com/uploads/2021/07/27/3.png)

```
输入：row = 3, col = 3, cells = [[1,2],[2,1],[3,3],[2,2],[1,1],[1,3],[2,3],[3,2],[3,1]]
输出：3
解释：上图描述了矩阵从第 0 天开始是如何变化的。
可以从最上面一行到最下面一行的最后一天是第 3 天。
```

#### 思路
这种最小天数问题，可以考虑用二分搜索来做。

那么二分搜索的 `check` 函数如何写作呢？用 BFS 就可以了
从第一行开始搜索, 枚举四个方向，同时做一下记忆化，用 `grid` 标记走过的地方。

这里注意本题的下标都是从 `1` 开始的

```cpp
/*
 * @lc app=leetcode.cn id=1970 lang=cpp
 *
 * [1970] 你能穿过矩阵的最后一天
 */

// @lc code=start
#include <bits/stdc++.h>
using namespace std;
class Solution {
  public:
    int latestDayToCross(int row, int col, vector<vector<int>>& cells) {
        int left = 1, right = cells.size(), ans = 0;

        auto check = [&](this auto&& dfs, int day) -> bool {
            vector<vector<int>> grid(row, vector<int>(col, 0));
            queue<pair<int, int>> q;
            for (int i = 0; i < day; i++) {
                grid[cells[i][0] - 1][cells[i][1] - 1] = 1;
            }

            for (int i = 0; i < col; i++) {
                if (grid[0][i] == 0) {
                    q.push({0, i});
                    // visited
                    grid[0][i] = 1;
                }
            }

            // init the directions
            int dx[] = {0, 0, 1, -1};
            int dy[] = {1, -1, 0, 0};

            while (!q.empty()) {
                auto [r, c] = q.front();
                q.pop();
                // do the bfs
                if (r == row - 1) {
                    return true;
                }

                int nr = 0;
                int nc = 0;
                for (int i = 0; i < 4; i++) {
                    nr = r + dy[i];
                    nc = c + dx[i];
                    if (nr >= 0 && nr < row && nc >= 0 && nc < col &&
                        grid[nr][nc] == 0) {
                        grid[nr][nc] = 1;
                        q.push({nr, nc});
                    }
                }
            }

            // don't hit, return false;
            return false;
        };
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (check(mid)) {
                ans = mid;
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return ans;
    }
};
// @lc code=end

```

### [洛谷P4310 绝世好题](https://www.luogu.com.cn/problem/P4310)
这题很有趣, 乍一看是个普通 dp，但是 `O(n^2)` 会超时。
联想到 `&` 的性质，我们知道一个满足条件的子序列 $[i,j]$, 若对 $\forall k\in[i+1,j],a[k]\&a[k-1]\neq{0}$，则我们知道，他们两两之间一定有一个二进制 `bit` 是 1. 像桥梁一样把它们串联在一起。

**这实际是一个状态压缩**。

则我们可维护以每一个二进制位结尾，其最长子序列的长度。
转移关系：每一个新的数 `x` 到来，都根据这个数各个位是否为 1，更新所有可能的二进制位的最长子序列长度。

- 如果 `x` 的第 `j` bit 为 1，则 `x` 可以从之前的 `j` bit 的最长子序列转移来，并+1.
- 在更新完 `x` 的所有 bit 的新值之后，我们发现，可以通过 `x` 的这些新 bit 来作为桥梁，串联之前的数。即我们要更新 `j` bit 结尾的最长子序列（反向更新）。
	- 更新成 `x` 的所有 bit 中，能伸的最长的值，作为之前结尾 bit 的新值。


```cpp
#include <algorithm>
#include<bits/stdc++.h>
#include <sys/signal.h>
using namespace std;
int Solution(int&n, vector<int>&a)
{
    // sliding window;
    // special case:
    if(n==1){
        return 0;
    }
    // 用dp表示第k位为1的最大结果。
    // 用位运算是一种聪明的方法。因为其将O(n)转化为了O(n*log m),其中m是数的最大值
    vector<int> dp(32,0);

    for(int i=0;i<n;i++){
        int now=1;
        for(int j=0;j<31;j++){
            if((a[i] & (1<<j) )!= 0){
                // 统计当前数可以从哪些二进制位数转移过来，更新不同转移中的最大值now
                now = max(now, dp[j]+1);
            }
        }

        for(int j=0;j<31;j++){
            if(a[i]&(1<<j)){
                dp[j] = now;
            }
        }
    }

    return *max_element(dp.begin(),dp.end());
}
int main()
{
    int n=0;
    cin>>n;
    vector<int> a(n);
    for(int i=0;i<n;i++){
        cin>>a[i];
    }
    int ans=Solution(n,a);
    cout<<ans<<endl;
    return 0;
}
```

### BFS 板子题 [3629. 通过质数传送到达终点的最少跳跃次数](https://leetcode.cn/problems/minimum-jumps-to-reach-end-via-prime-teleportation/)
给你一个长度为 `n` 的整数数组 `nums`。
你从下标 0 开始，目标是到达下标 `n - 1`。

在任何下标 `i` 处，你可以执行以下操作之一：

- **移动到相邻格子**：跳到下标 `i + 1` 或 `i - 1`，如果该下标在边界内。
- **质数传送**：如果 `nums[i]` 是一个**质数** `p`，你可以立即跳到任何满足 `nums[j] % p == 0` 的下标 `j` 处，且下标 `j != i` 。

返回到达下标 `n - 1` 所需的 **最少** 跳跃次数。

**质数** 是一个大于 1 的自然数，只有两个因子，1 和它本身。

- 这个题的关键是构造出这样一个无向图：
	- 左右挨着的下标连通
	- 按照质数规则，`nums[j] % p == 0` 的下标 `j`，且 `j != i` 的也可以连通
- 我们要返回的答案即 BFS 的层数..


#### Code
```cpp
const int MX = 1'000'001;
vector<int> prime_factors[MX];

int init = [] {
    for (int i = 2; i < MX; i++) {
        if (prime_factors[i].empty()) { // i 是prime
            for (int j = i; j < MX; j += i) {
                // insert prime
                prime_factors[j].push_back(i);
            }
        }
    }
    return 0;
}();

class Solution {
public:
    int minJumps(vector<int>& nums) {
        int n = nums.size();
        unordered_map<int, vector<int>> groups;
        // init the graph
        for (int i = 0; i < n; i++) {
            for (int p : prime_factors[nums[i]]) {
                // 质数i可以跳转到其因子的下标处
                groups[p].push_back(i);
            }
        }

        // form the bfs
        queue<int> q;
        vector<bool> vis(n, false);
        vis[0] = true;
        q.push(0);
        int ans = 0;

        while (!q.empty()) {
            int sz = q.size();
            for (int i = 0; i < sz; i++) {
                int u = q.front();

                q.pop();

                if (u == n - 1) {
                    return ans;
                }
                auto& idx = groups[nums[u]];
                idx.push_back(u + 1);
                if (u > 0) {
                    idx.push_back(u - 1);
                }
                // update queue
                for (auto j : idx) {
                    if (!vis[j]) {
                        vis[j] = true;
                        q.push(j);
                    }
                }
                
                groups[nums[u]].clear();
            }
            ans++;
        }
        return ans;
    }
};
```

#### After words..
细节：
- 我们用埃氏筛法获得可跳转的列表（建图）
- 为了不超时，你每次应该清除 `group[nums[u]]`，即 `group[nums[u]].clear()`，这样我们就不会发生重复的检查是否 `vis[j]`（因为质因子的特殊性，我们总是在第一次就访问了所有因为质因子关系的**边**，后面再访问必然不是最短路径）
- 这会使得时间复杂度从 $O(n^{2})$ 到 $O(n)$


### [153. 寻找旋转排序数组中的最小值](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)
#### 题面
已知一个长度为 `n` 的数组，预先按照升序排列，经由 `1` 到 `n` 次 **旋转** 后，得到输入数组。例如，原数组 `nums = [0,1,2,4,5,6,7]` 在变化后可能得到：

- 若旋转 `4` 次，则可以得到 `[4,5,6,7,0,1,2]`
- 若旋转 `7` 次，则可以得到 `[0,1,2,4,5,6,7]`

注意，数组 `[a[0], a[1], a[2], ..., a[n-1]]` **旋转一次** 的结果为数组 `[a[n-1], a[0], a[1], a[2], ..., a[n-2]]` 。

给你一个元素值 **互不相同** 的数组 `nums` ，它原来是一个升序排列的数组，并按上述情形进行了多次旋转。请你找出并返回数组中的 **最小元素** 。

你必须设计一个时间复杂度为 `O(log n)` 的算法解决此问题。

#### 思路

思路非常明确了，$O(\log n)$ 赤裸的暗示用二分。而且这个数组自带有序。基于一个观察（直接看代码吧）


#### Code
```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int l = -1;
        int r = nums.size()-1;
        // 二分法
        while(l+1 < r){
            int mid = l+(r-l)/2;
            // compare to last element. if nums[mid] > last, then we know mid must be the first segment, then the min element is on (mid, r)
            // else, the min element is on (l, mid)
            (nums[mid]<nums.back() ? r : l) = mid;
        }

        return nums[r];
    }
};
```


# 网易机考

## 守护者放置（STL 熟悉）

第一题：

放置守护者。
输入：
第一行 n, 我们守护者分布位置的坐标也是从 1-n
第二行 m
第 3 到第 m+2 行是 m 行数据，`t, id`

`1<=t<=2`, `1<=id<=n`

规则：守护者放置坐标，应该使得其到其他守护者的最小距离 **最大**

如果 t=1，就删除
t=2，就移除这个守护者，打印移除的 id


```cpp
#include <bits/stdc++.h>
using namespace std;

int n;
unordered_map<int, int> id2pos; // 使用map防止n过大
unordered_map<int, int> pos2id;
set<int> occupied_pos;          // 记录已被占据的位置，自动排序

void Solution(int t, int id) {
    if (t == 1) { // 放置守护者
        if (id2pos.count(id)) return;

        int best_pos = -1;
        int max_dist = -1;

        if (occupied_pos.empty()) {
            best_pos = 1;
        } else {
            // 1. 考虑左边界位置 1
            int first = *occupied_pos.begin();
            if (first > 1) {
                max_dist = first - 1;
                best_pos = 1;
            }

            // 2. 考虑中间空隙
            auto it = occupied_pos.begin();
            while (next(it) != occupied_pos.end()) {
                int l = *it;
                int r = *next(it);
                int d = (r - l) / 2;
                if (d > max_dist) {
                    max_dist = d;
                    best_pos = l + d;
                }
                it++;
            }

            // 3. 考虑右边界位置 n
            int last = *occupied_pos.rbegin();
            if (n - last > max_dist) {
                max_dist = n - last;
                best_pos = n;
            }
        }

        id2pos[id] = best_pos;
        pos2id[best_pos] = id;
        occupied_pos.insert(best_pos);
        cout << best_pos << endl;

    } else { // 移除守护者
		// unordered_map判断有没有元素的方式
        if (!id2pos.count(id)) return;
        int pos = id2pos[id];
        cout << pos << endl;
        
        occupied_pos.erase(pos);
        id2pos.erase(id);
        pos2id.erase(pos);
    }
}

int main() {
    ios::sync_with_stdio(false); // 优化IO
    cin.tie(NULL);
    if (!(cin >> n)) return 0;
    int m;
    cin >> m;
    while (m--) {
        int t, id;
        cin >> t >> id;
        Solution(t, id);
    }
    return 0;
}
```


测试样例：
- input:
```
7 9
1 1
1 2
1 3
2 1
1 4
2 2
1 5
1 6
1 7

```

- output
```
1
7
4
1
1
7
7
2
3
```


