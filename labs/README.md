# 从字节与启动信息开始观察状态

在第 04 章，主机程序先用同一段 `ABCDE` 比较有重叠时的搬运方向。第 05 章同样在主机上构造启动信息，验证内存范围是否可以交给内核。这两个算法只读写调用者提供的数组或结构，运行器负责通过主机 libc 打印结果；到后面的 QEMU 章节，同一部分实现才接到虚拟机里的启动入口。

- [重叠复制与格式化](host/base/memmove_trace.c)：沿第04节的同一个ABCDE数组观察正确反向复制、错误正向复制，以及容量5时的终止符与返回长度。
- [启动合同](host/boot/boot_info_probe.c)：沿第05节的两段物理地址范围，观察合法输入、版本错误、范围重叠与空段。

例如 memmove 观察中的错误正向复制会读到刚写过的字节，输出把这种破坏显示出来；主机并没有替我们实现或修正算法。完成 T03 后，`./airios learn lab memmove`和`./airios learn lab boot-info`会构建观察程序并把输出保存在artifacts/labs。在此前的章节中，使用各节已经提供的编译与运行命令。

[Linux入口对照](linux/p1/README.md)承接K13，实际连接状态与限制见[项目验证记录](../docs/verification.md)。可选的[GUI编辑事务观察](https://github.com/Airo-dynamic/Airi-OS-Test/blob/gui/dev-log/graphics/17-editing.md)在G17提供；合入并完成对应支线后才使用`./airios learn lab editor`。宿主编辑与保存不能证明guest已经具有文件系统。
