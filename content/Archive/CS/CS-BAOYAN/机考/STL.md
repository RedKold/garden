# STL 机考速查

> 面向 NJU CS 机考的 STL 复习/速查笔记。
> 环境：**C++11 + `-O2`**，可用 `#include <bits/stdc++.h>`（引入全部标准库）。
> 部分 C++17 函数会标注 `(C++17)`，在 C++11 下需自行实现或用 GCC 扩展。
> 配套：[[输入输出]]、[[机考复习建议与3天计划]]。

> **标准说明**：以机考环境的 **C++11** 为基线。个别 snippets 为了简洁用了 `auto` 泛型 lambda（C++14）或结构化绑定 `auto [a,b]`（C++17）；若你的判机严格 C++11，就把泛型 lambda 参数写成具体类型、把 `[a,b]` 拆成 `.first/.second` 即可（下方均已附 C++11 写法）。

---

## 0. 容器速查表

| 容器 | 头文件 | 有序 | 从头/尾插入 | 随机访问 | 适用场景 |
|---|---|---|---|---|---|
| `vector` | `<vector>` | 否 | 尾插高效 | 是 | 主力序列容器，排序、下标访问 |
| `array` | `<array>` | 否 | 否（定长） | 是 | 定长数组，`size()` 安全 |
| `deque` | `<deque>` | 否 | 头尾高效 | 是 | 窗口、双端增删 |
| `list` | `<list>` | 否 | 任意位高效 | 否 | 少用（机考基本用不到） |
| `string` | `<string>` | 否 | 尾插高效 | 是 | 字符串处理 |
| `map` | `<map>` | 是（按 key） | log n | 否 | 需要按序 / `lower_bound` |
| `unordered_map` | `<unordered_map>` | 否 | 均摊 O(1) | 否 | 计数、查询、映射 |
| `set` | `<set>` | 是（按值） | log n | 否 | 去重、求最值、有序成员 |
| `unordered_set` | `<unordered_set>` | 否 | 均摊 O(1) | 否 | 快速去重/成员判断 |
| `priority_queue` | `<queue>` | 堆 | log n | 否 | 求最大/最小，贪心 |
| `stack` | `<stack>` | 否 | 顶 O(1) | 否 | DFS / 括号匹配 |
| `queue` | `<queue>` | 否 | 头尾 O(1) | 否 | BFS |

**结论**：机考 90% 情况逻辑是「`vector` + 排序 + `map`/`unordered_map` + `priority_queue`」。`set` 与 `unordered_set` 负责去重，`deque` 负责滑动窗口。

---

## 1. 常用 `<algorithm>` 算法

所有算法均接收「 `[first, last)` 」迭代器区间，与 `v.begin(), v.end() ` 搭配。

### 1.1 查找

#### `find` / `find_if` —— 找值 / 找满足条件的元素

```cpp
// find: 返回第一个 == val 的迭代器，找不到返回 last
auto it = find(v.begin(), v.end(), val);
if (it != v.end()) { /* 找到 */ }

// find_if: 返回第一个让 pred 为真的迭代器
auto it2 = find_if(v.begin(), v.end(), [](int x){ return x > 0; });
```

- **复杂度 O(n)**。只想判断存不存在，可先放 `unordered_set` / `unordered_map`，查找降到 O(1)。
- `find_if_not` 返回第一个让 `pred` 为假的元素。

#### `count` / `count_if` —— 统计出现次数

```cpp
int cnt = count(v.begin(), v.end(), 1);            // 1 出现多少次
int neg = count_if(v.begin(), v.end(), [](int x){ return x < 0; }); // 负数个数
```

- 返回类型是 `difference_type`（`long long` 级别），机考用 `int` 通常够，但保险起见可用 `auto`。
- 例：统计每行 `'1'` 个数（2024 词频类思路）：

```cpp
int numberOfBeams(vector<string>& bank) {
    int ans = 0, last = 0;
    for (auto& row : bank) {
        int cnt = count(row.begin(), row.end(), '1');
        if (cnt == 0) continue;
        ans += last * cnt;
        last = cnt;
    }
    return ans;
}
```

#### `lower_bound` / `upper_bound` / `binary_search` —— 在有序区间二分

```cpp
// 前提: [first,last) 已按升序（或按 comp 定义的有序）
lower_bound(v.begin(), v.end(), x);  // 第一个 >= x 的迭代器
upper_bound(v.begin(), v.end(), x);  // 第一个 > x 的迭代器
equal_range(v.begin(), v.end(), x);  // 返回 pair(lower, upper)
binary_search(v.begin(), v.end(), x); // 是否存在，bool
```

- 长度为 `n` 时 `logn`；**只能用于已排序**的随机访问容器（`vector`/`array`，`string` 也可），`list`/`set` 用成员函数。
- 常用技巧：
  - `auto it = lower_bound(...)`，`int idx = it - v.begin();` 得到下标。
  - `upper_bound - lower_bound` 就是 x 的个数。

```cpp
sort(v.begin(), v.end());
auto lo = lower_bound(v.begin(), v.end(), 5);
int idx = lo - v.begin();          // 第一个 >=5 的下标
int cnt = upper_bound(v.begin(), v.end(), 5) - lo; // 5 的个数
```

- 自定义比较（如结构体按某字段）：`lower_bound(v.begin(), v.end(), val, comp)`，`comp(a,b)` 表示「a 排在 b 前」。

#### `max_element` / `min_element` —— 求最值及其下标

```cpp
auto mx = max_element(v.begin(), v.end());
auto mn = min_element(v.begin(), v.end());
int maxVal = *mx;                 // 解引用得到值
int maxIdx = mx - v.begin();      // 下标
```

- 支持自定义比较：`max_element(v.begin(), v.end(), [](int a,int b){ return a%10 < b%10; })`。

### 1.2 排序

#### `sort`
```cpp
sort(v.begin(), v.end());                          // 默认升序
sort(v.begin(), v.end(), greater<int>());          // 降序
sort(v.begin(), v.end(), [](const auto& a, const auto& b){
    return a.score > b.score;                       // 按分数降序
});
```

- **`sort` 是不稳定排序**，需要稳定用 `stable_sort`。
- 多关键字排序（先次数降序、再字典序）：

```cpp
sort(v.begin(), v.end(), [](const auto& a, const auto& b){
    if (a.first != b.first) return a.first > b.first; // 次数降序
    return a.second < b.second;                        // 字典序升序
});
```

#### `partial_sort` / `nth_element` —— 只要前 k 个 / 求第 k 大

```cpp
// 只要最小的 k 个（已排序），比全 sort 快
partial_sort(v.begin(), v.begin() + k, v.end());

// 把第 k 个放到最终位置，左边都 <= 它，右边都 >= 它，O(n)
nth_element(v.begin(), v.begin() + k, v.end());
int kth = v[k]; // 第 k 小（第 0 小是 v[0]）
```

- 求「前 k 大」：`nth_element(begin, begin + k, end, greater<int>())`。
- 注意 `nth_element` 的区间是半开，`begin + k` 就是要定位的那个位置。

#### `is_sorted` / `is_sorted_until`
```cpp
is_sorted(v.begin(), v.end());       // 是否升序
is_sorted(v.begin(), v.end(), greater<int>());
```

### 1.3 数值 / 变换（`<numeric>`）

#### `accumulate` —— 求和
```cpp
#include <numeric>
int sum = accumulate(v.begin(), v.end(), 0);     // 初始值 0
long long sum = accumulate(v.begin(), v.end(), 0LL); // 防溢出用 LL
// 自定义操作: 求乘积
int prod = accumulate(v.begin(), v.end(), 1, multiplies<int>());
```

#### `iota` —— 填入连续整数
```cpp
iota(v.begin(), v.end(), 0);  // v = [0,1,2,...,n-1]
```
- 适合「建下标数组，按值排序」或题号映射。

#### `partial_sum` / `adjacent_difference` / `inner_product`
```cpp
partial_sum(v.begin(), v.end(), res.begin());   // 前缀和
inner_product(a.begin(), a.end(), b.begin(), 0); // 点积
```

### 1.4 去重

`unique` 让相邻重复项坍缩，返回**新的逻辑末尾**（不改变 `size`），通常配合 `erase`：

```cpp
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());   // 经典去重
```

- 不去重地取「去重后序列」可用 `unique_copy` 到新容器。

### 1.5 反转 / 旋转 / 全排列

#### `reverse`
```cpp
reverse(v.begin(), v.end());
reverse(s.begin() + 1, s.end() - 1);   // 对子串反转
```

#### `rotate` —— 循环移动
```cpp
// 以 middle 为新的起点
rotate(v.begin(), v.begin() + k, v.end()); // 整体左移/循环
```

#### `next_permutation` / `prev_permutation` —— 枚举全排列
```cpp
sort(v.begin(), v.end());
do {
    // 处理当前排列
} while (next_permutation(v.begin(), v.end()));
```

- 从「字典序当前排列」变到下一个；`prev_permutation` 相反
- 重复到最后一个后会返回 `false` 并把序列重置为升序
- **前提**：先排序，才能遍历所有排列。

### 1.6 删除 / 填充 / 拷贝

#### `remove` / `remove_if` —— 逻辑删除（需配合 erase）
```cpp
v.erase(remove(v.begin(), v.end(), val), v.end());   // 删掉所有 == val
v.erase(remove_if(v.begin(), v.end(), [](int x){return x%2==0;}), v.end());
```

#### `fill` / `fill_n` / `assign`
```cpp
fill(v.begin(), v.end(), 0);
fill_n(v.begin(), n, 0);
v.assign(n, 0);      // vector 整体赋值为 n 个 0
```

#### `copy` / `copy_n` / `move` / `transform`
```cpp
copy(a.begin(), a.end(), b.begin());          // 复制
copy(a.begin(), a.end(), back_inserter(b));   // 追加到 b
reverse(s.begin(), s.end());                  // 字符串反转
transform(a.begin(), a.end(), a.begin(), [](int x){ return x*x; });
```

### 1.7 判断 / 归并 / 其他

```cpp
all_of(v.begin(), v.end(), pred);   // 是否全部满足
any_of(v.begin(), v.end(), pred);   // 是否存在满足
none_of(v.begin(), v.end(), pred);  // 是否全不满足

merge(a.begin(), a.end(), b.begin(), b.end(), res.begin()); // 归并两个有序区间

swap(x, y);         // 交换
iter_swap(it1, it2);// 交换迭代器指向
max(a, b); min(a, b);
minmax(a, b);       // 返回 pair

// 集合运算（输入需有序）
set_union(a,b,back_inserter(res));
set_intersection(a,b,back_inserter(res));
```

---

## 2. 常用容器详解

### 2.1 `vector` —— 主力序列容器

```cpp
#include <vector>
vector<int> v;             // 空
vector<int> v(n);          // n 个 0
vector<int> v(n, 5);       // n 个 5
vector<int> v = {1,2,3};   // 列表初始化
vector<vector<int>> g(n);  // 邻接表/二维

v.push_back(x);            // 尾部插入
v.emplace_back(x);         // 原地构造，效率略高
v.pop_back();              // 删除尾部
v.back(); v.front();       // 尾部/头部元素
v[i];                      // 随机访问 O(1)
v.size(); v.empty();       // 大小/空
v.clear();                 // 清空
v.reserve(n);              // 预留容量，避免多次扩容
v.resize(n);               // 改大小
v.insert(v.begin()+i, x);  // 插入（O(n)）
v.erase(v.begin()+i);      // 删除（O(n)）
```

- **下标越界不检查**，`O2` 下是 UB（可能 RE/诡异结果），务必用 `v.at(i)` 或自己检查边界。
- 迭代器：`begin() end() rbegin() rend()`。
- 遍历：`for (int x : v)` / `for (auto& x : v)`（引用可修改）。
- 邻接表读入：

```cpp
int n, m; cin >> n >> m;
vector<vector<int>> g(n);
while (m--) { int u,v; cin>>u>>v; g[u-1].push_back(v-1); g[v-1].push_back(u-1); }
```

### 2.2 `string` —— 字符串处理

```cpp
string s = "hello";
s.substr(pos);        // 从 pos 到结尾
s.substr(pos, len);   // 长度 len 的子串
s.find(sub);          // 返回首次出现位置，找不到返回 string::npos
s.find_first_of("aeiou");  // 首次出现任一字符的位置
s.find_last_of("aeiou");
s.replace(pos, len, str);
s.find(sub) != string::npos;   // 判断是否包含
stoi(s); stoll(s); stod(s);    // 字符串转数字 (C++11)
to_string(123);                // 数字转字符串
s += "x"; s.append("yz");
s.push_back(c); s.pop_back();
```

- 处理「每行个数不定 / 多空格」用 `getline + stringstream`：

```cpp
string line; getline(cin, line);
stringstream ss(line);
int x; while (ss >> x) { /* 逐个处理 x */ }
```

- `string::npos` 即 `size_t(-1)`，常用来判断 find 失败。
- 字符串可 `sort(s.begin(), s.end())` 或做 `unique`、`reverse`。

#### `string_view` —— 轻量只读视图（省拷贝）

[知乎介绍](https://zhuanlan.zhihu.com/p/691796211)
```cpp
string_view sv = s;          // 不拷贝 s 的数据
sv.size(); sv.empty();
sv.substr(pos, n);           // 返回 string_view
sv.find(c);                  // 查找
```
适合在大量子串扫描时避免反复 `substr` 拷贝，机考字符串题可用。

### 2.3 `map` / `unordered_map`

`unordered_map` — 哈希表，**均摊 O(1)** 增删查改；`map` — 红黑树，**O(log n)** 且按键有序。

#### 初始化
```cpp
unordered_map<string, int> m;
unordered_map<string, int> m = {{"a",1}, {"b",2}};
map<int, int> mp;
```

#### 插入 / 修改
```cpp
m["key"] = 42;          // operator[]：不存在会插入默认值！
m.insert({"key", 42});  // 键已存在不覆盖，返回 pair<iterator,bool>
m.emplace("key", 42);   // 原地构造
// (C++17) m.try_emplace("key", 42); // 键存在时不构造 value
```

#### 查询
```cpp
m.at("key");           // 不存在抛 out_of_range
auto it = m.find("key");
if (it != m.end()) { it->first; it->second; }
m.count("key");        // 存在返回 1，否则 0
// (C++20) m.contains("key");
```

- **不要用 `operator[]` 做「只查找」**——会插入默认值污染数据。用 `find` / `count`。
- `map`（有序）额外支持 `lower_bound` / `upper_bound` 二分。

#### 删除
```cpp
m.erase("key");                     // 按 key 删，返回删除个数
m.clear();
```

#### 遍历（`map` 按键升序）
```cpp
for (auto& p : m) cout << p.first << " " << p.second << "\n";
// (C++17) for (auto& [k, v] : m) cout << k << " " << v << "\n";
```

#### 词频统计（2024 T1 签到题核心）
```cpp
unordered_map<string, int> freq;
string w; getline(cin, line); stringstream ss(line);
while (ss >> w) freq[w]++;
```

### 2.4 `set` / `unordered_set`

去重、成员判断、求最值。

```cpp
set<int> s;                       // 有序，去重
s.insert(x);                      // 自动去重
s.count(x);                       // 0/1
s.erase(x);
s.lower_bound(x);                 // set 自身的二分（有序）
*s.begin();  *s.rbegin();         // 最小 / 最大
// size, empty, clear

unordered_set<int> us;            // O(1) 成员判断
us.insert(x); us.count(x);
```

- 由 `vector` 直接去重去序：`set<int> s(v.begin(), v.end());`
- `set::lower_bound` / `upper_bound` 可用于「有序集合里找区间」。

### 2.5 `stack` / `queue` / `deque`

```cpp
stack<int> st;
st.push(x); st.top(); st.pop(); st.empty();

queue<int> q;
q.push(x); q.front(); q.back(); q.pop(); q.empty();

deque<int> dq;
dq.push_back(x); dq.push_front(x);
dq.pop_back();  dq.pop_front();
dq.front(); dq.back(); dq[i];
```

- `stack` 单元素访问只有 `top()`（无 `front/back`）。
- `deque` 适合**单调队列 / 滑动窗口**（头尾增删 + 随机访问）。
- DFS 可用 `stack`（或用系统栈递归），BFS 用 `queue`。

### 2.6 `priority_queue` — 堆

参考：[cppreference priority_queue](https://cppreference.cn/w/cpp/container/priority_queue)

默认为**大顶堆**（`top()` 是最大值）。

```cpp
#include <queue>
priority_queue<int> pq;                 // 大顶堆
pq.push(x); pq.top(); pq.pop(); pq.size(); pq.empty();

// 小顶堆
priority_queue<int, vector<int>, greater<int>> pq;

// 自定义类型：按节点 t 升序（小顶堆）
struct Node { int id, t; };
struct Cmp { bool operator()(const Node& a, const Node& b) const {
    return a.t > b.t;          // 注意：比较关系与堆顺序相反
}};
priority_queue<Node, vector<Node>, Cmp> pq;
```

- 自定义比较：`comp(a,b)` 返回 `true` 表示「a 优先级低于 b」，即放在堆的更深处。要求 **小顶堆用 `>`，大顶堆用 `<`**。
- 用 lambda 时：`auto cmp = [](const Node& a, const Node& b){ return a.t > b.t; }; priority_queue<Node, vector<Node>, decltype(cmp)> pq(cmp);`

### 2.7 `pair` / `tuple` —— 成对/多元数据

```cpp
pair<int,int> p = {1, 2};
p.first; p.second;
make_pair(1, 2);

tuple<int,int,int> t = {1,2,3};
get<0>(t); get<1>(t); get<2>(t);
make_tuple(1,2,3);

int a,b; tie(a,b) = p;      // 解包
// (C++17) auto [a, b] = p; // 结构化绑定
```

- `vector<pair<int,int>>` 是排序 + 双关键字常用载体；`pair` 默认按 `first` 再按 `second` 排序。

---

## 3. 常用辅助函数

```cpp
#include <numeric>
std::gcd(a, b);    // (C++17) 最大公约数
std::lcm(a, b);    // (C++17) 最小公倍数
std::clamp(x, lo, hi); // (C++17) 夹逼
std::reduce(v.begin(), v.end(), 0LL); // (C++17) 并行求和
```

- C++11 下没有 `std::gcd/lcm`，最稳的是手写（如下）；个别 GCC 编译器额外提供非标准 `__gcd(a,b)`，但**跨平台不保证，别依赖**：

```cpp
int gcd(int a, int b){ return b ? gcd(b, a % b) : a; }
```

---

## 4. 机考常用小模板

### 4.1 main/快读模板
```cpp
#include <bits/stdc++.h>
using namespace std;

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t; cin >> t;
    while (t--){
        // solve
    }
    return 0;
}
```

### 4.2 每行个数不定 / 多空格输入
```cpp
int n; cin >> n; cin.ignore();      // 吃掉换行
while (n--){
    string line; getline(cin, line);
    stringstream ss(line);
    int x; while (ss >> x) { /* 处理 */ }
}
```

### 4.3 词频统计 + 排序（先次数降序，再字典序）
```cpp
vector<pair<int,string>> res;   // (次数, 词)
for (auto& p : freq) res.push_back({p.second, p.first});
sort(res.begin(), res.end(), [](const auto& a, const auto& b){
    if (a.first != b.first) return a.first > b.first;
    return a.second < b.second;
});
for (auto& p : res) cout << p.second << " " << p.first << "\n";
```

> 注：`freq` 为 `unordered_map<string,int>`，`p.first` 是词、`p.second` 是次数。若判机严格 C++11，把 `[](const auto& a,...)` 写成 `[](pair<int,string>& a, pair<int,string>& b)`。

### 4.4 有序数组二分（lower_bound 简化手写二分）
```cpp
auto it = lower_bound(v.begin(), v.end(), x);   // 第一个 >= x
if (it == v.end()) /* 不存在 */;
```

### 4.5 Top-K（第 k 大 / top-k）
```cpp
nth_element(v.begin(), v.begin() + k, v.end(), greater<int>());
cout << v[k] << "\n";
```

### 4.6 最小堆 / 最大堆（Dijkstra 常用）
```cpp
priority_queue<pair<long long,int>, vector<pair<long long,int>>, greater<pair<long long,int>>> pq;
pq.push({0, src});
```

---

## 5. 易错点速查

- `vector` 越界不检查，`O2` 下是 UB；多用 `at()` 或边界判断。
- `unordered_map` 的 `operator[]` 会插入默认值——只查用 `find/count`。
- `unique` / `remove` / `remove_if` **不会改变容器大小**，必须 `erase(...)` 配合。
- `sort` 不稳定，需要稳定用 `stable_sort`。
- `binary_search` / `lower_bound` / `upper_bound` **只在有序区间** 正确。
- `priority_queue` 的 `top()` 是堆顶（默认最大），空栈/队列访问 `top/front` 会崩。
- 求和用 `long long`（`accumulate` 初值写 `0LL`），防溢出。
- `getline` 前若用 `cin >>` 需 `cin.ignore()` 清掉换行。
- 自写 `gcd`/`lcm`（C++11 没有 `std::gcd`，`__gcd` 是非标准扩展，勿依赖）。
- 排序 lambda 的返回值是「a 是否排在 b 前面」，注意别写成箭头反了。
