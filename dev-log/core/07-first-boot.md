# 07 · 把 ELF 放入 UEFI 镜像并看到第一行

<a id="boot-medium"></a>

上一章用 `llvm-readelf` 看到了 `build/normal/airios.elf` 的入口地址。现在要让虚拟电脑从这个地址开始运行，并在终端看到内核发来的第一行文字。先将 ELF 放进一张可启动的虚拟光盘，再将光盘接到 QEMU。启动后，OVMF 先运行 Limine，Limine 再按光盘上的配置找到 ELF。内核发出的 `[AIRI_LESSON_READY] _start -> C -> UART` 会由 QEMU 写到主机日志。

介质采用 ISO 光盘映像，它是主机上的一个文件，保存虚拟光盘的目录、文件内容和启动信息。QEMU 把它接成 guest 的光盘后，固件和引导器读取的是这个介质。打包脚本会把主机的 `build/normal/airios.elf` 复制到介质内 `/boot/airios.elf`，后面的配置使用介质内路径。

UEFI 还需要先找到可执行的引导程序。这里使用 Limine 已经制好的 `limine-uefi-cd.bin`：内部是一份 FAT 文件系统映像，按目录和文件记录保存着 `/EFI/BOOT/BOOTX64.EFI`。FAT 的目录结构让固件能够按路径找到 EFI 程序；其中的机器码才是随后运行的 Limine。

xorriso 制作外层 ISO 时，将这份 bin 登记为 UEFI 光盘启动映像。OVMF 因而从 bin 内部取得 EFI 程序。脚本也会在外层 ISO 保存同名 EFI 路径，本次光盘入口的来源仍是已登记的 bin。Limine 固定版本的[构建规则](https://github.com/Limine-Bootloader/Limine/blob/v12.9.2/GNUmakefile.in#L229-L246)可以对应到这份预制内容：先建立 FAT，再放入 EFI 目录。

EFI 程序开始运行以后，Limine 再找到介质上的 limine.conf，按配置读取外层 `/boot/airios.elf`，装入并跳到 `_start`。前一次装载启动引导程序，后一次装载自己的内核；编译 ELF 与打包介质分别为它们提供输入。

## 配置指向介质里的内核

`timeout: 0` 跳过菜单倒计时，verbose/serial 选择引导器自己的详细和串口输出，不是调用内核日志函数。`/AiriOS` 是菜单项，缩进字段归它；protocol 指交接协议，`boot():/boot/airios.elf` 指启动介质上的载荷。

resolution 只是请求尺寸，实际可用帧缓冲由响应决定。kaslr=no 关闭内核地址随机化，使固定链接和调试地址一致；随机化本用于增加猜测地址的难度，当前先保留可重复布局。

**新建 `config/boot/limine.conf`：**

<a id="code-config-boot-limine-conf-1"></a>

<!-- write: config/boot/limine.conf -->
```text
timeout: 0
verbose: yes
serial: yes

/AiriOS
    protocol: limine
    path: boot():/boot/airios.elf
    resolution: 1280x800x32
    kaslr: no
```

## 主机先组织目录树，制镜像工具再写入启动信息

等我们运行 `make_command(target='all')`，Make 会先按上一章的规则构建 ELF，再执行 `python3 scripts/image.py normal`。`sys.argv[1]` 是 `normal`，所以 `out` 为学习目录下的 `build/normal`，`staging` 为其中的 `iso/`。这时目录还在主机磁盘上，脚本会重新建立这棵用来制盘的目录树。上一次写出的 `airios.elf` 与即将生成的 `airios.iso` 都在它外面。

四次 `shutil.copyfile()` 逐一安排光盘内容。表中的目标路径都从主机暂存目录 `build/normal/iso/` 开始计算。制盘后，同样的相对路径就能从光盘根目录下找到。

| 主机输入 | staging内的位置 | 后续用途 |
| --- | --- | --- |
| `build/normal/airios.elf` | `boot/airios.elf` | Limine 按配置装载的内核 |
| `config/boot/limine.conf` | `limine.conf` | 运行中的 Limine 读取配置 |
| `third_party/limine/BOOTX64.EFI` | `EFI/BOOT/BOOTX64.EFI` | 外层 ISO 保存的 EFI 文件 |
| `third_party/limine/limine-uefi-cd.bin` | `boot/limine/limine-uefi-cd.bin` | 内含 FAT 与 EFI 程序，登记为本次光盘启动映像 |

**新建 `scripts/image.py`，先建立目录和复制文件。**

<a id="code-scripts-image-py-1"></a>

<!-- write: scripts/image.py -->
```python
import shutil      # 复制文件及移除旧的打包目录树
import subprocess  # 启动主机工具，取得退出状态或保存进程对象
import sys  # 取得脚本文件名之后的 profile 参数
from tools import ROOT, tool  # 借用工程根路径及已确定的工具查找顺序

profile=sys.argv[1]  # 读取 Make 传入的第一个用户参数，例如 normal
out=ROOT/'build'/profile  # 当前 profile 的 ELF 输入和 ISO 输出共用此构建目录
staging=out/'iso'     # 暂存介质目录树，稍后整体交给 xorriso
if staging.exists():  # 本轮打包前判断旧 staging 是否存在，避免删除缺失路径
    shutil.rmtree(staging)  # 递归删除旧介质目录，下一步只放入本轮选定的文件
(staging/'boot/limine').mkdir(parents=True)  # 创建介质中的引导材料目录，并连同缺失的父目录建立
(staging/'EFI/BOOT').mkdir(parents=True)     # 创建 UEFI 默认启动路径的父目录
shutil.copyfile(out/'airios.elf',staging/'boot/airios.elf')  # 把本次 ELF 放到 Limine 配置将读取的介质路径
shutil.copyfile(ROOT/'config/boot/limine.conf',staging/'limine.conf')  # 把内核路径及交接协议配置放到介质根目录
shutil.copyfile(ROOT/'third_party/limine/BOOTX64.EFI',staging/'EFI/BOOT/BOOTX64.EFI')  # 在外层 ISO 保留同名 EFI 文件；本次光盘入口由登记的 bin 提供
shutil.copyfile(ROOT/'third_party/limine/limine-uefi-cd.bin',  # 选择已校验的 UEFI 光盘启动映像作为复制来源
                staging/'boot/limine/limine-uefi-cd.bin')  # 将光盘启动映像放进 xorriso 稍后登记的介质路径
```

### 将整棵目录写成可启动的光盘文件

复制完成后，`build/normal/iso/boot/airios.elf` 已经在主机上，但 QEMU 要接入的是一份光盘映像。下面启动 `xorriso`，把暂存目录作为输入，把 `build/normal/airios.iso` 作为 `-o` 的输出。特别注意 `--efi-boot` 的下一项是相对于暂存目录的路径 `boot/limine/limine-uefi-cd.bin`。制盘时将这份 FAT 映像登记为 UEFI 启动项，开机后 OVMF 才能从光盘的启动目录记录找到它。

**继续追加制盘命令和输出路径，完成 `scripts/image.py`。**

<!-- append: scripts/image.py -->
```python
subprocess.run([tool('xorriso','xorriso'),'-as','mkisofs','-R','-r','-J',  # 选择 xorriso，使用 mkisofs 参数风格与目录命名扩展建立 ISO
    '--efi-boot','boot/limine/limine-uefi-cd.bin','-efi-boot-part',  # 把这份映像登记为 UEFI 启动项，同时提供 EFI 启动分区形式
    '--efi-boot-image','--protective-msdos-label',str(staging),  # 登记启动映像及保护标签，最后传入待打包目录树
    '-o',str(out/'airios.iso')],check=True)  # 写入此 profile 的 ISO；制镜像工具失败会停止脚本
print(f'Image: {out/"airios.iso"}')  # 打印实际生成的主机镜像路径供启动脚本使用
```

## 用本次串口输出确认装载后实际执行

<a id="host-guest-output"></a>

主机脚本运行 QEMU，guest 在其中执行内核；脚本不直接读取内核局部数组，而用 `-serial file:路径` 接收 COM1 字节到 serial.log。QEMU 自身 stdout/stderr 写 qemu.log，分别保存 guest 输出与主机虚拟机诊断。

`-display none` 关闭图形窗口，串口仍工作；`-monitor none` 关闭 QEMU 自己的监控台，避免批处理标准输入接错。连接方式见 [QEMU 字符设备选项](https://www.qemu.org/docs/master/system/invocation.html#character-device-options)。

<a id="qemu-machine"></a>

机器固定为 q35 主板、qemu64 CPU、单 CPU、256 MiB。主板型号决定当前可用的设备和连线，CPU 型号决定暴露的指令能力；TCG 将 guest 指令翻译成主机可执行的操作，所以 Apple Silicon 也能运行这份 x86-64 内核。`cdrom` 连接新 ISO，`boot d` 让固件优先尝试光盘。

固件另由两份 `pflash` drive 提供。这里 pflash 模拟保存固件的 Flash 内容，code 放第 02 章校验过的只读机器码，vars 则采用本轮新复制的可写变量区。QEMU 创建机器后，虚拟 CPU 先执行这些固件代码；ISO 中的 Limine 直到 OVMF 完成启动选择后才运行。每轮复制 vars 使一次启动对变量的修改留在本轮目录中。

**新建 `scripts/first_boot.py`，先准备本轮文件和QEMU参数：**

<a id="code-scripts-first-boot-py-1"></a>

<!-- write: scripts/first_boot.py -->
```python
"""Bounded serial-only observation before the full QMP test harness exists."""  # 只按本次串口标记观察启动，超过截止时间即失败
from pathlib import Path  # 将文件名包装为可拼接、可读取的路径对象
import shutil      # 为本轮 QEMU 复制可写固件变量
import subprocess  # 启动主机工具，取得退出状态或保存进程对象
import time  # 用单调时钟等待启动，并在两次检查之间暂停
from tools import ROOT, tool  # 借用工程根路径及已确定的工具查找顺序

work = ROOT / 'build/first-boot'  # 把本轮启动副本与观察日志放在独立目录
work.mkdir(parents=True, exist_ok=True)   # 建立观察目录，已有目录中保留其他文件
firmware = ROOT / 'third_party/firmware'  # 固定固件缓存仅作为输入，不直接修改变量镜像
shutil.copyfile(firmware / 'edk2-i386-vars.fd', work / 'vars.fd')  # 为这轮 QEMU 复制可写变量文件，原始固件缓存保持固定
serial = work / 'serial.log'    # 主机用此文件接收 guest COM1 发出的字节
serial.unlink(missing_ok=True)  # 先删旧串口记录；不存在时不报错，避免旧成功被误认
command = [tool('qemu-system-x86_64', 'qemu'), '-machine', 'q35', '-accel', 'tcg',  # 选择 QEMU 并固定 q35 PC 与跨架构 TCG 执行
           '-cpu', 'qemu64', '-smp', '1', '-m', '256M', '-vga', 'std', '-display', 'none', '-monitor', 'none', '-no-reboot',  # 固定 CPU、单核和内存；关闭图形窗口，复位时不自动重启
           '-drive', f'if=pflash,format=raw,unit=0,readonly=on,file={firmware / "edk2-x86_64-code.fd"}',  # unit 0 只读装入固件机器码，f 字符串嵌入实际文件路径
           '-drive', f'if=pflash,format=raw,unit=1,file={work / "vars.fd"}',  # unit 1 装入本轮可写固件变量副本
           '-cdrom', str(ROOT / 'build/normal/airios.iso'), '-boot', 'd',  # 把当前 normal 镜像作为光盘，并优先从光盘启动
           '-serial', f'file:{serial}']  # 将 COM1 输出连接到此轮主机日志文件，列表到此闭合
```

### 等待串口送完完整的一行

`command` 已经指向本轮光盘、只读固件和变量副本，旧的 `serial.log` 也已经删去。调用 `subprocess.Popen()` 后，`process` 是这次主机 QEMU 进程，Python 不必等它退出就能继续。QEMU 的标准输出和标准错误都写进 `qemu.log`；上一段 `-serial file:...` 指定的 `serial.log` 则会收到虚拟串口送出的字节。

循环每隔 0.1 秒打开 `serial.log` 读一次。假如这次读到了 `[AIRI_LESSON_READY] _start -> C`，代码仍会等待，因为一行末尾的换行还没到。等完整行出现，`splitlines(keepends=True)` 给出的这一项既有标记前缀也以换行结束，脚本才打印串口内容并跳出循环。等待期间，`process.poll()` 若返回整数，说明 QEMU 已退出；进程仍在、但达到 90 秒的单调时钟截止点时，则从循环的 `else` 报告超时。

**继续追加启动和等待。下一段马上接上 `finally`，两段都写完再运行。**

<!-- append: scripts/first_boot.py -->
```python
with (work / 'qemu.log').open('w') as errors:  # 打开 QEMU 自身诊断文件；退出此范围时关闭主机文件句柄
    process = subprocess.Popen(command, stdout=errors, stderr=errors)  # 启动 QEMU 后立即取得进程对象；其 stdout/stderr 都写诊断文件
    try:  # 把本轮等待异常与 finally 中的进程清理关联起来
        deadline = time.monotonic() + 90    # 单调时钟的当前值加 90 秒，得到本轮等待截止点
        while time.monotonic() < deadline:  # 只在截止点之前继续读本轮串口记录
            text = serial.read_text(errors='replace') if serial.exists() else ''  # 日志存在才读取；未完整解码的字节替换成提示字符，尚无文件则用空串
            if any(line.endswith('\n') and line.startswith('[AIRI_LESSON_READY]')  # 同时要求完整换行和内核标记前缀，残缺行不能判断成功
                   for line in text.splitlines(keepends=True)):  # 保留每行尾部换行，逐行给 any 检查，直到取得一条完整标记
                print(text, end='')  # 显示本轮串口文字；不额外添加换行，因为日志已有行尾
                break  # 已取得完整成功标记，结束等待并进入 finally 回收 QEMU
            if process.poll() is not None:  # poll 返回退出状态时说明 QEMU 已结束，无法继续等待新标记
                raise RuntimeError('QEMU exited before the complete serial marker')  # 未看到标记就退出，报告启动失败而非把进程结束当成功
            time.sleep(0.1)  # 两次读日志之间暂停 0.1 秒，避免主机持续忙等
        else:  # while 未通过成功标记执行 break，说明等到截止时间仍无完整标记
            raise RuntimeError('Boot timed out after 90 seconds')  # while 无 break 地到达截止点，报告本轮等待超时
```

### 读到标记或报告失败后，结束本次虚拟机

内核打印标记后会执行 `hlt`，它暂停的是虚拟 CPU。主机上的 QEMU 进程仍持有光盘和日志，Python 还需要结束它。下面的 `finally` 与上面的 `try` 对齐，无论等待循环打印成功输出还是抛出异常，都会执行这里。从 `terminate()` 发出终止请求，到 `wait()` 收到进程退出状态，才算办完本次运行所用进程的清理。

**追加清理路径，完成 `scripts/first_boot.py`。**

<!-- append: scripts/first_boot.py -->
```python
    finally:  # 无论取得标记还是异常，都进入 QEMU 清理路径
        process.terminate()  # 先请求主机 QEMU 进程正常终止，guest 的 hlt 不会代替这个动作
        try:  # 先尝试带五秒上限的等待，超时才进入 kill 路径
            process.wait(timeout=5)  # 最多等五秒并回收 QEMU 的退出状态
        except subprocess.TimeoutExpired:  # QEMU 未在清理期限内退出，升级为强制结束
            process.kill()  # 强制结束仍未退出的 QEMU 进程
            process.wait()  # 回收被强制结束的进程，避免留下未收取的子进程状态
```

材料沿用第 02 章锁定版本。先执行 image，Make 会先满足 ELF 依赖，再打包本轮 ISO；随后 first_boot 才启动机器并等待设备输出。两步任一失败都不能用已有文件或旧标记替代。

命令块在独立的 `sh -eu` 中顺序执行，任一构建或检查失败都会结束这次 shell，后面的命令不会消费旧产物。外层 SH 与内层 PY 各自关闭完整程序，保留它们所在的独占行。

**在学习目录根目录运行：**

<!-- run -->
```sh
sh -eu <<'SH'  # 本次构建成功后才继续检查或启动；失败时结束独立shell
PYTHONPATH=scripts python3 - <<'PY'  # 标准输入中到下一独立 PY 行之前的内容交给 Python，不由 shell 展开
import subprocess  # 启动主机工具，取得退出状态或保存进程对象
from tools import make_command  # 取得指向当前工具和目标的 Make 参数列表
subprocess.run(make_command(target='all'), check=True)  # 按当前源文件生成 ELF 与 ISO；任一步非零退出停止此观察
PY
python3 scripts/first_boot.py  # 启动本轮虚拟机并等待完整串口标记，成功或失败后都回收进程
SH
```

先观察 `Image:` 所打印的 `build/normal/airios.iso`，然后等 `[AIRI_LESSON_READY] _start -> C -> UART`。前一行来自主机制盘脚本。后一行由写在 `kernel/boot/limine.c` 的 C 入口发出，经串口出现在 `build/first-boot/serial.log`。看到后一行，说明这次已经从光盘装入 ELF、换到内核的栈、进入 C 并写出了完整记录。

如果制盘时报告 `AIRI_XORRISO must name an executable file`，先检查这次 shell 的工具覆盖值，修正路径或执行 `unset AIRI_XORRISO` 恢复查找后，再运行整段命令。此时还没有启动本轮 QEMU。若已经出现 `Image:`，随后等待时报错，才去看 `build/first-boot/qemu.log` 中的 QEMU 诊断和 `serial.log` 中固件、引导器或内核实际已写出的文字。

当前入口能报告自己已经开始执行。下一章从运行中的 Limine 取得真实的内存地图，让内核在停机前回答这台虚拟机上哪些物理内存可以分配。
