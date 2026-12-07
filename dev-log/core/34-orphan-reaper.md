# K34 · 父进程退出后，继续运行并回收它的孩子

K33 的用户 shell 等到 `demo` 退出，收走它的退出码，再显示下一次提示符。假如 `demo` 再创建一个孩子，并在这个孩子之前退出，shell 仍只等待自己直接启动的程序。孩子以后退出时，不再有父进程来取走它的状态。K33 要等整次用户会话结束才会收走这些遗留资源，在只有八个进程槽的系统里，仍运行的 shell 很快就会无法启动新程序。

本章在 `sh>` 输入 `orphans`。每一轮让中间一代先退出或后退出，再观察它的孩子还能够通过管道送回一个字节，或者已经退出并等待回收。内核把已没有父进程的孩子接到自己名下，等孩子不再使用原有的页表和内核栈再释放它们。一个用户会话连续完成二十四轮，过程无需退出 shell。

<a id="orphan-handoff"></a>
## 退出父进程时，把孩子交给谁

K22 已将退出与资源释放分开：ZOMBIE 保留退出状态，REAP_PENDING 表示状态已不需要保留，但仍须等执行离开该进程的内核栈。K29 的启动服务栈提供另一个安全执行位置。本节沿用这套时序，只补上“谁还会取退出状态”的判断。

设用户 shell 是 S，它启动的程序是 A，A 再创建 B，B 创建 C。A 等待 B，但 B 没有等待 C 就退出。B 的退出码仍属于 A，不能丢弃；C 的原父已经无法 wait，内核将 C 的 `parent` 改为 0。这里的 0 是“由内核负责回收”的身份标记，进程表里没有一个 PID 为 0 的用户进程。C 不会变成 A 的可 wait 孩子，A 对直接孩子的语义保持原样。

父退出时分别处理孩子的状态：

- C 仍在运行、可运行或等待 I/O：只改变父身份，保留页面、FD 和等待请求；条件满足后按原现场继续。
- C 已经是 ZOMBIE：再没有用户会读取它的退出状态，改为 REAP_PENDING。
- C 已经是 REAP_PENDING：保留延后回收资格，不在父退出的调用链中另做一遍释放。

C 将来自己退出时，若查不到活父进程，也直接登记 REAP_PENDING。此时 CPU 仍在 C 的内核栈上，`exit_current` 只能登记；`collect_pending` 之后在别的进程陷入栈或长期启动服务栈上清理它。这个函数原来已经跳过 `current`，所以不会把正在执行的调用链归还页池。当前会话根仍由 `launch` 保留至会话末尾，以取得它的统计；本节没有把它改成永久 init。

```mermaid
flowchart LR
  P["B exit：A 仍可 wait B"] --> C["C.parent = 0"]
  C --> L["活 C 保留运行或等待状态"]
  C --> Z["僵尸 C → REAP_PENDING"]
  L --> X["C 退出 → REAP_PENDING"]
  X --> R["离开 C 的栈后 collect_pending"]
  Z --> R
  R --> F["页、页表、内核栈与槽归还"]
```

**在现有 `kernel/process/user.c` 中完成下面四组局部修改。** 每组第一块是旧文本，第二块是替换内容；只敲第二块，不把两块同时加入文件。未列出的函数保持 K33 的内容。先加入映像声明和目录项，让内核稍后能按 `orphans` 找到同一份用户 ELF。

<!-- replace: kernel/process/user.c -->
<!-- before -->
```c
extern const uint8_t airi_process_elf_start[], airi_process_elf_end[]; // 新的fork/wait和抢占工作负载。
```
<!-- after -->
```c
extern const uint8_t airi_process_elf_start[], airi_process_elf_end[]; // 新的fork/wait和抢占工作负载。
extern const uint8_t airi_orphans_elf_start[], airi_orphans_elf_end[]; // 持续会话中的孤儿回收与槽复用演示。
```

<!-- replace: kernel/process/user.c -->
<!-- before -->
```c
    {"sh", airi_shell_elf_start, airi_shell_elf_end}, // 独占串口输入的可选用户程序。
```
<!-- after -->
```c
    {"sh", airi_shell_elf_start, airi_shell_elf_end}, // 独占串口输入的可选用户程序。
    {"orphans", airi_orphans_elf_start, airi_orphans_elf_end}, // 不结束根会话也能回收退出的孤儿。
```

接着完整替换 `collect_pending`。回收条件仍是 REAP_PENDING 且不是当前进程；新增的局部 `pid` 和 `orphan` 在 cleanup 清空控制块之前保存。只有实际清理完成，才为托管对象发布 `[ORPHAN_REAP]`，普通父进程 wait 的回收不进入这项计数。

<!-- replace: kernel/process/user.c -->
<!-- before -->
```c
static void collect_pending(void) { // 在其他用户陷入栈或启动服务栈上回收，跳过仍在使用的当前进程栈。
    for (unsigned i = 0; i < PROCESS_COUNT; ++i) // 回收父进程已取得状态的孩子。
        if (&processes[i] != current && processes[i].state == USER_REAP_PENDING) // 当前真正运行的内核栈不能在此回收。
            cleanup(&processes[i]); // 非活动根和已离开的内核栈可安全解除。
}
```
<!-- after -->
```c
static void collect_pending(void) { // 在其他用户陷入栈或启动服务栈上回收，跳过仍在使用的当前进程栈。
    for (unsigned i = 0; i < PROCESS_COUNT; ++i) // 遍历已取得延后回收资格的进程，包括用户 wait 后的孩子与内核托管孤儿。
        if (&processes[i] != current && processes[i].state == USER_REAP_PENDING) { // 当前真正运行的内核栈不能在此回收。
            unsigned pid = processes[i].pid; // cleanup清零控制块前保存诊断身份。
            bool orphan = processes[i].parent == 0; // 用户wait回收与内核托管回收分开观察。
            cleanup(&processes[i]); // 非活动根和已离开的内核栈可安全解除。
            if (orphan) // 不把普通父wait冒充自动托管。
                airi_log("[ORPHAN_REAP] pid=%u released=1", pid); // 只在内存和FD资源实际释放后发布。
        }
}
```

最后完整替换 `exit_current`。退出者先关闭自己的文件和异步身份，再把直接孩子的父身份改为 0；活孩子的运行或等待状态保留，已经退出的孩子才取得延后回收资格。随后再判断退出者自己是否还有活父进程，并沿原来的 wait 唤醒与调度路径离开当前栈。会话根仍保留到 launch 收尾，新增分支不提前清掉它的统计。

<!-- replace: kernel/process/user.c -->
<!-- before -->
```c
static struct airi_trap_frame *exit_current(int code) { // CPU还在当前进程内核栈上，先结束身份而不释放栈。
    struct user_process *p = current; // 当前退出者的稳定控制块。
    if (p->async_owned) { // 用户身份结束，不能把旧CQ交给之后复用的进程槽。
        airi_async_close(p->pid); // QUEUED撤销，ACTIVE内核副本保持到收集。
        p->async_owned = false; // cleanup不重复关闭未来的新epoch。
    }
    airi_fd_close_all(&p->files, false); // exit立即释放文件，僵尸只保留等待状态与待回收内存。
    p->exit_code = code; // 保存给父进程wait读取。
    p->state = USER_ZOMBIE; // 不再运行，但资源和状态尚存在。
    if (p->pid == root_pid) // 整个会话的结果以最初根用户为准。
        session_result = code; // 孩子退出不改变根结果。
    struct user_process *parent = find_pid(p->parent); // 父身份可能已退出或不存在。
    if (parent && parent->state == USER_WAITING && (parent->wait_target == -1 || (uint64_t)parent->wait_target == p->pid)) { // 只有真正等待此孩子的父进程可以被唤醒。
        bool copied = !parent->wait_status || copy_user(parent, &code, parent->wait_status, sizeof(code), true); // 通过父进程自己的页表写结果。
        parent->frame->rax = copied ? p->pid : (uint64_t)-14ll; // 返回子PID或明确地址错误。
        parent->state = USER_RUNNABLE; // 结果形成后才公开可运行状态。
        parent->wait_target = 0; // 这一次等待已经结束。
        parent->wait_status = 0; // 不保留用户局部对象的过期地址。
        if (copied) // 地址错误时保留僵尸，让父进程能用有效指针重试。
            p->state = USER_REAP_PENDING; // 下一次别的用户陷入后才能释放本次仍在用的内核栈。
    }
    airi_log("[USER_EXIT] pid=%u code=%d user_ticks=%u", p->pid, code, p->user_ticks); // 正常系统调用上下文记录身份结果。
    return schedule(REASON_EXIT); // 子进程或父进程可继续，未必立刻回启动栈。
}
```
<!-- after -->
```c
static struct airi_trap_frame *exit_current(int code) { // CPU还在当前进程内核栈上，先结束身份而不释放栈。
    struct user_process *p = current; // 当前退出者的稳定控制块。
    if (p->async_owned) { // 用户身份结束，不能把旧CQ交给之后复用的进程槽。
        airi_async_close(p->pid); // QUEUED撤销，ACTIVE内核副本保持到收集。
        p->async_owned = false; // cleanup不重复关闭未来的新epoch。
    }
    airi_fd_close_all(&p->files, false); // exit立即释放文件，僵尸只保留等待状态与待回收内存。
    p->exit_code = code; // 保存给父进程wait读取。
    p->state = USER_ZOMBIE; // 不再运行，但资源和状态尚存在。
    if (p->pid == root_pid) // 整个会话的结果以最初根用户为准。
        session_result = code; // 孩子退出不改变根结果。
    for (unsigned i = 0; i < PROCESS_COUNT; ++i) { // 父退出时交接全部直接孩子，不等待整次会话收拢。
        struct user_process *child = &processes[i]; // 活孩子和未收的僵尸都可能仍引用此父PID。
        if (child->state == USER_UNUSED || child->parent != p->pid) // 只接管本次退出者真正拥有的孩子。
            continue; // 不改其他父子关系。
        child->parent = 0; // PID0表示内核托管者，不是可运行的用户进程。
        if (child->state == USER_ZOMBIE) // 父已无法取得这份退出状态。
            child->state = USER_REAP_PENDING; // 下一条安全内核栈回收，不让僵尸永久占槽。
        airi_log("[ORPHAN_ADOPT] pid=%u former_parent=%u finished=%u", child->pid, p->pid, child->state == USER_REAP_PENDING); // 活孩子仍正常调度或等待。
    }
    struct user_process *parent = find_pid(p->parent); // 父身份可能已退出或不存在。
    if (p->pid != root_pid && (!parent || parent->state == USER_ZOMBIE || parent->state == USER_REAP_PENDING)) { // 会话根的统计保留到launch结束；普通孤儿无需用户wait。
        p->parent = 0; // 不再保留已失效的用户父PID。
        p->state = USER_REAP_PENDING; // 当前栈仍在使用，只登记延后回收资格。
        airi_log("[ORPHAN_EXIT] pid=%u code=%d deferred=1", p->pid, code); // 真正释放发生在离开此栈后。
    }
    if (parent && parent->state == USER_WAITING && (parent->wait_target == -1 || (uint64_t)parent->wait_target == p->pid)) { // 只有真正等待此孩子的父进程可以被唤醒。
        bool copied = !parent->wait_status || copy_user(parent, &code, parent->wait_status, sizeof(code), true); // 通过父进程自己的页表写结果。
        parent->frame->rax = copied ? p->pid : (uint64_t)-14ll; // 返回子PID或明确地址错误。
        parent->state = USER_RUNNABLE; // 结果形成后才公开可运行状态。
        parent->wait_target = 0; // 这一次等待已经结束。
        parent->wait_status = 0; // 不保留用户局部对象的过期地址。
        if (copied) // 地址错误时保留僵尸，让父进程能用有效指针重试。
            p->state = USER_REAP_PENDING; // 下一次别的用户陷入后才能释放本次仍在用的内核栈。
    }
    airi_log("[USER_EXIT] pid=%u code=%d user_ticks=%u", p->pid, code, p->user_ticks); // 正常系统调用上下文记录身份结果。
    return schedule(REASON_EXIT); // 子进程或父进程可继续，未必立刻回启动栈。
}
```

这四组修改只接入托管与目录。`airi_orphans_elf_start/end` 还没有由包装汇编提供，先完成下面的用户程序、ELF 构建与映像接入，再编译运行。

`[ORPHAN_ADOPT]` 在父退出时发布，`finished=1` 表示孩子已经具备回收资格；`finished=0` 表示它还要继续运行。`[ORPHAN_EXIT]` 表示活孤儿后来退出。只有 `cleanup` 完成后才出现 `[ORPHAN_REAP] released=1`，因此三个记录分别对应身份交接、停止执行和资源释放，不能互相代替。用户 wait 取走状态的普通孩子不计入孤儿回收记录。

<a id="orphan-pipes"></a>
## 在同一会话中反复制造两种退出顺序

新建 `labs/airios/orphans.c`。程序 A 每轮建立两根阻塞管道，再 fork 中间父 B，由 B fork 孙 C。`gate` 由 A 写一个放行字节，`report` 由 C 写一个报告字节；关闭各进程不用的端点，使真正的引用关系决定 EOF 和 EPIPE。B 退出只关闭 B 的表项，C 自己继承的引用仍然有效。

偶数轮中，读 gate 的是 C。B 创建它以后直接退出，A 先 wait 取得 B 的退出码 31，才向 gate 写放行字节。因此 B 退出时，C 仍停在自己的 read 中；父身份交接不能撤销这次等待。放行以后，C 从原调用继续，向 report 写 L，再退出 17。

奇数轮把 gate 交给 B 等待，让 C 先向 report 写 Z 并退出。A 收到 Z 后让出四个 PIT tick，再放行 B；B 随后退出，内核应将已经是僵尸的 C 改为 REAP_PENDING。Z 只证明报告已写出，四个 tick 也只是给予执行机会，实际顺序还要由 `[ORPHAN_ADOPT] finished=1` 确认。

`pass_ticks()` 通过 `airi_ticks()` 观察时间，每轮用 `airi_yield()` 让出 CPU。A 取得报告和 B 的退出状态后再让出四个节拍，C 有机会退出，内核也有机会在另一份内核栈上回收 C 的资源。A 随后用 `airi_waitpid(-1, &status)` 检查自己已经没有直接孩子。先敲入创建两个管道、由 B 创建 C 并退出的部分，根进程的观察步骤随后追加。

<!-- write: labs/airios/orphans.c -->
```c
#include <airi_libc.h> // 用户只能通过既有进程、管道和时钟ABI观察托管。
static void pass_ticks(unsigned count) { // 给其他用户真实时间片，不拿主机sleep冒充guest执行。
    uint64_t start = airi_ticks(); // PIT提供单调事件基准。
    while (airi_ticks() - start < count) // 等待本轮有界时间，不依赖CPU执行速度。
        airi_yield(); // 让已就绪的孙进程完成退出与延后清理。
}
static int round_trip(unsigned finished) { // 两条路径分别覆盖先退出的僵尸和仍在等待的孤儿。
    unsigned gate[2], report[2]; // gate控制放行，report只传本轮一个完成字符。
    if (airi_pipe(gate, 0) || airi_pipe(report, 0)) // 一次最多四个额外FD，所有失败都以退出收拢。
        return 101; // 不用未初始化端点继续fork。
    long middle = airi_fork(); // 根持久运行，中间父进程将在本轮提前退出。
    if (middle < 0) // 槽泄漏会使后续轮次在此失败。
        return 102; // 不重试掩盖资源耗尽。
    if (!middle) { // 中间父进程拥有独立页，管道对象仍共享。
        airi_close(gate[1]); // 只有根负责放行。
        airi_close(report[0]); // 只有根读取报告。
        long leaf = airi_fork(); // 真正需要托管的孙进程。
        if (leaf < 0) // 上一轮没回收将逐渐耗尽八槽表。
            airi_exit(103); // 根wait取得明确错误。
        if (!leaf) { // 孙进程不会被根的waitpid直接回收。
            char value = 'L'; // 活孤儿得到放行后报告。
            if (!finished && airi_read(gate[0], &value, 1) != 1) // 等根已经wait中间父后才继续，确保发生活孤儿交接。
                airi_exit(104); // 不能把管道错误当放行。
            value = finished ? 'Z' : 'L'; // 区分两种实际运行路径。
            if (airi_write(report[1], &value, 1) != 1) // 一字节报告，不假设父退出会杀孩子。
                airi_exit(105); // 短写或错误明确失败。
            airi_exit(17); // 故意不由中间父wait，测试内核托管。
        }
        if (finished) { // 让孙先退出为僵尸，中间父再退出。
            char release; // 根先观察报告与时间片，再写放行字符。
            if (airi_read(gate[0], &release, 1) != 1) // 真阻塞，不能在孙之前抢先结束。
                airi_exit(106); // 错误不继续发布正常退出码。
        }
        airi_exit(31); // 不wait孙，FD由exit关闭，孙的引用仍有效。
    }
```

**追加 A 在两种退出顺序中的操作。** 如果这轮让 C 先退出，A 先从 `report[0]` 收到 `Z`，再向 `gate[1]` 送 `!`，让等待的 B 退出。另一轮 A 先等到 B 的退出码 31，才通过 `gate[1]` 放行 C，读回 `L`。若 A 还能通过 wait 收到任何状态，说明直接孩子关系或托管记录没有正确更新。

<!-- append: labs/airios/orphans.c -->
```c
    airi_close(gate[0]); // 根不读取放行管道。
    airi_close(report[1]); // 根不持有报告写端，能正确看到异常EOF。
    char value = 0; // 只接受本轮实际报告。
    if (finished) { // 先确保孙已运行，再让中间父退出。
        if (airi_read(report[0], &value, 1) != 1 || value != 'Z') // 报告来自孙的用户代码。
            return 107; // 不能用旧字节满足本轮。
        pass_ticks(4); // 让出四个 PIT tick 供孙继续执行 exit，实际僵尸状态由 finished=1 核对。
        if (airi_write(gate[1], "!", 1) != 1) // 放行中间父，不影响已经结束的孙。
            return 108; // 无读者等错误不能忽略。
    }
    int status = -1; // 中间父自己的退出结果。
    if (airi_waitpid(middle, &status) != middle || status != 31) // 根只能wait直接孩子，不知道孙的PID也能继续。
        return 109; // 子孙错误和槽耗尽使本轮明确失败。
    if (!finished) { // 中间父确认退出后，孙必须仍可继续执行。
        if (airi_write(gate[1], "!", 1) != 1 || airi_read(report[0], &value, 1) != 1 || value != 'L') // 管道引用跨父退出保持。
            return 110; // 活孤儿未正确保留运行或等待状态。
    }
    airi_close(gate[1]); // 根不保留跨轮引用。
    airi_close(report[0]); // 所有报告字节已消费。
    pass_ticks(4); // 孤儿退出后给内核下一条安全栈回收机会。
    if (airi_waitpid(-1, &status) != -10) // 托管者是内核PID0，不偷偷把孙变成根的可wait孩子。
        return 111; // 根的普通父子语义必须保持。
    return 0; // 此时根会话仍存活，尚未触发launch末尾的统一回收。
}
```

**追加入口，把两种顺序交替跑十二次。** 如果每次退出都还留下一个进程槽，程序总会在中途的一次 `fork()` 失败，不会走到最后的成功输出。即使看到成功标记，还要用内核日志分清是哪一只孩子、在哪一轮真正完成了回收。

<!-- append: labs/airios/orphans.c -->
```c
int main(void) { // 不依赖新系统调用，复用K33前已经实现的用户库。
    for (unsigned i = 0; i < 24; ++i) { // 共二十四轮，远超过八槽表能靠一次性分配承受的数量。
        int error = round_trip(i & 1u); // 交替验证活孤儿与已结束僵尸。
        if (error) // 第一次失败立即给shell完整退出码。
            return error; // 不用重启清空资源后假装持续运行。
    }
    airi_puts("[ORPHAN_USER_OK] rounds=24 live=12 zombie=12 session=alive\n"); // 只有同一根会话连续完成才出现。
    return 0; // launch最后再核对全部页面、FD与异步静态池归还。
}
```

返回 101–111 都是本程序对具体失败位置的报告，源码旁注给出了对应操作。遇到失败会结束这次用户程序并回到 shell，管道和页面仍由既有退出路径收拢。正常路径只在全部二十四轮结束后输出 `[ORPHAN_USER_OK]`。

## 把新用户程序放入初始 ELF 目录

在 `Makefile` 末尾追加下面规则。已有通用用户 `.o` 规则会编译 `orphans.c`，这里将其与 `USER_COMMON` 中的用户入口和库链接成独立 ELF。`images.o` 的额外依赖保证先链接完成，再让 `.incbin` 读取该配置文件；目标专属 `CPPFLAGS` 只为包装对象补上文件名宏。

<!-- append: Makefile -->
```make

# 孤儿工作负载复用用户入口和库，保持独立main。
$(OUT)/user/orphans.elf: $(USER_COMMON) $(OUT)/user/orphans.o labs/airios/program.ld
# 独立静态ELF不链接宿主libc。
	$(LD) -m elf_x86_64 -nostdlib -static -z max-page-size=0x1000 -z noexecstack -T labs/airios/program.ld $(USER_COMMON) $(OUT)/user/orphans.o -o $@
# 包装必须等待此配置自己的ELF完成。
$(OUT)/labs/airios/images.o: $(OUT)/user/orphans.elf
# 汇编只读当前文件路径，不能复用另一配置产物。
$(OUT)/labs/airios/images.o: CPPFLAGS += -DAIRI_ORPHANS_ELF='"$(OUT)/user/orphans.elf"'
```

在 `labs/airios/images.S` 末尾追加文件边界。它们和开头登记的 `airi_orphans_elf_start/end` 对应：内核持有原始 ELF 字节，装载器将段复制到用户页面，CPU 随后在 ring3 执行，不把这份映像当内核函数调用。

<!-- append: labs/airios/images.S -->
```asm

.section .rodata /* 孤儿回收使用真正用户ELF，不在内核中直接执行。 */
.global airi_orphans_elf_start, airi_orphans_elf_end /* 初始目录只持有完整输入字节。 */
airi_orphans_elf_start: /* 文件头起点。 */
.incbin AIRI_ORPHANS_ELF /* 当前配置的独立ELF。 */
airi_orphans_elf_end: /* 文件半开右端。 */
```

<a id="orphan-observation"></a>
## 从 UART 运行并核对真正的回收位置

先构建并运行默认串口目标，在 `airi>` 输入 `run sh`，进入用户 shell 后输入 `orphans`。可以在同一个 shell 中再次输入 `orphans`，再运行 `hello`，最后 `exit` 回监控台。父进程退出后的 C 仍应能报告，未收的僵尸也应被清掉。

```sh
./airios build # 构建当前配置的新用户ELF与内核镜像。
./airios run # 在UART输入run sh，再输入orphans、hello、exit；Ctrl-A X结束QEMU。
```

正常命令的结束记录为：

```text
[ORPHAN_USER_OK] rounds=24 live=12 zombie=12 session=alive
[SHELL_COMMAND_DONE] name=orphans code=0
```

一次实测中，`[ORPHAN_ADOPT] pid=41 former_parent=40 finished=0` 出现时，孩子 41 仍能运行。放行后它以 17 退出，同一个 PID 再收到 `[ORPHAN_REAP] released=1`。下一轮孩子 43 被接管时已是 `finished=1`，随后可以直接回收。二十四条回收行都出现在本次 shell 命令完成以前，其中十二次是活孩子稍后退出，另十二次在父亲退出前已结束。下次运行时用本轮的实际 PID 关联这些记录。

**在 `scripts/shell_test.py` 的程序测试循环之后插入 `orphans`。** 脚本发出一条新的串口命令，沿用 K33 的 `wait()` 等该程序返回 0，并把本次 `offset` 以后的输出交给计数。若缺少回收行，查看启用超时前已经写出的 `artifacts/shell-normal/serial.log`。成功时脚本继续从同一个 shell 查询程序目录。

<!-- replace: scripts/shell_test.py -->
<!-- before -->
```python
                for request,marker in [('storage','[STORAGE_USER_OK]'),('recover','[RECOVERY_USER_OK]'),('files','[FILES_USER_OK]'),('missing','exec failed: -2'),('broken','exec failed: -8'),('hello','[ELF_USER_OK]')]: # 正常、坏名字、坏ELF后仍可运行。
                    offset=len(text); wire.sendall((request+'\n').encode()); text=wait('[SHELL_COMMAND_DONE] name='+request+' ',offset) # 完整孩子退出才开始下一条。
                    assert marker in text[offset:] # 必须来自本条命令。
                offset=len(text); wire.sendall(b'programs\n'); text=wait('[USER_SHELL_PROMPT]',offset) # 用户查询来自真实注册目录。
```
<!-- after -->
```python
                for request,marker in [('storage','[STORAGE_USER_OK]'),('recover','[RECOVERY_USER_OK]'),('files','[FILES_USER_OK]'),('missing','exec failed: -2'),('broken','exec failed: -8'),('hello','[ELF_USER_OK]')]: # 正常、坏名字、坏ELF后仍可运行。
                    offset=len(text); wire.sendall((request+'\n').encode()); text=wait('[SHELL_COMMAND_DONE] name='+request+' ',offset) # 完整孩子退出才开始下一条。
                    assert marker in text[offset:] # 必须来自本条命令。
                offset=len(text); wire.sendall(b'orphans\n'); text=wait('[SHELL_COMMAND_DONE] name=orphans code=0',offset) # 同一用户shell持续服务，不靠返回monitor收拢孙进程。
                orphan_output=text[offset:] # 只核对本条命令的身份记录。
                assert '[ORPHAN_USER_OK] rounds=24 live=12 zombie=12 session=alive' in orphan_output # 超过八槽容量仍能连续fork。
                assert len(re.findall(r'\[ORPHAN_REAP\] pid=\d+ released=1',orphan_output))==24 # 不是launch收尾清空表冒充托管。
                assert len(re.findall(r'\[ORPHAN_ADOPT\].*finished=1',orphan_output))==12 # 先成为僵尸再失去父的路径实际运行。
                assert len(re.findall(r'\[ORPHAN_EXIT\]',orphan_output))==12 # 活孤儿放行后正常退出。
                offset=len(text); wire.sendall(b'programs\n'); text=wait('[USER_SHELL_PROMPT]',offset) # 用户查询来自真实注册目录。
```

**更新同一函数最后保存的结果。** 只有这二十四次回收已经发生、shell 还能退出并将串口交还监控台时，结果文件才带上 `orphan_rounds`。若命令返回 0 而先前的计数不对，脚本会在前面停止，保留日志供逐轮找出漏回收的孩子。

<!-- replace: scripts/shell_test.py -->
<!-- before -->
```python
                assert 'after-shell' in text[offset:] # 不只是退出而丢了后续UART。
                result={'passed':True,'ring3_shell':True,'ram_file_and_device_readback':True,'other_user_during_cq_wait':True,'qmp_iops':1,'error_exec_survived':True,'returned_to_monitor':True} # 只发布已观察事实。
                result_path.write_text(json.dumps(result,indent=2)+'\n'); print('PASS user shell: alloc/file/async wait/other task/CQ/readback, failed exec, return to monitor') # 阶段演示实际完成。
```
<!-- after -->
```python
                assert 'after-shell' in text[offset:] # 不只是退出而丢了后续UART。
                result={'passed':True,'ring3_shell':True,'ram_file_and_device_readback':True,'other_user_during_cq_wait':True,'qmp_iops':1,'error_exec_survived':True,'returned_to_monitor':True,'orphan_rounds':24} # 只发布已观察事实。
                result_path.write_text(json.dumps(result,indent=2)+'\n'); print('PASS user shell: alloc/file/async wait/other task/CQ/readback, failed exec, return to monitor') # 阶段演示实际完成。
```

<!-- run -->
```sh
./airios test # 完整启动与输入回归；真实shell中另核对二十四轮孤儿回收。
```

本节的 Linux 对照先回到 L03：父等待退出状态与进程内存的释放是不同动作。本实现的托管者是内核 PID0 标记；Linux 的孤儿接管还涉及 init、subreaper 与命名空间，不能把这里的规则当成它们的完整语义。P7 后续将建立自己的常驻 init，并让服务生命周期脱离演示会话；网络、线程和 C++ runtime 仍未由本节提供。
