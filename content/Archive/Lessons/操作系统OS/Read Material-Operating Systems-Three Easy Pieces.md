# Chapter 1 Dialog
**三个部分**：

- **虚拟化 virtualization**
- **并发 concurrency**
- **持久性 persistence**


# Chapter 2 操作系统介绍

> 有一类软件专门负责 **让程序运行变得容易**（甚至允许你同时运行多个程序），允许程序共享内存，让程序能够与设备交互，以及其他类似的有趣的工作。这些软件称为操作系统 (Operating System, OS)

## 虚拟化 virtualization
**Virtualization**
- 做到以上的主要技术
-  操作系统将物理 (physical)资源（如处理器，内存或磁盘）转换为更通用，更强大且更易于使用的虚拟形式。
- 操作系统->虚拟机

**操作系统**在干什么？可以从几个别名窥见一二
- virtual machine
	- 操作系统做虚拟化
- standard library
	- 提供 system call，让应用程序调用
- resource manager
	- 操作系统可以管理资源，共享内存、共享磁盘、共享 CPU 的处理

## 并发 concurrency
```c
**
 * 线程函数1：没有使用互斥锁，会产生竞争条件
 */
void* thread_func_no_mutex(void* arg) {
    int thread_id = *(int*)arg;
    int iterations = 100000;

    printf("线程 %d 开始 (无互斥锁)\n", thread_id);

    for (int i = 0; i < iterations; i++) {
        // 这是一个非原子操作，包含读取-修改-写入三个步骤
        shared_counter++;
    }

    printf("线程 %d 结束\n", thread_id);
    return NULL;
}

/**
 * 线程函数2：使用互斥锁保护共享变量
 */
void* thread_func_with_mutex(void* arg) {
    int thread_id = *(int*)arg;
    int iterations = 100000;

    printf("线程 %d 开始 (有互斥锁)\n", thread_id);

    for (int i = 0; i < iterations; i++) {
        // 使用互斥锁保护临界区
        pthread_mutex_lock(&mutex);
        shared_counter_with_mutex++;
        pthread_mutex_unlock(&mutex);
    }

    printf("线程 %d 结束\n", thread_id);
    return NULL;
}

/**
 * 演示并发执行的线程 - 展示线程交替执行
 */
void* thread_func_print(void* arg) {
    int thread_id = *(int*)arg;

    for (int i = 0; i < 5; i++) {
        printf("线程 %d: 执行步骤 %d\n", thread_id, i);
        // 让当前线程休眠，让其他线程有机会执行
        usleep(100000); // 休眠 100ms
    }

    return NULL;
}

int main() {
    pthread_t threads[4];
    int thread_ids[4] = {1, 2, 3, 4};
	
    for (int i = 0; i < 4; i++) {
        pthread_create(&threads[i], NULL, thread_func_print, &thread_ids[i]);
    }

    for (int i = 0; i < 4; i++) {
        pthread_join(threads[i], NULL);
    }


    shared_counter = 0;

    pthread_create(&threads[0], NULL, thread_func_no_mutex, &thread_ids[0]);
    pthread_create(&threads[1], NULL, thread_func_no_mutex, &thread_ids[1]);

    pthread_join(threads[0], NULL);
    pthread_join(threads[1], NULL);

    return 0;
}
```

理论上这个并发程序的结果应该是 `200,000`，因为两个进程各自 iterations 为 `100,000` 并加了两次。对共享变量加了。

但是实际结果并非如此。
- **这是因为**这个操作并不是 atomically 执行的（所有的指令一次性执行）。
	- load the value from memory to register
	- Do increment 
	- save it back to memory

## 持久性 persistence

DRAM：volatile（易失的）存储数值
硬件以Input/Output, I/O 的形式出现.

**操作系统**管理磁盘的软件：file system。

操作系统不会为每个应用程序创建专用的虚拟磁盘。相反，塔假设用户经常需要共享 (share) 文件中的信息
- 一个经典的 C 语言编写测试过程
	- 创建和编辑 C 文件
	- 编译器转换为可执行文件
	- 运行可执行文件 e.g.`./main`
- **访问设备**是一件困难的事情，索性 OS 提供了 API 


## 一个历史的回顾
**多道程序时代**在小型机 (minicomputer) 后变得普遍

**UNIX**汇集了很多了不起的思想——

- KISS
- Do one thing and do it well

# Chapter 3 关于虚拟化的对话
> [!Note] 虚拟化桃子🍑 
> **教授**：是的，一个桃子，我们称之为物理（physical）桃子。但有很多想吃这个桃子的人，我们希望向每个想吃的人提供一个属于他的桃子，这样才能皆大欢喜。我们把给每个人的桃子称为虚拟（virtual）桃子。我们通过某种方式，从这个物理桃子创造出许多虚拟桃子。重要的是，在这种假象中，每个人看起来都有一个物理桃子，但实际上不是。
> **学生**：所以每个人都不知道他在和别人一起分享一个桃子吗？ 
> **教授**：是的。
> **学生**：但不管怎么样，实际情况就是只有一个桃子啊。
> **教授**：是的，所以呢？ 
> **学生**：所以，如果我和别人分享同一个桃子，我一定会发现这个问题。教授：是的！你说得没错。但吃的人多才有这样的问题。多数时间他们都在打盹或者做其他事情，所以，你可以在他们打盹的时候把他手中的桃子拿过来分给其他人，这样我们就创造了有许多虚拟桃子的假象，每人一个桃子！

# Chapter 4 抽象：进程
讨论基本的抽象（**进程**）

想想上面的桃子讨论：

> [!Question] 关键问题：如何提供有很多 CPU 的假象？
> 虽然只有少量的物理 CPU 可用，但是操作系统如何提供几乎有无数个 CPU 可用的假象？

Answer: **虚拟化**CPU
**时分共享技术**(time sharing)

- 实现 CPU **的虚拟化**，需要一些低级机制和高级智能
	- 机制 (mechanism)
	- Context Switching

## 抽象：进程
OS 为正在运行的程序提供的抽象，就是所谓的进程（process）

- 可以清点一个进程在执行过程中访问/影响的系统的不同部分来概括他

- 理解进程的机器状态 (machine state)
	- **内存**(address space)
	- **寄存器**(register)
	- *特殊的寄存器*：
		- 程序计数器（PC）
		- 栈指针（stack pointer）
		- 帧指针（frame pointer）

## 进程 API
- 创建（create）
- 销毁（destroy）
- 等待 (wait)
- 其他控制 (miscellaneous control)
- 状态 (statu)

在早期的（或简单的）操作系统中，加载过程尽早（*eagerly*）完成，即在运行程序之前全部完成。现代操作系统惰性（*lazily*）执行该过程，即仅在程序执行期间需要加载的代码或数据片段，才会加载。


## 进程状态

进程可以处于以下三个状态之一：
- 运行 (running)
- 就绪 (ready)
- 阻塞 (blocked)

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260403154301.png)

## 数据结构
OS is a program, need to maintain a data structure

A *Context* structure

```c
struct proc {
    // Process "virtual machine" state:
    // Register & memory
    struct CPUState cpu;
    uint8_t mem[MEM_SIZE];

    // Operating-system internal state
    char buf[256];
    int buf_len;
    
    int pid;
	struct proc_state state;
	int killed;
	
	struct context context;
};
```



# Chapter 17 空闲空间管理 (Free-space management)

- **管理空闲空间**当然可以很容易，如果像分页一样，划分为固定大小的单元，这样只要维护空闲列表
- if free-space have various size, then things become *hard* and *fun*
	- `malloc(), free()`, or OS's `segmentation`
	- 碎片化的空间


## Assumption
```c
void* malloc(size_t size);

void free(void* ptr);
```

it need a parameter `size`, 是应用程序请求的字节数。返回一个指针（`void*`）。

在释放的时候，用户没有告知释放多大，所以*库* 必须维护这一点。
**假设**：
- **库管理的空间**——*堆*
	- **在堆上管理的数据结构**——*空闲列表*(free list)
- *外部碎片*(external fragmentation) 是主要讨论的对象
- *内存*一旦分配给客户，就不可以被重定位到其他位置
- 分配程序管理的是连续的*一块字节区域*

## 底层机制
### 分割与合并

### 追踪已分配空间的大小
分配程序在头块 (header) 保存额外信息，在内存中，通常在返回的内存块前

一个典型的简单 header:

```c
typedef struct header_t {
	int size;
	int magic;
} header_t;
```

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260408144357.png)


### 嵌入空闲列表
- free list now describe the free memory block in heap, but how to build this list inside free memory? (实践上的)

- *在一个典型的列表中*，我们需要用 `malloc()` 来分配新节点。但是在内存分配库中，无法这么做，需要在空闲空间本身中建立空闲空间列表。

```c
typedef struct node_t {
	int size;
	struct node_t *next;
} node_t;
```

![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260409091839.png)
- 我们加入了 `size: 100` 和 `magic: 1234567` 来记录 header 信息



### 让堆增长
- 如果堆中的内存空间耗尽，应该怎么办？
	- *最简单的方式*：返回失败
	- 返回 NULL 也是一种体面的方式
- 大多数传统的分配程序从很小的堆开始，当空间耗尽，再申请更大的空间。
	- 进行了某种系统调用 (`sbrk`)


## 基本策略
- How to manage free-space?
- **看起来**我们在 CSP-41 做的大模拟题：进程空间调度也和这个问题类似。

#### 最优匹配 (best fit)
- 遍历空闲列表，找到和请求大小一样或更大的空闲快，返回候选者中最小的一块

#### 最差匹配 (worst fit)
找到最大的空闲块，分割并满足用户的需求后，将剩余的块（很大）加入空闲列表。
- 尝试保留较大的块

#### 首次匹配 (first fit)
- 找到第一个足够大的块，将请求的空间返回给用户。同样，剩余的空闲空间留给后续请求。

#### 下次匹配 (next fit)
- 多维护一个指针，指向上一次查找结束的位置。对空闲空间的查找操作扩散到整个列表中去，避免对列表开头频繁的分割。这种策略的性能和首次匹配很接近


# Chapter 25 关于并发的对话
多线程 (multi-threaded) 程序，每个线程 (thread) 都像在这个程序中运行的独立代理程序，代表程序做事。但是这些线程访问内存。
- 和进程不一样了

# Chapter 26 并发：介绍

- **经典观点**：一个程序只有一个执行点（PC， store the inst need to be executed）
- **multi-threaded**
	- 多个执行点
	- **类似与独立的进程**
		- 一点区别：共享地址空间，访问相同的数据

- 从一个线程切换到另一个线程，必定发生 Context Switching
	- **PROCESS**: store state to PCB
	- **THREAD**: store state to TCB
	- **地址空间保持不变**(AddrSpace)


> [!Note] 线程和进程的另一个区别：栈
> 每个线程独立运行，地址空间里，**每个线程都有一个栈**。
**临界区**
- (critical section)
- 访问共享变量（共享资源）的代码片段

竞态条件

## 原子性愿望
如果有超级指令，硬件保证单步执行
x86 还真有


## 关键术语
- 临界区（critical section）访问共享资源的一段代码，资源通常是一个变量或数据结构
- 竞态条件 (race condition) 出现在多个执行线程大致同时进入临界区，它们都试图更新共享的数据结构，导致了令人惊讶的（不被希望的？）结果
- 不确定性 (indeterminate) 程序由一个或多个竞态条件组成，程序的输出因运行而异，具体取决于哪些线程在何时运行，导致结果不确定。

线程应该采用某些互斥 (mutual exclusion) 原语

Transaction （事务）的设计，也有同步原语的思想。（多个操作组合为单个原子操作）


# Chapter 27 线程 API
//TODO


