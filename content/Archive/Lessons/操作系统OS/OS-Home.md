Teacher: jyy

# Read
[[OS-OSTEP-security-access]]

[[OS-OSTEP-file-system]]

# Content
- [[OS-lecture-01 Introduction]]
- [[OS-lecture-02 应用视角的操作系统]]
- [[OS-lecture-03 硬件视角的操作系统]]
- [[OS-lecture-04-hacking-day-1]]

- [[OS-lecture-05 程序和进程]]
	- [[OS-lab-M1]]
- [[OS-lecture-06 进程的地址空间]]

- [[OS-lecture-07 访问操作系统对象]]
	- [[OS-lab-M2-pstree]]

- [[OS-lecture-08-hacking-day-2]] terminal

- [[OS-lecture-09 C标准库和实现]]

- [[OS-lecture-10 调试C标准库]]

	- [[OS-lab-M3-sperf]]

- [[OS-lecture-11 可执行文件]]
- [[OS-lecture-12 构建应用生态 (hacking day)]]

- [[OS-lecture-13 多处理器编程：从入门到放弃]]
- [[OS-lecture-14 并发控制：互斥]]

- [[OS-lecture-15 并发控制：同步]]
- [[OS-lecture-16 并发控制：同步2]]

- [[OS-lecture-17 并发Bugs和应对]]
- [[OS-lecture-18 并行算法和数据结构]]
 - [[OS-lecture-19 异步编程模型]]
- [[OS-lecture-20 GPU 和 SIMT 编程模型]]
- [[OS-lecture-21 数据中心和并发编程]]
	- [[OS-lab-M5]]
	- [[OS-lab-M7 HTTP Daemon]]
- [[OS-lecture-22 输入输出设备和驱动]]
- [[OS-lecture-23 持久数据的存储]]
- [[OS-lecture-24 文件系统API]]
- [[OS-lecture-25 文件系统API 2]]
- [[OS-lecture-26 文件系统实现和崩溃一致性]]
	- [[OS-lab-M8]]
- [[OS-lecture-27 数据库系统]] 
	- [[OS-lab-M9]]

- [[OS-lecture-29 虚拟机和容器]]
# Useful Material
From OS's QQ group, a js script to quick fix small slides problem:
```js
document.querySelectorAll('.wiki-new .slideshow').forEach(el => {
  el.style.height = '500px';
});
```

You can use F12 to run this to quick fix

## wget to get Code
A download by wget script

```bash
wget -r -np -nH --cut-dirs=3 -R "index.html*" https://jyywiki.cn/OS/demos/virtualization/pipe/
```

IF you use wget, how to download this in a grateful way?

● Here's a clean way to download all files with wget:

  # Option 1: Download specific files
  wget https://jyywiki.cn/OS/demos/virtualization/bloat/{Makefile, README. md, bloat. c, sample. c}

  # Option 2: Mirror the whole directory (cleaner)
  wget -r -np -nH --cut-dirs=3 https://jyywiki.cn/OS/demos/virtualization/bloat/

  The second option is cleaner because:
  - -r - recursive download
  - -np - don't go to parent directories
  - -nH - don't create host directory (jyywiki. cn/)
  - --cut-dirs=3 - remove first 3 directory levels (OS/demos/virtualization/)

  This will download just the 4 files directly into current directory.




## [[Read Material-Operating Systems-Three Easy Pieces]]

# [[OS-Review]]