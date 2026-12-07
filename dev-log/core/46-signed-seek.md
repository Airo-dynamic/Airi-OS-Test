# K46 · 在共享打开对象内完成有符号定位

K45 的 `preadv()` 可以按一次明确的偏移读文件，原描述符的下次读取位置保持不变。现在希望改变这个位置。K44 的 `libc` 已经写入 300 字节的 `/abi`，并从普通编号读到了位置 3。调用 `lseek(fd, -1, SEEK_CUR)` 应把下一次读取位置退到 2；若从文件尾退一字节，应该是 299。此前用户库对这两种基准都返回 `ENOSYS`。

本章把读取位置、当前文件长度和允许的最大位置都交给同一次文件层调用处理。用 `libc` 继续定位到原文件尾以后，此时读取仍返回 0。直到在 302 写入一个 `Q`，文件才增加到 303 字节，原尾部后面的两个未写位置读回为零。

<a id="seek-object"></a>
## 三种基准属于同一个打开对象

[定位手册](https://man7.org/linux/man-pages/man2/lseek.2.html)区分SET、CUR和END：分别以0、当前打开对象的偏移和文件当前内容长度为基准，加有符号差值形成新位置。这里沿用这三种关系，最终位置仍限于当前RAM模型的0至1024，不提供稀疏磁盘文件或SEEK_DATA/HOLE。

打开对象持有offset，文件节点持有size，容量1024又是第三个数值。假设内容300字节、当前位置3：SEEK_CUR的−1得到2，SEEK_END的−1得到299；SEEK_END的10得到310，但size仍为300，此时read返回EOF。只有在302实际写一个Q，size才变303，中间两个未写字节变零。

不能在用户库先查当前位置，再另发绝对定位。dup/fork可以让不同执行者引用同一打开对象，两次调用之间别人可能推进offset。当前单CPU内核将取基准、验证和提交放在一个文件层函数，用户库只发一次调用；以后加入SMP还需给共享对象加相应同步，不能由此直接推定多核安全。

先在file.h增加airi_fd_seek_from，旧airi_fd_seek保持绝对语义。新参数delta是有符号64位，whence0/1/2由文件对象所有者解释。

<details>
<summary>include/airi/file.h 的完整终点</summary>

<!-- write: include/airi/file.h -->
```c
#ifndef AIRI_FILE_H // 内核FD对象与用户整数句柄分开。
#define AIRI_FILE_H // 包含保护。
#include <airi/base.h> // 长度、固定宽度和基础复制。
#include <stdbool.h> // 显式状态。
#define AIRI_FD_COUNT 16u // 每进程最多十六个表项。
#define AIRI_OPEN_READ 1u // 自有ABI标志，不沿用Linux数字。
#define AIRI_OPEN_WRITE 2u // 写访问。
#define AIRI_OPEN_CREATE 4u // 名称不存在时创建。
#define AIRI_OPEN_TRUNCATE 8u // 有写权限才可清空。
#define AIRI_OPEN_CLOEXEC 16u // 成功替换时关闭此表项。
#define AIRI_OPEN_NONBLOCK 32u // 管道可显式选择非阻塞，不支持普通文件open这个标志。
#define AIRI_READY_READ 1u // 管道读不会等待，可能得到数据或EOF。
#define AIRI_READY_WRITE 2u // 当前有读者且有缓冲空间。
#define AIRI_READY_HUP 4u // 读端已无写者，仍须先消费已有数据。
#define AIRI_READY_ERROR 8u // 写端已无读者，下一次写得到EPIPE。
struct airi_open_file; // 全局打开对象由实现拥有。
struct airi_fd_entry { struct airi_open_file *file; bool cloexec; }; // 偏移不放在进程表项中。
struct airi_fd_table { struct airi_fd_entry entries[AIRI_FD_COUNT]; }; // fork逐项增加引用。
void airi_files_init(void); // 仅启动时初始化内存文件系统。
void airi_fd_init(struct airi_fd_table *table); // 初始stdout/stderr指向串口对象。
void airi_fd_clone(struct airi_fd_table *destination, const struct airi_fd_table *source); // 目标必须为空。
void airi_fd_close_all(struct airi_fd_table *table, bool exec_only); // exit关闭全部，exec只关闭标志项。
long airi_fd_open(struct airi_fd_table *table, const char *path, unsigned flags); // 接收已复制的内核路径。
long airi_fd_close(struct airi_fd_table *table, unsigned fd); // 释放表项与其引用。
long airi_fd_dup(struct airi_fd_table *table, unsigned fd, bool cloexec); // 新表项共享偏移。
long airi_fd_seek(struct airi_fd_table *table, unsigned fd, uint64_t offset); // 首版只支持绝对偏移。
long airi_fd_seek_from(struct airi_fd_table *table, unsigned fd, int64_t delta, unsigned whence); // SET/CUR/END在同一打开对象内取基准、检查并提交。
long airi_fd_read(struct airi_fd_table *table, unsigned fd, void *buffer, size_t bytes, bool positioned, uint64_t offset); // 输出是内核副本。
long airi_fd_write(struct airi_fd_table *table, unsigned fd, const void *buffer, size_t bytes, bool positioned, uint64_t offset); // 输入不被异步保留。
bool airi_fd_console(const struct airi_fd_table *table, unsigned fd); // 终端发送由设备适配完成。
long airi_fd_pipe(struct airi_fd_table *table, unsigned ends[2], bool nonblocking); // 原子创建两个FD和有界共享缓冲，失败不改输出。
long airi_fd_ready(const struct airi_fd_table *table, unsigned fd); // 本阶段只查询管道当前条件，不订阅事件。
bool airi_fd_nonblocking(const struct airi_fd_table *table, unsigned fd); // 后续等待层据此决定是否可阻塞。
unsigned airi_files_open_count(void); // 不含固定终端对象，用于会话回收检查。
bool airi_fd_input(const struct airi_fd_table *table, unsigned fd); // 判断固定终端输入，设备读取在陷入层。
bool airi_fd_attach_input(struct airi_fd_table *table); // 仅空FD0可接入CLOEXEC输入；已有表项时不改变引用。
#endif // 结束保护。
```

</details>

<a id="seek-arithmetic"></a>
## 最小负数不能直接取负，失败先不动对象

计算 `base + delta` 看似只有一行，却不能直接在有符号整数上做任意加法。极端输入可能溢出；`-INT64_MIN`也超出正数范围，在C里不能用它求绝对值。

以刚才当前位置3向前退一字节为例，base为3、delta为−1，需要先得到退回幅度1，确认它不大于base，再用无符号减法得到2。幅度若大于base，最终位置会小于0，此时直接返回EINVAL，原位置不动。

为了让同一条路径也能处理 INT64_MIN，幅度写成 `(uint64_t)(-(delta+1))+1`：先加1得到可取负的−9223372036854775807，取负并转为uint64_t后，再补1得到2^63。全过程没有对最小负数直接取负。非负方向则先检查 delta 不超过1024减base，通过后才做无符号相加；两条路径最后都得到容量内的位置，才允许提交。

所有错误分支都在写file->offset之前。合法结果形成后只提交一次，dup别名和fork引用一起看到新位置；size在此不改。坏FD返回EBADF，UART和管道没有可定位节点，返回ESPIPE。完整更新file.c，新函数位于旧绝对seek之后，原读写及引用逻辑保持。

在原绝对定位之后、transfer 之前加入有符号定位。原 seek 的行为保持，新增函数自己完成基准读取、验证与一次提交。

本章每组替换的第一块只用于定位旧文本，敲入第二块替换它，不把两块同时加入文件。各组按正文顺序完成。

<!-- replace: kernel/fs/file.c -->
<!-- before -->
```c
    file->offset = offset; // 所有dup/fork引用一起观察新偏移。
    return (long)offset; // 返回定位后的偏移。
}
static long transfer(struct airi_fd_table *table, unsigned fd, void *buffer, size_t bytes, bool write, bool positioned, uint64_t offset) { // 这里只操作内核缓冲，不验证用户指针。
    struct airi_open_file *file = get(table, fd); // 当前表里的整数转内部对象。
    if (!file || !(file->flags & (write ? AIRI_OPEN_WRITE : AIRI_OPEN_READ))) // 错误访问模式也返回EBADF。
```
<!-- after -->
```c
    file->offset = offset; // 所有dup/fork引用一起观察新偏移。
    return (long)offset; // 返回定位后的偏移。
}
long airi_fd_seek_from(struct airi_fd_table *table, unsigned fd, int64_t delta, unsigned whence) { // 一次内核操作读取并更新共享打开对象位置。
    struct airi_open_file *file = get(table, fd); // 不把FD整数当文件地址。
    if (!file) // 关闭或越界表项无目标。
        return -9; // -EBADF，旧对象不变。
    if (!file->node) // 管道、UART没有可定位的RAM节点。
        return -29; // -ESPIPE，不伪造流位置。
    if (whence > 2) // 0/1/2分别SET/CUR/END，未知值拒绝。
        return -22; // -EINVAL。
    uint64_t base = whence == 0 ? 0 : whence == 1 ? file->offset : file->node->size; // END使用内容长度，不是预留容量或当前偏移。
    uint64_t next; // 只在完整合法后才写回共享对象。
    if (delta >= 0) { // 非负方向先确认容量差，不做可能回绕的有符号相加。
        if ((uint64_t)delta > FILE_BYTES - base) // 当前base本身始终位于0至1024。
            return -22; // 超出本轮有界文件定位范围。
        next = base + (uint64_t)delta; // 已确认结果在显式上限内。
    } else { // 负偏移不能直接对INT64_MIN取负。
        uint64_t magnitude = (uint64_t)(-(delta + 1)) + 1; // 先加1再取负，提升无符号后补1，完整表达2^63。
        if (magnitude > base) // 最终位置将小于0。
            return -22; // 原共享偏移保持。
        next = base - magnitude; // 只有合法的向前回退。
    }
    file->offset = next; // 单核不可抢占内核中一次提交，dup/fork引用一起观察。
    return (long)next; // 定位不扩文件，只有后续写入才会改变size并清零洞。
}
static long transfer(struct airi_fd_table *table, unsigned fd, void *buffer, size_t bytes, bool write, bool positioned, uint64_t offset) { // 这里只操作内核缓冲，不验证用户指针。
    struct airi_open_file *file = get(table, fd); // 当前表里的整数转内部对象。
    if (!file || !(file->flags & (write ? AIRI_OPEN_WRITE : AIRI_OPEN_READ))) // 错误访问模式也返回EBADF。
```

<a id="seek-boundary"></a>
## 原始位模式到标准有符号差值

user.c增加37号分支，先检查完整FD和whence，防止高位被窄化后变成另一项。RSI保存delta的完整64位二补数位模式，在当前固定x86-64目标转换为int64_t后交文件层。它不需要用户指针，也不在用户库查询size或offset。

旧14号调用仍接无符号绝对偏移，已有airi_seek及旧教程检查点继续成立。标准lseek改用新入口，不把“负参数”一概判错；SEEK_SET负结果自然被文件层拒绝，CUR/END的负差值则可能合法。

接下来按现有 `kernel/process/user.c` 中的位置逐组替换，未列出的前章内容保持。所有映像、用户库与构建接入完成后再运行。

在35/36号向量调用之后、未知调用拒绝之前插入37号分支。完整 FD 和 whence 检查通过以后，才把有符号差值交给文件对象。

<!-- replace: kernel/process/user.c -->
<!-- before -->
```c
        f->rax = current->fs_base; // 低半区基址可由long无歧义表示，不返回内核地址。
    else if (f->rax == 35 || f->rax == 36) // 自有显式偏移向量操作，R10保存第四参数。
        f->rax = (uint64_t)vector_transfer(current, f->rdi, f->rsi, f->rdx, f->r10, f->rax == 36); // 描述和前缀在调用内完成，不建立异步借用。
    else // 尚未提供的接口都明确拒绝。
        f->rax = (uint64_t)-38ll; // -ENOSYS。
    poll_waiters(); // 文件/流修改完成后立即重查其他等待者，不等用户轮询。
```
<!-- after -->
```c
        f->rax = current->fs_base; // 低半区基址可由long无歧义表示，不返回内核地址。
    else if (f->rax == 35 || f->rax == 36) // 自有显式偏移向量操作，R10保存第四参数。
        f->rax = (uint64_t)vector_transfer(current, f->rdi, f->rsi, f->rdx, f->r10, f->rax == 36); // 描述和前缀在调用内完成，不建立异步借用。
    else if (f->rax == 37) { // 有符号相对定位仍由打开对象的所有者一次完成。
        if (f->rdi >= AIRI_FD_COUNT) // 完整64位编号不能截成另一个合法FD。
            f->rax = (uint64_t)-9ll; // -EBADF。
        else if (f->rdx > 2) // 原始调用也不能靠窄化whence绕过检查。
            f->rax = (uint64_t)-22ll; // -EINVAL。
        else // RSI位模式在当前二补数x86-64目标解释为有符号偏移。
            f->rax = (uint64_t)airi_fd_seek_from(&current->files, (unsigned)f->rdi, (int64_t)f->rsi, (unsigned)f->rdx); // 一次读取基准、验证并提交，旧14号绝对接口保留。
    }
    else // 尚未提供的接口都明确拒绝。
        f->rax = (uint64_t)-38ll; // -ENOSYS。
    poll_waiters(); // 文件/流修改完成后立即重查其他等待者，不等用户轮询。
```

<details>
<summary>labs/airios/include/airi_libc.h 的完整终点</summary>

<!-- write: labs/airios/include/airi_libc.h -->
```c
#ifndef AIRI_USER_LIBC_H // 用户库头与内核基础库分开。
#define AIRI_USER_LIBC_H // 包含保护。
#include <airi/vector_abi.h> // 显式偏移向量描述采用固定16字节原始记录。
#include <airi/io_abi.h> // 自有固定宽度提交、完成和只读状态，不包含内核结构。
#include <stddef.h> // 用户对象字节长度。
#include <stdint.h> // 用户ABI的64位寄存器值。
void *memcpy(void *destination, const void *source, size_t bytes); // 双方不重叠的用户空间复制。
void *memmove(void *destination, const void *source, size_t bytes); // 允许同一用户数组内重叠移动。
void *memset(void *destination, int value, size_t bytes); // 按字节填充用户对象。
int memcmp(const void *left, const void *right, size_t bytes); // 首个不同无符号字节决定结果。
size_t strlen(const char *text); // 用户有效NUL字符串长度。
long airi_write(unsigned fd, const void *buffer, size_t bytes); // 自有int80 ABI，失败直接返回负数。
long airi_getpid(void); // 获取当前用户身份。
_Noreturn void airi_exit(unsigned code); // 退出不返回用户调用方。
long airi_puts(const char *text); // 有界 FD 写入，不自动补换行。
long airi_fork(void); // 首版内核直接复制用户页，子返回0，父返回子PID。
long airi_waitpid(long pid, int *status); // pid=-1或指定孩子；status是普通退出值。
void *airi_alloc(size_t bytes); // 零填充页申请，失败NULL；显式release整页或进程结束回收。
uint64_t airi_ticks(void); // 实际时钟事件计数。
void airi_yield(void); // 主动交接，不等同于时钟抢占。
long airi_exec(const char *name); // 成功替换映像不返回；失败保留旧PID和调用链，返回负错误。
#define AIRI_READ 1u // 以下标志只属于自有open ABI。
#define AIRI_WRITE 2u // 写访问。
#define AIRI_CREATE 4u // 名字不存在时创建。
#define AIRI_TRUNCATE 8u // 清空可写文件。
#define AIRI_CLOEXEC 16u // 成功exec关闭此表项。
long airi_open(const char *path, unsigned flags); // 平坦绝对名字，返回FD或负错误。
long airi_close(unsigned fd); // 关闭不删除名字。
long airi_dup(unsigned fd, unsigned cloexec); // 与源共享偏移。
long airi_seek(unsigned fd, uint64_t offset); // 只支持绝对定位。
long airi_read(unsigned fd, void *buffer, size_t bytes); // EOF为0，短读是实际完成数。
long airi_pread(unsigned fd, void *buffer, size_t bytes, uint64_t offset); // 不移动共享偏移。
long airi_pwrite(unsigned fd, const void *buffer, size_t bytes, uint64_t offset); // 第四参数R10。
long airi_log_append(const void *data, size_t bytes); // 最多480字节，成功返回从1开始的sequence。
long airi_log_read(unsigned index, void *data, size_t capacity); // 索引从0，返回实际长度。
long airi_log_count(void); // 已恢复有效前缀，错误为负。
#define AIRI_READABLE 1u // 当前read可得到数据或EOF。
#define AIRI_WRITABLE 2u // 当前有读者和空位。
#define AIRI_HANGUP 4u // 最后写者关闭，仍应排空已有数据。
#define AIRI_ERROR 8u // 最后读者关闭，写将EPIPE。
long airi_pipe(unsigned ends[2], unsigned nonblocking); // nonblocking=0阻塞，1暂不可完成时返回-11。
long airi_ready(unsigned fd); // 管道当前条件查询，不是Linux epoll ABI。
long airi_wait_ready(unsigned fd, unsigned events, unsigned ticks); // READ/WRITE条件，0纯查询，最多500tick，超时返回0。
long airi_io_alloc(void); // 注册一个512字节内核buffer，返回句柄而不是指针。
long airi_io_put(uint64_t handle, const void *data, size_t bytes); // IDLE可修改，BUSY返回-16。
long airi_io_get(uint64_t handle, void *data, size_t bytes); // CQ收集后才可读取。
long airi_io_free(uint64_t handle); // 旧句柄-9，BUSY-16。
long airi_io_submit(unsigned operation, uint64_t handle, const struct airi_io_submission *submission); // 0仅接收，描述在返回前已复制。
long airi_io_next(struct airi_io_completion *completion, unsigned wait); // 0不等，1阻塞；返回0仅表示交出一条CQ。
long airi_io_state_get(struct airi_io_state *state); // 当前轮次与同PID退役ACTIVE的只读数值。
long airi_sleep(unsigned ticks); // 0立即成功，1至6000tick真阻塞；此时钟100Hz，不是墙钟。
long airi_release(void *address, size_t bytes); // 解除一至六十四个完整动态页；允许部分范围，失败不改整段。
long airi_programs(char *names, size_t capacity); // 真实初始ELF目录，每行名称，容量不足不截断。
long airi_fs_set(uintptr_t base); // 自有ABI设置低半区FS基址，0停用；不创建或固定映射。
long airi_fs_base(void); // 返回当前用户FS基址，尚不是通用arch_prctl或完整TLS运行库。
long airi_preadv(unsigned fd, const struct airi_iovec *vectors, unsigned count, uint64_t offset); // 35号调用，负错误原样返回。
long airi_pwritev(unsigned fd, const struct airi_iovec *vectors, unsigned count, uint64_t offset); // 36号调用，一次至多256字节。
long airi_seek_from(unsigned fd, int64_t delta, unsigned whence); // 37号调用，0/1/2按SET/CUR/END选择基准，可有符号回退。
#endif // 结束包含保护。
```

</details>

在 `labs/airios/libc/syscall.c` 末尾追加以下内容，前章已有部分保留。

<!-- append: labs/airios/libc/syscall.c -->
```c

long airi_seek_from(unsigned fd, int64_t delta, unsigned whence) { // 有符号差值按完整64位二补数传入RSI。
    return call3(37, fd, (uint64_t)delta, whence); // 基准由内核在同一打开对象上决定，不做用户侧查询加定位。
}
```

更新unistd.h中三种基准与lseek声明的范围说明。posix.c只在本地拒绝未知whence，再将参数交新原始调用，使用已有result转换错误；成功位置仍不清errno。原来的CUR/END返回ENOSYS分支删除。

<details>
<summary>labs/airios/include/unistd.h 的完整终点</summary>

<!-- write: labs/airios/include/unistd.h -->
```c
#ifndef AIRI_UNISTD_H // 有界POSIX风格用户接口，不读取Mac/Linux宿主头。
#define AIRI_UNISTD_H // 包含保护。
#include <sys/types.h> // size_t、ssize_t、off_t和pid_t属于当前目标。
#define STDIN_FILENO 0 // 当前前台UART输入表项。
#define STDOUT_FILENO 1 // UART输出表项。
#define STDERR_FILENO 2 // 同一固定UART输出对象。
#define SEEK_SET 0 // 以文件起点0为基准。
#define SEEK_CUR 1 // 以共享打开对象的当前位置为基准。
#define SEEK_END 2 // 以当前内容长度为基准，定位本身不扩文件。
#ifdef __cplusplus // 允许后续C++源使用同一C实现。
extern "C" { // 不使用C++名字改编。
#endif // C语言直接声明。
ssize_t read(int fd, void *buffer, size_t bytes); // 单次至多256字节，可能短读，EOF为0，失败-1并置errno。
ssize_t write(int fd, const void *buffer, size_t bytes); // 返回实际前缀，不偷偷循环写满。
ssize_t pread(int fd, void *buffer, size_t bytes, off_t offset); // 显式非负偏移，不改共享位置。
ssize_t pwrite(int fd, const void *buffer, size_t bytes, off_t offset); // 同上，只写实际前缀。
int close(int fd); // 成功0，错误-1；不能以旧errno判断成功调用失败。
int dup(int fd); // 共享打开对象与偏移，新FD默认非CLOEXEC。
int pipe(int ends[2]); // 阻塞管道；当前64字节容量，不承诺完整POSIX PIPE_BUF原子性。
off_t lseek(int fd, off_t offset, int whence); // SET/CUR/END支持有符号差值，最终位置仍限0至1024。
pid_t getpid(void); // 返回真实身份，非槽下标。
void _exit(int code) __attribute__((noreturn)); // 不运行stdio刷新或析构，直接结束当前用户。
#ifdef __cplusplus // 结束函数声明的C链接范围。
} // 类型与宏不需要语言包装。
#endif // 结束语言差异。
#endif // 结束包含保护。
```

</details>

<details>
<summary>lseek 改走带基准的原始调用</summary>

<!-- replace: labs/airios/libc/posix.c -->
<!-- before -->
```c
}
off_t lseek(int fd, off_t offset, int whence) { // 尚无文件长度/当前位置查询，不虚构完整定位能力。
    if (offset < 0 || (whence != SEEK_SET && whence != SEEK_CUR && whence != SEEK_END)) // 先拒绝明显非法输入。
        return invalid(EINVAL); // 未修改共享位置。
    if (whence != SEEK_SET) // 常量存在不表示操作已经实现。
        return invalid(ENOSYS); // 调用方可明确识别当前缺口。
    return result(airi_seek((unsigned)fd, (uint64_t)offset)); // 返回实际绝对位置。
}
pid_t getpid(void) { // 当前原始getpid不会失败，仍复用一致转换。
```
<!-- after -->
```c
}
off_t lseek(int fd, off_t offset, int whence) { // 负差值可用于CUR/END，最终位置由内核有界检查。
    if (whence != SEEK_SET && whence != SEEK_CUR && whence != SEEK_END) // 源码未知基准先拒绝。
        return invalid(EINVAL); // 不查询或修改对象。
    return result(airi_seek_from((unsigned)fd, offset, (unsigned)whence)); // 原子地读取共享基准并提交新位置，成功不清errno。
}
pid_t getpid(void) { // 当前原始getpid不会失败，仍复用一致转换。
```

</details>

<a id="seek-observe"></a>
## 共享引用、极值和真实零洞分别观察

更新file_test.c，使用同一只读/seed在END−1后读到f，再用CUR回退。dup别名推进后原FD查询也应得到新位置。INT64_MIN、INT64_MAX、未知whence和最终负位置都拒绝，旧offset保持；定位1024允许但不扩size，下一步越界仍拒绝，END仍返回原内容长度6。ASan/UBSan同时检查这段有符号运算没有未定义行为。

宿主检查只操作模型中的对象，不替代用户入口。posix-probe另在guest通过标准lseek观察文件300字节尾、向后读EOF、实际写入后size303和零洞，以及极值失败后当前位置303仍在。原来的“CUR未实现”观察改为这些新行为，旧K44正文及快照保留当时的接口。

先在文件检查中接入这组定位观察，再更新下面的用户程序。

在原文件与管道检查之后，使用新表打开同一 /seed，接入共享偏移、极值和内容长度不变的观察。

<!-- replace: tests/unit/file_test.c -->
<!-- before -->
```c
    airi_fd_close_all(&child,false); airi_fd_close_all(&parent,false); // 最后输入引用释放不能清空固定对象配置。
    airi_fd_init(&parent); assert(airi_fd_attach_input(&parent)); // 再次启动shell可重新使用相同输入对象。
    assert(airi_fd_input(&parent,0)); airi_fd_close_all(&parent,false); // 重复会话完整回收。
    puts("PASS RAM files/pipes: offsets, fork/exec references, sparse zero, short I/O, FIFO wrap, endpoint lifetime, exhaustion"); // 全部边界通过才发布。
    return 0; // 宿主测试成功。
}
```
<!-- after -->
```c
    airi_fd_close_all(&child,false); airi_fd_close_all(&parent,false); // 最后输入引用释放不能清空固定对象配置。
    airi_fd_init(&parent); assert(airi_fd_attach_input(&parent)); // 再次启动shell可重新使用相同输入对象。
    assert(airi_fd_input(&parent,0)); airi_fd_close_all(&parent,false); // 重复会话完整回收。
    airi_fd_init(&parent); // 单独验证一次基准读取与共享位置提交。
    assert(airi_fd_open(&parent, "/seed", AIRI_OPEN_READ) == 0); // 内容长度6，偏移0。
    assert(airi_fd_seek_from(&parent, 0, -1, 2) == 5 && airi_fd_read(&parent, 0, data, 1, false, 0) == 1 && data[0] == 'f'); // END使用size而非容量。
    assert(airi_fd_seek_from(&parent, 0, -2, 1) == 4); // 当前6回退2为4。
    int alias = (int)airi_fd_dup(&parent, 0, false); // 同一对象的新引用。
    assert(alias >= 0 && airi_fd_seek_from(&parent, (unsigned)alias, 1, 1) == 5 && airi_fd_seek_from(&parent, 0, 0, 1) == 5); // dup任一表项更新都反映在共享字段。
    assert(airi_fd_seek_from(&parent, 0, INT64_MIN, 1) == -22 && airi_fd_seek_from(&parent, 0, INT64_MAX, 1) == -22); // 极值差不做未定义有符号运算。
    assert(airi_fd_seek_from(&parent, 0, -7, 2) == -22 && airi_fd_seek_from(&parent, 0, 0, 99) == -22 && airi_fd_seek_from(&parent, 0, 0, 1) == 5); // 所有失败保持原5。
    assert(airi_fd_seek_from(&parent, 0, 1024, 0) == 1024 && airi_fd_seek_from(&parent, 0, 1, 1) == -22 && airi_fd_seek_from(&parent, 0, 0, 2) == 6); // 最终位置上限与内容长度分别维护，定位不扩size。
    assert(airi_fd_seek_from(&parent, 1, 0, 0) == -29 && airi_fd_seek_from(&parent, AIRI_FD_COUNT, 0, 0) == -9); // 终端不可定位与坏FD分开。
    airi_fd_close_all(&parent, false); assert(!airi_files_open_count()); // 新观察不泄漏打开对象。
    puts("PASS RAM files/pipes: offsets/signed seek, fork/exec references, sparse zero, short I/O, FIFO wrap, endpoint lifetime, exhaustion"); // 全部边界通过才发布。
    return 0; // 宿主测试成功。
}
```

<details>
<summary>在原 libc 探针里加入三种定位</summary>

<!-- replace: labs/airios/posix-probe.c -->
<!-- before -->
```c
        return 235; // 不让包装破坏原内核错误原子性。
    if (pread(fd, output, 1, -1) != -1 || errno != EINVAL || lseek(fd, 0, SEEK_CUR) != -1 || errno != ENOSYS) // 本地负参数和当前未实现操作明确区分。
        return 236; // 不虚构完整POSIX定位。
    if (close(fd) || close(fd) != -1 || errno != EBADF || open("/missing", O_RDONLY) != -1 || errno != ENOENT || open("/seed", O_ACCMODE) != -1 || errno != EINVAL) // 真实内核错误和库参数错误都转换为-1+正errno。
```
<!-- after -->
```c
        return 235; // 不让包装破坏原内核错误原子性。
    if (pread(fd, output, 1, -1) != -1 || errno != EINVAL || lseek(fd, 0, SEEK_CUR) != 3 || lseek(fd, -1, SEEK_CUR) != 2) // 显式读偏移不能为负，当前位置的合法负差值却应成功。
        return 236; // 参数的意义不同，不能统一拒绝所有负数。
    if (lseek(fd, -1, SEEK_END) != 299 || read(fd, output, 1) != 1 || output[0] != input[299] || lseek(fd, 10, SEEK_END) != 310 || read(fd, output, 1) != 0 || lseek(fd, 0, SEEK_END) != 300) // 文件尾、定位后EOF与不扩文件分别观察。
        return 252; // 容量1024不能当作当前内容尾。
    if (lseek(fd, 302, SEEK_SET) != 302 || write(fd, "Q", 1) != 1 || pread(fd, output, 3, 300) != 3 || output[0] || output[1] || output[2] != 'Q') // 真正写入才扩size并清零两字节洞。
        return 253; // 不允许暴露原来未写的旧内容。
    if (lseek(fd, -304, SEEK_END) != -1 || errno != EINVAL || lseek(fd, INT64_MIN, SEEK_CUR) != -1 || errno != EINVAL || lseek(fd, INT64_MAX, SEEK_CUR) != -1 || errno != EINVAL || lseek(fd, 0, 99) != -1 || errno != EINVAL || lseek(fd, 0, SEEK_CUR) != 303) // 最小/最大差值与非法基准不能修改旧位置。
        return 254; // 不在有符号加法或对最小整数取负中产生UB。
    airi_puts("[LIBC_SEEK_OK] set=1 cur=1 end=1 signed=checked hole=zero failure=unchanged\n"); // 新语义由guest实际核对。
    if (close(fd) || close(fd) != -1 || errno != EBADF || open("/missing", O_RDONLY) != -1 || errno != ENOENT || open("/seed", O_ACCMODE) != -1 || errno != EINVAL) // 真实内核错误和库参数错误都转换为-1+正errno。
```

</details>

shell_test在真实libc命令的输出中额外要求LIBC_SEEK_OK，再继续原短I/O、错误槽和成功exec检查；其他用户、输入、服务和设备路径保持完整回归。

在本次 libc_output 中额外要求 LIBC_SEEK_OK，其余 I/O、errno 与 exec 检查保留。

<!-- replace: scripts/shell_test.py -->
<!-- before -->
```python
                assert 'ELF TLS size or alignment is unsupported' in ctls_output # 超限真实样本必须在装载器拒绝。
                offset=len(text); wire.sendall(b'libc\n'); text=wait('[SHELL_COMMAND_DONE] name=libc code=0',offset) # 用户库转换真实内核结果，errno来自编译器TLS。
                libc_output=text[offset:] # 不使用旧映像或启动期输出。
                assert '[LIBC_IO_OK] short=256 pipe=64 eof=zero offset=preserved bad_buffer=unchanged' in libc_output # 正常、短操作和坏缓冲区均由guest验证。
                assert '[LIBC_ERRNO_OK] initial=0 fork=copied preempt=private success=preserved exec=reset' in libc_output and '[LIBC_EXEC_RESET_OK] errno=zero cloexec=closed' in libc_output # 同一身份成功exec重置错误并关闭表项。
                offset=len(text); wire.sendall(b'vector\n'); text=wait('[SHELL_COMMAND_DONE] name=vector code=0',offset) # 散布缓冲必须由真实内核边界校验后完成一次文件操作。
```
<!-- after -->
```python
                assert 'ELF TLS size or alignment is unsupported' in ctls_output # 超限真实样本必须在装载器拒绝。
                offset=len(text); wire.sendall(b'libc\n'); text=wait('[SHELL_COMMAND_DONE] name=libc code=0',offset) # 用户库转换真实内核结果，errno来自编译器TLS。
                libc_output=text[offset:] # 不使用旧映像或启动期输出。
                assert '[LIBC_SEEK_OK] set=1 cur=1 end=1 signed=checked hole=zero failure=unchanged' in libc_output # 相对定位、极值失败和真实零洞均由guest观察。
                assert '[LIBC_IO_OK] short=256 pipe=64 eof=zero offset=preserved bad_buffer=unchanged' in libc_output # 正常、短操作和坏缓冲区均由guest验证。
                assert '[LIBC_ERRNO_OK] initial=0 fork=copied preempt=private success=preserved exec=reset' in libc_output and '[LIBC_EXEC_RESET_OK] errno=zero cloexec=closed' in libc_output # 同一身份成功exec重置错误并关闭表项。
                offset=len(text); wire.sendall(b'vector\n'); text=wait('[SHELL_COMMAND_DONE] name=vector code=0',offset) # 散布缓冲必须由真实内核边界校验后完成一次文件操作。
```

全部修改完成后运行：

<!-- run -->
```sh
./airios build # 新37号调用承接有符号差值，旧绝对入口保留。
./airios test # 宿主运算边界与真实用户定位、原有服务和I/O一起运行。
```

Mac默认仍是旧Python时给命令前加 `PATH=/opt/homebrew/bin:$PATH`。交互 `./airios run`，输入 `run sh`，再输入libc，新增观察先于原I/O成功行：

```text
[LIBC_SEEK_OK] set=1 cur=1 end=1 signed=checked hole=zero failure=unchanged
[LIBC_IO_OK] short=256 pipe=64 eof=zero offset=preserved bad_buffer=unchanged
```

SEEK_END此处得到的是RAM节点的内容长度，不是磁盘大小；位置310的EOF也不表示已存在310字节内容。seek只改变打开对象偏移，既不预分配页、不写数据，也不执行fsync。后续真正文件系统还要分别实现容量、稀疏分配与持久化语义。

到此，源程序可以用三种基准定位，错误转换与向量前缀继续保持。线程、futex、完整用户堆和C++运行时仍在后续，Linux实验与真实板状态另行记录。

