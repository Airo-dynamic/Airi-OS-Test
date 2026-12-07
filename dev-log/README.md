# 从串口进入内核与 Linux I/O

最先看到的内核结果，是主机终端里的一行字。运行在 QEMU 里的内核已经从引导器取得控制权，再通过模拟串口发出文字。等它也能接收按键，终端中的一行输入就可以成为内核要处理的命令。后来让内核启动用户程序，用户程序能申请内存、打开文件和等待设备，终端里可以看到一次 I/O 从提交到继续执行的过程。

从空的 `~/Desktop/AiriOS-work` 目录起步时，先写主机上的工具脚本，再准备固件、编译器和引导材料。已经完成 02，就在原来的目录接着写 03。这个阶段内核还没有入口，先用主机 C 程序看 `ABCDE` 向两个方向移动，等能保证字节不被提前覆盖，再写出五字节数组容纳 `IO:123` 的规则。同一份 C 实现随后会编进内核，给第一行串口日志生成文字。

K11–K13 把构建、启动和串口观察接进同一个命令。此后 Linux 对照从 L01 开始，观察主机程序怎样进入 Linux 内核。学习目录里的 AiriOS 程序则通过自己写的入口调用 QEMU 中的 AiriOS 内核。每次命令应在哪台机器运行，文件写到哪里，观察的是哪套内核，各章会在使用时交代。需要查看早先的完整源码时，参考工程还提供 T01–T04 的重建和导出工具。

| 集合 | 入口与前置 | 怎样继续 |
| --- | --- | --- |
| [内核](core/README.md) | 00–10、K11–K13 | 在同一学习目录继续，以串口观察结果 |
| [Linux 对照](linux/README.md) | L01 承接 K13 | 必修；分别观察普通程序、系统调用和内核入口 |
| [作者工具](tools/README.md) | T01–T04 接在 L01 后 | 沿 main 写出重建、校验和导出工具，无需 GUI |
| [图形课程](https://github.com/Airo-dynamic/Airi-OS-Test/blob/gui/dev-log/graphics/README.md) | 独立 gui 分支，运行需 K11，G24 需 K13 | G11–G23 先作宿主观察，G24 接 guest，G26 检查图形行为 |

## 先接上正在编写的源码

- [00 · 从空目录找到并运行一个程序](00-first-tool.md)
- [01 · 让构建使用正确的一份工具](01-tools.md)
- [02 · 让外部引导材料有可验证的身份](02-dependencies.md)
- [03 · 让字节复制在重叠时仍然正确](core/03-bytes.md)

编号记录此时的源码状态。下一章从上一章留下的文件继续，可以在任何一个已经写完的检查点停下来。内核课程沿串口推进，想学习窗口、字体和图形输入时，可以走表里的图形路线。

## 需要对照时，从参考工程导出

```sh
./airios learn list # 默认列出main当前已发布节点。
./airios learn list --track core # 只显示内核课程及其前置。
./airios learn show K11 # 阅读这一检查点的完整正文。
./airios learn progress --record 02 # 记录自己的主线停留位置。
./airios learn export K13 /tmp/airios-core-reference # 在新目录重建纯串口对照源码。
./airios snapshots # 在 HISTORY 中生成各检查点的独立对照目录。
```

这些命令从参考工程执行。导出源码用于对照，带敲目录仍从章首声明的起点连续增长。progress 只记录所选路线的位置，不修改学习源码；export 拒绝已有目标目录。HISTORY 由固定来源和教程重建，快照被编辑后不会直接覆盖。

## 组合可选图形停点

main 当前有 00–10、K11–K68、L01–L08、T01–T04，共 81 个检查点。gui 从共同的 00 根提交分叉，有 G11–G24、G26 共 15 个节点，并只增加自己的文件。因此 gui 可以无冲突合入任一现有 main 阶段，既不替换主线入口和 Makefile，也不修改文本模型。

图形的运行前置另行声明：运行需主线到 K11，G24 的 guest 接入需 K13。合并 gui 后出现独立的 graphics.json，learn 才增加图形节点；未合并时，主线列表、导出和快照只处理 main。

```sh
./airios learn list --track graphics # 合并 gui 后查看可选课程。
./airios learn progress --record G13 # 单独记录图形停留位置。
./airios learn export K13 /tmp/airios-core-with-g13 --alongside G13 # 组合当前主线与图形停点。
```

组合会闭合所选检查点的前置，只应用一次共享基础。G13 的图形文件不会把 K13 的内核退回 K11；HISTORY 中的图形检查点也包含其需要的主线基础。图形进度不推进或重置内核位置，G11–G23 的宿主结果也不代表 guest 已经显示图形。

[当前验证](../docs/verification.md)记录实际运行和未验证平台；[系统实践地图](../docs/system-practice.md)说明这些机制怎样回到 BOSS、Taishan 和以前的网络库。

完成 K13 和 L01 后，从一次异常返回进入 K14，再逐步建立物理页和用户态。K24 能打开并共享一个文件位置，K27 把一条用户记录交给块设备，重启后重新读回。K33 在用户 shell 里把申请内存、文件操作和设备完成接到一条命令上。这些机制在 Linux 上有对应的独立实验，按主线的依赖读到附近章节时，可直接进入相应实验目录运行。[内核主线](core/README.md) · [Linux 对照](linux/README.md)

同一 shell 能继续执行命令以后，K34 从它启动的子孙进程开始处理持续回收，K36 和 K39 使它由 init 重启和自动启动。K52 用两个工作者读完同一文件的前两字节，K53–K68 再处理共享数据时需要的等待、所有权与对象寿命。继续时取自己实际完成的学习停点作为下一章的输入。

[首轮完整演示](core/33-shell-pipeline.md)与[知识地图](../docs/knowledge-map.md)可用于回查整条路径，Linux实际环境限制见[Linux集合](linux/README.md)。

P7 从 [K34 孤儿托管](core/34-orphan-reaper.md) 继续。后续按[部署路线](../docs/deployment-roadmap.md)追加升级检查点，旧课程与个人学习位置保留。

[K35 用户页归还](core/35-user-page-release.md)继续处理同一地址空间内的资源复用与解除映射故障。

[K36 常驻 init](core/36-init-supervisor.md)把用户前台服务的退出、阻塞退避与重启串成持续运行路径。

[K37 用户内存扩容](core/37-user-capacity.md)让大BSS、跨页用户栈与1024页的fork/exec进入同一条可重复路径。

[K38 内核堆扩展](core/38-kernel-heap-growth.md)接入有界页面增长，并同步任务与用户会话的资源核对。

[K39 服务启动](core/39-service-boot.md)将资源初始化与教学观察分开，支持无需输入run init的自动监督。

[K40 设备中断](core/40-block-interrupts.md)把硬件提示交给普通完成收集，不以中断次数代替请求结果。

## 用户 CPU 状态与源码接口

[K41 浮点与向量状态](core/41-user-fpu-state.md)给每个用户独立CPU状态页，沿抢占、fork、exec与退出保持所有权。

[K42 用户FS基址](core/42-user-fs-base.md)将实际FS寻址接入统一用户保存与恢复，验证不同基址的抢占、fork/exec及释放后缺页。

[K43 C11线程本地变量](core/43-static-tls.md)从静态ELF模板创建用户TLS副本，验证负偏移、初值/零尾部、fork继承、exec重建及超限拒绝。

[K44 errno与文件包装](core/44-posix-errno.md)提供显式链接的用户POSIX源码子集，保留短操作、EOF和原始ABI，验证本地错误跨fork/exec的生命周期。

[K45 显式偏移向量I/O](core/45-positioned-vectors.md)先复制描述与核对实际前缀，再以一次文件操作聚合/分散；保留短返回、共享偏移和坏后项无副作用。

[K46 有符号定位](core/46-signed-seek.md)在共享打开对象中一次完成SET/CUR/END，验证负差值、极值失败保持和写入后的零洞。

[K47 名义单调时钟](core/47-monotonic-clock.md)通过受检查的clock_gettime输出PIT时间，验证真实阻塞窗口并明确10ms量化与墙钟边界。

[K48 用户对象分配](core/48-user-malloc.md)在独立用户arena中提供malloc/free/calloc/realloc，验证原始页不足后的重试、复用清零、扩容失败保持和fork/exec生命周期。

## 共享进程与独立执行者

[K49 用户内存所有权](core/49-user-memory-owner.md)将页表与页面记录单独持有，exec只转移新旧内存，保持内核栈、FD与进程身份，切根后再回收旧页。

[K50 用户执行现场](core/50-user-execution.md)将CPU状态、陷入栈与等待条件集中到execution，调度同时选择内存与现场，并保持离开栈后再销毁的顺序。

[K51 TLS零尾部](core/51-tls-zero-tail.md)以较短普通BSS复现真实LLD布局，修正过严的TLS总长检查，同时保持完整文件初值、孤立模板与页预算校验。

[K52 同进程工作执行者](core/52-shared-executions.md)共享用户内存、FD与异步buffer，独立保存栈、TLS和CPU环境，提供阻塞join并验证容量、复用和整个进程的退出故障。

[T04 精确编辑](tools/04-exact-edits.md)继续核对 T01 已有的 before/after 合同，以独立测试观察唯一匹配、拒绝歧义和整章失败保持。

[K53 私有内存等待](core/53-private-futex.md)加入条件比较与登记、显式有界唤醒、PIT超时与进程/VA私有键，并把真实程序目录分段输出。

[K54 用户互斥](core/54-owned-mutex.md)以原子TID所有权、固定截止及futex重试保护普通数据，验证带锁yield、错误所有者和非robust死亡边界。

[K55 共享分配器](core/55-shared-malloc.md)将公开调用与内部操作分开，保护唯一arena与一致快照，验证四执行者分配和跨执行者归还。

[K56 运行头身份](core/56-runtime-identity.md)由内核在启动、原始fork、exec及工作槽复用时发布版本化TCB，普通TID读取留在用户态，后备查询有独立陷入证据。

## 等待、通知与对象存活

[K57 请求计数](core/57-syscall-count.md)在真实128号入口按执行者计数，区分fork新建与exec保留，测出八对无竞争锁的八次通知基线。

[K58 通知快路径](core/58-mutex-notification.md)用SC参与者登记、再次争取和统一撤销保留真实竞争等待，同一八对无竞争锁减少八次系统调用。

[K59 受控交错](core/59-mutex-races.md)暂停同一次加锁的三个用户窗口，再与真实睡眠比较，区分省略通知、空通知、比较失败和真正唤醒。

[K60 变化序号](core/60-sequence-events.md)把旧快照、原始通知与真正变化分开，验证两位worker重查、广播、迟到新快照与拒绝回绕。

[K61 有界工作队列](core/61-bounded-queue.md)组合锁和变化通知，实际验证四槽背压、空满超时、双侧关闭排空及48项锁外计算。

[K62 线程源码入口](core/62-pthread-entry.md)以正确函数类型交接启动包和指针结果，保留errno并返回正错误，验证容量和分配失败的归还。

[K63 嵌套创建](core/63-nested-workers.md)允许worker创建同进程leaf，先收拢并复用creator槽，再确认仍活着的leaf保留独立TLS、TCB与结果。

[K64 对等join](core/64-peer-join.md)在目标上唯一认领结果，登记前检查有界等待链，实测重复认领、闭环和坏输出保持。

[K65 pthread互斥](core/65-pthread-mutex.md)映射默认ERRORCHECK，维护静态/动态寿命，并在内部200tick到期以后继续公开无总超时lock。

[K66 八字节等待](core/66-futex64.md)保留完整64位期望值，把宽度纳入私有键，并用相同VA的两种通知顺序验证隔离。

[K67 完整宽快照](core/67-wide-events.md)分开完整64位数据与错误状态，并分别观察推进版本、通知一人和通知所有等待者。

[K68 互斥对象存活](core/68-mutex-lifetime.md)用真实worker验证暂时释放后仍须保留对象，先重取再归还引用，空闲可以继续使用但不能提前销毁。
