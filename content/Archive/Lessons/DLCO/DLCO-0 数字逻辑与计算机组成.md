---
本科课程: DLCO
tags:
  - 课程归档
---
## Basic Information
- 数字逻辑和计算机组成
- 考核
	- 课后作业、问答：15%
		- [click me check the 3 chapter assignment|600](https://kold.oss-cn-shanghai.aliyuncs.com/d18405c59099b86d65d4996969d22007.png)
		- [[DL-CO-1]]
		- [[DL-CO-3|Chapter3 组合逻辑相关]]
		- [[DL-CO-4|Chapter 4 时序逻辑相关]] 
		- [[DLCO-6| Chapter 6 机器数表示]]
		- [[DLCO-7 | Chapter 7 ISA related]]
		- [[DLCO-8 CPU| Chapter 8 CPU]]
	
	

	- 六次实验成绩: 35% （实验验收、报告）
		- [[ DLCO-labs-note| About labs]] 
		- [[DLCO-lab1-report]]
		- [[DLCO-lab2-report]]
		- [[DLCO-lab3-report]]
		- [[DLCO-lab4-report]]
		- [[DLCO-lab5-report]] 
		- [[DLCO-lab6-report]]
	- final exam 50%
		- [学长回忆版试卷-2025 Spring](https://yama-lei.top/posts/3f9169848111/index.html)
		


- 世界上第一台电子计算机 ABC（非通用）
	- 不可编程
- 通用电子计算机 ENIAC
	- 能变成
	- 二进制
	- 非存储程序
	- 非冯诺伊曼结构
- **冯诺依曼结构**
	- **存储器**存放数据、指令，都是二进制
	- **控制器**自动取出指令来执行
	- **运算器**进行算术逻辑等运算
	- 通过输入设备、输出设备和主机进行通信。
	- 存储程序工作方式
## [[DLCO - Data in Computer]]
## [[DLCO - Logic Gate and CMOS]]
## [[DLCO - BooleanAlgebra]]
##  [[DLCO - 组合逻辑电路]]

## [[DLCO - 时序逻辑电路]]

##  [[DLCO - FPGA 设计和硬件描述语言]]

##  [[DLCO - Compute Algorithm and Compute Part]]

## Floating-point number
**不考**

 **浮点数运算结果**
$A=M_{a}\cdot_{2}^{E_{a}}$
$B=M_{b}\cdot 2^{E_{b}}$

则
$$
A\pm B=(M_{a}\pm M_{b}\cdot2^{-(E_{a}-E_{b})})\cdot{2}^{E_{a}}
$$

### 加减法

四个步骤：
- **对阶**
- **尾数加减**
- **尾数规格化**
- **尾数舍入**

## ISA
**从指令执行周期看指令设计涉及的问题**

```mermaid
graph TD
A[Instruction Fetch]-->B[Instruction Decode]
B-->C[Operand Fetch]
C-->D[Execute]
D-->E[Result Store]
E-->F[Next Instruction]
F-->A
```

参考 PA
[[ICS-PA2 note#更新 PC|如何更新PC]]

- IBM370
**思考**：我们用 16 个通用寄存器来做，**编号需要几位**？
- `4` bit


- **不同指令设计风格**
- CISC
	- Complex Instruction Set Computing
	- 通用寄存器型
- RISC
	- Reduced Instruction Set Computing
	- load/store 型
	- 也用内存，但是必须有专门的访问内存的指令
中断：
- **内部中断**
- **外部中断**
	- **打印机缺纸**



### RISCV 寄存器约定
可以阅读 [[ICS-PA2 note#`riscv` 如何判别 `call` 和 `ret`？|riscv判别`call`和`ret`的办法]]

### 具体指令

你参加的 PA 是 `riscv32` 的，这对你再熟悉不过 [[ICS-PA2 note]] 

**这门课需要你更注意一些基于这些最基本指令的高级语言层面操作**。

> [!Note] `long long` 64bit 数相加的机器级表示
> x 的高、低 32 位分别存放 `x13`, `x12`
> y 的高、低 32 位分别存放 `x15`, `x14`
> z 的高、低 32 位分别存放 `x11`, `x10`

 在以上假设下，我们可以用 `sltu` 将低 32 位的进位加入到高 `32` 位中
- **为什么**？如果 `sum < 两个加数`，一定产生了进位。
```asm
add 	x10,	x12,	x14
sltu	x11,	x10,	x12		// if x11(low_x+low_y) < x12, then R[x11]<-1
add		x16,	x13,	x15		// R[x16]<-R[x13]+R[x15] (high_x+high_y)
add		x11,	x11,	x16		// R[x11]<-R[x11]+R[x16]	(compute carry bit)
```






## [[DLCO - CPU Related]]


## test
- 都是简答题
- 电路和 CPU
- **时序电路设计**
	- 状态设计
	- 卡诺图化简
- **CPU**
	- 不能单靠 CPU，相关联的几个题
	- 后面这部分没有画图了
	- 分析计算。



![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251224154854.png)
- **题型**

- CPU
	- 多周期、流水线两个题
- 大概一共那么多章内容。
- **不考除法**！
- **浮点数不考**！
**异常中断**不考


### Review
- 不同层次语言之间的等价转换
- You must be clear with how the high-level source code finally become machine level code, and to do at hardware by the ISA.
- ISA:
	- **Instruction Set Architecture**
	- format, operation type, addressing model

- **数据的编码**
	- **补码**
	- IEEE754（不需要记住具体）
	- BCD
	- 格雷码
- **宽度**

- **数字逻辑基础**
	- **逻辑门**可通过 CMOS 晶体管实现
	- CMOS **晶体管**：
		- PMOS、NMOS
		- 常用 CMOS 门电路
		- **非**：一个 CMOS
		- 与非：两个 CMOS
		- 或非：两个 CMOS
- 不需要掌握 PMOS NMOS 门 
- 了解缓冲-三态门原理即可
- **但是可能有**连线。
- 不会考基于布尔代数的背诵。
- **参考作业题**（卡诺图！） #必考 
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251231150821.png)
- 德摩根定理的利用。
- 

- **组合逻辑电路**：
	- 输出值仅仅依赖于输入值
	- **电路设计**：*参考作业题*

- 会计算组合逻辑电路的
	- **传输延迟**
		- *关键路径上*所有元件的传输延迟之和
		- [[DL-CO-3#11 传输延迟问题]]
	- **最小延迟**
		- *最短路径*上所有元件的最小延迟之和
	- 时序逻辑电路分析的基础。

- **时序逻辑基本元件**
	- D **触发器**的大概的原理， #必考 
		- 什么是 ` Clk-Q time`
		- 什么是 Setup 时间
		- 什么是 Hold 时间
	- 不仅依赖当前输入，**还要依赖电路现在的状态**
	- *状态图* 或者状态表
	- *时序电路设计* #必考 
		- 功能分析-状态图-**状态化简和编码**-逻辑表达式-画图-评价（***参考作业题***）
	- *未用状态分析*（挂起/无法[[DLCO - 时序逻辑电路#^66eb7b|自启动]]）
	- **定时分析**
	- 基本的元件


- 存储器的结构和基本概念。
	- **只需要掌握**存储器和寄存器大概的样子即可
		- 存储器阵列中每位数据对一个记忆单元 (cell)，称为存储元


- **运算部件设计**
	- 乘法：（关注思路，参考作业题）
	- 无符号数乘法
		- 判断，加，右移。
	- 原码乘法
		- 符号数值分开运算。用于浮点数尾数乘法运算。一位两位。
	- 补码乘法
		- 符号数值一起算。采取 Booth 算法。
	- **两位的怎么做**？其实就是写递推方程，代入的过程。
		- 对于原码，我们可能会遇到 `3X` 的需求，计算机实际使用 `4X-X` 来实现的
	- 

- **ISA**
	- *周而复始的执行指令*
		- 隐式的自动按顺序取
		- 显式的在指令中给出“下条指令地址。”
- **CPU**
	- CPU 执行时间 = `指令条数 x CPI x 时钟周期`
	- CPU
		- 数据通路：实现 ISA 中所有指令的操作功能 
		- **控制器**：控制数据通路中各部件进行正确操作

- 单周期 **CPU**
	- *每条指令在一个时钟周期内完成*
	- 每个时钟到来时，都开始进入进入取指令操作。
		- 经过 `clk-to-Q`，PC 得到新值，经过 access time 后得到当前指令。
	- 按三种方式分别计算下条指令地址。
- 多周期 **CPU**
	- 每条指令分为多个阶段，**每个阶段在一个时钟内完成**
	- 不同指令包含的时钟个数不同。
	- 需要 **临时**寄存器存放指令执行的中间结果
	- 同一个功能部件能在不同的时钟中被重复利用
	- 可用 PLA 和 micro program **来实现控制器**。
		- 纯组合逻辑 PLA：可编程逻辑阵列。
		- 微程序：需要控制门和寄存器。
- 流水线 **CPU**
	- 和多周期类似：和指令规范位若干个同样的流水线阶段
		- **每个流水阶段**在一个时钟内完成。
	- 为了避免结构冒险。规约成同样数量的阶段。
	- 需要**流水段寄存器**
	- 每个流水阶段一个 `clk`
	- [[DLCO - CPU Related#流水线的三种冒险]]
- **单周期多周期流水线性能对比（对比 RISC-V）**
	- 熟悉汇编代码 -仅限于若干条指令。
	- 会对比性能吗？
	- **看一下课程**ppt。
	- 习题 [[DLCO-8 CPU#11 流水线 Pipeline]]
	- [[单周期-多周期-流水线性能比较]]
---
指令备忘

```
lui		rd,		imm20
add/sub/or...	x10,	x12,	x14
slt		x11,	x10,	x12
addi/subi	x5,		x5,		-1
ori/andi	rd,		rs1,	imm12
slti		rd,		rs1,	imm12
jal			rd,		imm20
bne/beq		x28,	x29,	imm12
lw			rd,		imm12(rs1)
sw			rs2,	imm12(rs1)
```

- **LUI (load upper immediate)** is used to build 32-bit constants and uses the U-type format. LUI places the 32-bit U-immediate value into the destination register `rd,` filling in the lowest 12 bits with zeros.
- **SLT(set less than)**: set the `rd` to `1`, if ` rs1 < rs2 `
- **JAL (Jump and Link)**: jump to `PC + imm20`
	- [[ICS-PA2 note]]
- **BNE**
	- `ZF != 0`
- **BLT**
	- less than?
	- if `u`, then if `CF=1`
	- if `signed`, then if `SF=1 and OF =1`
- **STORE**
	- `M[rs1 + SEXT(imm)] = R[rs2]`;