## Review

![](https://kold.oss-cn-shanghai.aliyuncs.com/20251226212119.png)
> 关于编程题的要求：mapreduce编程可以用伪代码，但必须表述清楚map，reduce及其他必要的过程，定义key，value的来龙去脉。hive/spark编程要求写源代码。不限定编程语言，java/python/scala均可。



- 填空题（**概念**）
	- 20 = `1*20`
- 简答题（**概念与原理**）
	- 20 = `5*4`
- 论述题 (**分析和设计**)
	- 60= `15*4`
	- 最后两题 Programming
		- MapReduce Programming
		- Spark Programming
			- Full Spark? or +Hive
		- 和实验密不可分
---



- Ch. 1 Big Data
	- **大数据背景**
		- 科学研究的四个范式
		- 实验科学、理论科学、计算科学、数据科学
			- **今年不会出了**。可能填空题
	- 什么是大数据？
		- 不会出。
	- 大数据的 5V 特征：
		- Volume 大量
		- Variety 多样
		- Velocity 速度 
		- Veracity 真实性
		- Value 价值
	- 类型
		- 结构特征；获取和处理方式；关联特征
	- 关键技术
		- 构架层、系统层、算法层、应用层
	- **金融大数据特征**
		- 一般具有流数据特征，需要在短时间内快速处理
		- *逻辑关系严密*
		- *处理实时性要求高*
		- *可展示需求强*


- Ch. 2 并行计算和 MPI 基础编程
	- 提高计算机性能的主要手段
		- 提高处理器字长
		- 摩尔定律主导
			- *提高集成度*
		- ILP，RISC 结构。指令级并行。流水线
		- 摩尔定律失效，遇到瓶颈
			- 串行计算 -> 并行计算时代
	- 为什么需要并行计算？
	- 并行计算的分类
		- 按数据和指令处理结构；
			- Flynn 分类
			 - SISD
				- 单指令单数据流
				- 传统单处理器串行处理
			- SIMD
				- 单指令多数据流
				- 向量机，信号处理系统
			- MISD
				- 多指令单数据流
				- 很少
			- MIMD
				- 多指令多数据流
				- 最常用。
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20250901141635.png)
		- 按并行类型
			- Bit-level 位级别并行
			- ILP: Instruction-Level Parallelism 指令级别并行
			- Thread-Level Parallelism 进程级别并行
				- Data-level? Task-level
		- 按存储访问构架
			- Shared Memory: UMA (Uniform Memory Access)
				- **共享内存**
				- 所有处理器通过总线共享内存
			- Distributed Shared: NUMA (Non-Uniform Memory Access)
				- **分布共享存储体系**
				- 有本地，同时再共享一个
			- Distributed Memory:
				- **分布式内存**
				- 各个处理器独立存储
		- 按系统类型
			- MC (Multi-*Core*)
				- Chip-level.
			- SMP (Symmetric Multi Processing)
				- 多个相同类型处理器通过总线连接并共享存储器
			- MPP (Massive Parallel Processing)
				- 内联网连接
			- Cluster
			- Grid
			- Cloud
		- 按计算特征
			- 数据密集型（Data-Intensive Parallel Computing）
			- 计算密集型 (Computation-Intensive Parallel Computing)
			- 混合
		- 按并行程序设计模型方法
			- Shared Memory Variables
				- 共享内存。需要引入同步控制！(`Pthread`)
			- *Message* Passing
				- **MPI**. 用消息分发
			- **MapReduce**
	- **主要技术问题**
	- 如何评估程序的*可并行度* Amdahl
		- Amdahl *定律* 阿姆达尔定律
			- $\dfrac{W_{s}+W_{p}}{W_{s}+\frac{W_{p}}{p}}$
			- $W_{s}$ ，$W_{p}$ 分别表示问题规模的串行分量（问题中不能被并行化的部分）和并行分量。$p$ 表示平行计算时节点数量。
			- 一个并行程序可加速程度 *是有限制的*，并非可无限加速，并非处理器越多越好
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251227193307.png)

	- **MPI**特点 (Message Passing Interface)
		- 可靠的、面向消息的通信
		- 是一种规范。
		- 独立于语言的编程规范，可移植性好
	- MPI **通信机制**
		- **点对点通信** Point-point communication
			- 同步、异步
		- **节点集合通信** Collective communication
			- 有 MapReduce 的雏形-reduce 方法
		- **用户自定义的复合数据类型传输**
	- MPI 并行程序设计接口
		- 了解一下
		- `MPI_Init`, All MPI program should start with it
		- `MPI_Finalize`, All MPI program should end with it
		- `MPI_Comm_Size`: 确定指定范围内处理器/进程数目
		- `MPI_Comm_Rank(comm, rank)`: 确定一个处理器/进程的标识号
		- `MPI_Send(buf, count, datatype, dest, tag, comm)`: 发送一个消息
		- `MPI_Recv(buf, count, datatype, source, tag, comm, status)`: 接受消息
			- rank: 指定进程的 id
	- MPI 的不足
		- **抽象层度不高**
		- **用户开发负担重**

- Ch. 3 MapReduce
	- **基本模型**
		- 分而治之
		- **构建抽象模型**：Map and Reduce, Barrier 作用
		- 上升到构架：自动并行化并隐藏低层细节
			- 隐藏细节。提供统一的计算框架
	- **主要设计思想和特征**
		- 向“外”横向扩展，而非向“上”纵向扩展
		- **失效**被认为是常态，把计算处理向数据迁移；顺序处理数据，避免 **随机访问数据**
		- 为应用开发者隐藏系统层细节 


- Ch. 4 Google MapReduce 的基本架构 (**三驾马车**)
	-  ![image.png|600](https://kold.oss-cn-shanghai.aliyuncs.com/20250911144518.png)
	- 基本工作原理
		- 什么时候 local/remote read/write, figure it out
			- local write: 在 Map Phase, worker 本地写。
			- 尽可能读取本地或本机架的数据进行计算，*更快*
			- 中间可能有 *sorting*, *combining* ,等操作
			- 从本地磁盘到 Reduce，是 remote read，然后再写到。
	- 失效处理：主节点失效，工作节点失效
		- if *Master* failed
			- set the *checkpoint*, if failed, re-start from the latest checkpoint
			- if only one master, then stop it
		- If *Worker* failed
			- It's quite normal
			- *Master* will send check command to *Worker*, so if it doesn't response in time, then re-schedule its job to other *Worker*
	- 带宽优化（*Combiner*）
		- **键值对**引起通信带宽开销
		- *解决*: All Mapper node proceed middle-key-value *pair* would be compress by *Combiner*.
			- **归并**
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251227202543.png)

	- 计算优化：*冗余*
		- 把一个 Map 计算任务交给多个 *Map*节点，**取最快者的结果**！
	- 用数据分区解决相关性问题（Partitioner）
		- Problem: the data from one *Reducer* may come from multiple *Mapper*, so we need to *merge* data that from same *Reducer*
		- **Solution**: partitioning the middle result of *Mapper*.
			- 数据分区，类似快速排序中的 `split`
	- Google GFS 的基本设计原则
		- 廉价本地磁盘分布存储
		- 多数据自动备份
		- 为上层的 MapReduce 计算框架提供支撑
	- Google GFS 的基本构架和工作原理
		- GFS Master 的主要作用
			- 三种元数据
				- `Name space`, 分布式文件系统的目录结构
			    - 映射表 (`Chunk -> filename`)
			    - `chunk` 副本的位置信息。
		- GFS Chunk Server 的主要作用
			- `GFS chunkserver`
				- 保存大量实际数据的服务器
				- 每个数据块会在 3 个不同的地方复制副本。
		- 数据访问工作过程
			- view [[FBDP-3#3 . 简述GFS的基本架构和数据访问过程。]]
			- 不经过 Master，实现了并发访问.
	-  Big Table
		- 设计目标
			- **存储多种数据**
			- **海量的服务请求**
			- **商用数据库无法使用**
		- Data Model: *Parse, Distributed, Persistent, Multidimensional Sorted Map*
			- 分布式的持久化存储的多维的有序表
			- 行关键字，列关键字，时间戳
		- 物理上的构架
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251227204059.png)
			- 子表服务器
			- 子表存储结构 SSTable（用于 GFS 数据块）
			- 子表数据格式
			- **子表寻址**：3 级 `B+树`
- Ch. 5 Hadoop MapReduce 基本架构
	- Hadoop 平台的基本组成和生态系统
	- HDFS
		- 基本特征（和前面对应）
		- 基本构架
			- **课内作业**[[FBDP-4]]
			- `NameNode`: `FsImage`,` EditLog`
				- 记录了每个文件中各个块所在的*数据节点的位置信息*，管理元数据。
				- **回想一下**你的编程实践过程。
				- `Editlog`: 你的改动序列
			- `SecondaryNameNode`
				- HDFS 组成部分。**保存 NameNode**中对 HDFS 元信息的备份
				- 减少重启时间。
			- `DataNode` 
				- **负责数据的存储和读取**
				- 根据客户端或者 NameNode 的调度来进行数据的存储和检索。
				- 定期发送自己所存储的块的列表。
				- 保存在各个节点的本地 linux 文件系统
		- 数据分布设计、数据存储策略
			- 分级文件体系
			- 部署在 *集群* 上的分布式文件系统。
			- **通信协议**：TCP/IP
			- **数据分布设计**
				- 多副本块形式存储。按照块的方式随机选择存储节点
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251227211527.png)
			- **数据存取**
			- 存放：
				- 第一个副本：上传文件的数据节点。
				- 第二个副本：与第一个不同机架的节点
				- 第三个副本：与第一个相同机架的其他节点
				- MORE： random
			- 读取
				- HDFS provide a *API* to identify the ID which the data node belong to
				- 
		- 读过程、写过程
			- ![](https://kold.oss-cn-shanghai.aliyuncs.com/20251227211725.png)
			- 理解即可
		- *可靠性和出错恢复*
			- DataNode:
				- **心跳**： NameNode *check* whether the DataNode is valid
				- If invalid, find a new node.
			- 数据一致性：checksum
			- NameNode 元数据失效
				- FsImage, EditLog
				- **需要备份**：出错处理备份。将核心文件 FsImage 和 EditLog 存放在 SecondaryNameNode 上。
	- Hadoop MapReduce
		- 基本构架
		- 主要组件
		- MapReduce v 1.0
			- `JobTracker`, `TaskTracker` 
		- YARN (v2.0)
			- `ResourceManager`, `NodeManager`, `ApplicationMaster`
		- MapReduce 作业执行过程 
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101150436.png)



 #必考 
- Ch. 7/8
	- **有一道编程题**
	- MapReduce 流水线及主要部件
		- 数据记录读入 RecordReader
		- *Mapper*：每个 Mapper 类的实例生成了一个 Java 进程，在某一个 InputSplit 上执行
		- *Combiner*: 合并相同 *key* 的键值对，减少 *partition* 时的数据通信开销；
			- 是在本地执行的一个 Reducer
		- *Partitioner* & *Shuffle*
			- 在 Map 工作完成后，每一个 Map 函数会将结果传到对应的 Reducer 所在的节点。此时，用户可以提供一个 Partitioner 类，用来决定一个给定的 (key, value) 对传输的具体位置
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101151059.png)
		- *Sort*
			- 被 hadoop 排序。

	- WordCount 1.0&2.0
		- ```java
		  	public void map(Object key, Text value, Context context) throw IOException, InterruptException{
		  		StringTokenizer itr = new StringTokenizer(value.toString());
		  		while(itr.hasMoreTokens()){
		  			word.set(itr.nextToken());
		  			context.write(word,one);
		  		}
		  	}
		  ```
	  - Reduce 方法直接遍历即可。add up all value
	- 关系代数运算
		- 选择、投影、并、交、差以及自然连接
		- **这里把关系抽象为了每一条记录**。例如交，就是如果有重复的则不输出。否则输出。我们发射的是 `<集合元素,1>`，如果计数为 2 则输出。
	- 排序算法
	- 二级排序
		- MapReduce 在 Reduce 的时候实际会做一个排序。我们可以重写 key 和 comparator 方法。
		- `((left, right), right)`
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101153715.png)
	- 单词同现
		- **问题表述**：
		- 语料库的单词重现矩阵是一个二维 NxN 矩阵。
		- N 是语料库的词汇量（不同单词的数目）
		- 矩阵元素 $M[i,j]$ 表示单词 $W[i]$ 和单词 $W[j]$ 在一定范围内同现的次数。
		- **问题**：Building word co-occurrence matrices from large corpora
			- a common task in text processing, and provides the starting point to many other algorithm
		- how to?
			- 这里涉及到[[高级键值对方法]]
		- ```python
		  	class Mapper
		  		method Map(docid a, doc d)
		  			for all term w in doc d do
						# Neighbors here is a abstract co-relation
		  				for all term u in Neighbors(w) do
		  					// Emit count for each co-occurrence
		  					Emit(pair(w,u), count 1)
		  	class Reducer
		  		method Reduce(pair p; counts[c1,c2,...])
					s <- 0;
					for all count c 2 counts[c1, c2, ...] do
						s <- s+c // sum co-occurrence counts
						
					Emit(pair p, count s)
		  ```
	- 倒排索引
		- Inverted Index(倒排索引)是目前几乎所有支持全文检索的搜索引擎都要依赖的一个数据结构。基于索引结构，给出一个词(term)，能取得含有这个term 的文档列表(the list of documents) 
		- Web Search中的问题主要分为三部分： 
			- crawling(*gathering* web content) 
			- indexing(*construction* of the inverted index) 
			- retrieval(**ranking documents given a query**) 
		- crawling和indexing都是离线的，retrieval是在线、实时的 
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101155432.png)
		- 最直观的 MR 解决方案：Mapper `emit(<word, <doc, count>>)`
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101155851.png)
	- 专利文献数据分析

	
- Ch. 9
	- 设计输出格式？
	- 复合键值对的使用
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101160226.png)

	- 伪代码实例
	- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20251225143213.png)
	- 迭代完成 MapReduce 计算。
		- 可能需要 `IterDriver` 类来支持
	- 链式 MapReduce 任务
		- 需要分为多趟简单些的 MapReduce 任务完成
	- 全局参数的传递
		- 可以在命令行输入这些参数。

- Ch. 10 搜索引擎算法
	- Graph
		- 邻接矩阵、邻接表
	- PageRank
		- rank leak, rank sink
			- rank leak: some node, only in no out, its page rank would leak to inf
	- MapReduce 实现  [[FBDP Home 金融大数据处理技术#MapReduce 的搜索引擎算法|PageRank]]
- Ch. 11, 12, 13
	- **数据挖掘算法不考**

- Ch. 14 NoSQL 数据库
	- SQL，RDBMS 和 ACID
		- SQL: Structured Query Language
		- RDBMS: Relational Database Management System
			- 基于关系模型
			- 是 SQL 的基础
		- ACID：一个数据库事务具有 ACID 四性
			- A: Atomicity
				- 事务是原子工作单元。对于其数据修改，要么不执行，要么全都执行
			- C: Consistency
				- 事务在完成时，必须使所有的数据都保持一致状态
			- I: Isolation
				- 隔离性。并发事务所做的修改必须和其他并发事务修改隔离
			- D: Durability
				- **持久性**。事务完成后，它对系统的影响是永久性的，该修改即使出现致命的系统故障也将一直保持
	- NoSQL and RDBMS
		- Not Only SQL 非关系型
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101162516.png)

	- NoSQL 4 type
		- *键值数据库*
		- *列族数据库*
			- HBase 和 BigTable 都是列族数据库。
		- *文档数据库*
			- 实际记数据记录，这个记录对数据类型和内容进行自我描述。
			- 例如 XML，HTML 和 JSON 文档。
			- 比如 MongoDB
		- *图形数据库*
			- 图结构。专门处理具有高度互联关系的数据。
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101162619.png)
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101162629.png)
	- NoSQL 的**三大基石**
		- CAP，BASE，最终一致性
		- CAP 定理：对于一个分布式计算机系统，不可能同时做到以下三点
			- Consistency
			- Available
			- Partition tolerance
		- BASE: NoSQL 对可用性和一致性的弱要求原则
			- Basically Available
			- Soft State: 软状态/柔性事务。无连接的。
				- 状态可以有一段时间不同步，有一定的滞后性
			- Eventually Consistent：最终一致性。
		- 解决了 CAP 过于抽象的问题。是 AP 系统的总体工程实践思想。
	- 从 NoSQL 到 NewSQL
		- 对各种新的可扩展、高性能数据库的简称。它寻求为在线交易处理 （OLTP）工作提供NoSQL系统的可扩展性，同时维护传统数据库系统的ACID保证。
		- 具有 NoSQL 对海量数据的管理存储能力
		- 保持 ACID 和 SQL 等特性，都支持关系数据模型。使用 SQL 作为主要的接口。
- Ch. 15 HBase
	- free of exam.
	- 
 - Ch. 16
	 - 什么是 Hive
		 - Apache Hive is a distributed, fault-tolerant data warehouse system that enables analytics at a massive scale and facilitates reading, writing, and managing petabytes of data residing in distributed storage using *SQL*
		- 为 Hadoop 加入了数据分析功能。
		- 优点：可拓展性、延展性、良好的容错性
	 - RDBMS vs. Hive
	 - Hive 体系结构
		 - ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101190731.png)
		 - *Driver*：核心组件。包括 *Compiler, Optimizer and Executor*，解析 HQL 语句，生成执行计划，执行底层的 MapReduce 计算框架
		 - *Metastore*：数据服务组件。用以存储 Hive 的元数据：存储操作的数据对象的格式信息，在 HDFS 的存储位置的信息以及其他的数据转换的信息 SerDe 等。Hive 的元数据存储在关系数据库，比如 derby 和 mysql
		 - *CLI*：Command Line Interface
		 - *ThriftServers*: 提供 JDBC 和 ODBC 接入的能力，它用来进行**可扩展且跨语言**的服务的开发，Hive 集成了该服务，能让不同的编程语言调用 Hive 的接口。
		 - *Hive WEB Interface*(HWI): 通过网页访问 Hive 的接口。
		 - *HiveQL*：Hive 的数据查询语言，类似 SQL。Hive 提供这个数据查询语言和用户的接口：
			 - shell 接口
			 - 网络接口
			 - JDBC 接口（可以编程）
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101191329.png)

	 - Hive 的数据模型：*数据表*
		 - *Tables*（表）：数据表中的列有类型 (int, float, string, data, boolean)，也可以是复合的
		 - *Partitions*(分区)：数据表可以根据一定的规则进行划分 *Partition*
		- *Buckets*：数据存储的桶。**在一定范围内的数据按照 Hash** 的方式进行划分。
		- 从上往下是更细粒度的*数据分布*
	

	 - 了解 Hive 的 Metastore 原理。
		 - Hive 中一系列的数据表组成一个*命名空间*，关于这个命名空间的描述信息会保存在 metastore 的空间中
		 - 元数据使用 SQL 的形式存放在传统关系数据库中，因此可以用 Derby，MySQL 等存储
		 - 保存最重要的信息：**数据库中的数据表格描述**
		- 元数据存储：Metastore
			- **存储服务组件**，用以存储 Hive 的元数据：存储操作的数据对象的格式信息，在 HDFS 中的存储位置的信息以及其他的用于数据转换的信息。
			- **两个部分**：服务和后台的数据存储
			- Embedded metastore: 使用内嵌的 Derby 数据库实例，每次只能打开一个 Hive
			- Local metastore: 可以使用运行在一个进程中的 meta 进程访问独立的数据库。通过 JDBC 进行设置具体的数据库访问。
			- Remote metastore：一个或多个 metastore 服务器和 Hive 服务运行在不同的进程内
			- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101192104.png)

	- 数据的**物理分布情况**
		- Hive 在 HDFS 中有固定的位置：通常 `/user/hive/warehouse`
		- 每个数据表被存放在 warehouse 的子目录中。
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101191700.png)
		- 表、分区、桶
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260101191718.png)

	- Hive QL
		- DDL，DML，QUERY
		- DDL：数据定义语句。(Data Definition Language)
			- `CREATE, ALTER, SHOW, DESCRIBE, DROP`
		- DML：数据操作语句。（Data Manipulation Language）
			- `LOAD DATA, INSERT`
		- QUERY：数据查询语句。主要是 `SELECT`
		- **编程题**[[Hive Gemini Tutorial]]
		- [[FBDP-lab3 Hive]]

		

- Ch. 17 Spark
	- 为什么会有 Spark
		- MapReduce 计算模式存在缺陷。
		- Originally designed for high-throughput batch data processing, not good at low latency（低延迟）
		- Needs to store data into HDFS between jobs, *inefficient* for data sharing in iterative *computing*
		- Not designed for making good use of *memory*, hard to achieve *high* performance
		- MapReduce is not expressive for *complex* computing problem, such as *graph* computing, *iterative* computing
		- 两阶段固定模式，磁盘计算大量 I/O *性能低下*
		- Spark 基于内存计算思想提高计算性能
			- RDD：基于内存的弹性分布式数据集
			- 形成灵活的计算流图。
	- What is Spark
		- 加州大学伯克利分校 AMP 实验室开发的通用内存计算框架。2010 年开放源代码
		- Apache 顶级项目
	- 基本构架和组件 
		- 整体架构
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260102221639.png)
			- Master node: 集群的控制器。管理 Worker Node
			- Worker node: 计算节点，接收主节点命令与进行状态汇报
			- Executors: 每个 Worker 上有一个 Executor 负责完成 Task 程序的执行。
			- Spark 集群部署后，需要在主从节点启动 Master 进程和 Worker 进程，对整个集群进行控制
		- *Application*: 基于 Spark 的用户程序，即由用户编写调用的 Spark API 的应用程序，由一个集群上的驱动（Driver）程序和多个执行器 (Executor) 程序组成
		- *SparkContext*: Spark 所有功能的主要入口点。用户逻辑和 Spark 集群主要的交互接口。通过 *SparkContext*可以链接到集群管理器 (Cluster Manager)。
		- *Cluster Manager*：即集群管理器，它存在于 Master 进程中，主要用来对应用程序申请的资源进行管理。
		- *Worker Node*： 任何能在集群中运行 Spark 程序的节点
		- *Task*: 由 SparkContext 发送到 Executor 节点上执行的一个工作单元
		- *Driver*: **驱动器节点**。运行在 Application 中 `main ()` 函数并创建 *SparkContext*的进程。负责提交 Job，将 Job 转化为 Task，在各个 Executor 进程中协调 Task 的调度。Driver 节点可以不运行在集群节点机器上。
		- *Executor*：执行器节点。工作在一个工作节点（Worker Node）上为 *Application*启动的进程。能够运行 *Task*并将数据保存在内存或磁盘存储中，也能够将结果数据返回给 *Driver*
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260102225726.png)

	- Spark Context 初始化了什么？
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260102223322.png)
		- Your application: Spark Context
		- 交给 Cluster manager
	- Executor 启动了什么？
	- Spark *的任务调度*
		- RDD 调度过程：DAGScheduler, Task Scheduler
		- DAGScheduler ：把一个 Job 根据 RDD 之间的依赖关系，划分为多个 Stage，对于划分后的每一个 Stage 都抽象为一个由多个 Task 组成的任务集（TaskSet），并交给 TaskScheduler 来进行进一步的任务调度。TaskScheduler 负责对每个具体的 Task 进行调度
		- [[FBDP-lab4]]
		- ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260102231132.png)
		- 创建 RDD 并生成 DAG，由 *DAGScheduler* 分解 DAG 为包含多个 Task（即 *TaskSet*）的 *Stages*，再将 TaskSet 发送至 *TaskScheduler* 由 *TaskScheduler* 来调度每个 *Task*，分配到 *Worker*上执行，最后得到计算结果。
	- *Spark***的程序执行过程***
		- 1. 用户编写的Spark程序提交到相应的Spark运行框架中。
		- 2. Spark创建SparkContext作为本次程序的运行环境。
		- 3. SparkContext连接相应的集群配置，*来确定程序的资源配置使用情况*。
		- 4. 连接集群资源成功后，*Spark 获取当前集群上存在 Executor的节点*，即当前集群中Spark部署的子节点中处于活动并且可用状态的节点（Spark准备运行你的程序并且确定数据存储）
		- 5. Spark分发**程序代码**到各个节点。
		- 6. 最终，**SparkContext**发送tasks到各个运行节点来执行。
	- 一个 Job 就是一组 Transformation 和一个 action 操作的集合。每执行一个 action 就会提交一个 Job. 一个作业 (Job) 就是一张 RDD 世系图 (Lineage)  ![image.png|400](https://kold.oss-cn-shanghai.aliyuncs.com/20260102232119.png)

	- Task 作用的单位是 *Partition*.
	- **容错**:
		- Spark 提供了世系 (Lineage) 图来容错：
			- RDD 是不可变的，它会记录自己是从哪个父 RDD 通过哪种**算子**转换而来的。这种依赖关系形成了一个有向无环图（DAG）。
			- 只记录指令。
		- Checkpoint
			- 传统的备份。
	- **技术特点**
		-  **内存计算**。比 MapReduce 更快

- Ch 18/19 Spark basic programming
- Spark install and run
- Spark programming model
	- RDD's operation, execution, fault tolerance, reliance, persistent
	- key-value 操作
		- 聚合 `groupby` 
		- 链接 `link`
		- 排序 `sort`
		- 分区 `partition`
	- **共享变量**
		- 共享变量：广播变量，累加器
	- 还是去看 lab 吧，孩子！

# 后日谈

填空题
- 弗林分类的四个类型
- YARN 启动了 xx 和 xx 进程 
- MPI 的 API
- RDD 的持久化存储的方式（） （） （）
- Hive 编程