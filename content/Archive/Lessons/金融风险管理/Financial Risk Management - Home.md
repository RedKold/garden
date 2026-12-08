- email address: 
```
liuye@nju.edu.cn
```

If you wanna learn something from AI, you must have your own framework about what you wanna ask.

**作业截止**

try `claude-code`

什么是基点？bps
- `0.01%`
# 0. Home
- *FRM* 's salary is about 300k - 500k

why we need to study FRM?
- 完善金融理论体系

- 2008
	- 经济非常繁荣可能蕴藏危机，逆周期监管，需要提高自有资金率

- 2015.6 - 2015.7 我国股灾
	- *没有对冲的工具*


![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260305103625.png)

- recommended *material*:
	- John C. Hull, 《风险管理与金融机构》，机械工业出版社，2015，第三版


## 成绩评定
- 成绩评定：
	- 平时成绩 30%
		- 个人 50%, 小组 50%
		- 个人平时成绩：FRM 作业
		- 小组平时成绩：编程实验
	- 期末闭卷考试。 70%


## Lab
> [!Note] Where to send your report
> @全体成员各位同学，小组报告请发送至公邮： njusme_frm@163.com ，请以小组为单位发送实验报告。邮件标题：第几次实验+第几组。word或者pdf报告格式：code截图+运行结果截图，谢谢！


[[FRM-lab2]]
[[FRM-lab6]]
[[FRM-lab9-KMV]]

## 绪论
什么是金融风险？
- Risk: 未来收益的不确定性
- Financial Risk: 金融资产组合未来收益的不确定性

**全面风险管理**：
- 建立风险管理策略、方法以及与全面风险管理策略相一致的程序；


金融风险管理框架
- 识别 
- 度量
- 控制
	- Avoid
	- Diversity
		- Remember CAPM model [[金融经济学#资产定价关系 CAPM]]
	- Transfer
	- Accept
- 检测


**通常来说**：资本金(股东权益)是指资产与负债的差额

$$
资本充足率=\frac{{资本}}{总资产}
$$

- 从银行角度来说，它希望吸收的存款越多越好，能动用的资源多（盈利角度）
- 但是因此降低了的资本充足率，会导致其能以自有资本承担损失的程度下降。


### 监管资本
> [!Note] 监管资本
> 监管机构要求金融机构必须计提的*强制性基本要求*（最低资本要求）

巴塞尔引入了第二种资本充足率公式：
$$
资本充足率=\frac{资本}{风险调整后的总资产}
$$

### 经济资本
- **经济资本**：与商业银行真是风险水平对应的资本金
$$
经济资本=(一定置信水平下的最大损失-预期损失)
$$




### Understanding RAROC

The Risk-Adjusted Return on Capital (RAROC) is a framework used to analyze risk-adjusted financial performance. The basic formula is:

$$\text{RAROC} = \frac{\text{Expected Return} - \text{Expected Loss} - \text{Operating Expenses}}{\text{Economic Capital}}$$

- 经济资本的计量思路
- 经济资本=（一定置信水平下的最大可能损失 - 预期损失）

![image.png|500](https://kold.oss-cn-shanghai.aliyuncs.com/20260628104805.png)
- *经济资本*和*监管资本*的关系



# 3. 利率风险管理
**套期保值**

- 硅谷银行（SVB）倒闭案例
	- 1983, establish
	- 存/贷款客户为 PE/VC + 科技型初创企业 
		- 科技型初创企业（技术、生命科学、医疗保健）
	- 2021，科创企业通过一系列募资，推动了存款（*尤其是无息存款*） 激增
	- 美国量化宽松，利率接近 0
	- **主要的投资**
		- 可供出售证券 AFS
		- 持有至到期证券 HTM
		- 收益率较低，但是由于利率也较低，仍然有利可图
	- 2022 ，美国加息，资本支出增加
	- SVB 为了补充流动性，出售 AFS（低买高卖）
- **破产原因**
	- 资产负债的期限错配，没有管理好净利息收入
	- 没有管理好固定收益证券组合的利率风险（组合价值对利率变动的敏感性）
	- *导致了流动性危机*

## 久期模型
*又称为有效期模型*。
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260319092808.png)
- C 比 B 更早收到现金流，因此债券 C 的风险小于投资债券 B

---
要求用一个指标衡量*债券价值*对风险因子（利率）变动的敏感程度，同时综合体现时间跨度和流量大小
- *久期*


### *久期的定义*. 
- 固定收益证券交易员投资于某 $T$ 年期息票债券，假设该债券每年付息一次，第 $t$ 年的本息合计为 $Ct$，$r$ 为市场利率
$$
D=-\frac{{dP/P}}{dr/(1+r)}=\frac{dP}{dr}|_{r=r_{0}}\cdot{\frac{{1+r_{0}}}{P_{0}}}
$$
- *Duration*, Macauly Duration
	- 理解一下：$\frac{dP}{P}$：债券价格变动的百分比
	- $\frac{dr}{(1+r)}$：利率的**相对变动**（用 $(1+r)$ 做一下*尺度化*）
	- 这里有一个*负号*，主要是让 $D$ 是正的。
	
- 有一个具体的定义
- 如果把 $P$ 写成 $P=\sum_{t=1}^{T}{\frac{C_{t}}{(1+r)^{t}}}$
	- 贴现来的
- 则 $\frac{{dP}}{dr}=\frac{1}{1+r}{\sum_{t=1}^{T}\left[ t\cdot{\frac{C}{(1+r)^{t}}} \right]}$
- 然后再求导就可以得到

$$
D = \frac{\sum_{t}t \cdot \frac{\mathbf{C}_{t}}{(1+r)^{t}}}{\mathbf{\sum_{t}\frac{C_{t}}{(1+r)^{t}}}}
$$
- $C_{t}$ 实际就是现金流
进一步说，*久期是各期现金流抵补最初投入（本金+利息）的平均时间。*
$$
\sum_{t=1}^{T}{\frac{PV_{t}}{P}}\cdot t
$$

### 修正久期
- 久期
$$
D=-\frac{{dP/P}}{dr/(1+r)}
$$

 - *修正久期*
 - 我们用证券市场价值变动的百分比来衡量
$$
D^{*}=-\frac{1}{P}{\frac{{dP}}{dr}=\frac{D}{1+r}}
$$

### 美元久期
- *美元久期*

$$
DD=-\frac{{dP}}{dr}
$$
利率变动以单位引起债券市场的变动（美元）
有时候用一个基点（万分之一）利率变动引起的美元价值 (dollar value of a a basis point) 来度量风险


### 有效久期
有些债券，现金流无法确定，难以求导，所以使用*有效久期*

$$
D^{E}=\frac{{P_{-}-P_{+}}}{2P\cdot\Delta r}=\frac{{P(r-\Delta r)-P(r+\Delta r)}}{2\cdot P(r)\cdot\Delta r}
$$
**直觉**：
和修正久期的微分形式是对应的

## 凸度模型
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260319104257.png)

$$
\Delta P \approx-D\cdot \frac{P}{1+r}\cdot\Delta r
$$

### **二阶泰勒**展开

$$
dP=P(r+dr)-P(r)\approx \frac{dP}{dr}\cdot dr+\frac{1}{2} \frac{{d^{2}P}}{dr^{2}}\cdot(dr)^{2}
$$

故
$$
dP\approx-\left( \frac{D}{1+r}-\frac{1}{2}C\cdot dr \right) \cdot P\cdot dr
$$
其中，

$$
C=\frac{1}{P} \frac{d^{2}P}{dr^{2}}
$$
称为**凸度 (Convexity)**
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260319105639.png)


**整理一下**:
$$\frac{\Delta P}{P} \approx -D_{mod} \times \Delta y + \frac{1}{2} \times C \times (\Delta y)^2$$

### 有效凸度
- **凸度**
$$
C={\frac{d\left( \frac{1}{P} \frac{dP}{dr} \right)}{dr}=-\frac{dD^{*}}{dr}}
$$
	- 修正久期的一阶导数
- **有效凸度**
$$
C^{E}=\frac{{D_{-}-D_{+}}}{\Delta r}
$$
	- 直觉：有效久期的导数

## 组合久期和组合凸度

对于一个组合，我们可以写为
$P=\sum_{i=1}^{N}P_{i}$
$$
D=-\frac{{\frac{dP}{P}}}{\frac{dr}{1+r}}=-\sum_{t} \left( \frac{dP_{i}}{dr}\cdot \frac{{1+r}}{P_{i}} \right) \cdot \frac{P_{i}}{P}=\sum_{i}(D_{i}\cdot w_{i})
$$
where $w_{i}$ 是权重

组合的凸度也是加权平均值，证明类似
$$
C=\sum_{i}(C_{i}\cdot w_{i})
$$

## 用久期和凸度控制组合利率风险
- **风险控制策略思想**：调整资产权重，使得组合的久期等于特定值（比如 4），同时凸度最小
- **等价于求解**
$$
\min C_{Portfolio}=\sum_{k=1}^{N}w_{k}\cdot C_{k}
$$
s.t.
$$
\begin{matrix}
D_{Portfolio}=\sum_{k=1}^{N}w_{k}D_{k}\\ \\
\sum_{k=1}^{N}w_{k}=1
\end{matrix}
$$

## 久期缺口模型
管理好利率风险，希望风险到来净值不变动

$$
D_{gap}=D_{A}-\mu D_{L}
$$
- $D_{gap}$ 为久期缺口
- $D_{A}$ 为总资产的久期
- $D_{L}$ 为总负债的久期
- $\mu$ 为资产负债率，$\frac{P_{L}}{P_{A}}$
	- $P_{A}$ 总资产的初始现值，$P_{L}$ 为总负债的初始现值

$$
NW=P_{A}-P_{L}
$$
**变动额**：
$$
\Delta NW=\Delta P_{A}-\Delta P_{L}
$$
根据久期近似值共识，当市场利率变动时：
$$
\begin{align}
\Delta P_{A}=-\left( D_{A} \frac{P_{A}}{1+r} \right)\Delta r \\
\Delta P_{L}=-\left( D_{L} \frac{P_{L}}{1+r} \right)\Delta r \\
\end{align}
$$

代入净值式子，得到

$$
\Delta NW=-\frac{(D_{A}P_{A}-D_{L}P_{L})\times\Delta r}{1+r}
$$

整理可得
$$
\Delta NW=-\frac{\Delta r}{1+r}D_{gap}P_{A}
$$



- 久期缺口为正
	- 净值随着市场利率上升而下降
- 久期缺口为负
	- 净值随着市场利率上升而上升
- 久期缺口为 0
	- 净值在利率变动时不变


- 净价交易和全价交易
	- 算/不算之前的利息

---
```
Lab
Code
__
Result
```

## 利率曲线移动

- 什么是利率曲线？
	- **利率曲线**是某一时点即时利率于到期期限所决定的点的连线。
	- **利率曲线**（利率期限结构）是流动性、税收、风险等其他条件相同而期限不同的金融工具的期限和利率之间的关系。

![image.png|500](https://kold.oss-cn-shanghai.aliyuncs.com/20260326091219.png)

- A simple idea is: we can get $r$ and $T$ from this image, then we can easily calculate *duration* and moreover, *pricing*
- **平行移动**
	- 久期模型和凸度模型假设利率曲线是平行移动的

- **非平行移动**
	- 不同期限利率的变动幅度不同。
	- **情形**1: 不同期限利率的变动互不相关
		- **计算局部修正久期**$D_{i}^{*}=-\frac{1}{P} \frac {{\partial P}} {\partial r_{i}}\approx -\frac{1}{P} {\frac{\Delta P_{i}}{\Delta r_{i}}}$
		- **衡量**第 i 期利率扰动而期限利率不动对组合价值的影响

	- **情形 2**：不同期限利率的变动幅度不同
	- Step. 1
		1. **找到关键年期**, 5 year shift... 7 year shift...
		2. 假设 **关键利率** 的变动幅度，比如上升 100bp
		3. 假设关键利率的变动对其他期限利率的影响呈线性关系
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260326093934.png)
		4. 计算第 i 年期（比如 i=7）关键利率变动前后债券的价值
			- **初始价值**：$P(r_{i})$
			- **利率变动后价值**：$P(r_{i}+\Delta r_{i})$
		5. 计算第 i 年期关键利率修正久期 (key rate modified duration),
			- that is 第 i 年期关键利率变动1单位带来的债券价值变动百分比
			- $$
D^{*}_{i}=-\frac{1}{P} \frac{{\partial P}}{\partial r_{i}} \approx-\frac{{P(r_{i}+\Delta r_{i})-P(r_{i})}}{P(r_{i})\cdot\Delta r_{i}}
$$
		6. 关键利率久期之和 $D^{*}=D^{*}_{i=7}+D_{i=10}^{*}$
		7. 计算 $\Delta P/P\approx D^{*}_{i=10}\cdot\Delta r_{i=10} +D^{*}_{i=10}\cdot\Delta r_{i=10}$

## 再定价模型
- Repricing Model, aka rate-sensitive model
- **商业银行**：存短贷长，利率风险大

- **Steps**
- step1: 确定应将资产和负债按照到期日或者定价日分几组
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260326103342.png)
- step2: 确定每一项资产和负债的利率敏感性，即：要等待多久，*才可以改变该资产和负债的既定利率*
- step3: 按照不同到期期限，分组列出金融机构的再定价缺口（利率敏感性缺口）
$$
利率敏感性缺口(GAP_{i})=利率敏感性资产(RSA_{i})-利率敏感性负债(RSL_{i})
$$
- step4
	- 分析利率变动时，**利率敏感性缺口**如何影响金融机构净利息差额（收入）
$$
净利息收入变动值(\Delta NII_{i})=利率变动(\Delta R_{i})\times 利率敏感性缺口（GAP_{i}）
$$
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260326111309.png)

- **SHIBOR**(Shanghai Interbank offered rate)
	- 单利、无担保、批发性利率
- LPR 改革 (Load Prime Rate), 贷款基础利率


# 4. 衍生品的风险管理和希腊字母

## Pre-Knowledge


- 期货(future)期权(option)的定价公式和概念。
- 什么是*套期保值*？

### 〇、什么是 short position 和 long position 和 underlying stock
> [!Note] What Is a Short Position?
> A short position involves selling a security with the expectation of buying it back at a lower price, aiming for profit if the price drops. Among the strategies available to investors, shorting is best suited for those confident in their prediction of falling prices. Knowing the difference between [naked](https://www.investopedia.com/terms/n/nakedshorting.asp) and covered shorts, along with the potential risks like unlimited losses, is crucial before engaging in short selling.



> [!Note] 标的股票是什么？(underlying stock)
>  An underlying stock is the actual stock on which a derivative, such as an option or a futures contract, is based.

### 一、期货 (Futures) ：关于“义务”的约定

期货合约是买卖双方约定在**未来特定日期**，按照**约定价格**买卖某种资产的标准化协议。

#### 1. 核心定义

- **期货合约**：一份法律合同。重点在于“标准化”（数量、质量、交割时间都定好了）和“必须执行”。
- **期货多方 (Long Position)**：合约的**买进方**。他们承诺在未来买入资产。
    - _心理预期_：**看涨**。希望未来价格涨得比合约价高，这样就能便宜买入。
- **期货空方 (Short Position)**：合约的**卖出方**。他们承诺在未来卖出资产。
    - _心理预期_：**看跌**。希望未来价格跌得比合约价低，这样就能高价卖出。

期货合约可以用来风险管理，“赌”未来价格

---

### 二、 期权 (Options) ：关于“权利”的约定

期权赋予持有人在未来某个时间以约定价格**买入或卖出**资产的**权利**（而非义务）。

#### 1. 核心定义

- **期权合约**：买方付钱买“权利”，卖方收钱担“义务”。
    
- **期权多方 (Buyer/Long)**：权利的**持有者**。
    
    - 如果行情有利，我就行权；如果行情不利，我可以放弃行权，损失仅限“权利金”。
        
- **期权空方 (Seller/Short/Writer)**：权利的**卖出者**。
    
    - 处于被动地位。只要多方要求行权，空方必须配合，换取的是先收到的“权利金”。
        

#### 2. 两种基本类型

- **看涨期权 (Call Option)**：赋予多方“买”的权利。
    - 所以是希望涨，这样我买的便宜
- **看跌期权 (Put Option)**：赋予多方“卖”的权利。
    

---

### 三、 期货定价公式的简单推导

期货定价公式 $f = S - K e^{-r(T-t)}$ 实际上描述的是一份**现有的远期/期货合约多方的价值**。

#### 1. 变量含义

- $f$：远期合约多方的当前价值。
    
- $S$：标的资产的当前市场价格（现货价）。
    
- $K$：合约中约定的交割价格。
    
- $e^{-r(T-t)}$：连续复利下的折现因子（把未来的钱换算成现在的钱）。

#### 2. 简单推导逻辑（无套利定价原理）

想象你有两种方案可以实现在时刻 $T$ 拥有该资产：

1. **方案 A**：现在直接买入资产，成本是 $S$。
    
2. **方案 B**：现在签一份远期合约（价值为 $f$），同时拨出一笔钱存入银行（金额为 $K e^{-r(T-t)}$），保证这笔钱到 $T$ 时刻刚好变成 $K$ 用来买资产。
    

根据“**同物同价**”原则，这两个方案的当前成本必须相等：

$$S = f + K e^{-r(T-t)}$$

移项后即得：

$$f = S - K e^{-r(T-t)}$$

**直观理解**：合约的价值 = 资产现在的价格 - 约定买入价折算到现在的钱。

### 四、期权定价：B-S 模型结论

Black-Scholes (B-S) 模型是金融学中最伟大的公式之一，它解决了如何给“权利”定价的问题。

#### 1. 核心公式（以看涨期权 $C$ 为例）

$$C = S_0 N(d_1) - K e^{-rT} N(d_2)$$
- 更严谨的可能是 $T\to(T-t)$
#### 2. 你需要记住的结论：

- **它不需要预测价格走势**：定价只依赖于现在的价格、波动率等，不需要知道未来涨跌的概率。
    
- **影响价格的五个要素**：
    
    1. **标的股价 ($S$)**：股价越高，看涨期权越贵。
        
    2. **执行价格 ($K$)**：执行价格越高，看涨期权越便宜。
        
    3. **有效期 ($T$)**：时间越长，不确定性越大，期权通常越贵。
        
    4. **无风险利率 ($r$)**：利率上升会增加看涨期权的价值。
        
    5. **波动率 ($\sigma$)**：**这是最重要的变量**。资产波动越剧烈，期权越值钱（因为期权限制了亏损，但保留了巨大的盈利可能）。
        

---

#### 预习小结表

| **特性**    | **期货**        | **期权**             |
| --------- | ------------- | ------------------ |
| **权利与义务** | 双方都有义务        | 买方只有权利，卖方只有义务      |
| **保证金**   | 双方都要缴纳        | 仅卖方缴纳              |
| **盈亏分布**  | 对称（大涨大赚，大跌大赔） | 不对称（买方风险有限，收益理论无限） |
| **成本**    | 签订时通常为 0 成本   | 买方需支付权利金 (Premium) |

## 衍生品风险管理的问题界定

交易员持有不付红利的欧式看涨*期权*，当前价值 $V_{t}$ 已知，$dt$ 时刻后的价值 $V_{t+dt}$ 是不确定的，因此损益 $\Delta V=V_{t+dt}-V_{t}$ 不确定

### BS 公式解读
根据 BS 公式：

$$
c_{t}=S_{t}N(d_{1})-Xe^{{-r(T-t)}}N(d_{2})
$$
- $c_{t}$ 表示期权价值
- $S_t$ 表示标的资产当前价格
- $r$ 表示无风险利率
- $T$ 表示到期时间
- $t$ 表示第 $t$ 期（当前）
- $X$ 表示期权执行价格
- $\sigma$ 表示标的资产价格的波动率
- $N()$ 表示标准正态分布的分布函数

$$
d_{1}=\frac{{\ln \frac{S_{t}}{X}+\left( r+\frac{\sigma^{2}}{2} \right)(T-t)}}{\sigma \sqrt{ T-t }},d_{2}=d_{1}-\sigma \sqrt{ T-t }
$$

**风险因子**
$S,\sigma,r,t$

### 泰勒展开-查看敏感性指标

衡量期权价值对风险因子变动的敏感性，我们用泰勒展开的方式

$$
\Delta V=\frac{{\partial}V}{\partial S}\Delta S+\frac{{\partial V}} {\partial \sigma}\Delta \sigma

+\frac{{\partial V}} {\partial t}\Delta t

+\frac{{\partial V}} {\partial r_{f}}\Delta r_{f}

+\frac{{\partial^{2}V}} {\partial S^{2}}(\Delta S)^{2}


+\frac{{\partial^{2}V}} {\partial \sigma^{2}}(\Delta \sigma)^{2}
$$

- 敏感度度量指标：
- Delta, Gamma, Vega, Theta, Rho

- $\Delta$: $S$
- $\Gamma$: $S^{2}$
- $\nu$: $\sigma$
- $\theta$: $t$
- $\rho$: $r_{f}$

- 均为对应项的*偏导数*来定义


## 希腊字母
用统一的符号表示：
![image.png|381](https://kold.oss-cn-shanghai.aliyuncs.com/20260618104339.png)
$$
G(a,b,c,d):=\frac{{\partial^{a+b+c+d}V}}{\partial S^{a}\partial \sigma^{b}\partial t^{c}\partial r^{d}}
$$
这样说：
$\Delta$: $G(1,0,0,0)$
$\Gamma$: $G(2,0,0,0)$
$\nu$: $G(0,1,0,0)$
$\Theta$: $G(0,0,1,0)$
$\rho$: $G(0,0,0,1)$


### Delta 线性产品
Delta 对冲 (Delta hedging)

$$
\Delta=\frac{{\partial V}}{\partial S}

$$

组合对黄金价格有敏感性，
黄金对黄金价格的敏感性恒为 $1$ 所以用来抵消风险。

对一个期权的卖方来说，delta >0 说明期权价格会随着 underlying 价格上涨而上涨，而这会对我造成亏损

if linear, easy to delta hedging

#### 💡 记住这个原则：

计算对冲调整量时，永远要用 **原始头寸的数量（那 20,000 份期权）** 去乘以 **Delta 的变化值**。不要用你手里用来对冲的股票数去乘。

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260408160851.png)


### Delta 非线性产品
必须不断调整对冲状态，才能保证 Delta 中性。称为 Dynamic hedging

### Gamma
Delta 中性只能在标的资产价格变化幅度很小时提供保护

$$
Gamma=\frac{{\partial^{2}P}}{\partial S^{2}}
$$

Gamma 对冲


### Vega
$Vega$ ($\nu$)
- 期权价格对标的资产波动率 (Volatility) **变化的敏感程度。**

**核心定义**
$$
Vega=\frac{{\partial C}}{\partial \sigma}
$$

- 一个 Gamma 中性的交易组合一般不会是 Vega 中性，需要额外的要求

- 维护风险对冲，可能是要求一个多方程的解了，变量是可以选择对冲的金融产品。

> [!Note] 一个 Vega 有用的性质
> 期权多头方（无论看涨、看跌）的 Vega 为正



# 5. VaR 基础
## VaR 的定义
- Def
$$
Prob(\Delta P<-VaR)=1-X\%
$$


## VaR 的第二种应用：资本金
- Artzner：计算资本金，一个好的风险度量，**应该满足**
	- 单调性 (Monotonicity)，如果所有的不同情形下，交易组合 A 的回报均低于另一个交易组合 B，那么这里的交易组合 A 的风险度量一定要比另一组合 B 大
	- **平移不变性（Translation Invariance）**: 如果我们在交易组合中加入 K 数量的现金，交易组合所对应的风险度量要减少 K 数量
	- **齐次性(Homogeneity)**: 假定一个交易组合内含资产品种和相对比例不变，但内含资产的数量增至原数量的 $\lambda$ 倍，此时新交易组合的风险度量值应是原风险的 $\lambda$ 倍
	- **次可加性(Subadditivity)**: 两个交易组合合并成一个新交易组合的风险度量小于或等于最初两个交易组合的风险度量的和。

- VaR 不满足次可加性


## VaR 的计算原理

### 积分
$$
1-c=Prob(\Delta P<-VaR)=\int_{-\infty}^{-VaR}f(x)dx
$$

### 单资产且收益率服从正态分布
- **以单资产为例**：假设初始价值为 $P_{0}$，日投资收益率 $R$ 服从正态分布，收益率的期望和波动率分别为 $\mu$ 和 $\sigma$，于是在置信度 $c$ 下的日 $VaR_{A}$ 为：
$$
VaR_{A}=P_{0}(\Phi^{-1}(c)\cdot \sigma-\mu)
$$
- where $\Phi^{-1}(c)$ 表示，标准正态分布下对应置信度 $c$ 的**分位数**
	- 实际很好理解嘛，就是标准正态分布密度函数的反函数
	- $\times \sigma-\mu$ 是一个归一化的算子

### VaR 的时间加总问题
- VaR 的时间加总问题
- **基本思路**: 当求出 1 日的 VaR，可以直接利用时间加总公式求出，持有期为 $T$ 日的 VaR
- **计算公式**：
	- 假设组合每日的投资收益率是独立的，并且均服从正态分布 $N(\mu,\sigma^{2})$，于是 $T$ 日的投资收益率服从正态分布 $N(T\cdot \mu,T\cdot \sigma^{2})$, $T$ 日的 VaR 为：
$$
VaR_{A}=P_{0}(\Phi^{-1}(c)\sigma \sqrt{ T }-\mu \cdot T)
$$
	- simple proof: $\frac{P_{1}-P_{0}}{P_{0}}\approx \ln\left( \frac{P_{1}}{P_{0}} \right)$, when $x\to 0$
	- 所以加总后，都可以消掉。非常好！

- 保证了可加性，然后只需要变换正态分布形式即可了

### Why it's proper? from claude
  The Setup

  You have a portfolio worth $P_0$. Daily return $r \sim N(\mu, \sigma^2)$,
  i.i.d. across days.

  1-day VaR is the threshold loss at confidence level $c$:

  $$P(\text{loss} > \text{VaR}) = 1 - c$$

  Solving for it:

  $$\text{VaR}_1 = P_0(\Phi^{-1}(c)\cdot\sigma - \mu)$$

  ---
  Why T-day VaR Has That Form

  Since returns are independent and identically distributed, the T-day return
  is:

  $$R_T = r_1 + r_2 + \cdots + r_T$$

  *By the sum of normals property:*

  $$R_T \sim N(T\mu,\ T\sigma^2)$$

  - Mean scales linearly: $T\mu$
  - Std dev scales by $\sqrt{T}$: $\sigma\sqrt{T}$

  Plugging into the same VaR formula with the T-day distribution:

  $$\boxed{\text{VaR}_T = P_0\left(\Phi^{-1}(c)\cdot\sigma\sqrt{T} - \mu\cdot
  T\right)}$$

  ---
  Why the Log-Return Approximation Matters

  This is the subtle part. Simple returns are not additive across time:

  $$(1+r_1)(1+r_2) \neq 1 + r_1 + r_2$$

  But log returns are additive:

  $$\ln\frac{P_T}{P_0} = \sum_{t=1}^{T} \ln\frac{P_t}{P_{t-1}}$$

  The approximation $\frac{P_1 - P_0}{P_0} \approx \ln\frac{P_1}{P_0}$ (valid
  when $r \approx 0$) lets you treat simple returns as if they were log returns
  — so the a*dditivity holds*, the normal distribution assumption survives across time, and the aggregation formula is valid.

  ---
  The Famous **Special Case**

  When $\mu \approx 0$ (common assumption over short horizons):

  $$\text{VaR}_T = \sqrt{T} \cdot \text{VaR}_1$$

  This is the square-root-of-time rule — 10-day VaR is just $\sqrt{10}$ times
  the 1-day VaR. Basel regulations use this extensively.

  ---
  What Makes It "Proper"

  Three things have to hold simultaneously:
  1. Returns are i.i.d. (no autocorrelation, no volatility clustering)
  2. Returns are normally distributed (or approximately so)
  3. The log-return approximation holds (small daily moves)

  If any of these break down — fat tails, GARCH effects, large moves — the formula underestimates true risk, which is a well-known limitation of parametric VaR.

> [!summary] 平方根法则 · 一句话总结
> 当 $\mu \approx 0$ 且收益率 i.i.d. 正态时，T 天 VaR 可由 1 天 VaR 乘以 $\sqrt{T}$ 得到：
> $$
> \text{VaR}_T = \sqrt{T} \cdot \text{VaR}_1
> $$
> **为什么是平方根？** 因为 i.i.d. 下 T 天累计收益的方差 = T × 日方差，标准差乘 $\sqrt{T}$。
> **⚠️ 局限性**：若存在肥尾、波动率聚集（GARCH）、自相关，法则会**低估真实风险**。

## 回顾测试 (backing-test) VaR 模型评价
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260409114440.png)
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260409114457.png)


**一个统计量的问题**



# 5 波动率和相关性的估计

## 波动率

### 波动率-定义
- If $S_{i}$ is financial asset's price at $i$ -th day, then the *percentage* return rate is :
$$
r_{i}=\frac{{S_{i}-S_{i-1}}}{S_{i-1}}
$$
- Log-return is:
$$
u_{i}=\ln(S_{i}/S_{i-1})
$$

每日对数收益率约等于日百分比收益率（一个乘上的概念）
- a simple proof by Taylor's formula


- $u_{i}$ 的*波动率*用 $u_{i}$ 的标准差 $\sigma$ 衡量。也称为资产价格 $S$ 的波动率
- **时间可加性**
	- 来自于相互独立正态分布标准差可叠加的特性
	- 根据日波动率 $\sigma$ 计算该资产的 $T$ 日波动率
$$
\sigma \sqrt{ T }
$$
- 年波动率：假设有 252 交易日：$\sqrt{ 252 }倍$
---

> [!Definition] 定义-波动率
> 定义 $\sigma_{n}$ 为第 $n-1$ 天结束时所估计的资产价格 $S_i$ 在第 $n$ 天的波动率。
> - 是条件波动率


- **尖峰厚尾**问题

### 峰度系数 (Kurtosis)
- 对数据分布尖峰程度的测度
$$
Kurtosis=\frac{1}{n-1} \sum_{i=1}^{n}(x_{i}-\bar{x})^{4}/\sigma^{4}
$$
	- 峰度系数为 3: 正态分布
	- 峰度系数小于 3: 扁平分布
	- 峰度系数大于 3: 尖峰分布


## 隐含波动率
- 期权公式中：唯一不能直接观察到的一个参数就是股票的波动率
$$
c=S\Phi(d_{1})-Xe^{-r(T-t)}\Phi(d_{2})
$$
- where
$$
d_{1}=\frac{{\ln\left( \frac{S}{X} \right)+\left( r+\frac{\sigma^{2}}{2} \right)(T-t)}}{\sigma \sqrt{ T-t }},\;d_{2}=d_{1}-\sigma \sqrt{ T-t }
$$
	- $c$：期权的价格
	- $S$：标的资产价格
	- $r$：无风险利率
	- $T$：到期时间
	- $t$：第 $t$ 期
	- $X$：期权的执行价格
	- $\sigma$：标的资产的波动率
	- $\Phi(\cdot)$：表示标准正态分布的分布函数

- **隐含波动率**：从期权价格隐含反推计算出的波动率

## 监测日波动率
- $S_{i}$ 是某金融资产在第 $i$ 天末的价格，该资产的日对数收益率：
$$
u_{i}=\ln(S_{i}/S_{i-1})
$$
- Def $\sigma$ as estimated volatility of $S_i$ at $n$ -th day, when the $n-1$ day ends. How to detect $\sigma_{n}$?
### **标准法**
$$
\begin{align}
\sigma_{n}^{2}=\frac{1}{m-1}{\sum_{i=1}^{m}(u_{n-i}-\bar{u})^{2}} \\
\bar{u}=\frac{1}{m}\sum_{i=1}^{m}u_{n-i}
\end{align}
$$
- Assume $\bar{u}\approx 0$, use $m$ as a substitute for $m-1$, we simplize as:
$$
\sigma^{2}_{n}=\frac{1}{m}\sum_{i=1}^{m}u_{n-i}^{2}
$$

### 加权移动平均模型 (MA)
$$
\sigma_{n}^{2}=\sum_{i=1}^{m}\alpha_{i}u_{n-i}^{2}
$$
where
- $\sum_{i=1}^{m}\alpha_{i}=1$
- $\alpha _i<\alpha_{j}$, when $i>j$

## 监测日波动率 3——指数加权移动平均模型 EWMA
- 指数加权移动平均模型（EWMA）
$$
\sigma_{n}^{2}=\lambda \sigma_{n-1}^{2}+(1-\lambda)u_{n-1}^{2}
$$
- 第 $n-1$ 天预测的第 $n$ 天波动率 $\sigma_{n}^{2}$ 是由第 $n-2$ 天预测的第 $n-1$ 天波动率 $\sigma_{n-1}^{2}$ 及最近一天资产价格变化率 $u_{n-1}$ *的数据来决定的*

### ARCH（m）模型

金融计量学学习过，笔记-
- [[FE 金融计量学#自回归条件异方差 (ARCH) 模型]]

### GARCH (1,1) 模型
- [[FE 金融计量学#GARCH]]

我们给予长期平均方差一定的权重
$\sigma^{2}_{n}=\gamma V_{L}+\alpha u_{n-1}^{2}+\beta \sigma^{2}_{n-1}$

- For sum of weight is 1, so we have
$$
\gamma+\alpha+\beta=1
$$
- (1,1)：表示每天的 $\sigma_{n}^{2}$ 由最近的 $u$ 的观测值以及最新的方差 $\sigma_{n-1}^{2}$ 而估算所得

- 模型刻画了波动持久性(冲击需要持续一段时间才会消失)，
- 适合于对具有尖峰厚尾特征的收益率建模。

GARCH (p, q) 模型：
$$
\sigma_{n}^{2}=\omega+\sum_{i=1}^{p}\alpha_{i}u_{n-i}^{2}+\sum_{j=1}^{q}\beta_{j}\sigma_{n-j}^{2}
$$

## 波动率模型的参数估计

### 最大似然估计法
maximize the likely of data happen.

### GARCH (1,1)
- $\sigma^{2}_{n}=\omega+\alpha u_{n-1}^{2}+\beta \sigma^{2}_{n-1}$
- **最大似然估计**：
- 对数估计。GARCH (1,1)，$i-1$ -th day ends, return sim to *normal distribution*
$$
\prod _{i=1}^{n}\left[ \frac{1}{\sqrt{ 2\pi \sigma_{i}^{2} }}  \exp\left( {-\frac{u_{i}^{2}}{2\sigma_{i}^{2}}} \right)\right]
$$
	- choose parameter $\omega,\alpha,\beta$, maximize the expression above
	- equal to maximize below:
$$
\sum_{i=1}^{n}\left[ -\ln(\sigma_{i}^{2})-{\frac{u_{i}^{2}}{\sigma^{2}_{i}}} \right] 
$$
### 模型表现如何
- GARCH 模型的检验
	- 刻画波动集聚性：$\sigma^{2}_{n}=\omega+\alpha u_{n-1}^{2}+\beta \sigma_{n-1}^{2}$
	- If GARCH is valid, then sequence $\frac{u_{i}^{2}}{\sigma_{i}^{2}}$ is no longer self-related
- 如果 GARCH 模型有效，**则序列 $\frac{u_{i}^{2}}{\sigma_{i}^{2}}$ 不再有** 自相关性
	- $\sigma^{2}_{i}$ 包含了前 $i-1$ 天的所有信息，不应该和第 $i$ 天相关

### 相关系数定义
关于相关系数的定义：
[[随机变量的数据特征#相关系数r]]



#### 检测相关系数-EWMA 模型和 GARCH 模型

GARCH (1,1):
$$
cov_{n}=\omega+\alpha x_{n-1}y_{n-1}+\beta cov_{n-1}
$$
- 习题
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260416113257.png)

## Copula 函数
If has estimated $V_{1}$ and $V_{2}$ (market variables)'s edge distribution, what assumption is needed to determine the union distribution between variables?
- 如果 $V_{1}$ 和 $V_{2}$ 的编辑分布不服从正态分布，该如何做？

### Copula 函数——高斯 Copula 函数



# 其他 VaR
在计算之前，你需要先得到组合的总体风险指标。

- **组合 VaR ($\text{VaR}_p$):**
    
    $\text{VaR}_p = W \cdot \sigma_p \cdot Z_{\alpha}$
    
    其中 $W$ 为组合总价值，$\sigma_p$ 为组合收益率标准差，$Z_{\alpha}$ 为对应置信水平的分位数（如 95% 对应 1.645）。
    
- **边际 VaR (Marginal VaR):**
    
    表示在组合中增加 1 单位金额的某资产时，组合总 VaR 的变化量。
    
    $$\text{MVaR}_i = \frac{\partial \text{VaR}_p}{\partial w_i} = \frac{\text{VaR}_p}{W} \cdot \beta_i$$
    
    _注：这里的 $\beta_i$ 是资产 $i$ 相对于整个组合的 Beta 系数。_
    
- **成分 VaR (Component VaR):**
    
    表示该资产对组合总 VaR 的具体贡献金额。
    
    $$\text{CVaR}_i = \text{Amount}_i \cdot \text{MVaR}_i = \text{VaR}_p \cdot w_i \cdot \beta_i$$
    
    _注：所有资产的 CVaR 之和等于组合的总 VaR。_
    

---

## VaR 预算

**VaR 预算（VaR Budgeting）** 是风险管理中的一种资产配置方法，其核心是将机构总体的风险水平（以 VaR 表示）科学地分配给不同的资产类别、部门或投资经理。

以下是关于 VaR 预算问题的核心逻辑和计算要点：

### 1. 核心目标：风险分解与聚合

在 VaR 预算框架下，风险管理不再仅仅关注“钱”的分配，而是关注“风险”的分配。

- **自上而下：** 确定机构总体的 VaR 上限（Risk Appetite）。
    
- **分散化效应：** 由于资产之间并非完全正相关，子组合风险之和通常大于总体风险。
    
- **预算分配：** 为不同的管理人或策略设定 VaR 额度。
    

---

### 2. 数学原理：VaR 的平方和法则

当我们将总风险预算分配给多个子策略时，必须考虑它们之间的**相关性 (ρ)**。

对于两个管理人（或资产），假设各自分配到的 VaR 预算为 VaR1​ 和 VaR2​，则总 VaR 预算为：

$$
VaR=\sqrt{ VaR_{1} ^{2}+VaR_{2}^{2}+2VaR_{1}VaR_{2}}
$$


---

## 最优配置原则
### 1. 核心原理：最优配置原则

在一个最优的投资组合中，每一单位“风险预算”所带来的“预期超额收益”在所有资产上应该是相等的。这个衡量指标通常被称为 **超额收益与边际风险之比**：

$$\frac{E(R_i) - R_f}{\text{MVaR}_i}$$

- 如果某个资产的比例更高，说明在该资产上增加投入能带来更高的风险补偿。
    
- 为了优化组合，经理应该**增持**比值较高的资产，**减持**比值较低的资产。

# 8. 情景分析和压力测试
- Introduction
	- 如果只从 2008 **年金融危机吸收一个教训**：应该更加重视压力测试 (Stress Testing) -John C. Hull
	- **测试的目的**：评估极端情况的影响，这些情况可能发生，但没有被 VaR 模型所考虑


## 为什么要进行压力测试
- **压力测试**目的：评估金融机构的产品组合在极端市场条件下的表现。
- **压力测试**的两类主要方法：
$$
\Delta P=\Delta P(f_{1},f_{2},\cdots,f_{n})
$$

	- 情景分析法
	- 系统化压力测试

## 情景分析法
**情景分析法**：评估一个或几个市场变量（市场风险因子）突然从当前市场情景变化到某些极端情景或事件的过程中对资产组合价值变化的影响程度。

- 主要包含两个关键步骤
$$
\Delta P=\Delta P(f_{1},f_{2},\cdots,f_{n})
$$

	- 情景构造+情景评估=情景分析法

### 情景构造
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260507093606.png)
	- 挪一下风险因子进行压力测试


- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260507093844.png)
	- 多个风险因子，我们通常用历史上出现的极端变化场景


### 情景评估
- 对极端情景下资产组合价值的可能变化进行评估
	- 根据资产定价映射关系，得到市场极端情景下的组合价值
	- 减去组合当前市场价值，得到极端情景发生时组合价值在未来的变化量
- 如何结合两份分析 ？

# 系统化压力测试
- **系统化压力测试**：一定条件下，对影响资产组合价值 $P$ 的风险因子 $r_{1},r_{2},\cdots,r_{n}$，采用数学或者统计方法生成大量市场场景，然后评估这些场景对资产组合价值变化的影响，**从中搜寻最坏场景(Worst-case Scenarios)**，即导致资产组合价值损失最大的压力场景

- **基本思路**：转化为以下最优化问题
$$
r^{*}=argmin_{r\in D}\{ P(r_{1},r_{2},\dots,r_{n}) \}
$$


# 9. 信用风险

## 信用风险管理的问题界定
假设投资某企业发行的一年期债券，面值为 $F$，违约概率为 $p$，预计期末以概率 $1-p$ 回收 $F$，概率 $p$ 回收 $F*R$，其中 $R$ 为违约回收率。信用损失的分布是什么？预期信用损失，未预期信用损失分别为多少？

- 信用损失 $L$
$$
L=\begin{cases}
F\cdot(1-R),\quad  & p \\
0,\quad  & 1-p
\end{cases}
$$
- 预期损失 (Expected Loss): $\mathrm{EL}=E(L)=p*F*(1-R)$
- 未预期损失 (Unexpected Loss): $\mathrm{UL}=\mathrm{WCL}-\mathrm{EL}$
	- WCL (Worst Case Loss)
- 资本金=未预期损失
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514091431.png)

- 回收率和违约率的估计不够完善。和数据的可得性有关


## 信用损失度量
### 基本参数
> [!Tip] 违约概率
>  **违约概率**（PD, Probability of Default）：指交易对手在给定时期内违约的可能性
>  什么是违约呢？（巴塞尔委员会参考）：下列事件只要有一个事件在某个特定的债务人身上发生就可以认定为违约：
>  - 已经判明债务人不准备全部履行其偿债义务（本金、利息或手续费）
>  - 与债务人的任何义务有关的信用损失，比如债务注销、提取了特定准备金、债务重组，包括本金、利息和手续费的减免或延期支付。
>  - 债务人未能履行某些信用义务，逾期超过 90 天
>  - 债务人已经申请破产或向债权人申请保护

> [!Tip] 信用风险暴露
> - **信用风险暴露**(EAD, Exposure at Default)：可能发生违约风险的资金头寸

> [!Tip] **违约回收率**(RR)
> - **违约回收率**（RR, Recovery Rate）：债券刚违约时其市场价值与债券面值的比率。
> - 违约了，能卖出去收回的钱就是市场价值。

> [!Tip] 违约损失率（LGD）
> - **违约损失率**(LGD, Loss Given Default) = 1 - 违约回收率


> [!Note] 相关关系
G> - 违约损失率与违约概率正相关
> - 违约回收率和违约概率负相关

## 估计违约概率

### 历史违约概率
- 最简单的方法：收集同类债券 (如信用等级相同、期限相同) 的历史违约信息
- 统计违约的样本数 $N_{1}$，未违约的样本数 $N_{2}$
- 历史违约概率= $N_{1}/(N_{1}+N_{2})$


- 历史违约概率
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514094850.png)
- **累计违约概率**：在 $x$ 年内的违约概率总和
	- 假设你持有一张 5 年期的债券，累计违约概率回答的是：“这 5 年里，它在任何一个时刻倒闭的可能性有多大？”
		- **第 1 年累计违约概率：** 仅指第 1 年违约的概率。
		- **第 2 年累计违约概率：** 指（第 1 年就违约）+（第 1 年没违约但在第 2 年违约）的总和

- **条件违约概率**：债券第一年未违约的条件下，第 2 年违约的概率
	- $P(第2年违约|第1年未违约)$
	- **条件违约概率**(conditional probability)
		- a.k.a. forward probability
		- Contigent to the survival rate

- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514102044.png)
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514103027.png)
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514103034.png)


### 历史违约概率-传统估计方法
- Altman's Z 得分模型
	- 用于评估企业破产或者违约概率。首次将数理统计方法引入该领域
	- 基于财务指标的违约概率估计办法
	- $X_{1}$ =流动资金/总资产
	- $X_{2}$ =留存收益/总资产
	- $X_{3}$ =息税前利润/总资产
	- $X_{4}$ =股票市值/负债账面总额
	- $X_{5}$ =销售收入/总资产
$$
Z=1.2X_{1}+1.4X_{2}+3.3X_{3}+0.6X_{4}+0.99X_{5}
$$
	- 如果Z大于3，公司违约的可能性不大；Z介于2.7-3之间，信用处于戒备状态；在1.8-2.7之间，公司有一定的违约可能；小于1.8，违约的可能性很大

- 难点：单个金融机构可获得的样本数据非常少。

### 用信用溢差来估计违约概率——根据债券收益率溢差
- **信用溢差**(Credit Spread)：债券投资人因承担信用风险而索取的高于无风险利率的回报
$$
债券收益率溢差=预期信用损失=PD\times LGD
$$

	- **信用利差 = 违约概率 (PD) × 违约损失率 (LGD)**
	- $债券信用溢差\approx债券收益率-无风险利率$
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514104719.png)
- 对于风险定价的思想，可以参考[[金融工程学 Financial Engineering#风险中性定价]]


![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260514112127.png)


### CDS
**信用违约互换**
**CDS（Credit Default Swap）即 “信用违约互换”**，是一种场外金融衍生品，本质上相当于给债券或贷款买的 “违约保险”，用来转移信用风险。
-  一、核心结构（三方关系）
- **买方（保护方）**：持有债券 / 贷款，担心对方违约，定期支付 “保费”（CDS 利差）。
- **卖方（担保方）**：收取保费，承诺若发生信用事件，赔付买方损失。
- **参考实体**：被投保的公司 / 政府（如某房企、某国国债），与 CDS 合约本身无关。
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260521101654.png)

> [!Note] CDS 溢差和债券收益率溢差的关系
> 可证明，对于平价债券，$CDS溢差\approx 债券收益率溢差$

- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260521101806.png)
- **无风险利率为 $5\%$**
	- 因为其购买 CDS 的目的就是对冲风险，获得一个无风险的利率
	- CDS 的价格太高，则投资人不愿意购买；价格会降低。反之亦然，所以 CDS 理论价格就是满足
$$
CDS溢差\approx债券收益率溢差(=债券收益率-无风险利率)
$$
#### 1. 核心公式回顾

对于 1 年期的短期限 CDS，其公平差价（Spread, $s$）与违约概率（$PD$）、违约损失率（$LGD = 1 - R$）满足以下近似线性关系：

$$s \approx PD \times (1 - R)$$

由此可以推导出市场隐含回收率（Market Implied Recovery Rate, $R$）的表达式：

$$1 - R \approx \frac{s}{PD} \implies R \approx 1 - \frac{s}{PD}$$

### 用股价来估计违约概率

#### Merton Model
**Merton 模型**
We hold some assumption
> [!Note] Assumption for PD
> 1. 企业只通过权益 $S_{t}$ 和一种零息债券 $B_{t}$ 进行融资;
> 2. 债券现值为 $B_{t}$，$T$ 时到期，到期时本息合计为 $D$;
> 3. 公司总资产的价值 $V_{t}=S_{t}+B_{t}$ 服从几何布朗运动

- **违约率计算思想**
	1. 若 $T$ 时刻公司的资产价值 $V_{t}$ 小于负债 $D$，就会存在违约的可能性
	2. 此时公司的违约概率为: $P(V_{T}\leq D)$;
	3. 将公司的资产价值 $V_{t}$ 所**服从的分布**代入上述公式进行计算

$$
\frac{\mathrm{d}V_{t}}{V_{t}}=\mu \mathrm{d}t+\sigma_{v}\mathrm{d}Z_{t}
$$
$$
V_{t}=V_{0}\exp \left\{ \left( \mu-\frac{\sigma_{v}^{2}}{2} \right) t+\sigma_{v}\sqrt{ t }\varepsilon \right\} 
$$
$$
PD=P(V_{T}<D)=P\left\{ \varepsilon<-\frac{{\ln\left( \frac{V_{0}}{D} \right)+\left( \mu-\frac{\sigma_{v}^{2}}{2}T \right)}}{\sigma_{V}\sqrt{ T }} \right\}=\Phi(-d) 
$$
	- **物理违约概率**不包括无风险利率 $r_{F}$
	
- **违约距离**$d$ 可以用来简化表达式 (aka $DD$, Distance to Default)

$$
d = \frac{ \ln\left( \frac{V_0}{D} \right) + \left( \mu - \frac{\sigma_V^2}{2} \right) T }{ \sigma_V \sqrt{T} }
$$

> [!Question] How to estimate $V_{0}$ and $\sigma_{V}$?
> - **期权定价模型**将今天公司股票价值 $E_{0}$ 和公司资产价值 $V_{0}$ 和资产的波动率 $\sigma_{V}$ 联系起来
> - $E_{0}=V_{0}N(d_{1})-De^{-rT}N(d_{2})$
>  where $d_{1}=\frac{{\ln(V_{0}/D)+(r+\sigma^{2}_{V}/2)T}}{\sigma_{V}\sqrt{ T }}$
>  $d_2=d_1-\sigma_{V}\sqrt{T}$

#### KMV model
- KMV model is proposed by KMV company, based on Merton model
1. **KMV**将违约概率重新定义为：
$$
P(V_{T}\leq V_{DEF})
$$
	- where $V_{DEF}$ 为理论上不大于 $D$ 的违约点（临界值）。通常用短期债务+长期债务的一半替代


KMV Model has two unknown variable. you can estimate them by formula groups


- e.g.
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260602220112.png)
- 这题给出了公司原来用 Merton 模型，估计出 PD 是 1.25%。
- 然后问切换到 KMV 模型 PD 是多少
- 表给出了 DD-PD 的映射表
	- 然后，KMV 只改变了违约概率计算方式，从单纯的 $PD=P(V_{T}<D)$ 到了 $PD=P(V_{T}<V_{DEF})$，所以不会改变该公司 DD 的大小。
- 根据 Tip $N(-2.24)=1.25\%$，而 $PD=\Phi(-d)$ ，（虽然符号有点混乱，但是 $N$ 和 $\Phi$ 都是正态分布函数）故可以确定 $D=-2.24$
	- 对照新表，得到 $1.6\%$ 


# 11.CVaR

## Some Definition
- **信用损失 CL**(Credit Loss)：由信用风险所引起的损失。
- **预期损失 EL**(Expected Loss)：
$$
EL=E[CL]
$$
- 一定置信度 $c$ 下的**最大可能损失 WCL**(Worst-Case Loss)
$$
Prob(CL\leq WCL)=1-c
$$
- 信用风险价值 **CVaR**（Credit VaR）
$$
CVaR=UL=WCL-EL
$$



## 信用损失分布
资产 $i$ 的信用损失 $CL$
$$
CL_{i}=b_{i}\times EAD_{i}\times LGD_{i}
$$
where $b_{i}$ represents: 违约 or NOT。服从伯努利分布
- 违约时 $b_{i}=1$，概率为 $p$
- 不违约时 $b_{i}=0$，概率为 $1-p_i$

- **组合**的信用损失 CL：
$$
CL=\sum_{i=1}^{N}CL_{i}=\sum_{i=1}^{N}b_{i}\times EAD_{i}\times LGD_{i}
$$

- **预期损失**EL：
	- 若 $b_{i}$、信用风险暴露、违约损失率不相关，则：$EL=\sum_{i=1}^{N}PD_{i}\times EE_{i}\times E[LGD_{i}]$
	- **不需要假设**资产之间*不存在违约相关性*
- **风险暴露**$EE$
	- 也是可以加权计算的
- **未预期损失**UL
$$
CVaR=UL=WCL-EL
$$
	- where *UL* is also called CVaR, *WCL*: worst case loss (VaR), 一定置信度下
	- $WCL\neq \sum_{i=1}^{N}WCL_{i}$, 存在违约相关性。不可加

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260528103632.png)

- 违约相关性 $\rho=1$ 意味着要么都违约，要么都不违约，因此 20 个头寸的投资组合的违约概率 $PD=2\%$

## Credit Risk Plus Model
- **CreditRisk**：瑞士信贷银行 (Credit Suisse) 金融产品部
- **基本思想**：来源于**财产保险方法**
	- 贷款违约概率分布也符合 Possion 分布的特征
- 失火行为是随机的，单栋住房失火概率为 $P$，$P$ 很小
- 每栋住房的失火行为与其他住房无关；
- 在一个时期内失火的住房数量与另一时期的失火住房数量无关
- 给定期间内，住房失火的概率分布服从[[常用随机变量分布类型总结#1. 泊松分布|泊松分布]]
$$
P(n栋住房失火)=\frac{\lambda^{n}e^{-\lambda}}{n!}
$$
	- $n=0,1,2,3,\dots$, $\lambda$ is average

- **把失火对照过来**
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260528105124.png)


### 具体流程
#### 1. 风险暴露频段分级
- 设定风险暴露频段值，记为 $L$，比如 $L$ =2 万美元
- 用 $N$ 笔贷款中最大一笔贷款风险暴露值除以频段值 $L$，取整后得到 $m$ 个风险暴露频段级，依次为 $v_{1},v_{2},\dots,v_{m}$
- 将每笔贷款的风险暴露数量除以频段值 $L$，取整后将该笔贷款归类到对应的频段级，归类

#### 2. 计算**各个频段级贷款的违约概率及损失分布**
- 假设处于 $v_{i}$ 频段级的贷款的平均违约数为 $\lambda_{i}$
- 求出处于 $v_{i}$ 频段级有 $j$ 笔违约的概率及其对应的损失
$$
P_{i}(j)=\frac{\lambda_{i}^{j}e^{-\lambda_{i}}}{j!}
$$
	- where $损失=j\cdot L_{i}=j\cdot iL$

#### 3. 计算**所有频段贷款组合的违约概率和损失分布**
- 假设 $N$ 笔贷款中处于 $v_i$ 频段级的违约数为 $n_{i}$，根据 $L_{i}=L\times i$ 可计算出损失为：
$$
L_{1}n_{1}+L_{2}n_{2}+\dots+L_{m}n_{m}=(n_{1}+2n_{2}+\dots+mn_{m})\cdot L
$$

- 对应于违约组合 $(n_{1},n_{2},\dots,n_{m})$ 的 $N$ 笔贷款组合的违约概率为
$$
P(n_{1},n_{2},\dots ,n_{m})=\prod_{i=1}^{m}  \frac{{\lambda}_{i}^{n_{i}}e^{-\lambda_{i}}}{n_{i}!}
$$

- $N$ 笔贷款组合的违约损失等于 $nL$ 的概率
	- $P(损失=nL)=\sum_{(n_{1},n_{2},\dots,n_{m})\in G}P_{n}(n_{1},n_{2},\dots ,n_{m})$

#### 4. 根据得到的违约概率，和违约分布，我们就可以计算出 EL, WCL, UL



# 12. 操作风险管理
## 操作风险的定义和度量方法分类
> [!Note] Base II：
> 由于内部流程、人员或系统的不足或失效，以及外部事件引发损失的风险
> - 包括法律风险，不包括**战略和声誉风险。**

> [!Note] Base III:
> 由于内部流程、人员或系统的不足或失效，以及外部事件引发损失的风险
> 归纳：
> - 内部欺诈
> - 外部欺诈
> - 雇佣及工作现场安全性
> - 客户、产品以及经营行为
> - 有形财产损失
> - 经营中断和系统出错
> - 执行、交割以及交易过程管理

**度量方法**
- 基本指标法 (BA, Basic Indicator Approach)
- 标准法 (SA, Standardized Approach)
- 高级计量法 (AMA, Advanced Measurement Approach)


## 基本指标法 (Basic Indicator Approach) BIA
- 基本指标法：操作风险资本要求等于该机构过去三年毛收入的平均值 $GI$ 乘以风险敏感系数 $\alpha$：
$$
ORC^{BIA}=GI\times\alpha
$$
	- $GI$: 机构过去三年毛收入加的平均值
$$
GI=\sum_{t=1}^{n}GI_{t}/n
$$
		- 其中, $n$ 为毛收入大于 0 的年份数
	- $\alpha=15\%$：风险敏感系数 (巴塞尔委员会的设定)
-  ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260607163659.png)
	- especially care: $n$ is the amount of years where gross return >0, so here we get $2$, instead of $3$


## 标准法（Standardized Approach）SA
- **标准法**：过去三年中，各年度 8 种业务的毛收入与对应 $\beta$ 系数乘积之和，经年度**负值归零**后累加，再取三年算术平均值
$$
ORC^{SA}=\frac{{\sum_{t=1}^{3}\max\left[ \sum_{i}(GI_{i}\times \beta) ,0 \right] }}{3}
$$ 
	- $\beta$ 因子：风险敏感系数。
	- 取 $\max$ 就是一个**负值归零**的过程
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260607140924.png)
- 考试出题，可以去查表找 $\beta$ 系数，然后加权求和就好了

## 动态：标准计量法 SMA
> [!Note] 标准计量法 SMA (Standardized Measurement Approach )
> **核心思想**： 操作风险资本要求由业务指标组件与内部损失乘数共同决定
$$
 ORC=BIC\times ILM 
$$
>  **ORC**(Operational Risk Capital)：操作风险资本要求
> **业务指标组件**(BIC, Business Indicator Component)：用银行的业务规模衡量基础风险暴露；
> **内部损失乘数**(ILM, Internal Loss Multiplier)：用**过去**操作风险的**实际损失**对 BIC 进行调整。
> - 最关键的创新



### SMA-业务指标 BI 与 BIC
SMA
- Standard Measurement Approach
**业务指标**BI (Business Indicator): 业务规模
$$
BI=ILDC+SC+FC
$$

- *ILDC*: **利息、租赁和股息部分** (interest, lease, dividend)
- SC：服务部分
- FC: 金融部分
**业务指标组件 BIC**：累进分段系数计算


### SMA-内部损失乘数 ILM
**内部损失乘数 ILM**：体现风险敏感性。操作风险的历史损失越高，则资本要求越高

LM 是 SMA 相对旧标准法 (**SA**) 最关键的创新。它的目的是让资本要求反映银行**实际发生的操作风险损失**，公式如下：


$$
ILM=\ln \left[ \exp(1)-1+\left( \frac{LC}{BIC} \right)^{0.8} \right] 
$$

 - 损失组件 $LC=15\times过去10年平均年度操作风险损失（放大15倍）$
	 - if $LC=BIC$, then $ILM=1$，资本要求等于 $BIC$
	 - if $LC>BIC$, then $ILM>1$, 资本要求大于 $BIC$

- 用  的设计目的是使 ILM 的取值在 1 附近平滑变化，避免剧烈跳跃
- 0.8 次方起到压缩作用，防止极端损失值过度影响资本要求
- 整体保证了，且对损失有凸性

#### 为什么用这个奇怪的函数形式？

- 使用 $\ln[\exp(1)-1+x^{0.8}]$ 设计目的是使 ILM 的取值在 1 附近平滑变化，避免剧烈跳跃
- 0.8 次方起到压缩作用，防止极端损失值过度影响资本要求
- 整体保证了，且对损失有凸性

## 高级计量法（AMA, Advanced Measurement Approach）

### 损失分布法 (LDA)
- 损失分布法：**假设 $(i, j)$ 是 `7*8=56` 个风险单元中的任一风险单元**
	- 在任一时间段内，该单元损失事件的出现是随机的，且某一损失事件与另一损失事件无关；
	- **该时间段内**损失事件与其他时间段内损失事件无关；
	- 该时间段内**损失频率**(Loss Frequency) 是随机变量: **一段时间内发生多少次损失事件**
	- **损失强度**(Loss Severity) 也是随机变量；
		- 损失强度：**损失发生时损失的金额**
	- 损失频率分布和损失强度结合得到损失分布
		- **损失**：$损失=损失频率\times损失强度$
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260607144152.png)

#### 损失概率分布
- **损失频率分布**(Loss Frequency Distribution)：给定时间段内损失次数的分布
	- [[常用随机变量分布类型总结#1. 泊松分布|泊松分布]]
$$
P(损失n)次=\frac{\lambda^{n}e^{-\lambda}}{n!}
$$
	- 该时间段内损失 $n=0,1,2,3$ 次的概率，$\lambda$ 是泊松分布的均值（平均的损失次数）
	- 伯努利？
#### 损失强度分布
- **损失强度分布**(Loss Severity Distribution)：**损失发生后损失金额的分布**
	- 对数正态分布（高频风险事件），概率密度函数：
$$
g(x)=\frac{1}{\sqrt{ 2\pi \sigma }}\exp \left[ -\frac{1}{2}\left( \frac{\ln(x-\mu)}{\sigma} \right)^{2} \right],x>0 
$$
- 指数分布（高频风险事件）
- Gamma 分布（较大偏度和峰度的损失）
- 极值理论

---

Now you get each unit's $UL_{ij}$，how to estimate the whole *unpredicted* loss>
- Case 1：各风险单元的操作风险事件同时发生，且结果相互独立
$$
UL=\sum_{i} \sum_{j}UL_{ij}
$$
- Case 2: 各风险单元的操作风险**不相互独立**
	- Copula 函数：由**损失概率边缘分布**得到联合分布
	- 相关系数：由损失概率边缘分布得到联合分布

- e.g.
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260607172115.png)
- steps：
	1. 先用均值算出 $EL$
	2. 然后用 CDF算 $VaR$
	3. $\text{Unexpected Loss}=VaR-EL$
	- refered [[#11.CVaR#Some Definition]]
	
### 情景分析法
- 情景分析：**生成低频高危损失情景**
- **高度主观**。可能需要复杂方法。

### Also Two can be hybrid
- 损失分析法和情景分析可以结合
- 用损失分布法 LDA 分析损失分布的左尾

## 极值理论
> We always wanna learn from extreme situation. but human didn't do well at it.


- 对损失分布均值附近性质的讨论，依赖于**中心极限定理**
- 对损失分布的尾部性质（厚尾）的讨论，依赖于**极值理论（Extreme Value Theory）**
	- 广义极值分布 (Generalized Extreme Value Distribution)
	- POT Model (Peaks-over-Threshold Approach) 或者广义帕累托分布

- **广义极值分布可描述多个分布的尾部状态**
	- 假设 $X$ 是一段时间内的损失，$X_{1},X_{2},\dots,X_{n},\dots$ 是与总体 $X$ 独立同分布的非退化随机样本序列；
		- 不含负号。如果损失是 5000 万，则 $X=5000万$
	- 样本极大值 $M_{n}=\max\left\{ X_{1},X_{2},\dots,X_{n} \right\}$
	- 样本极小值 $m_{n}=\min\left\{ X_{1},X_{2},\dots,X_{n} \right\}$

#### GEV:
> [!Note] Fish-Tippet 定理
> **极值理论中的"中心极限定理"**——回答了"样本极大值的分布会收敛到什么形式"这个问题。
>
> **定理内容**：
> 设 $X_1, X_2, \dots, X_n$ 为 i.i.d. 随机变量，$M_n = \max\{X_1, \dots, X_n\}$。若存在归一化常数 $a_n > 0$、$b_n$ 使得：
> $$
> \frac{M_n - b_n}{a_n} \xrightarrow{d} H
> $$
> 则 $H$ 必属于以下三种**广义极值分布 (GEV)** 之一：
>
> | 类型 | 名称 | 尾部特征 |
> |------|------|---------|
> | **Gumbel** ($\xi = 0$) | 轻尾（指数型尾部） | 如正态分布、对数正态 |
> | **Frechet** ($\xi > 0$) | **厚尾**（幂律尾部） | 如 t 分布、帕累托（**操作风险常见**） |
> | **Weibull** ($\xi < 0$) | 有界尾部 | 如均匀分布 |
>
> **统一表达**（GEV 分布）：
> $$
> H(x) = \exp\left\{ -\left[ 1 + \xi \cdot \frac{x - \mu}{\sigma} \right]^{-1/\xi}_+ \right\}
> $$
> 其中 $\xi$ 为**形状参数**，$\mu$ 为位置参数，$\sigma$ 为尺度参数。
>
> **对操作风险的意义**：
> - 损失分布的尾部往往很厚（Frechet 吸引域），意味着**极端损失比正态分布预测的更频繁**
> - 这解释了为什么 VaR 模型会低估操作风险的资本要求
> - 极值理论为估计高置信度（如 99.9%）下的 WCL 提供了理论依据 ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260607154815.png)


#### POT -GPA

> [!Note] POT 模型 (Peaks-over-Threshold Approach) 广义帕累托分布 (Generalized Pareto Approach)
> **Fisher-Tippett 关注"块最大值"**（每段取一个最大值），但这样只用了少量数据，浪费了其他极端观测。
>
> **POT 的改进**：直接对**超过某个高阈值 $u$ 的所有观测值**建模，用数据更充分。
>
> **核心结论（Pickands-Balkema-de Haan 定理）**：
> 当阈值 $u$ 足够大时，超出量 $Y = X - u$ 的条件分布近似服从**广义帕累托分布 (GPD)**：
> $$
> G(y) = 1 - \left(1 + \xi \cdot \frac{y}{\sigma}\right)^{-1/\xi}_+ , \quad y > 0
> $$
>
> | $\xi$ 符号 | 尾部类型 | 含义 |
> |-----------|---------|------|
> | $\xi > 0$ | **厚尾**（帕累托尾部） | 操作风险、金融数据常见 |
> | $\xi = 0$ | 指数型尾部 | 对数正态、正态 |
> | $\xi < 0$ | 有界尾部 | 分布有上界 |
> - *Increasing $\xi$ will increasing both VaR and ES*
>
> **POT 操作步骤**：
> 1. 选择一个足够高的阈值 $u$（通过平均超出量函数图选取）
> 2. 提取所有 $X_i > u$ 的超出量 $y_i = X_i - u$
> 3. 用 MLE 估计 GPD 参数 $\xi, \sigma$
> 4. 计算高置信度 $c$ 下的 VaR（即 WCL）：
> $$
> \text{VaR}_c = u + \frac{\sigma}{\xi}\left[\left(\frac{n}{N_u}(1-c)\right)^{-\xi} - 1\right]
> $$
> 其中 $N_u$ 为超出阈值的样本数，$n$ 为总样本数。
>
> 

**待估参数比广义极值分布更少**。

在 POT 框架下：
$$\text{VaR}_\alpha = u + \frac{\beta}{\xi} \left[ \left( \frac{N}{n}(1 - \alpha) \right)^{-\xi} - 1 \right]$$


$$\text{ES}_\alpha = \frac{\text{VaR}_\alpha + \beta - \xi u}{1 - \xi}$$ 

**需要确定**：
- scale： $\sigma$ 
	- 控制超出量 $y=X-u$ 的分散程度
- tail/shape: $\xi$
- threshold: $u$

# 13. 流动性风险管理

## 流动性和流动性风险的概念
> [!Note] 流动性 (Liquidity) 的含义
> - **市场流动性**(Market Liquidity)，或称交易流动性（Transaction Liquidity）：金融资产在市场上变现的能力，即与现金转换的难易程度。
> - **融资流动性**(Funding Liquidity)：金融机构满足资金支付需求（偿还到期债务）的能力


> [!Note] 流动性风险 (Liquidity Risk)：
> 是指因流动性不足而导致资产价值在未来产生损失的可能性
> - 市场流动性风险，or交易流动性风险：资产头寸无法轻易变现的风险
> - 融资流动性风险，金融机构没有筹集资金满足支付要求（偿还到期债务）的风险


## 交易流动性风险的度量和控制
- **交易流动性风险**:资产头寸无法轻易变现的风险
- 假设交易员出售某资产，该**资产的变现能力取决于**：
	- 资产的价格
		- 在做市商市场，可用中间价（买入价和卖出价的中间值）估计
		- **做市商的买入价**(Bid Price)：交易员可按该价格卖出正常市场容量的资产
		- **做市商的卖出价**(Ask Price)：交易员可按该价格买入正常市场容量的资产
$$
卖出者_{出价}\to做市商_{要价}\to买入者
$$
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260611102540.png)
- and
	- **资产被出售的数量**
		- 交易数量较大时，做市商将提高卖出价，降低买入价
	- **资产被变卖的速度**
	- **市场条件**：市场经济条件差时更难出售；交易者数量

- 若资产具有较好流动性，则可以迅速以*有利价格交易一定量*的该资产，而不对资产价格产生较大影响

### 价差
- 在理论上，**中间价**就是市场价值
- 通常用**价差**(Spread) 衡量**流动性**
	- 用货币价值衡量
$$
p=卖出价-买入价
$$
	- 用资产价格的比率衡量
$$
s=\frac{{卖出价-买入价}}{中间价}
$$
		- where $中间价$ =卖出价和买入价的平均值，$s$ 称为买卖价差比率
	- 交易数量较小时，可假设价差外生（**外生流动性**，Exogenous Liquidity）
	- 交易数量较大时，价差是交易数量的函数（**内生流动性**，Endogenous Liquidity）


### LC, Liquidity Cost
#### 外生流动性
Case 1: **外生流动性**
- **流动性成本**(LC, Liquidity Cost)：交易账户中头寸平仓（变现）的费用
	- 正常市场条件下，资产 $i$ 的平仓费用
$$
LC_{i}=\frac{p_{i}}{2}=\frac{s_{i}\alpha_{i}}{2}
$$
	- where $\alpha_{i}$ 为资产 $i$ 的价值（中间价计）
		- 除以 2 是因为：平仓时你只能按**买入价**（bid price）卖出，相比中间价损失了半个价差
		- 这里的 bid price 是做市商提供的。因为你只能卖给**做市商**
	- **组合的平仓费用**：
$$
LC=\sum_{i=1}^{n} \frac{1}{2}p_{i}=\sum_{i=1}^{n} \frac{1}{2}s_{i}\alpha_{i}=组合Q\times \frac{1}{2} s_{i}\alpha_{i}
$$

	- **受压市场条件下**(Random Spread Method)
$$
LC=\sum_{i=1}^{n} \frac{1}{2}(\mu_{s_{i}+}\lambda\sigma_{s_{i}})\alpha_{i}
$$
	- $\mu_{s_{i}},\sigma_{s_{i}}$ 是买卖价差比率 $s_{i}$ 的均值和标准差，$\lambda$ 是指置信参数 (if normal distribution assumption, then it's the *Quantile*)

- **对交易账户头寸进行平仓时**，定义经流动性调整的 VaR (Liquidity Adjusted VaR)
$$
LVaR=VaR+LC
$$
$VaR$ 是常规的 VaR。价格波动导致的

#### 内生流动性
考虑交易对市场的冲击。
- 交易员交易较大数量头寸，会对市场价格产生冲击，**会造成损失**
	- 卖出：价格下跌
- 市场价格受到冲击越大，VaR 的调整幅度就越大，a simple idea
$$
LVaR=VaR\times\left( 1-\frac{\Delta P}{P} \right)
$$

**最优变现策略**
- 在 $n$ 天内将 $V$ 个单位的头寸平仓
- 交易发生在每天的开始，$q_{i}$ 为在第 $i$ 天的交易量
- $x_{i}$ 为第 $i$ 天末交易员的头寸，$x_{i}=x_{i-1}-q$, $(i=1,2,\dots,n), x_{0}=V$
- 一天内，交易员交易 $q_{i}$ 单位数量头寸的买卖价差为 $p(q_{i})$（有一个函数关系），**以没单位美元价格**计算
- **价差带来的交易费用**：
$$
\sum_{i=1}^{n}q_{i} \frac{{p(q_{i})}}{2}
$$
- 假定市场中间价格的变化服从正态分布，中间价格每天变化的标注差为 $\sigma$
- 头寸 $x_{i}$ 在第 $i$ 天价值（以中间价计）变化的方差为 $\sigma^{2}x_{i}^{2}$
- 常规的 $VaR$:
$$
\lambda \sqrt{ \sum_{i=1}^{n} \sigma^{2} x_{i}^{2} }
$$
**目标函数**：$LVaR$
**最优变现策略**$q_i$: 使得
$$
\min \lambda \sqrt{ \sum_{i=1}^{n} \sigma^{2} x_{i}^{2}  }+\sum_{i=1}^{n}q_{i} {\frac{p(q_{i})}{2}}
$$
## 融资流动性风险的度量和控制

### LCR（Liquidity Coverage Ratio，流动性覆盖率）

**目标**：确保银行在**短期**（30 天）压力情景下有足够的优质流动性资产存活下来。

**公式**：
$$
LCR = \frac{\text{HQLA（优质流动性资产）}}{\text{未来 30 天净现金流出}} \geq 100\%
$$

**分子 - HQLA（High Quality Liquid Assets）**：
- 能在压力下快速变现且价值稳定的资产
- 分级：
  - **Level 1**：国债、央行储备 → 计入 100%
  - **Level 2A**：高评级公司债、政府债 → 计入 85%
  - **Level 2B**：低评级公司债、股票 → 计入 50%
  - Level 2 合计不能超过 HQLA 的 40%

**分母 - 净现金流出**：
- = 预计现金流出 - 预计现金流入
- 流入不能抵消超过 75% 的流出（防止过度依赖流入）
- 压力情景假设：零售存款流失、批发融资枯竭、信用评级下调等

**简单理解**：银行要持有足够的"救命钱"，确保在流动性危机中能撑过 30 天，等监管或央行来救。

### NSFR（Net Stable Funding Ratio，净稳定融资比率）

**目标**：确保银行的**长期**资产负债期限匹配，鼓励用稳定资金支持长期资产。

**公式**：
$$
NSFR = \frac{\text{ASF（银行可用稳定资金来源）}}{\text{RSF（业务所需稳定资金来源）}} \geq 100\%
$$

**分子 - ASF（Available Stable Funding）**：
按资金来源的稳定性加权：

| 资金来源 | ASF 因子 |
|---------|---------|
| 资本金、期限 > 1 年的负债 | 100% |
| 期限 6-12 个月的批发融资 | 50% |
| 期限 < 6 个月的批发融资 | 0% |
| 零售存款（稳定部分） | 95% |
| 零售存款（不稳定部分） | 90% |

**分母 - RSF（Required Stable Funding）**：
按资产的流动性加权（流动性越差，需要的稳定资金越多）：

| 资产类型 | RSF 因子 |
|---------|---------|
| 国债、央行储备 | 5%（容易变现，几乎不需要） |
| 高评级公司债 | 50% |
| 住房抵押贷款 | 65% |
| 对企业和零售客户的贷款 | 85% |
| 固定资产 | 100% |

**简单理解**：防止银行"借短贷长"过度——用短期资金去放长期贷款，期限错配太严重。

### 对比总结

| 维度 | LCR | NSFR |
|------|-----|------|
| **时间跨度** | 30 天（短期） | 1 年（长期） |
| **核心问题** | 能不能撑过短期危机？ | 资产负债结构是否合理？ |
| **监管含义** | **生存** | **健康** |
| **应对的风险** | 流动性挤兑 | 期限错配 |

**一个形象的类比**：
- **LCR** = 你的应急现金储备（钱包里的钱 + 活期存款），够不够付 30 天的账单
- **NSFR** = 你的资产和负债期限是否匹配（不会用下月要还的信用卡债去买房）



## 流动性黑洞：市场震荡造成流动性枯竭

#  [[FRM-review]]