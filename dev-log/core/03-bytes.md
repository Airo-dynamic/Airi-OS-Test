# 03 · 让字节复制在重叠时仍然正确

第 02 章已经在学习目录中准备了虚拟机启动要用的固件和引导器。从这个目录继续写。第 06 章才会写出第一个内核入口，现在可以先把一项内核和主机都能做的工作写好，也就是在一块已经存在的内存里搬动字节。

以后在 AiriOS 的控制台写满八个命令历史槽，再提交第九条时，要丢掉最早的一条。第 09 章的控制台保存历史的数组叫 `c->history`。回车提交时，它从第二个槽开始读取，把七个槽原样挪到数组开头，再将新命令填进腾出的最后一槽。源和目标是同一个数组的一部分，要写入的七个槽中，有六个也在源范围内。复制顺序不合适时，一次写入就可能盖掉接下来还要读的命令。

先用当前就能编译运行的 `labs/tutorial/bytes.c` 观察这个过程。它有两份独立的 `ABCDE`。其中 `left` 相当于把历史向前挪，`right` 用相反的方向检验同一个函数。观察程序用主机的 C 运行时进入 `main()`，用 `printf()` 显示数组。真正搬运的 `airi_memmove()` 在我们现在要写的 `kernel/lib/base.c` 里。函数只在实参给出的地址之间读写，将来可以把同一份 C 实现重新编译进内核。

<a id="nul-string"></a>

字符串 `"ABCDE"` 在这两个数组里各占六个字节，下标 `0` 到 `4` 依次是五个字母，下标 `5` 是值为零的结束字节 NUL，写作 `\0`。按这里的 ASCII 编码，`A` 和 `B` 分别保存整数 65 和 66。搬运函数收到几个字节，就读写几个位置。下文两次搬运都只在下标 `0` 到 `4` 中发生，原来的 NUL 仍留在下标 `5`。程序随后可以将移动结果交给 `printf()` 的 `%s`，由它读到 NUL 为止。

## 调用者提供空间，函数只处理其中的字节

观察程序会在一份 C 文件中调用 `airi_memmove()`，实现在另一份文件里。这两份文件先用同一份头文件 `include/airi/base.h` 约定参数和返回类型。编译器通过 `<stddef.h>` 认识表示对象尺寸的 `size_t`，通过 `<stdint.h>` 认识定宽整数以及能保存指针数值的 `uintptr_t`。`<stdarg.h>` 留给下一章的日志参数。编译时这些头文件提供声明和宏，之后的链接才把本项目的函数定义接到调用点上。

<a id="byte-pointers"></a>

函数的 `dst` 和 `src` 分别收到写入起点和读取起点，`n` 是从这两个起点算起的字节数。`void *` 让调用方可以传入不同类型的对象地址。实现里把地址赋给 `unsigned char *` 以后，每加 1 就沿本目标的内存前进一个八位字节，读到的值在 0 到 255 之间。源用 `const unsigned char *` 访问，编译器会拒绝通过这个指针写入。目标需要有足够可写空间，源也要有足够可读空间，两处空间都由调用者准备。

`uint8_t`、`uint32_t` 和 `uint64_t` 是后续报文和内核数据会用到的 8、32、64 位整数。当前用于搬运判断的是 `uintptr_t`，稍后把两个地址转成这种无符号整数，比较本项目所用平台上的先后位置。头文件外层的 `#ifndef`、`#define` 和 `#endif` 让预处理器在同一份 C 源码的编译中只纳入一次声明。

在学习目录根下用 `mkdir -p include/airi kernel/lib labs/tutorial` 准备本章的三个父目录，再新建 `include/airi/base.h`。

<a id="code-include-airi-base-h-1"></a>

<!-- write: include/airi/base.h -->
```c
#ifndef AIRI_BASE_H  // 第一次包含时进入此范围，后续同一翻译单元跳过重复声明
#define AIRI_BASE_H  // 记录基础头文件已处理，配合末尾 endif 构成包含保护
#include <stddef.h>  // 取得 size_t、ptrdiff_t、NULL 等工具链定义
#include <stdint.h>  // 取得固定宽度整数及 uintptr_t，不会因此链接宿主 libc
#include <stdarg.h>  // 取得 va_list 和可变参数遍历宏，稍后的格式函数会使用

void *airi_memcpy(void *dst, const void *src, size_t n);   // 从 src 读 n 字节写入 dst，双方不得重叠，返回原目标地址
void *airi_memmove(void *dst, const void *src, size_t n);  // 按地址次序选择搬运方向，允许双方范围重叠
void *airi_memset(void *dst, int value, size_t n);  // 将 value 转成一个无符号字节，填入 dst 的 n 个位置
int airi_memcmp(const void *a, const void *b, size_t n);  // 按无符号字节比较 n 项，首个差异决定返回值正负
size_t airi_strlen(const char *s);  // 读到 NUL 才停止，返回前面的字符数，不计 NUL
#endif  // 结束头文件包含保护，后续使用同一公开声明
```

先做两个独立数组之间的复制。第 09 章按回车时，控制台会调用 `airi_memcpy(command, c->input, sizeof(command))`，把输入数组的全部字节复制到本次提交的局部数组 `command`，连原有的结束零一起带过去。这里一边写 `command`，一边读 `c->input`，所以可以从下标 0 开始依次复制。`airi_memcpy()` 的 `i` 每轮增加 1，`n` 保持原始长度，最后返回原来的 `dst`。当 `n` 为零，循环体从第一轮起就跳过，函数不会读取或写入任何地址。

新建 `kernel/lib/base.c`，先写这项只用于不重叠范围的复制。两个输入范围可能重叠时，调用方将使用下一节的 `airi_memmove()`。

<a id="code-kernel-lib-base-c-1"></a>

<!-- write: kernel/lib/base.c -->
```c
#include <airi/base.h>  // 按公开声明编译自己的字节函数，保证定义与调用使用同一签名
#include <limits.h>     // 取得 INT_MAX，为格式化返回值的饱和处理提供上限

void *airi_memcpy(void *dst, const void *src, size_t n) {  // 本函数只处理互不重叠的两个已准备范围，不分配内存
    unsigned char *d = dst;  // 目标转成字节指针，每个下标对应一个可写字节
    const unsigned char *s = src;   // 源转成只读字节指针，此函数不通过它写入
    for (size_t i = 0; i < n; ++i)  // 从低下标搬运前 n 个字节，n 为零时不访问源和目标
        d[i] = s[i];  // 先读取当前源字节，再写同一偏移的目标位置
    return dst;  // 交回调用者最初提供的目标起点，便于继续处理该范围
}
```

<a id="overlap-copy"></a>

## 重叠时，先保护下一次还要读的源字节

观察里的第一条调用是 `airi_memmove(right + 1, right, 4)`。`src` 接到 `right` 的起点，读下标 `0` 到 `3`。`dst` 接到 `right + 1`，写下标 `1` 到 `4`。如果照 `airi_memcpy()` 从下标 0 一端开始，第一次先读出 A，再把它写到本该读 B 的下标 `1`。下一轮从下标 `1` 读到的又是 A，四轮后会得到 `AAAAA`。

这一次从高处开始读。先读下标 `3` 的 D，写到下标 `4`，然后依次处理 C、B、A。每个源字节都在被覆盖之前读出。

| 完成一次写入后 | `right` 下标 `0` 到 `4` | 下次要读的源下标 |
| --- | --- | --- |
| D 写到 `4` | `ABCDD` | `2` |
| C 写到 `3` | `ABCCD` | `1` |
| B 写到 `2` | `ABBCD` | `0` |
| A 写到 `1` | `AABCD` | 已经搬完 |

第二条调用 `airi_memmove(left, left + 1, 4)` 从另一份 `ABCDE` 起步。它从下标 `1` 读 B，写到下标 `0`，下一次要读的下标 `2` 仍保存 C。按这个顺序继续就得到 `BCDEE`，最后一个 E 和结束零位于目标范围以外。控制台丢掉最早一条历史时正是这个方向，只是每个槽里有 `AIRI_COMMAND_SIZE` 个字节，`n` 取七个槽的总字节数。挪完以后，最后一槽的旧内容留给接下来写入的新命令覆盖。

在 `airi_memmove()` 中，目标地址小于等于源地址时走低地址到高地址，否则从后往前搬。在本项目的 x86-64 内核和主机实验中，`uintptr_t` 转换得到可以按地址顺序比较的数值。把此实现移到别的地址表示时，需要重新核对这个约定。倒序让 `i` 从 `n` 开始，每轮只用 `i - 1`。例如 `n` 为 4 时先写目标的第四个字节，也就是相对 `dst` 偏移 `3`。当 `i` 已到 0，循环结束，因而零长度和结束时都不会计算 `0 - 1`。

在 `kernel/lib/base.c` 末尾追加 `airi_memmove()`。

<a id="code-kernel-lib-base-c-2"></a>

<!-- append: kernel/lib/base.c -->
```c
void *airi_memmove(void *dst, const void *src, size_t n) {  // 在调用者提供的范围中搬字节，重叠时保护尚未读取的源内容
    unsigned char *d = dst;  // 目标转成字节指针，每个下标对应一个可写字节
    const unsigned char *s = src;  // 源转成只读字节指针，此函数不通过它写入
    /* 地址转换为整数后比较；本实现依赖 x86-64 和主机实验的平坦地址表示。 */
    if ((uintptr_t)d <= (uintptr_t)s) {  // 在本目标的平坦地址表示下比较地址整数，目标不高于源时向前搬
        for (size_t i = 0; i < n; ++i)  // 从低下标搬运前 n 个字节，n 为零时不访问源和目标
            d[i] = s[i];  // 先读取当前源字节，再写同一偏移的目标位置
    } else {  // 目标高于源时改为逆序，先保存靠近末尾的源字节
        for (size_t i = n; i != 0; --i)  // 先从数量 n 开始，每轮使用 i-1；零长度不会下溢
            d[i - 1] = s[i - 1];  // 依次写最后一个到第一个字节，避免覆盖后续待读源字节
    }
    return dst;  // 交回调用者最初提供的目标起点，便于继续处理该范围
}
```

## 同一份内存怎样被清零、比较和判定字符串长度

搬完以后，观察程序要确认数组里是 `AABCD` 或 `BCDEE`，并确认下标 `5` 仍是零。比较函数 `airi_memcmp()` 从下标 0 开始逐字节读两处。第一次不同就返回左边减右边，例如比较 ASCII 的 A 和 B 是 `65 - 66`，结果为负。调用方只依赖正、零、负三个结果。比较 6 字节能把结束零一起核对。给 `n = 0` 时没有循环迭代，直接返回相等，观察程序会用两个 `NULL` 执行这个分支。

处理控制台的一条命令时，还需要知道从第一个字符到 NUL 有多长。`airi_strlen()` 没有长度参数，调用时已经要有一个保证含结束零的可读范围。它从 `s[0]` 读到首个零，计数不包含这一格。第 09 章处理输入时会先去掉前导空格，再从剩下的文字起点量长度。创建控制台会话时，它还会用 `airi_memset(c, 0, sizeof(*c))` 将状态结构的所有字节置零。`airi_memset()` 把 `int value` 转成 `unsigned char`，留下低八位，再填满调用方指定的范围。因此保存输入长度和历史数量的字段都从 0 开始。

在 `kernel/lib/base.c` 末尾追加这三个函数。到这里一个完整的基础库文件已经能和主机观察程序一起编译。

<a id="code-kernel-lib-base-c-3"></a>

<!-- append: kernel/lib/base.c -->
```c
void *airi_memset(void *dst, int value, size_t n) {  // 把调用者已有范围填成相同字节，不创建新对象
    unsigned char *d = dst;  // 目标转成字节指针，每个下标对应一个可写字节
    for (size_t i = 0; i < n; ++i)  // 依次填充目标前 n 个字节，n 为零时不访问目标
        d[i] = (unsigned char)value;  // 转换后的低八位写入当前位置，例如 value=0 清零
    return dst;  // 交回调用者最初提供的目标起点，便于继续处理该范围
}
int airi_memcmp(const void *a, const void *b, size_t n) {  // 首个不同字节确定次序；n=0 时两指针都不解引用
    const unsigned char *x = a, *y = b;  // 把两个输入都按无符号字节查看，避免高位字符产生负值
    for (size_t i = 0; i < n; ++i)  // 依次比较前 n 个字节，n 为零时不读取任一输入
        if (x[i] != y[i])  // 只有当前字节不相等才结束比较，前面各项均已相等
            return (int)x[i] - (int)y[i];  // 先提升成 int 再相减，返回负、零、正值表达字节次序
    return 0;  // 前 n 项全部相同，返回相等结果
}
size_t airi_strlen(const char *s) {  // 输入必须在可读范围内存在 NUL，本函数没有额外容量参数
    size_t n = 0;  // 从字符串第零字节开始累计可见字符长度
    while (s[n])   // 当前字节非零时继续，NUL 使条件为假
        ++n;  // 计入一个非零字节，下一轮检查紧随其后的字节
    return n;  // 交回 NUL 前的字节数量，终止零本身未被计入
}
```

## 让两份独立输入分别经过两个方向

现在让主机程序真正调用两次 `airi_memmove()`。`right` 和 `left` 分别从自己的 `ABCDE` 开始，`printf()` 将两个结果和零长度比较的返回值写到同一个终端。最后用 `||` 连接两个六字节比较，任一比较结果非零就以状态 1 退出，两份数组从第一个字符到 NUL 均相等时才返回 0。

新建 `labs/tutorial/bytes.c`。

<a id="code-labs-tutorial-bytes-c-1"></a>

<!-- write: labs/tutorial/bytes.c -->
```c
#include <airi/base.h>  // 取得自有字节或格式函数声明，主机观察程序按这些签名调用
#include <stdio.h>      // 主机观察程序借用 printf 和 puts 显示结果；内核函数仍使用自己的实现
int main(void) {  // 主机 C 运行时调用此入口，返回值成为观察进程退出状态
    char right[] = "ABCDE", left[] = "ABCDE";  // 准备两个独立六字节数组，各含五个字符和一个 NUL
    airi_memmove(right + 1, right, 4);  // 把前四字节向高地址挪一格，逆序搬运后得到 AABCD
    airi_memmove(left, left + 1, 4);    // 把偏移 1 的四字节向低地址挪一格，得到 BCDEE
    printf("right=%s left=%s zero=%d\n", right, left, airi_memcmp(NULL, NULL, 0));  // 显示两数组并执行零长度比较；memcmp 不读 NULL 指向的字节
    return airi_memcmp(right, "AABCD", 6) || airi_memcmp(left, "BCDEE", 6);  // 比较包含 NUL 的六字节，任一结果不符就返回非零
}
```

在学习目录根下把 `labs/tutorial/bytes.c` 和 `kernel/lib/base.c` 一起交给主机编译器 `cc`。两份 `.c` 各自编译，链接器把观察程序对 `airi_memmove()` 和 `airi_memcmp()` 的引用接到基础库的定义上，把 `printf()` 的引用接到主机的 C 库，生成 `build/probe`。`-Iinclude` 使 `<airi/base.h>` 能找到刚写的头文件。`-std=c11` 选择语言版本，`-O0` 关闭优化，`-g` 保留调试信息，`-Wall -Wextra -Werror` 打开常见警告并把它们当作编译失败。

`<<'SH'` 将接下来的命令交给单独的 `sh -eu`。结束行 `SH` 顶格输入，`-e` 使 `cc` 失败时跳过最后的 `./build/probe`，免得看到旧程序的输出。`-u` 将读到未定义变量视为错误。这一次真正运行程序是在最后一行带 `./` 的命令。

<!-- run -->
```sh
sh -eu <<'SH'  # 构建失败便结束，不继续运行先前的主机产物。
mkdir -p build  # 建立主机观察产物目录，已有目录也可继续
cc -std=c11 -O0 -g -Wall -Wextra -Werror -Iinclude labs/tutorial/bytes.c kernel/lib/base.c  -o build/probe  # 把本轮观察源码和实现编译链接成指定主机可执行文件
./build/probe  # 运行刚生成的主机观察，非零退出表示实际结果不符
SH
```

```text
right=AABCD left=BCDEE zero=0
```

`right` 和 `left` 分别对应两条搬运，`zero=0` 来自零长度比较。改错方向时，先看是哪一边出现连续的 A 或 E，再回到该分支核对第一次写入是否覆盖下一次要读的位置。如果编译器报告找不到 `airi/base.h`，检查当前目录和 `include/airi/base.h` 的实际位置。若启动后两个结果打印正常而进程退出非零，回到末尾的六字节比较检查期望文字和 NUL 所在的位置。

现在我们可以把已有的文字移动到合适的位置。第 04 章继续在这份 `base.c` 后追加生成文字的代码，把整数 123 变成三个数字字符，再把它们填入调用者的数组。以后控制台保存刚腾出位置的新命令时，也会用同一个格式化入口。
