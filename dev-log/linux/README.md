# Linux对照：把内核机制接回实际开发

自制内核里，一次用户程序退出后会由内核交回退出码。在 Linux 上做同样的操作时，`waitpid()` 返回的 `status` 还会编码退出方式，程序要先解码才能读到退出码。也可以从一次 TCP 接收观察区别，`epoll_wait()` 给出可以尝试读的连接，调用 `recv()` 才能得到字节。每章从这样一个能运行的操作开始，写出程序并查看 Linux 实际交回的数据。

Linux 实验与自制内核共同构成主线。学习目录可直接位于 x86-64 Linux 上，也可位于 macOS，再由统一入口将每阶段需要的文件交给个人 Linux 主机。通过统一入口运行时，个人主机在 `AiriOS-labs/` 下为每个阶段使用独立目录。

| 章节 | 观察的问题 | 命令phase |
| --- | --- | --- |
| [L01 · 程序入口](01-entry.md) | 普通C与无libc、ELF、_start、寄存器与退出 | p1 |
| [L02 · 虚拟与驻留](02-memory.md) | mmap、触页、RSS、mprotect与故障 | p2 |
| [L03 · 进程替换](03-process.md) | COW、fork/exec/wait、FD与CLOEXEC | p3 |
| [L04 · 存储与同步](04-storage.md) | 向量短I/O、页缓存、直接I/O、预分配、同步替换 | p4 |
| [L05 · 线程和futex](05-threads.md) | 有界队列、条件谓词、原子发布与比较入睡 | p5-threads |
| [L06 · TCP就绪](06-epoll.md) | epoll LT/ET、排空、背压与半关闭 | p5-epoll |
| [L07 · io_uring完成](07-uring.md) | 部分提交、cookie、短读、错误CQ与缓冲寿命 | p5-uring |
| [L08 · 同负载对照](08-comparison.md) | 同一TCP回显的同步、epoll与io_uring等待位置 | p6 |

以 L06 为例，在 x86-64 Linux 上可以进入 `labs/linux/p5-epoll` 执行 `sh run.sh`，直接取得两次 `abc` 的等待结果和压力连接的调用日志。若从本地用 `./airios linux-lab --phase p5-epoll` 调度到个人主机，脚本会先上传本阶段的源码和 `run.sh`，执行后将日志取回 `artifacts/linux-p5-epoll/`。先看程序退出状态和本次 `result.json`，再读 `strace` 的系统调用。如果需要 GDB 对照普通程序与底层入口，L01–L03 提供具体停点。

## 怎样辨认本次是否实际运行

2026 年 12 月 8 日在本机 x86-64 Linux 分章重建并运行了 L01–L08。L01–L03 实际使用 GDB 观察入口、映射和 exec。L04–L08 各自保存系统调用跟踪；L04 的临时文件未提供直接 I/O 对齐字段，程序仍完成向量读取、同步和名称替换。L07 与 L08 使用 liburing 2.15。

通过统一入口启动时，连接失败会在 `remote.json` 留下本轮状态，并把原因写入 `connection.log`。直接在 Linux 运行则看实验自己的 `artifacts/result.json`。若退出 77，先依照这一章的提示查当前机器和工具，修好后再重跑这一阶段。

[验证记录](../../docs/verification.md)、[系统实践地图](../../docs/system-practice.md)与[知识地图](../../docs/knowledge-map.md)分别说明实际证据、项目问题和未覆盖范围。
