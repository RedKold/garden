# Prefab
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260415104813.png)
- **前端**：对源语言进行分析并产生中间表示
- 处理与源语言相关的细节，与目标机器无关
- 前端后端分开的好处：不同的源语言，不同的机器可以得到不同的编译器*组合*（$m\times n$）


---

我们所有的中间代码生成方案，都可以通过生成并遍历语法树来实现。



## 中间代码表示及其好处
- 形式
	- 多种中间表示
	- *抽象语法树*
	- *三地址代码*
- **重定位**
	- 为新的机器建编译器，只需要做从中间代码到新的目标代码的翻译器（前端独立）
- **高层次的优化**
	- *优化*与源语言和目标机器都无关

## 中间代码的实现
- *静态类型检查* 和 *中间代码生成* 的过程都可以用 *语法制导的翻译*(SDT) 来描述和实现
- 对于抽象语法树这种中间表示的生成，第五章已经介绍过了...

## 生成抽象语法树的语法制导定义
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260415110815.png)


### 表达式的有向无环图（DAG）
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260415105424.png)

### DAG 构造
- **与语法树类似**
- **叶子结点**
	- 原子运算分量
- **内部结点**
	- 运算符
- **SPECIAL**
	- 构造 DAG，像 `Leaf` 和 `Node` 函数每次调用，会首先检查是否已存在这样的结点。如果存在，就返回这个已有的结点。
		- 调用 `Node(op, left, right)`
		- 找有没有这样的结点：
			- 该结点的标号为 `op`，两个子结点为 `left`, `right`
			- 有则返回
		- 没有则创建新的
	- *而语法树*每次都新建

### 如何画出符合左结合的 DAG？

在绘图时，你需要遵循 **“自底向上”和“从左到右”** 的原则：

# 三地址代码

- 每条指令右侧最多有一个运算符
	- 一般情况可以写成 $x=y\;op\;z$
- 允许的 **运算分量** （地址）
	- 名字：源程序中的变量名字作为三地址代码的地址
	- 常量：源程序中出现或生成的常量
	- 编译器生成的临时变量


## 指令集合
- 运算/赋值
	- $x=y\;op\;z$, $x=\;op\;y$
- 复制指令
	- $x=y$
- 无条件转移指令
	- $goto\;L$
- 条件转移指令
	- $\mathrm{if}\;x\;goto\;L$
	- $\mathrm{if}\;False\;x\;goto\;L$
	- $\mathrm{if}\;x\;relop\;y\;\mathrm{goto\;}L$

- 过程调用/返回
	- param $x_{1}$
	- param $x_{2}$
	- ...
	- param $x_{n}$
		- call $p,n$ // 调用过程 $p$ , $n$  为参数个数（可能嵌套调用）
- 带下标的复制指令：$x=y[i]$, $x[i]=y$
	- $i$ **表示距离数组位置 $i$ 个内存单元（字节**），不是数组的第 $i$ 个元素
- 地址/指针赋值指令
	- $x=\&y$ 
	- $x=^{*}y$
	- $^{*}x=y$

## 表示

### 四元式表示 (quadruple)
- 四元式（quadruple）：可以实现为记录（或结构）
```
格式		op	arg1	arg2	result
		+	y		z		x
```
- $op$: 运算符的内部编码
- $arg_{1},arg_{2},result$ 是地址
- $x=y+z$: 见上面表示

- **单目运算符不使用 $arg_{2}$**
	- 比如 `=（ASSIGNOP）`

- param 运算不使用 $arg_{2}$ 和 $result$
- 条件/非条件转移将目标标号放在 $result$ 字段

### 三元式表示（triple）
```
格式		op	arg1	arg2
```
- 使用三元式的***位置***来引用运算结果

- $x=y\;op\;z$
```
- 	?	op	y		z
-		=	x		(?)
```

我们通过 $(?)$ 引用了上一条指令的运算值

- 我们需要规定一下 $x[i]=y$ 的指令顺序（保证一致性来完成作业）

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260415114222.png)


```
			op		arg1	arg2	result
x=y[i]:		=[]		y		i		x
x[i]=y:		[]=		i		y		x

			__		op		arg1	arg2
x=y[i]:		0		=[]		y		i
			1		=		x		(0)			
x[i]=y:
			0		+		x		i
			1		[]=		(0)		y
```


### 间接三元式表示 (indirect triple)

包含了一个指向三元式的*指针*的列表
- 可对该列表进行操作


### 静态单赋值形式
- 静态单赋值 (SSA): 所有赋值都是针对具有不同名字的变量
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260415114825.png)


# 类型和声明
- 类型检查 (type checking)
	- 利用一组规则来检查*运算分量*的类型和运算符的预期类型是否匹配
- 类型信息的用途
	- 查错、确定名字需要的内存空间、计算数组元素的地址、类型转换、选择正确的运算符
- 本节的内容
	- *确定名字的类型*
	- *变量的存储空间布局* （相对地址）

## 类型表达式 (type expression)
- 表示类型的结构
	- 基本类型？
	- 类型构造算子？
- `int [2][3]`：表示由两层数组组成的数组

## 类型等价
- 结构等价 (structurally equivalent)
	- 相同的基本类型，or
	- 由相同的构造算子作用于等价的类型而得到，or
	- 一个类型是另一个类型表达式的名字
- **名等价 (name equivalence)**
	- 类型名仅代表自身（仅有前两个条件）

## 类型的声明
- 处理基本类型、数组类型或记录类型的文法
	- $D\to T\;id;\;D\;|\;\varepsilon$
	- $T\to B\;C\;|\;\mathrm{record}$
	- $B\to \mathrm{int}\;|\;\mathrm{float}$
	- $C\to\varepsilon\;|\;[num]\;C$
## 局部变量的存储布局
- 确定变量需要的内存
	- **类型的宽度**
	- 可变大小的数据结构只需要考虑指针
	- special: aligned, padding, pack
- 函数的局部变量 **总是** 分配在 **连续** 的区间
	- 因此给每个变量分配一个相对于这个区间开始处的相对地址
- 变量的类型信息保存在 **符号表** 中


```
1. 值编码不用管

237页，6.2.2
- 做第一题，第二小题。 （做不出来!）
- 注重格式
- 每个数组元素占8 byte
- 只翻译成四元式和三元式
```

- [[POC-assignment-0415]]

## 声明序列的 SDT
- When dealing a process/function, local variable should be set in *single* symbol-table

- 这些变量的内存布局独立
	- 相对地址从 0 开始，变量的放置和声明的顺序相同
- SDT 的处理办法
	- *offset* 记录当前可用的相对地址
	- 每分配一个变量 offset 增加相应的值
- $top.put(id.lexeme,T.type,offset)$
	- 在符号表创建条目，记录标识符的类型和偏移量
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260420105950.png)



## 记录和类中的字段


## 类型检查和转换
- **类型系统**(type system)
	- 给每一个组成部分赋予一个 *类型表达式*
	- 可通过一组逻辑规则来表达类型表达式必须满足的条件
- **类型检查**
	- 动态
		- python?
	- 静态
		- C

## 类型系统分类
- **类型综合**(type synthesis)
	- 根据子表达式的类型构造出表达式的类型


# 增量式翻译方案
- 边扫描边生成

## 数组元素的寻址
- 假如数组元素被存放在连续的存储空间汇总，元素从 0 到 n-1 编号，第 $i$ 个元素的地址为: `base + i * w`


## 数组引用的翻译
- 为数组引用生成代码要解决的主要问题
	- 数组引用的文法和地址计算相关联
- 假定数组编号从 $0$ 开始，基于宽度来计算相对地址

- **文法**
	- 非终结符号 $L$ 生成数组名，加上一个下标表达式序列
$$
L\to L[E]\;|\;\mathrm{id}\;[E]
$$

### 翻译方案
- 非终结符号 $L$ 的三个综合属性
	- $L.array$ 是一个指向数组名字对应的符号表条目的指针
		- $L.array.base$ 为该数组的基地址
	- $L.addr$ 指示一个临时变量，计算数组引用的偏移量 (offset)
	- $L.type$ 是 $L$ 生成的 **子数组的类型**
		- 对于任何（子）数组类型 $L.type$，其宽度由 $L.type.width$ 给出，$L.type.elem$ 给出其数组元素的类型

- **核心**：确认数组引用的地址
-  ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422105732.png)
	- 这个也比较好理解，在 $L.type=L_{1}.type.elem$ 即内层数组处理要降一个维度
	

- $L$ 的代码只计算了 *偏移量*
	- 数组元素的存放地址还需要进一步计算：$L$ 的数组基址加上偏移量
	- 三地址指令：$x=a[i]$
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422110535.png)
		- $id$: `E.addr = top.get(id.lexeme);` 可以用来 get 到标识符所在的地址

	- 使用三地址指令 $a[i]=x$
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422110829.png) 
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422111221.png)


## 控制流的翻译
- **布尔表达式**：改变控制流/计算逻辑值
- 文法：
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422112729.png)
		- 前面四个是递归表达式, 要传递继承属性给递归的子节点
		- 第五个 $E\;\mathrm{rel}\;E$ 是两个表达式之间的俄关系，翻译为三地址比较指令
			- `if a<b goto B.true`
			- `goto B.false`
- **语义**
	- $B_{1}\;||\;B_{2}$ 中 $B_{1}$ 为真时，不计算 $B_{2}$，整个表达式为真，因此，当 $B_{1}$ 为真时应该跳过 $B_{2}$ 的代码
		- **短路求值**
	- $B_{1} \&\&B_{2}$ 中 $B_{1}$ 为假时，不计算 $B_{2}$，整个表达式为假
- **短路代码**
	- 通过**跳转指令**实现控制流，**逻辑运算符**本身不出现
	- **例子**
		- 语句
			- `if(x<100 || x>200 && x!=y) x=0;`
		- 代码
			- ```
			  			if x<100 goto L2
			  			if False x > 200 goto L1
			  			if False x != y	goto L1
					L2: x=0
					L1: Following Code..
			  ```


## 控制流语句的翻译
- 控制流语句
	- `S -> if (B) S1` 
	- `S -> if(B) else S2`
	- `S -> while(B) S1`
- **继承属性**
	- `B.true`: B 为真时的跳转目标
	- `B.false`: B 为假时的跳转目标
	- `S.next`: S 执行完毕时的跳转目标
- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422114230.png)


### 语法制导的定义 (SDD)
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422115436.png)
![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260422115446.png)



- **增量式生成代码**
```c
S -> while(
{ begin = newlabel(); B.true = newlabel(); B.false = S.next; gen(begin ':');}
B) {S1.next = begin; gen(B.true ':');} S1 {gen('goto' begin);}
```
**布尔**$B$：一定要准备好 False目标和 True 目标



### 布尔表达式的代码的 SDD
```
production					semantic rule
B -> B1 || B2				B1.true = B.true		// 短路求值
							B1.false = newlabel() // 放在B1和B2中间
							B2.true = B.true
							B2.false = B.false
							B.code = B1.code || label(B1.false) || B2.code
				
B -> B1 && B2				B1.true = newlabel()
							B1.false = B.false
							B2.true = B.true
							B.code = B1.code || label(B1.true) || B2.code
							
B -> !B1					B1.true = B.false			
							B1.false = B.true
							B.code = B1.code

B -> E1 rel E2				B.code = E1.code || E2.code
								||	gen('if' E1.addr rel.op E2.addr 'goto' B.true)
								|| gen('goto' B.false)

B -> true					B.code = gen('goto' B.true)
B -> false					B.code = gen('goto' B.false)
```

我们能自动生成布尔表达式代码，就大功告成了。

## 回填 (backpatching)
补充性技术。
- 生成一个跳转指令时，暂时不确定该跳转目标的目标，这样的指令都放到一个由跳转指令组成的列表中。等到能够确定正确的目标标号时采取填充这些指令的目标标号。同一个列表中的跳转指令具有相同的目标标号

### 布尔表达式的回填
非终结符号 $B$ 的综合属性 $truelist$ 和 $falselist$ 将用来管理布尔表达式的跳转代码中的标号。特别的，$B.truelist$ 将是一个包含跳转或条件跳转指令的列表。

使用三个函数
- $makelist(i)$ 创建一个只包含 $i$ 的列表。这里 $i$ 是指令数组的下标。函数 $makelist$ 返回一个指向新创建的列表的指针
- $merge(p_{1},p_{2})$ 将 $p_{1}$ 和 $p_{2}$ 指向的列表进行合并，它返回的指针指向合并后的列表
- $backpatch(p,i)$ 将 $i$ 作为目标标号插入到 $p$ 所指列表的各指令中

**文法**引入 *标记非终结符号 $M$*，它引发的语义动作在适当的时刻获取将要生成的下一条指令的下标。该文法如下：

- true/false 的填充，对应于 truelist/falselist 的处理和 merge


> **布尔表达式**的回填只能解决一部分问题


### 控制语句的回填翻译

- **语句**
```
S -> if(B) S | if(B) S else S | while(B) S | {L} A ;
L -> L S | S
```


- **综合属性** $nextlist$
	- $nextlist$ 中跳转指令的目标是 $S$ 执行完毕后紧接着执行的下一条指令的标号
	- 考虑 $S$ 是 $\mathrm{if}$ 语句，$\mathrm{while}$ 语句的子语句时，分别跳到哪里？

- **引入非终结符号**
	- $M$：用 $M.instr$ 记录下一条指令的标号
	- $N:$ 生成 goto 指令坯，$N.nextlist$ 包含该指令标号

- 为了获得指令序号，我们将产生式 $M\to\varepsilon$ 和语义动作
$$
\{M.instr=nextinstr;\}
$$
关联起来。
- $M$ 是个空产生式，它唯一的语义动作就是记录**当前指令序号**。把它插在合适的位置（比如 $B_{1}||$ 之后，$B_{2}$ 之前），就能捕获到 $B_{2}$ 代码的起始位置，然后回填 $B_{1}.falselist$


变量 `nextinstr` 保存了紧跟着的下一条指令的序号。

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260505153431.png)


```
M -> :e		{M.instr = nextinst;}
N -> :e		{
				N.nextlist = makelist(nextinst)	;
				gen('goto -');
			}
```