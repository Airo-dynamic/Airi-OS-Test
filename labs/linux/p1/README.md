# Linux P1：main 与原始 syscall

两份程序都在 Linux 用户态输出文字，差别在入口与服务路径。ordinary 由 C 运行时准备 main，raw 则由我们自己的 _start 直接布置 Linux 系统调用寄存器；两者都没有像 guest 内核那样直接写 UART。

完整程序：[ordinary.c](ordinary.c)、[raw_start.S](raw_start.S)；执行与 GDB 检查：[run.sh](run.sh)。需要 x86-64 Linux、cc、readelf、objdump、nm、GDB、Python3。macOS 不可直接运行这个 Linux raw ELF。

若已经在 x86-64 Linux，进入本目录运行 `sh run.sh`。本轮从此入口编译并运行两份程序，随后由 GDB 执行原始 `write`，看到返回 47 字节。若当前是 Mac，可从工程根用 `./airios linux-lab`。脚本把此实验源码放到个人 Linux 主机的 `~/AiriOS-labs/p1`，构建、运行、单步，再取回 `artifacts/linux-p1` 中的记录。

run.sh 用显式参数调用 ordinary，所以预期看到 main(argc=3)，并非每次随意启动都固定为 3。raw 输出 `raw: _start -> syscall(write) -> syscall(exit)`。run.sh 还验证 raw 无解释器/未定义符号，GDB 单步 write 的返回值等于写入字节数，下一 RIP 对应 airi_after_write。正常程序入口来自运行时，main 的返回由运行时转成退出行为。

这两条路径怎样把参数、寄存器和退出交给 Linux，见 [L01 完整教程](../../../dev-log/linux/01-entry.md)。这两个程序运行于 Linux，不是 AiriOS 用户程序。
