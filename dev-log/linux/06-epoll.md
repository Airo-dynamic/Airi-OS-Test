# L06 · 用 epoll 等连接就绪，再用 recv 和 send 推进读写

从 L05 的学习目录继续。这次在 x86-64 Linux 上开一条只经过本机的 TCP 连接。发送端发出 `abc`，接收端收到一次 `EPOLLIN` 后，先用 `recv()` 只取一个字节 `a`。如果此时再等一次通知，什么时候还会得到事件？一直等不到时，剩下的 `bc` 又在哪里？这个问题会直接影响 Reactor 的读回调应该读一次，还是一直读到本轮没有数据为止。

程序用两条新建的连接分别走一次默认的水平触发 LT 和显式的边缘触发 ET。随后再开一条连接，让发送端在对端暂不读取时连续发送，看看 `send()` 接受了多少，什么时候必须事后再发。三次连接都由同一个 Linux 进程创建。本章写的程序因此既能决定何时读写，又能打印每次等待或读写的实际结果。

<a id="epoll-pair"></a>
## 两个连接端，各自有接收缓冲区和发送进度

在学习目录根下用 `mkdir -p labs/linux/p5-epoll` 建立本次的实验目录，再新建 `labs/linux/p5-epoll/epoll.c`。文件开头先引入 Linux 的套接字和 epoll 接口。`require()` 在系统调用失败或观察条件不符时结束进程，`now_ms()` 用单调时钟算经过的毫秒，等待到达和等待发送进展时都用这一路时间决定何时停止。

<!-- write: labs/linux/p5-epoll/epoll.c -->
```c
#define _GNU_SOURCE // 暴露Linux的epoll与非阻塞socket扩展。
#include <stdio.h> // 主机输出用于保存真实观察。
#if defined(__linux__) && defined(__x86_64__) // 与个人Linux实验目标一致。
#include <arpa/inet.h> // loopback地址和端口字节序。
#include <errno.h> // EAGAIN/EINTR来自当前失败调用。
#include <fcntl.h> // 把已建立的连接改为非阻塞。
#include <poll.h> // 仅用于等待初始三个字节到达。
#include <stdlib.h> // exit与错误出口。
#include <string.h> // 初始化待发字节。
#include <sys/epoll.h> // Linux就绪集合。
#include <sys/ioctl.h> // FIONREAD观察当前接收字节数。
#include <sys/socket.h> // 本机TCP连接。
#include <time.h> // 单调截止时间不受时钟校准影响。
#include <unistd.h> // close/read。
static void require(int yes, const char *what) { // 条件失败立即停止，不继续制造成功标记。
    if (!yes) { perror(what); exit(1); } // 同时保留最近系统错误，逻辑断言另有明确名称。
}
static long long now_ms(void) { // 为所有循环提供总预算。
    struct timespec t; require(clock_gettime(CLOCK_MONOTONIC, &t) == 0, "clock"); // 查询实际单调时钟。
    return (long long)t.tv_sec * 1000 + t.tv_nsec / 1000000; // 纳秒换成毫秒。
}
```

`pair()` 会给同一个调用者两个已连接的文件描述符 `fd[0]` 和 `fd[1]`。它先创建监听套接字，用 `bind()` 把它限定在本机的 `127.0.0.1`。`sockaddr_in a` 没有为 `sin_port` 指定值，C 初始化时将这项设为 0。这样由 Linux 选择空闲端口，`getsockname()` 将实际地址写回同一份 `a`，随后 `connect()` 使用这个地址。`accept4()` 返回另一端，两个连接端在 `close(listener)` 后仍然有效。

建连时使用阻塞套接字，运行脚本为整个进程设了超时。建好以后 `fcntl(F_GETFL)` 读取各自的原标志，`F_SETFL` 写回原标志加 `O_NONBLOCK`，此后的读写在暂时不能推进时就能立即返回。连接只用于回环实验，`fd[0]` 发出的字节由本机 Linux 送到 `fd[1]` 对应的接收缓冲。继续向 `epoll.c` 追加这段建连代码。

<!-- append: labs/linux/p5-epoll/epoll.c -->
```c
static void pair(int fd[2]) { // 私有TCP连接，不占固定端口，不访问外网。
    int listener = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0); // 仅监听当前实验。
    require(listener >= 0, "listener"); // 缺资源立即失败。
    struct sockaddr_in a = {.sin_family=AF_INET, .sin_addr.s_addr=htonl(INADDR_LOOPBACK)}; // port零由内核分配。
    require(bind(listener, (void *)&a, sizeof a) == 0 && listen(listener, 1) == 0, "bind/listen"); // 接受单一连接。
    socklen_t len = sizeof a; require(getsockname(listener, (void *)&a, &len) == 0, "getsockname"); // 取得实际端口。
    fd[0] = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0); // 发送端先阻塞建立本机连接。
    require(fd[0] >= 0 && connect(fd[0], (void *)&a, sizeof a) == 0, "connect"); // 外层timeout保护整个实验。
    fd[1] = accept4(listener, NULL, NULL, SOCK_CLOEXEC); require(fd[1] >= 0, "accept"); // 教学建连不混进后面的reactor。
    close(listener); // 已连接FD不依赖监听FD继续存活。
    for (int i=0; i<2; ++i) { // 两端后续都不能阻塞事件循环。
        int flags=fcntl(fd[i], F_GETFL); require(flags>=0 && fcntl(fd[i],F_SETFL,flags|O_NONBLOCK)==0,"nonblock"); // 保留原标志。
    }
}
```

接下来需要知道哪个端点值得读。调用者用 `epoll_create1()` 新建一个由内核维护的 epoll 实例，得到用来操作它的描述符 `ep`。`add()` 调用 `epoll_ctl(ep, EPOLL_CTL_ADD, fd, &e)`，将要观察的套接字和事件位登记到这个实例。`e.data.fd` 是程序随登记保存的连接身份，Linux 把这个值带回 `epoll_wait()` 的结果。在实际服务里，可以用它找到这条连接的输入状态和待发队列。本章实验只有两个连接端，调用者已经知道各自该读或该写哪一个。

`events()` 每次最多取两个事件，传入的 `ms` 是这次等待的毫秒数。返回 1 表示事件数组有一个有效条目。数据仍在套接字的接收缓冲里，调用 `recv()` 时才复制到进程提供的数组。`events()` 将遭信号中断的 `EINTR` 记成无事件，压力循环可以继续到自己的总截止。下面的对照实验要求初次等待正常返回，并逐项检查随后的等待结果。把登记与等待两个助手追加到同一份 `epoll.c`。有关内核维护的兴趣与就绪记录，见 [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)。

<!-- append: labs/linux/p5-epoll/epoll.c -->
```c
static void add(int ep, int fd, unsigned flags) { // data.fd让返回事件关联原连接。
    struct epoll_event e={.events=flags,.data.fd=fd}; // 不保存临时栈指针。
    require(epoll_ctl(ep,EPOLL_CTL_ADD,fd,&e)==0,"epoll add"); // 失败不能假装已经订阅。
}
static int events(int ep, struct epoll_event *e, int ms) { // 返回实际就绪数量。
    int n=epoll_wait(ep,e,2,ms); // 最多两个连接事件。
    require(n>=0 || errno==EINTR,"epoll wait"); return n<0?0:n; // EINTR交回外层总截止重试。
}
```

<a id="epoll-lt-et"></a>
## 只读走 a 后，为什么两次等待的结果不同

`trigger(0)` 和 `trigger(1)` 使用相同输入，各自新建连接，只改变接收端的登记条件。两者都登记 `EPOLLIN`，第二次另外设置 `EPOLLET`。`send(fd[0], "abc", 3, MSG_NOSIGNAL)` 只交出三个内容字节。如果发送因连接关闭而返回 `EPIPE`，`MSG_NOSIGNAL` 会抑制额外的 `SIGPIPE`，程序可以检查这次调用的错误。

这次发送返回 3 后，先用 `ioctl(fd[1], FIONREAD, &available)` 确认接收端已经看到全部三个字节。`ioctl()` 把内核接收缓冲中的字节数写到 `available`，数据仍留在内核。必要时用 `poll()` 暂等，再查一次，最多等两秒。等到 `available == 3`，后续观察就由同一批已经到达的 `abc` 产生。

| 两条连接都执行的操作 | LT | ET |
| --- | --- | --- |
| `abc` 到齐，第一次等 `EPOLLIN` | 返回 1 项 | 返回 1 项 |
| `recv(fd[1], bytes, 1, 0)` | 取出 `a`，内核还保存 `bc` | 取出 `a`，内核还保存 `bc` |
| 紧接着等 50 毫秒，期间没有新发送 | 可读条件仍成立，返回 1 项 | 已交过这一轮通知，通常等到超时并返回 0 |
| 主动 `recv(..., 3, ...)` 后再读一次 | 拿到 `bc`，再读得到 `EAGAIN` | 拿到 `bc`，再读得到 `EAGAIN` |

ET 让应用依靠新的就绪变化取得通知。在这个已经收齐三个字节、发送端保持安静的安排下，只读走 `a` 后继续等待可能错过仍可取的 `bc`。实际的 ET 回调要继续调用非阻塞 `recv()`，直到返回 `-1` 且 `errno` 为 `EAGAIN` 或 `EWOULDBLOCK`，才把这条连接交还给事件循环。这里两端保持打开，所以排空后得到 `EAGAIN`。如果稍后对端关闭发送方向，读尽剩余数据后 `recv()` 返回 0，含义是本方向的字节流结束。 [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html) · [recv(2)](https://man7.org/linux/man-pages/man2/recv.2.html)

把下面的 `trigger()` 追加到 `epoll.c`。`again` 保存第二次等待的返回值，程序验证这个值以后继续取出 `bc`，由实际读取确认超时后仍有数据。

<!-- append: labs/linux/p5-epoll/epoll.c -->
```c
static void trigger(int edge) { // 同样三个字节，比较LT与ET未读尽的结果。
    int fd[2]; pair(fd); int ep=epoll_create1(EPOLL_CLOEXEC); require(ep>=0,"epoll create"); // 每个模式新建连接。
    add(ep,fd[1],EPOLLIN | (edge?EPOLLET:0)); // ET需要调用者主动排空。
    require(send(fd[0],"abc",3,MSG_NOSIGNAL)==3,"send abc"); // 不在后面追加新数据。
    int available=0; long long end=now_ms()+2000; // 先保证三个字节全部到达。
    while (available!=3 && now_ms()<end) { // 避免第二个TCP包被误当ET重复通知。
        require(ioctl(fd[1],FIONREAD,&available)==0,"FIONREAD"); // 只观察，不消费。
        if (available!=3) { struct pollfd p={fd[1],POLLIN,0}; require(poll(&p,1,10)>=0,"poll arrival"); } // 到达后再做正式比较。
    }
    require(available==3,"three bytes arrived"); struct epoll_event e[2]; // 后续无新数据来源。
    require(events(ep,e,1000)==1,"first readiness"); char bytes[4]={0}; // 第一次必须有可读事件。
    require(recv(fd[1],bytes,1,0)==1 && bytes[0]=='a',"read one"); // 故意留下bc。
    int again=events(ep,e,50); require(again==(edge?0:1),"LT repeats / ET needs drain"); // LT条件仍真，ET没有新边沿。
    require(recv(fd[1],bytes,3,0)==2 && bytes[0]=='b' && bytes[1]=='c',"drain bc"); // 作者现在把遗漏数据取完。
    require(recv(fd[1],bytes,1,0)<0 && (errno==EAGAIN || errno==EWOULDBLOCK),"drain to EAGAIN"); // ET停止读取的可靠位置。
    printf("[EPOLL_%s_OK] remaining_before_drain=2 second_events=%d drained_to=EAGAIN\n",edge?"ET":"LT",again); // 记录真实返回值。
    close(ep); close(fd[0]); close(fd[1]); // 取消订阅并回收全部连接。
}
```

<a id="epoll-pressure"></a>
## 发送缓冲写满以后，下一次从哪里继续

刚才的 `bc` 已经到达对端，有时剩下的字节还停在发送进程里。新开的 `pressure()` 连接会发送 262,144 个 `x`。程序向内核把发送缓冲 `SO_SNDBUF` 请求调为 8192，实际可用量由 Linux 决定。应用有一块填满 `x` 的 4096 字节数组 `data`，每次 `send()` 最多从它读 4096 字节。

一次 `send()` 若返回 4096，`sent` 就推进 4096，表示 Linux 已接受这部分数据。若正返回小于本次请求量 `want`，只增加实际返回的部分，`shorts` 增一。随后再发时，尚待提交的总数仍是 `TOTAL - sent`。这个实验中的每个字节都是 `x`，所以后续仍可从 `data` 的开头取字节。服务要发内容各异的响应时，就用实际发送量推进当前缓冲的偏移，并保留未交给内核的后缀。如果返回 `-1/EAGAIN`，这次没有推进 `sent`，程序将 `blocked` 加一，离开发送循环，转去消费接收端。 [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)

接下来先写 `pressure()` 的连接准备和发送部分。内层循环在全部字节都交给内核，或者这次遇到背压时退出。此时仍在外层的一轮里，还要接本轮的接收操作。

<!-- append: labs/linux/p5-epoll/epoll.c -->
```c
static void pressure(void) { // 有界发送队列遇到背压后交还事件循环。
    int fd[2]; pair(fd); int small=8192; // 内核可能把请求缓冲区大小加倍，不能当精确容量。
    require(setsockopt(fd[0],SOL_SOCKET,SO_SNDBUF,&small,sizeof small)==0,"SO_SNDBUF"); // 鼓励出现实际EAGAIN。
    int ep=epoll_create1(EPOLL_CLOEXEC); require(ep>=0,"pressure epoll"); // 单循环管理发送和接收。
    add(ep,fd[0],EPOLLOUT); add(ep,fd[1],EPOLLIN|EPOLLRDHUP); // 只有尚有待发数据时订阅可写。
    enum {TOTAL=262144}; char data[4096]; memset(data,'x',sizeof data); // 相同字节便于逐块核对。
    size_t sent=0,received=0; unsigned blocked=0,shorts=0; int shut=0,eof=0; // 偏移和半关闭各有独立状态。
    long long end=now_ms()+10000; // 即使丢失推进条件也不能无限运行。
    while (!eof && now_ms()<end) { // 每轮先尝试发送，满后立刻处理接收端。
        while (sent<TOTAL) { // 不把一次send当成完整消息。
            size_t want=TOTAL-sent; if (want>sizeof data) want=sizeof data; // 限制本次借用范围。
            ssize_t n=send(fd[0],data,want,MSG_NOSIGNAL); // 数据在调用返回前保持有效。
            if (n>0) { sent+=(size_t)n; shorts+=(size_t)n<want; continue; } // 仅推进已接受前缀。
            if (n<0 && errno==EINTR) continue; // 被信号打断尚无进度可重试。
            require(n<0 && (errno==EAGAIN || errno==EWOULDBLOCK),"send pressure"); ++blocked; break; // 满了交回reactor。
        }
```

### 发送一端结束以后，读完对方最后的字节

从发送部分继续时，先看 `sent`。如果只完成了一部分，发送端保留 `EPOLLOUT` 登记，接收端先取走已经到达的字节。如果 `sent == TOTAL`，Linux 已经接受全部待发字节，程序用 `EPOLL_CTL_DEL` 移除发送端的登记，空队列就不会再因水平触发被唤醒。接着 `shutdown(fd[0], SHUT_WR)` 关闭发送方向，TCP 在这些字节之后发送 FIN，`shut` 记住这一步已经完成。接收端收到 `EPOLLRDHUP` 时仍要取完缓冲中的数据。 [shutdown(2)](https://man7.org/linux/man-pages/man2/shutdown.2.html) · [recv(2)](https://man7.org/linux/man-pages/man2/recv.2.html)

`recv()` 把读到的字节写进 `data`，程序先逐个确认都是 `x`，再把正返回值加到 `received`。这个实验前后都使用同样的 `x`，同一块数组可以在下一轮继续用来发送。若本轮读到 `EAGAIN`，程序用 `events(ep, e, 100)` 等下一次推进机会，再按先发后收的顺序尝试。若 `recv()` 返回 0，将 `eof` 设为一，循环就结束。一个实际的多连接事件循环会根据返回的连接身份做相应处理，还需要限定每条连接单轮的读写量。

把这一部分接在刚写好的发送循环后面。`pressure()` 在退出前核对是否真正到过 EOF、两侧各推进了 262,144 字节，并且发送至少一次遇到 `EAGAIN`。`short_send` 允许为 0，例如每次成功的发送恰好都接受了请求的整块。`main()` 再按顺序运行两次 `abc` 对照与压力连接，三次都成功才输出最后的完成标记。

<!-- append: labs/linux/p5-epoll/epoll.c -->
```c
        if (sent==TOTAL && !shut) { // 没有用户待发数据就停止订阅可写，防止LT忙转。
            require(epoll_ctl(ep,EPOLL_CTL_DEL,fd[0],NULL)==0,"remove EPOLLOUT"); // 关闭注册而非关闭连接。
            require(shutdown(fd[0],SHUT_WR)==0,"half close"); shut=1; // FIN排在已发送字节之后，接收仍须排空。
        }
        for (;;) { // 接收端始终读到EAGAIN或真正EOF。
            ssize_t n=recv(fd[1],data,sizeof data,0); // RDHUP本身不说明没有尾部数据。
            if (n>0) { for (ssize_t i=0;i<n;++i) require(data[i]=='x',"payload"); received+=(size_t)n; continue; } // 核对实际内容。
            if (!n) { eof=1; break; } // 只有recv零才消费到字节流结尾。
            if (errno==EINTR) continue; // 重新读取当前状态。
            require(errno==EAGAIN || errno==EWOULDBLOCK,"recv pressure"); break; // 当前排空，等新就绪。
        }
        if (!eof) { struct epoll_event e[2]; (void)events(ep,e,100); } // LT会再次报告仍可推进的一端。
    }
    require(eof && sent==TOTAL && received==TOTAL && blocked>0,"pressure finished with real EAGAIN"); // 不把超时或零背压冒充演示。
    printf("[EPOLL_PRESSURE_OK] sent=%zu received=%zu EAGAIN=%u short_send=%u EOF=%d\n",sent,received,blocked,shorts,eof); // 短写次数允许为零。
    close(ep); close(fd[0]); close(fd[1]); // 资源不留给下一实验。
}
int main(void) { trigger(0); trigger(1); pressure(); puts("[LINUX_EPOLL_OK]"); return 0; } // 三种真实行为都通过才成功。
#else // Mac不能提供Linux epoll语义。
int main(void) { fputs("x86-64 Linux is required for epoll.\n",stderr); return 77; } // 未验证出口。
#endif // Linux实现结束。
```

<a id="epoll-observe"></a>
## 运行 Linux 程序，按实际返回值核对三条连接

新建 `labs/linux/p5-epoll/run.sh`。先确定当前主机是 x86-64 Linux，再在这个实验目录创建 `artifacts`。脚本先写 `passed: false`，再查当前 `PATH` 上是否有 `cc`、`strace` 和 `timeout`。缺少哪项就显示工具名称和安装提示，以 77 退出。依赖都在时，将主机与工具版本写入 `environment.txt`。先写到这里，下一块再接编译和运行。

<!-- write: labs/linux/p5-epoll/run.sh -->
```sh
#!/bin/sh
set -eu # 未定义变量或命令失败都停止。
if [ "$(uname -s)" != Linux ] || [ "$(uname -m)" != x86_64 ]; then # 固定个人x86-64 Linux观察路径。
    echo 'x86-64 Linux is required for epoll/TCP observation.' >&2 # 不用Mac模拟Linux。
    exit 77 # 未验证。
fi # 结束环境检查。
mkdir -p artifacts # 本阶段独立证据目录。
printf '{"passed":false,"phase":"p5-epoll"}\n' > artifacts/result.json # 先撤销旧成功。
for required in cc strace timeout; do # 核心编译、观察和运行上界缺一不可。
    if ! command -v "$required" >/dev/null 2>&1; then # 先给具体修复方法，不运行半个实验。
        echo "Missing $required. Debian/Ubuntu: apt install build-essential strace coreutils; Arch/CachyOS: pacman -S base-devel strace coreutils." >&2 # 这里只提示，不擅自提权安装。
        exit 77 # 依赖未满足，不能写passed。
    fi # 当前工具存在才继续。
done # 所需工具都已找到。
uname -a > artifacts/environment.txt # 实际Linux与架构。
cc --version >> artifacts/environment.txt # 实际C11编译器。
strace --version >> artifacts/environment.txt # 跟踪器必须真实存在。
timeout --version >> artifacts/environment.txt # GNU coreutils总运行上界，缺工具不能无限等待。
getconf GNU_LIBC_VERSION >> artifacts/environment.txt 2>&1 || true # 非glibc系统可以缺此项，其他环境事实仍保存。
```

### 同时取得程序输出与系统调用记录

追加到 `run.sh`。`cc` 先把刚写好的 `epoll.c` 编成 `epoll`。随后 `strace` 启动这个程序，将其系统调用写到 `artifacts/epoll-syscalls.log`，Shell 重定向将程序输出留在 `artifacts/epoll.log`。`timeout -k 2 30` 到 30 秒时请求进程结束，再给 2 秒退出。Linux 的 libc 提供 C 源码中的 `send()` 和 `recv()`，本次跟踪看到的是下面的 `sendto` 和 `recvfrom`。返回的值就是函数中判断 `n` 时使用的值。追踪会影响发送与接收的时序，背压和短写次数也会随运行改变。

程序失败时，脚本先用 `$?` 记住 `timeout` 或被跟踪程序交回的退出状态，再打印本轮日志后按同一状态退出。程序的 `require()` 用 `perror()` 报告检查标签。遇到系统调用失败时，可以同时看随后打印的 `errno`。遇到字节数核对失败时则要先看标签和返回值，`perror()` 后缀可能属于上一次系统调用。

<!-- append: labs/linux/p5-epoll/run.sh -->
```sh
cc -std=c11 -O0 -g -Wall -Wextra -Werror epoll.c -o epoll # 编译真实Linux epoll路径。
if timeout -k 2 30 strace -f -o artifacts/epoll-syscalls.log -e trace=epoll_create1,epoll_ctl,epoll_wait,sendto,recvfrom,shutdown ./epoll > artifacts/epoll.log 2>&1; then # 跟踪本机TCP和就绪调用，整个观察最多三十秒。
    cat artifacts/epoll.log # 完成后回显真实输出。
else # 超时、程序错误和工具失败都保留证据。
    status=$? # 不被后续cat覆盖。
    cat artifacts/epoll.log >&2 # 具体失败原因。
    exit "$status" # 不发布passed。
fi # 程序正常退出。
grep -q '^\[LINUX_EPOLL_OK\]' artifacts/epoll.log # 不能仅以strace进程存在当成功。
printf '{"passed":true,"phase":"p5-epoll","airios_network_stack_implemented":false}\n' > artifacts/result.json # Linux观察不冒充AiriOS网络栈。
```

如果学习目录就在 x86-64 Linux 上，此时可以从根目录运行这一组合成的实验。括号里的 `cd` 只改变这一次命令的工作目录，输出保存在 `labs/linux/p5-epoll/artifacts/`。学习目录在 macOS 时，继续写下一节的远程入口，再在 Linux 上执行同一个脚本。

```sh
(cd labs/linux/p5-epoll && sh run.sh)
```

### 从已有的 Linux 实验入口选择这一阶段

现在实验自身可以由 `run.sh` 执行。还需要让 `./airios linux-lab --phase p5-epoll` 找到它。`scripts/linux_lab.py` 的阶段字典为每个阶段记录要传过去的文件，从当前阶段名取得 `('epoll.c', 'run.sh')` 后，脚本会在个人 Linux 主机的 `AiriOS-labs/p5-epoll` 目录运行 `sh run.sh`，再取回 `artifacts`。在已有阶段字典中找到下面的旧窗口，替换成含 `p5-epoll` 的版本。

<!-- replace: scripts/linux_lab.py -->
<!-- before -->
```python
    'p2': ('memory.c', 'run.sh'), # 匿名映射、驻留与权限。
    'p3': ('process.c', 'run.sh'), # fork/exec与FD继承。
    'p4': ('io.c', 'run.sh'), # 向量、缓存和同步替换。
    'p5-threads': ('threads.c', 'run.sh'), # 线程队列、原子发布与futex。
}
parser=argparse.ArgumentParser()  # 主机参数解析器提供--host选项与用法提示。
```
<!-- after -->
```python
    'p2': ('memory.c', 'run.sh'), # 匿名映射、驻留与权限。
    'p3': ('process.c', 'run.sh'), # fork/exec与FD继承。
    'p4': ('io.c', 'run.sh'), # 向量、缓存和同步替换。
    'p5-epoll': ('epoll.c', 'run.sh'), # 本机TCP就绪与背压。
    'p5-threads': ('threads.c', 'run.sh'), # 线程队列、原子发布与futex。
}
parser=argparse.ArgumentParser()  # 主机参数解析器提供--host选项与用法提示。
```

`./airios` 先进入 `scripts/manage.py`，这里由 `argparse` 判断 `--phase` 是否在允许列表里。上一处字典提供了文件名，这里把阶段加入 `choices`，选中的名字才会交给 `linux_lab.py`。找到下面的参数声明窗口并替换。

<!-- replace: scripts/manage.py -->
<!-- before -->
```python
    parser.add_argument('--app',choices=('terminal','files','editor','tasks','system','settings','viewer'),default='editor')  # 主机窗口默认Editor，只接受已知应用名。
    parser.add_argument('--state',choices=['normal','empty','loading','error','offline'],default='normal')  # 状态名限定到共享视图已有的五种状态。
    parser.add_argument('--profile',choices=PROFILES,default='normal')  # 镜像默认普通配置，只接受已发布配置。
    parser.add_argument('--phase',choices=('p1','p2','p3','p4','p5-threads'),default='p1') # Linux阶段显式选择，默认保持P1。
    parser.add_argument('--host',default='airi@ssh.airi-dynamic.top')   # 个人Linux主机可以显式替换，不涉及公司机器。
    parser.add_argument('--graphics', action='store_true', help='explicitly enable the optional desktop')  # 默认 False，不读取图形目录。
    args=parser.parse_args()      # 把进程参数转为Namespace，后续通过args.action等属性读取。
```
<!-- after -->
```python
    parser.add_argument('--app',choices=('terminal','files','editor','tasks','system','settings','viewer'),default='editor')  # 主机窗口默认Editor，只接受已知应用名。
    parser.add_argument('--state',choices=['normal','empty','loading','error','offline'],default='normal')  # 状态名限定到共享视图已有的五种状态。
    parser.add_argument('--profile',choices=PROFILES,default='normal')  # 镜像默认普通配置，只接受已发布配置。
    parser.add_argument('--phase',choices=('p1','p2','p3','p4','p5-threads','p5-epoll'),default='p1') # Linux阶段显式选择，默认保持P1。
    parser.add_argument('--host',default='airi@ssh.airi-dynamic.top')   # 个人Linux主机可以显式替换，不涉及公司机器。
    parser.add_argument('--graphics', action='store_true', help='explicitly enable the optional desktop')  # 默认 False，不读取图形目录。
    args=parser.parse_args()      # 把进程参数转为Namespace，后续通过args.action等属性读取。
```
### 从实验输出回到一次具体的读写

如果学习目录已经在 x86-64 Linux 上，并且能找到 `cc`、`strace` 和 `timeout`，从根目录进入本章实验再运行。跟踪文件在实验目录的 `artifacts` 中。

```sh
( cd labs/linux/p5-epoll && sh run.sh )
```

如果学习目录在 macOS，从根目录运行统一入口。它默认选择个人 Linux 主机，也可显式加 `--host` 选择自己的目标。取回的记录位于学习目录的 `artifacts/linux-p5-epoll/`。若连接失败，先检查其中的 `connection.log` 和 `remote.json`，此时还没有进入远端的实验程序。

```sh
./airios linux-lab --phase p5-epoll
```

在 x86-64 Linux 上一次运行的实际输出如下。LT 与 ET 的返回结果来自两个相同输入的连接，压力结果另属第三个连接。`EAGAIN` 次数和 `short_send` 以这次实际运行所见为准。

```text
[EPOLL_LT_OK] remaining_before_drain=2 second_events=1 drained_to=EAGAIN
[EPOLL_ET_OK] remaining_before_drain=2 second_events=0 drained_to=EAGAIN
[EPOLL_PRESSURE_OK] sent=262144 received=262144 EAGAIN=3 short_send=0 EOF=1
[LINUX_EPOLL_OK]
```

在 `epoll-syscalls.log` 找到带 `EPOLLET` 的注册。紧接 `recvfrom(..., "a", 1, ...) = 1`，第二次 `epoll_wait()` 返回 0，后面的 `recvfrom(..., "bc", 3, ...) = 2` 仍然取到了余下两字节。再看压力连接，`sendto()` 报 `EAGAIN` 时，应用还要保留没有发送的数量。到最后，发送端 `shutdown(..., SHUT_WR)` 后，接收端仍能取得正数的结果，最终一次 `recvfrom()` 返回 0 才到结尾。脚本看到当前程序的完成标记才会把 `result.json` 的 `passed` 写成 `true`。

K32 的 AiriOS 异步读写会交回已提交请求的完成记录。这里的 epoll 事件只让调用者知道该去尝试哪次读写。两边的输出都可以用来安排后续动作，读字节的时点不同。下一章延续这个区别，用 Linux 的 io_uring 取得一次特定请求的完成结果。
