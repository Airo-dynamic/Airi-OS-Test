# 04 · 在容量有限的数组里形成一行日志

第 03 章已经能把已有文字搬到指定的内存中。现在考虑第一行内核日志怎样形成。假设代码拿到的是整数 `123u`，希望主机终端有一天显示 `IO:123`。串口接收的是先后排好的字节。它收到 `1`、`2`、`3` 三个数字字符，终端才会显示出这个数。因此要先在内核的一块数组里组成整行，再将数组里的文字交给串口。

先在主机上使用同一个格式化函数 `airi_snprintf()`。`labs/tutorial/format.c` 会给它一个五字节数组 `text`，用格式 `"%s:%u"` 依次取出 `"IO"`、照抄冒号、把 `123u` 写成十进制。所需文字有六个字符，数组还要给结束零留一格。这一次只能保存 `IO:1`。调用方同时需要知道原本要写六个字符，否则拿到四个字符时只会以为日志本来就这么短。

## 字符形成以后，才交给发送通路

<a id="serial-model"></a>

第 06 章在 QEMU 中运行的内核会用模拟的串口发字节。实际串口按顺序传输各位，接收端再组回字节。QEMU 把这个设备发出的字节转给主机的文件或终端，所以主机可以直接看到来宾的输出。

按 ASCII 编码，终端把 65 显示为 `A`，把 10 解释为换行，把 49、50、51 显示为 `123`。当前先解决数组里的三个数字字符如何产生，主机观察程序用自己的 `printf()` 显示数组。等第 06 章加入 `airi_log()`，内核会用本章的同一个格式化实现写入自己的 `line[512]`，再调用 `airi_serial_write()` 逐字节读这份日志。

<a id="format-capacity"></a>

## 一次输出同时有完整长度与实际保存量

把这个调用的五项实参放回接口中。`dst` 接到 `text` 的起点，`cap` 是 `sizeof(text)` 得到的 5，`fmt` 指向 `"%s:%u"`。后面两个实参的数量和类型由 `fmt` 约定，所以声明在 `fmt` 后写 `...`。`%s` 需要一个能读到 NUL 的文字指针，`%u` 消费一个 `unsigned`。可以先把 `va_list` 理解成描述下一个实参位置的遍历状态，下面会在实际读取处看到它怎样前进。

调用完成后，`text` 的五个位置依次是 `I`、`O`、`:`、`1` 和 NUL。返回值是完整字符数 6，结尾 NUL 单独占容量。于是调用者可以用返回值与容量比较，当返回值大于等于 5 时，这个五字节数组无法装下整行。

在 `include/airi/base.h` 末尾找到第 03 章写下的 `#endif`。用新文本替换这一行，使两个格式化声明也位于头文件的包含保护内。

<a id="code-include-airi-base-h-1"></a>

<!-- replace: include/airi/base.h -->
<!-- before -->
```c
#endif  // 结束头文件包含保护，后续使用同一公开声明
```
<!-- after -->
```c
/* 截断时仍返回完整所需字符数，不含 NUL。
 * 支持 %s/%c/%d/%u/%x/%p/%%、l/ll/z 及整数前导零宽度。 */
int airi_vsnprintf(char *dst, size_t cap, const char *fmt, va_list args);  // 接收已开始遍历的参数状态，按 cap 截断保存并返回完整所需长度
int airi_snprintf(char *dst, size_t cap, const char *fmt, ...);  // 普通调用入口，省略号接收 fmt 所约定的额外实参
#endif  // 结束头文件包含保护，后续使用同一公开声明
```

主机观察程序调用普通入口 `airi_snprintf()`，由它建立遍历状态，然后交给 `airi_vsnprintf()`。第 06 章的 `airi_log()` 自己也接收 `...`。它已经有了遍历状态时，就可以直接调用 `airi_vsnprintf()`，使用同一套格式解释和容量判断。

<a id="code-kernel-lib-base-c-1"></a>

打开第 03 章写好的 `kernel/lib/base.c`，从最后一个函数之后开始追加。先写接收单个字符的助手，用它统一决定每个字符落到哪里。格式扫描与入口都追加完成后，再和主机观察程序一起编译。

## 所有字符经过 emit，截断也继续统计

一次 `airi_vsnprintf()` 在栈上放一份 `struct output o`。它借用 `text` 的起点、记住容量 5，令已产生字符数 `count` 从 0 开始。函数 `emit(&o, c)` 接到此次记录和下一个字符。`count` 同时是这个字符在完整输出中的下标，条件 `o->cap && o->count < o->cap - 1` 只允许前四个下标写入数组。`&&` 从左到右检查，容量为零时就跳过右边，也不会计算无符号的 `0 - 1`。每处理一个字符都将 `count` 加一，容量为零时也可以用返回值知道整行有多长。

| 调用 `emit()` 时处理的字符 | 写入 `text` 的位置 | 处理后 `count` |
| --- | --- | ---: |
| `I`、`O` | 下标 0、1 | 2 |
| `:` | 下标 2 | 3 |
| `1` | 下标 3 | 4 |
| `2`、`3` | 都装不下 | 6 |

在 `kernel/lib/base.c` 末尾追加输出记录和 `emit()`。这几行给出单个字符的保存规则，下一小节用它把整数拆出的多个字符依次送入数组。

<a id="code-kernel-lib-base-c-2"></a>

<!-- append: kernel/lib/base.c -->
```c
struct output {  // 把一次格式化的保存位置与统计状态放进同一个记录
    char *dst;  // 调用者已经准备的输出字符数组，本记录只借用它
    size_t cap, count;  // cap 为数组总字节数，count 为产生的字符数，包含被截断部分
};
static void emit(struct output *o, char c) {  // 仅在本文件使用的单字符出口，所有转换共享同一容量规则
    if (o->cap && o->count < o->cap - 1)  // 容量非零才求 cap-1；只写 NUL 预留格之前的位置
        o->dst[o->count] = c;  // 将本次字符放到逻辑位置，该位置已由上面的条件证明可写
    ++o->count;  // 无论字符是否存得下，完整所需长度都增加一项
}
```

### 把整数 123 拆成依次送出的三个字符

`number()` 负责从整数中取出数位。第一次做 `123 % 10` 得到 3，从 `"0123456789abcdef"` 的下标 3 取出字符 `3`。`digits[n++]` 用旧的 `n` 当下标，再增加一位已存数位。整数除以 10 后留下 12，后两次再得到 2 和 1。临时数组里的次序是 `3`、`2`、`1`，取出时 `digits[--n]` 先减下标，从高位往低位发给刚写的 `emit()`。

`do ... while` 先执行一次取余，即使整数为零也能产生 `0`。宽度大于已有数位时，函数先向 `emit()` 交够前导零。宽度约束当前整数的显示，数组容量仍由 `emit()` 决定。在同一文件末尾追加 `number()`，稍后的 `%u` 会选择十进制，并把 `123u` 交给它。

<!-- append: kernel/lib/base.c -->
```c
static void number(struct output *o, uint64_t value, unsigned radix, unsigned width) {  // 把无符号量按 10 或 16 进制转换，输出由 o 统一限容
    char digits[64];  // 临时保存倒序数位，64 格足以容纳 uint64_t 的二进制位数
    unsigned n = 0;   // n 记录临时数组中已保存的数位数量
    do {  // 先生成一位再检查，数值零也必须产生字符 0
        digits[n++] = "0123456789abcdef"[value % radix];  // 余数选择数位字符，写旧下标 n 后再增加有效数位数
        value /= radix;  // 丢掉已保存的最低位，下一轮处理更高位
    } while (value);     // 仍有更高位就继续，数值耗尽时结束逆序存放
    while (width > n) {  // 最小零填充宽度大于实际数位数时，先输出补足的零
        emit(o, '0');  // 将一个前导零交给统一限容输出，仍计入完整长度
        --width;  // 本次已补一格，缩小剩余宽度直到不超过实际数位数
    }
    while (n)  // 临时数组还有数位时继续，从末尾取出恢复正常顺序
        emit(o, digits[--n]);  // 先将 n 减一，再读取该数位，按高位到低位输出
}
```

## 从格式字符串找到什么时候取实参

现在写 `airi_vsnprintf()`。函数先从 `dst`、`cap` 和计数 0 建立输出记录，再沿 `fmt` 扫描。`"%s:%u"` 中的冒号会走普通字符分支，`*fmt++` 先取冒号交给 `emit()`，再把指针移到下一个 `%`。遇到 `%` 则先前移，查看后面要做的转换。末尾孤立的 `%` 后已经是 NUL，函数先保存一个 `%` 再结束扫描。

先追加函数开头。这段代码在遇到 `%` 后停在该次转换的起点，下面会继续写在同一个 `while` 循环里。

<a id="code-kernel-lib-base-c-3"></a>

<!-- append: kernel/lib/base.c -->
```c
int airi_vsnprintf(char *dst, size_t cap, const char *fmt, va_list args) {  // 扫描格式与实参，在借用数组中保存截断文本并统计完整长度
    struct output o = {dst, cap, 0};  // 按成员声明顺序初始化目标、容量和已产生长度
    while (*fmt) {  // 格式指针尚未遇 NUL 时处理当前字符
        if (*fmt != '%') {  // 普通文字不取实参，直接作为一个输出字符处理
            emit(&o, *fmt++);  // 取当前字符交给 emit，再将格式指针前移一字节
            continue;  // 当前普通字符已输出，直接处理下一格式字符而不误当转换项
        }
        ++fmt;  // 越过百分号，开始读取宽度、长度修饰或转换字母
        if (!*fmt) {  // 百分号之后已到 NUL，避免继续向字符串外读取
            emit(&o, '%');  // 保留一个字面百分号；完整百分号转换和残缺转换都使用此出口
            break;  // 格式已结束，退出扫描后统一写终止零和返回长度
        }
```

### 百分号之后先读宽度、类型修饰和转换字母

第一次走进 `"%s:%u"` 的 `%` 分支时，`fmt` 已指向 `s`。`width` 默认是 0，只有在这里遇到 `0` 才开始读补零宽度。`length` 默认是 `NORMAL`，只有 `l`、`ll` 或 `z` 会改用另一种取参类型。本次没有这两部分，`char spec = *fmt++` 直接读到 `s`，留下 `fmt` 指向冒号。下一块再按 `s` 从参数列表取出 `"IO"`。

为了能给整数指定宽度，第 K12 章的主机检查还会把 `0xab` 交给 `%08x`。`0` 启用补零，`8` 留在 `width` 中，`x` 进入 `spec` 指定十六进制。之前的 `number()` 得到宽度 8 时会交给 `emit()` 八个字符 `000000ab`。扫描时把 `width` 限到 64，异常大的宽度值只会要求有界的补零数。以下代码继续接在刚才检查末尾 NUL 的 `if` 之后。

<!-- append: kernel/lib/base.c -->
```c
        unsigned width = 0;  // 本次转换默认不补前导零，宽度只影响当前整数
        if (*fmt == '0') {   // 只有以 0 开始的宽度属于当前支持的零填充格式
            ++fmt;  // 越过零填充标记 0，开始收集后面的宽度数字
            while (*fmt >= '0' && *fmt <= '9') {  // 逐个消费宽度十进制数字，停在非数字的长度或转换字母
                /* 宽度限制到 64，畸形格式也不能产生无限补零工作。 */
                width = width < 64 ? width * 10 + (unsigned)(*fmt - '0') : 64;  // 旧宽度乘十加当前数字；已有 64 时不再继续扩大
                if (width > 64)  // 本次累加也可能超过 64，统一限制最多补到 64 位
                    width = 64;  // 使畸形巨大宽度不能让格式化无限补零
                ++fmt;  // 本次宽度数字已加入统计，继续读取下一字符
            }
        }
        enum { NORMAL, LONG, LLONG, SIZE } length = NORMAL;  // 局部枚举记录实参应按哪一种整数类型读取，初始为普通 int/unsigned
        if (*fmt == 'l') {  // 第一字母 l 将实参类型从普通整数改成 long
            length = LONG;  // 后面的 va_arg 将根据此值读取 long 或 unsigned long
            ++fmt;  // 越过第一个 l，下一步判断是否还有第二个 l
            if (*fmt == 'l') {  // 已越过第一个 l，此处识别第二个连续 l，改用 long long 类型
                length = LLONG;  // 第二个连续 l 改为 long long 对应类型
                ++fmt;  // 越过第二个 l，让格式指针到达转换字母
            }
        } else if (*fmt == 'z') {  // z 修饰大小类型，和上面的 l/ll 分支互斥
            length = SIZE;  // 无符号读取 size_t；固定 LP64 目标的有符号分支读取 long
            ++fmt;  // 越过 z 长度修饰，下一步读取转换字母
        }
        if (!*fmt) {  // 百分号之后已到 NUL，避免继续向字符串外读取
            emit(&o, '%');  // 保留一个字面百分号；完整百分号转换和残缺转换都使用此出口
            break;  // 格式已结束，退出扫描后统一写终止零和返回长度
        }
        char spec = *fmt++;  // 保存转换字母，然后让格式指针指向下一个普通字符
```

### 第一个实参取出 IO，冒号继续走自己的分支

取到 `spec = 's'` 后，`va_arg(args, const char *)` 才取得第一个附加实参。`s` 指向 `IO`，每次调用 `emit()` 后前移，到这份字符串的 NUL 处停止。此时 `count` 是 2，`args` 已指向下一项，`fmt` 仍指向冒号。下一轮冒号走此前写好的普通字符分支，`count` 变为 3，`args` 留在原处。等扫描到 `%u`，才会继续使用下一个整数实参。

这里的 `va_arg()` 依赖调用者提供与格式匹配的类型。`%s` 的实现按 `const char *` 读取，C 字符串字面量作为实参会退化成 `char *`。当前目标的函数传参约定，也就是 ABI，用相同方式传递这两种指针，现有观察程序依赖这个性质。新写符合 C 类型约定的调用时，可以先把文字赋给 `const char *`，再把这个值交给 `%s`。空指针则由函数改用固定文字 `(null)`。有关取参类型见 [C11 草案 §7.16.1.1](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf#page=288)。

接下来的代码还处理字面 `%`、单字符和指针。`%%` 无需实参。`%c` 从参数中读取经过默认整数提升的 `int`，再转回用于输出的 `char`。`%p` 读取 `void *`，先送出 `0x`，再用已经写好的 `number()` 转成十六进制整数。把这一部分接到 `char spec = *fmt++` 后，末尾的指针分支还需要接着写整数分支。

<!-- append: kernel/lib/base.c -->
```c
        if (spec == '%')     // 双百分号形成一个字面字符，不消耗额外实参
            emit(&o, '%');  // 保留一个字面百分号；完整百分号转换和残缺转换都使用此出口
        else if (spec == 's') {  // 字符串转换读取一项字符指针，逐字节输出到 NUL
            const char *s = va_arg(args, const char *);  // 按调用者约定的字符指针类型取得下一实参
            if (!s)  // 空字符串指针无法解引用，改用固定提示文字
                s = "(null)";  // 把 NULL 参数显示成六个字符，不尝试访问零地址
            while (*s)  // 只输出终止零前的字符，NUL 不计入格式长度
                emit(&o, *s++);  // 读取当前源字符，输出后前移源指针
        } else if (spec == 'c')  // 单字符实参经默认提升成为 int，随后再转换成 char
            emit(&o, (char)va_arg(args, int));  // 读取提升后的 int，并把字符值交给限容输出
        else if (spec == 'p') {  // 指针显示采用固定 0x 前缀及地址的十六进制数字
            emit(&o, '0');  // 将十六进制地址前缀的第一个字符 0 写入输出
            emit(&o, 'x');  // 完成指针的 0x 前缀，后面跟地址数字
            number(&o, (uintptr_t)va_arg(args, void *), 16, width);  // 读取 void* 实参，按本目标的整数地址表示转换成十六进制
```

### 下一项取出 123，末尾写结束零并交回长度

这次 `spec` 为 `u`，`length` 仍是 `NORMAL`，所以 `va_arg(args, unsigned)` 取出 `123u`。格式扫描决定实参类型和进制，数字的具体字符由刚才的 `number()` 生成，再送给同一份 `emit()`。对于 `l` 和 `ll`，有符号分支依次用 `long` 和 `long long`，无符号分支则取它们的无符号版本。`%zu`、`%zx` 取 `size_t`。本项目的 LP64 目标上，`long` 和指针均为 64 位，`size_t` 是 `unsigned long`，所以 `%zd` 取它对应的有符号类型 `long`。

`%d` 遇到负数先发出负号。把负值转成 `uint64_t`，再用无符号的 `0 - value` 取量级，可以处理绝对值超出有符号范围的最小整数。遇到不支持的转换字母，例如 `%q`，函数保留这两个字符，参数位置停在原处。当前的转换只处理列出的文字、整数和指针。

继续追加。从下一个 `else if` 接起，把整数、未知转换和函数结尾写齐。

<!-- append: kernel/lib/base.c -->
```c
        } else if (spec == 'd' || spec == 'u' || spec == 'x') {  // 其余支持的整数分别为有符号十进制、无符号十进制和十六进制
            uint64_t value;     // 统一保存待转换的无符号量，负号另行输出
            if (spec == 'd') {  // 有符号转换先按长度读取，再分离符号和绝对量
                int64_t signed_value = length == LLONG  ? va_arg(args, long long)  // 长度为 ll 时读取 long long；其余分支继续选择匹配类型
                                       : length == LONG ? va_arg(args, long)  // 长度为 l 时读取 long，不把参数字节误当另一种类型
                                       : length == SIZE ? va_arg(args, long)  // 固定 LP64 目标上 size_t 是 unsigned long，zd 对应的有符号类型为 long
                                                        : va_arg(args, int);  // 没有长度修饰时按默认提升后的 int 读取
                value = (uint64_t)signed_value;  // 先转为无符号表示，负数按模 2^64 规则转换
                if (signed_value < 0) {  // 只有负数需要额外输出负号并求其无符号量级
                    emit(&o, '-');      // 负号独立占一个输出字符，不计入数位的零填充宽度
                    value = 0 - value;  // 无符号减法取得负数的量级，避免对最小有符号值取负溢出
                }
            } else {  // u/x 没有负号，按无符号实参类型读取
                value = length == LLONG  ? va_arg(args, unsigned long long)  // 无符号 ll 按 unsigned long long 读取，不能用有符号类型替代
                        : length == LONG ? va_arg(args, unsigned long)  // 无符号 l 按 unsigned long 读取
                        : length == SIZE ? va_arg(args, size_t)  // 无符号 z 按 size_t 读取，例如 sizeof 的结果
                                         : va_arg(args, unsigned);  // 无修饰时读取 unsigned，调用者须传入匹配类型
            }
            number(&o, value, spec == 'x' ? 16 : 10, width);  // x 采用 16 进制，d/u 采用 10 进制，均传入当前零填充宽度
        } else {  // 未识别的转换保留原来的百分号与字母，不消耗实参
            emit(&o, '%');   // 保留一个字面百分号；完整百分号转换和残缺转换都使用此出口
            emit(&o, spec);  // 不认识的转换保留该字母，与前面的百分号一起显示
        }
    }
    if (cap)  // 调用者提供非零容量时才允许放终止零
        dst[o.count < cap ? o.count : cap - 1] = '\0';  // 完整结果较短时跟随内容放 NUL，截断时用数组最后一格
    return o.count > INT_MAX ? INT_MAX : (int)o.count;  // 返回完整字符数，超过 int 可表示范围时饱和为 INT_MAX
}
```

扫完整行时 `count = 6`。`cap = 5`，所以末尾用 `cap - 1` 在下标 4 写 NUL，外层拿到 `IO:1\0` 和返回值 6。如果完整文字短于容量，例如只输出两个字符，结束零就写到紧随文字的下标 `2`。容量为零时省去写这一步。接口返回 `int`，计数超出 `INT_MAX` 时就交回 `INT_MAX`。

现在把普通调用接进来。在 `kernel/lib/base.c` 末尾追加 `airi_snprintf()`。`va_start(args, fmt)` 用最后一个具名参数初始化本次附加实参的遍历，接着把原有 `text`、容量、格式和这份状态交给 `airi_vsnprintf()`。后者消耗实参并返回长度。`va_end(args)` 与 `va_start()` 配对，之后就能把长度交回 `labs/tutorial/format.c`。

<a id="code-kernel-lib-base-c-4"></a>

<!-- append: kernel/lib/base.c -->
```c
int airi_snprintf(char *dst, size_t cap, const char *fmt, ...) {  // 普通调用方通过省略号提供额外参数，此入口建立遍历状态
    va_list args;  // 保存本次可变参数遍历状态，不是实际参数数组
    va_start(args, fmt);  // 用最后一个具名参数 fmt 作为起点初始化遍历
    int count = airi_vsnprintf(dst, cap, fmt, args);  // 转交同一数组与参数序列，取得完整所需字符数
    va_end(args);  // 结束本次遍历，和 va_start 成对使用
    return count;  // 把完整所需长度交回调用者，不将截断长度误作结果
}
```

## 用实际的两个实参核对长度与保存字节

新建 `labs/tutorial/format.c`，在主机 `main()` 中用一个五字节的局部数组调用刚写好的 `airi_snprintf()`。收回完整长度后，`printf()` 用 `%s` 读取保存的文字，用 `%d` 显示 `int required`，再用 `%zu` 显示 `sizeof(text)` 得到的 `size_t`。结尾比较长度与五个保存字节，两个条件都符合才返回 0。

<a id="code-labs-tutorial-format-c-1"></a>

<!-- write: labs/tutorial/format.c -->
```c
#include <airi/base.h>  // 取得自有字节或格式函数声明，主机观察程序按这些签名调用
#include <stdio.h>      // 主机观察程序借用 printf 和 puts 显示结果；内核函数仍使用自己的实现
int main(void) {  // 主机 C 运行时调用此入口，返回值成为观察进程退出状态
    char text[5];  // 观察数组只有五字节，最多保存四个字符和一个 NUL
    int required = airi_snprintf(text, sizeof(text), "%s:%u", "IO", 123u);  // 传字符串与 unsigned 实参，保存 IO:1 并取得所需长度 6
    printf("stored=%s required=%d capacity=%zu\n", text, required, sizeof(text));  // 并排显示实际文字、完整长度和数组容量，分别使用匹配格式
    return required != 6 || airi_memcmp(text, "IO:1", 5) != 0;  // 长度不符或保存的五字节含 NUL 不符时，观察程序失败
}
```

第二个主机程序接着验证上一章推演的错误方向。它另外准备 `wrong` 数组，在其中从左向右做一次右移，第一次写覆盖后续要读的 B，最后得到 `AAAAA`。正确的两次搬运仍调用原来的 `airi_memmove()`。同一进程另有五字节数组 `output`，这次只用 `%s` 将 `abcdef` 写进去。没有整数转换，`emit()` 和末尾的 NUL 处理依然应当给出 `abcd`、6 这两个结果。

用 `mkdir -p labs/host/base` 建立父目录，再新建 `labs/host/base/memmove_trace.c`。

<a id="code-labs-host-base-memmove-trace-c-1"></a>

<!-- write: labs/host/base/memmove_trace.c -->
```c
#include <airi/base.h>  // 取得自有字节或格式函数声明，主机观察程序按这些签名调用
#include <stdio.h>      // 主机观察程序借用 printf 和 puts 显示结果；内核函数仍使用自己的实现
#include <string.h>     // 主机观察用 strcmp/strcpy 检查或准备文字，不加入内核链接

int main(void) {  // 主机 C 运行时调用此入口，返回值成为观察进程退出状态
    char right[] = "ABCDE", left[] = "ABCDE", wrong[] = "ABCDE";  // 三个独立数组分别观察两个正确方向及错误正向算法
    airi_memmove(right + 1, right, 4);  // 把前四字节向高地址挪一格，逆序搬运后得到 AABCD
    airi_memmove(left, left + 1, 4);    // 把偏移 1 的四字节向低地址挪一格，得到 BCDEE
    for (unsigned i = 0; i < 4; ++i)    // 故意从低到高搬四字节，用于展示错误，不改变基础库
        wrong[i + 1] = wrong[i];  // 目标覆盖下一轮待读源字节，B/C/D 会先后丢失
    printf("right: ABCDE -> %s (expected AABCD)\n", right);  // 显示正确逆序搬运的实际结果和期望值
    printf("left:  ABCDE -> %s (expected BCDEE)\n", left);   // 显示正确正序搬运的实际结果和期望值
    printf("wrong forward loop: %s (source bytes overwritten)\n", wrong);  // 显示错误算法所得 AAAAA，将故障与正确实现并排观察
    char output[5];  // 另准备五字节数组，用于观察较长文字的截断
    int count = airi_snprintf(output, sizeof(output), "%s", "abcdef");  // 仅保存 abcd 和 NUL，但返回完整所需长度 6
    printf("format: cap=5 stored=%s required=%d\n", output, count);     // 同时显示截断结果与完整长度，防止混淆两种数量
    if (strcmp(right, "AABCD") || strcmp(left, "BCDEE") || strcmp(wrong, "AAAAA") ||  // 检查三个搬运结果，任一不符便进入失败出口
        strcmp(output, "abcd") || count != 6)  // 再检查截断文字与所需长度，两项都必须符合当前容量模型
        return 1;  // 本轮实际结果与期望不符，以非零状态结束主机观察
    puts("PASS lab/memmove: direction and truncation observed");  // 全部观察符合才打印本次成功标记
    return 0;  // 本轮所有结果均符合，向 shell 交回成功状态
}
```

在学习目录根目录运行下面的命令。第一条 `cc` 用本章新的 `main()` 重新生成 `build/probe`。第二条将另一份 `main()` 和同一个 `base.c` 链成 `build/memmove`。两个程序分别使用各自的 `main()`，并在主机上链接用于显示和比较的 C 库函数。仍用第 03 章的 `sh -eu`，两份程序中任一编译失败或退出非零，后面的命令便停止。

<!-- run -->
```sh
sh -eu <<'SH'  # 构建失败便结束，不继续运行先前的主机产物。
mkdir -p build  # 建立主机观察产物目录，已有目录也可继续
cc -std=c11 -O0 -g -Wall -Wextra -Werror -Iinclude labs/tutorial/format.c kernel/lib/base.c  -o build/probe  # 把本轮观察源码和实现编译链接成指定主机可执行文件
./build/probe  # 运行刚生成的主机观察，非零退出表示实际结果不符
mkdir -p build  # 建立主机观察产物目录，已有目录也可继续
cc -std=c11 -O0 -g -Wall -Wextra -Werror -Iinclude labs/host/base/memmove_trace.c kernel/lib/base.c  -o build/memmove  # 把本轮观察源码和实现编译链接成指定主机可执行文件
./build/memmove  # 显示两个正确方向、错误循环和截断的实际结果
SH
```

```text
stored=IO:1 required=6 capacity=5
right: ABCDE -> AABCD (expected AABCD)
left:  ABCDE -> BCDEE (expected BCDEE)
wrong forward loop: AAAAA (source bytes overwritten)
format: cap=5 stored=abcd required=6
PASS lab/memmove: direction and truncation observed
```

如果保存的 `IO:1` 正确，但所需长度只有 4，回到 `emit()` 检查 `count` 是否在拒绝写入 `2` 和 `3` 时照样增加。若只在 `"%s:%u"` 的观察里失败，先确认冒号走普通字符分支，`%u` 取到的仍是第二个实参。仅用 `%s` 的第二个程序共用输出规则，可以帮忙判断问题在哪段转换。

现在已经有能传给串口的文字了。内核开机时还需要决定写下哪些值。第 05 章先用主机程序填一份启动地图，检查地址范围与各段用途。等真实引导响应接进来，内核就能通过同一个校验过程，取得以后要用日志报告的内存数据。
