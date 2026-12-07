# AiriOS知识地图：实现、实验与未覆盖范围

这张地图用于带着一个具体疑问回查课程。例如“同一个指针为什么在父子中读到不同值”进入任务与进程，“设备已经完成为什么还不能 free buffer”进入提交与完成。先用下表找到机制所在的阶段，再沿后面的检查点说明追到同一对象的后续变化。Linux 的实际验证状态单独列出；它不随 guest 实现完成而自动改变。

下表中的 Linux 实验均已在本机 x86-64 Linux 独立重建并执行。可从对应章节按命令重跑。直接 I/O、远端传输等另有条件的操作按实际环境记录。[运行验证](verification.md)

| 路径 | 教程中的实现 | Linux对照状态 | 阶段边界与后续变化 |
| --- | --- | --- | --- |
| 入口与调用 | [00–K13](../dev-log/core/README.md)：独立ELF、引导合同、串口、字节库 | 普通 C 与原始 `_start`，GDB 核对 47 字节写入。[L01](../dev-log/linux/01-entry.md) | Limine引导；AiriBoot另列 |
| 异常与内存 | [K14–K17](../dev-log/core/14-exceptions.md)：IDT/TSS、页池、四级表、权限、堆 | 映射、触页后驻留增长、改变权限后的缺页。[L02](../dev-log/linux/02-memory.md) | 低1GiB页池、4KiB页、K38堆按64KiB增长至1MiB；无COW/SMP |
| 任务与进程 | [K18–K23](../dev-log/core/18-timer.md)：PIT/PIC、独立栈、ring3、int80、ELF、fork/exec/wait | 父子映射、替换映像及继承的 FD 仍共享位置。[L03](../dev-log/linux/03-process.md) | K23 为单执行者静态 ELF、复制 fork；K41 加 x87/SSE2，K52 起共享执行，K63–K64 放宽创建/join；仍无信号 |
| 文件与流 | [K24](../dev-log/core/24-files.md)、[K28–K29](../dev-log/core/28-pipes.md)：FD/OFD、共享偏移、RAM文件、管道与等待 | 向量读取返回 5、空管道读被信号中断、共享映射可见。本轮直接 I/O 未取得对齐字段。[L04](../dev-log/linux/04-storage.md) | 平坦8文件、24打开对象、4条64字节管道；非完整POSIX |
| 设备与恢复 | [K25–K27](../dev-log/core/25-block-device.md)：VirtIO DMA、FLUSH、有界超时、CRC提交日志与恢复 | 预分配、同步新文件、替换名字和同步目录的调用顺序。[L04](../dev-log/linux/04-storage.md) | legacy PCI、单在途；K40增加IRQ提示、used收集与PIT后备；QEMU 进程重启保持宿主供电 |
| 等待与通知 | [K29](../dev-log/core/29-wait-queues.md)：保存请求、阻塞、唤醒、有限条件等待 | 20 项队列与实际 futex 唤醒，LT/ET、TCP 背压与半关闭。[L05](../dev-log/linux/05-threads.md) · [L06](../dev-log/linux/06-epoll.md) | K53 起私有 futex，K54–K56 接互斥、共享 malloc 与 TCB；K62–K68 提供有界 pthread 源码子集，尚无完整条件变量/socket；单 CPU 内核不可抢占 |
| 提交与完成 | [K30–K32](../dev-log/core/30-block-begin-poll.md)：begin/poll、SQ/CQ、cookie、handle、epoch、退出晚完成 | liburing 送交五项，再按 cookie 取得短读、坏编号与正常完成。[L07](../dev-log/linux/07-uring.md) | 注册缓冲为内核副本 |
| 完整工作流 | [K33](../dev-log/core/33-shell-pipeline.md)：真实用户shell、页/FD/块请求、等待切换、继续和回收 | 三种等待路径各回显 64 条 256 字节消息。[L08](../dev-log/linux/08-comparison.md) | UART独占，无参数/重定向/作业控制；不发布吞吐排名 |

使用地图时也要继续追到实际接口。例如表中的“用户库”不意味着宿主 libc 已经进入 guest：基础包装只覆盖头文件列出的字节函数和系统调用，错误直接返回负值；K44 另提供显式链接的 errno 与 POSIX 文件子集，仍无 stdio、locale；K48–K55 另提供固定 arena 的自有对象分配和同步，不能据此推导完整 C/POSIX 运行库。内核基础库与用户库分开链接。[用户头文件](../labs/airios/include/airi_libc.h)是当前支持范围，不能据“libc”名称推定完整 C 标准库。

显示出一个窗口，也不意味着窗口背后已经有独立进程与持久文件。图形支线已提供绘图、输入、主题、控件与窗口参考，但窗口不是独立进程，参考Files/Tasks不是guest持久文件或调度数据。图形TTY、IPC和共享表面属于后续接入；无屏主线不受其进度影响。

读到后续扩展时，先对照当前路径缺少哪项能力，而不是把下面的名称当作实现清单。尚未实现或实测覆盖的部分包括完整TCP/IP、页缓存/回写实现、信号、SMP、抢占内核、AVX/XSAVE上下文、多线程内存模型在真实Linux上的观察、IOMMU/通用DMA分配、IOAPIC/MSI-X、完整文件系统和物理掉电持久性。第二架构和开发板仍未选定；现有arch/驱动边界减少耦合，不自动完成移植。ss、vmstat、iostat、perf尚无本轮实际输出，不能因课程提到名称就记为掌握或验证。

[验证记录](verification.md)记录作者实际结果，[系统实践地图](system-practice.md)把每项机制接回BOSS、Taishan与旧网络库的问题。

## 沿检查点回查同一机制的变化

下面每项保留该停点建立的能力和当时限制。例如 K48 的单线程分配在 K55 接入锁，K52 的主管理在 K63–K64 放宽；旧项用于说明为什么需要下一项，当前终点按后面的实际扩展理解。

P7 已亲手实现的新增路径：[K34](../dev-log/core/34-orphan-reaper.md)孤儿托管、[K35](../dev-log/core/35-user-page-release.md)整页归还与空洞复用、[K36](../dev-log/core/36-init-supervisor.md)常驻用户init、单一UART消费身份与阻塞重启、[K37](../dev-log/core/37-user-capacity.md)按需页记录、大映像与跨页用户栈，以及[K38](../dev-log/core/38-kernel-heap-growth.md)堆扩展和缓存/活对象核对、[K39](../dev-log/core/39-service-boot.md)初始化与诊断分离、自动init与坏初始映像恢复、[K40](../dev-log/core/40-block-interrupts.md)PCI/PIC设备提示与普通used收集。真实板、网络、线程与C++ runtime仍按[部署路线](deployment-roadmap.md)继续，已提供解释不代表读者已掌握。

P8已提供[K41](../dev-log/core/41-user-fpu-state.md)用户x87/SSE2状态：每次陷入保存、返回恢复、fork继承、exec重建、GP隔离。[K42](../dev-log/core/42-user-fs-base.md)已提供用户FS基址与硬件寻址隔离，[K43](../dev-log/core/43-static-tls.md)提供静态ELF TLS模板与C11变量，[K44](../dev-log/core/44-posix-errno.md)再提供显式用户errno和文件源码包装，[K45](../dev-log/core/45-positioned-vectors.md)提供显式偏移向量复制与前缀检查，[K46](../dev-log/core/46-signed-seek.md)补齐有符号定位，用户堆由K48接入，线程、futex与C++ runtime继续追加；不是完整POSIX或AVX环境。

[K47](../dev-log/core/47-monotonic-clock.md)提供受检查的名义单调查询：PIT量化10ms，真实sleep前后比较；没有可信日期或独立高精度时钟源。

[K48](../dev-log/core/48-user-malloc.md)亲手实现用户对象包装：页面缓存与活请求分别统计，零长度策略、calloc溢出与每次清零、realloc峰值失败和fork/exec状态；当前固定256KiB且单线程，不等于生产分配器。

[K49](../dev-log/core/49-user-memory-owner.md)亲手区分用户内存与执行状态：小描述转移不复制页面，fork仍深复制，exec保留进程资源并在切根后回收旧页；共享线程和最后引用退出规则尚待实现。

[K50](../dev-log/core/50-user-execution.md)亲手归属执行现场与阻塞状态：页表归进程，CPU现场与内核栈归执行者，返回时二者必须匹配；销毁仍要求先离开目标栈。

[K51](../dev-log/core/51-tls-zero-tail.md)亲手区分TLS初值、运行总长与普通LOAD长度；真实LLD样本和宿主损坏输入分别验证合法零尾部与缺失初值。

[K52](../dev-log/core/52-shared-executions.md)亲手实现真正同进程共享执行：TID与PID、TLS初值和FPU环境继承、独立陷入栈、join与延后回收、C11发布、容量/页不足恢复和整组退出。已实测注册buffer共享，未计为多消费者SQ/CQ压力；互斥/futex及POSIX运行库继续后续。

[K53](../dev-log/core/53-private-futex.md)亲手实现比较到等待的不可分割边界、私有进程/VA键、显式通知与截止、无等待信用和整组退出清理；C11发布与裸通知职责分开。互斥、条件变量、线程安全分配仍待后续。

[K54](../dev-log/core/54-owned-mutex.md)亲手组合用户锁：CAS失败观察值交给WAIT，通知后重新争取，release/acquire保护两项普通状态，重试不延长截止；核对非持有者、自重入与非robust死亡，以及原子指令和C++头兼容的证据范围。

[K55](../dev-log/core/55-shared-malloc.md)亲手区分共享分配元数据和应用对象所有权：外层一次锁、内部复合操作、错误出口释放、一致但不持续冻结的快照；四执行者96轮及四次跨执行者归还，普通和观察编译的证据分开。

[K56](../dev-log/core/56-runtime-identity.md)亲手区分普通TLS运行数据与内核发布的线程身份，固定16字节版本头、原始fork和exec更新、槽复用、用户加载与特权陷入；以七次真实参考/后备查询和目标反汇编核对快路径，不推断整个互斥已无系统调用。

[K57 每执行者请求观察](../dev-log/core/57-syscall-count.md)亲手实现实际入口计数，明确查询自身的开销与fork/exec生命周期；不把次数当耗时，不用其他执行者的请求污染局部测量。

[K58 参与者与通知](../dev-log/core/58-mutex-notification.md)亲手连接两个原子字段的SC顺序，区分登记、内核睡眠、通知与取得，验证超时撤销以及无竞争零额外请求。尚未提供公平、PI、robust或SMP内核。

[K59 受控调度观察](../dev-log/core/59-mutex-races.md)实现独立原子握手，恢复同一次未结束的锁调用，亲自区分慢路径人数、等待请求、内核登记和通知结果；普通库没有观察回调。

[K60 变化通知](../dev-log/core/60-sequence-events.md)亲手实现序号快照、发布CAS和有界等待；实际区分早发布、无变化通知、双人广播与新快照到期，32位范围到顶明确失败。

[K61 有界队列](../dev-log/core/61-bounded-queue.md)亲手实现条件谓词与同锁快照、环绕FIFO、背压、等待预算、双侧关闭和排空；按值保存ID，锁外计算，接受与完成分开。

[K62 类型与错误适配](../dev-log/core/62-pthread-entry.md)亲手连接void*工作函数、64位返回载体、启动包寿命和正错误；实际覆盖errno隔离、创建后容量失败及创建前分配失败，不以pthread名称冒充完整兼容。

[K63 创建关系与资源寿命](../dev-log/core/63-nested-workers.md)亲手区分current资源归属与running创建者，实际跨creator收拢/旧槽复用保持leaf独立TLS/TCB，按内核creator关系分析交错日志。

[K64 等待边与认领](../dev-log/core/64-peer-join.md)亲手区分A等B与B结果归A，唯一认领不能替代无环检查；坏输出在认领前拒绝，实测B闭环失败以后正常返回、A完成原等待。

[K65 默认策略与寿命](../dev-log/core/65-pthread-mutex.md)实现pthread属性和静态/动态互斥，区分底层有限超时与公开无总超时等待，明确销毁检测不能替代排除使用者。

[K66 宽度与私有键](../dev-log/core/66-futex64.md)实现完整高位比较、八字节对齐/跨度及同VA宽窄键隔离，两个通知先后顺序都只完成自己的执行者；用户原子发布不等于内核复制已支持SMP。

[K67 完整值与状态](../dev-log/core/67-wide-events.md)解释为什么全部64位数据与负错误不能共享一个返回字，实际验证高位/全1快照、输出失败保持、无变化通知和仅推进不唤醒。

[K68 对象寿命与所有权](../dev-log/core/68-mutex-lifetime.md)区分当前没人持锁与没有未完成使用。worker暂释后owner0/ref1，主可trylock但不能destroy，原worker重取归还并收拢后才静止销毁。
