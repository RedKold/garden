## 实际执行和符号执行

|     |     |
| --- | --- |
|     |     |


### 动态符号执行 (dynamic symbolic execution/concolic testing)

# 编译器测试
- **如何测试**？
- *测试预言问题*：给定任意的输入（源语言程序），需要能知道所期望的输出（目标语言程序）
	- 编译器测试难以做到这点
- **转化为**：给定输入（源语言程序）的**变换** -> 知道输出（目标语言程序）的**变换**
	- 编译器测试有机会做到
## 蜕变测试: metamorphic testing
> [!Note] Testing Attempts: Equivalence
> - *Mettoc*: equivalent programs should behave identically
> 	- revealed real bugs in GCC

e.g.:
`x=b*2 -> x=b+b`
`gcd(z,x) -> gcd(6*z, 6*x)`



# 测试
如果生成一个合理的**源程序**？
- **最好的工具**RCGen
- RCGen 甚至可以发现 GCC 的真实问题


**测试生成**（充分性问题）
**测试语言**（可能性问题）


# 编译器测试 2
现代编译测试技术有什么变化？
- 运行时即时编译优化：测试**预言**的设计
- 被编译程序编译算子：测试**输入**的设计

现在的编译更多是两层了。


# 智能化的编译器蜕变/变异测试
Validating JIT Compilers via Compilation Space Exploration

## Existing: Testing LVMs
- Language Virtual Machine

- Program generators:
	- JVM
	- JavaScriptor

## Existing: Testing JIT Compilers
- Differential testing: ALL-INT vs ALL-JIT vs Defaultc
我们无法获得中间态的样本。


## How did We Achieve This

- **Finding II**: $N$ method calls => $\Omega(2^{N})$ different JIT compilations choices
	- **test** will solve 2 problem
		- 找到所有可能？
		- **预言**：对还是不对？
			- 测试预言不是个问题，我们只是做优化

交替的 JIT 和 INT **的谱系**


> [!Note] Small Explanation Hypothesis \[ Yanyan@ChinaSoft22 \]
> 任何的解释都可能很短
> - 多线程程序的缺陷，debug 可能很复杂，但是可能找到问题根源了解释了很简单
> 	- 忘了加锁了
> 	- 忘了释放内存了
> **启示**：科研变成了自然语言的穷举组合




---

## INT State vs JIT State

| State | Full Name | Meaning |
|---|---|---|
| **INT** | Interpretation | VM 通过解释器逐条执行字节码，不生成本地代码，不优化 |
| **JIT** | Just-In-Time Compilation | VM 在运行时将字节码编译为本地机器码，应用优化后直接执行 |

### 差分测试 (Differential Testing): ALL-INT vs ALL-JIT

同一个程序在三种模式下运行，比较输出：

```
Same Input Program
        │
        ├─── ALL-INT mode ──→ Interpreter (慢，但作为 oracle / 正确基准)
        │
        ├─── ALL-JIT mode ──→ JIT compiler + native execution (快，但易有 bug)
        │
        └─── Default mode ──→ VM 的启发式混合策略
```

- **ALL-INT**: 强制 VM **永不 JIT 编译**，全部走解释器。解释器简单、bug 少，作为 **测试预言 (oracle)**。
- **ALL-JIT**: 强制 VM **全部 JIT 编译**（或最大阈值），充分测试 JIT 优化路径。
- **Default**: VM 的正常行为（如热点代码达到 N 次调用后才 JIT）。

> ALL-INT 和 ALL-JIT 输出不一致 → **JIT 编译器 bug**。

### 为什么这样有效

```
Interpretation:  bytecode ──→ decode & dispatch ──→ result
                      (简单，每一步独立可验证)

JIT Compilation: bytecode ──→ IR ──→ optimize ──→ native code ──→ result
                      (复杂，多个优化 pass 都可能引入 bug)
```

解释器是"参考实现"——更简单、经过更充分的测试。

### 缺失中间态问题 (Missing Middle)

```
ALL-INT ───────────────────────── ALL-JIT
   [        没有中间态可采样        ]

  ●───────────────────────────────────●
 INT                                  JIT
```

纯解释执行和完全 JIT 编译之间没有明确定义的中间采样点。无法定位"哪个优化 pass 引入了 bug"——只知道 bug 在 JIT 管线的某处。

### 具体示例 (JVM)

```bash
java -Xint   MyProgram   ← ALL-INT (强制解释执行)
java -Xcomp  MyProgram   ← ALL-JIT (强制所有方法 JIT 编译)
java         MyProgram   ← Default (HotSpot 启发式)
```

### 图示

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Source Program                                            │
│         │                                                   │
│         ▼                                                   │
│   ┌─────────────┐        ┌──────────────────┐               │
│   │ Interpreter │        │   JIT Compiler   │               │
│   │  (INT)      │        │   (JIT)          │               │
│   │             │        │                  │               │
│   │ Simple      │        │ Parse → IR → Opt │               │
│   │ Dispatch    │        │ → Native Code    │               │
│   │             │        │                  │               │
│   │ ✅ Correct  │        │ ❌ May have bugs │               │
│   │ (oracle)    │        │   (optimization  │               │
│   │             │        │    errors)       │               │
│   └──────┬──────┘        └────────┬─────────┘               │
│          │                        │                          │
│          └──────────┬─────────────┘                          │
│                     ▼                                        │
│            Compare Outputs                                   │
│            ┌──────────────┐                                  │
│            │ Same? → OK   │                                  │
│            │ Diff? → BUG! │                                  │
│            └──────────────┘                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```



## JIT-Op  Neutral Mutation
- Mutate with help of *JIT-relevant operations(code structs)*
	- INT to JITs: loops and method calls
		- 控制流变复杂了，编译器就被哄过去了
	- JITs to INT: various unexpected conditions
- **加了一些无聊的操作**。


