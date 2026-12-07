# 01 · 让构建使用正确的一份工具

上一章已能找到一个程序并运行版本命令。接下来要让编译器处理我们写的 C 文件，但同一份工程会产生两类程序：主机观察程序直接在当前 Mac 或 Linux 上运行，内核则交给 QEMU 中的 x86-64 CPU。即使源码相同，目标环境也不同，不能把生成 Mac 应用的默认选项直接用于内核。

编译器本身仍运行在主机上，为另一种机器或环境生成代码，这称为交叉编译。LLVM 是一组编译工具，Clang 把 C 变成目标代码，LLD 将目标文件连成可装载的程序。macOS 系统 Clang 和 Homebrew 安装的 LLVM 可以同时存在；Homebrew 是主机的软件包管理器，本章用它的安装位置优先选择内核工具，目标架构与具体选项稍后进入构建规则。

留在上一章创建的学习目录，本章新建 `scripts/tools.py`，继续使用同一个 `scripts/`。我们会得到一组可以交给 Make 的参数。Make 是以后负责按规则执行编译的程序，其中 `CC` 指定内核 C 编译器，`LD` 指定内核链接器，`HOST_CC` 指定在主机上编译观察程序所用的编译器。现在先打印参数，等第 06 章写好构建规则，再用这组参数真正编译内核。

## 先让脚本定位到自己的工程

<a id="tool-paths"></a>

查找工具以后还要读取锁文件、写 build 目录，因而脚本需要知道工程在哪里。终端的当前工作目录可以改变，模块自己的源码位置却仍属于这份工程。`tools.py` 将从后者建立 ROOT，其他脚本再复用它。

绝对路径从 `/` 起算，如 `/Users/airi/AiriOS-work`；相对路径从当前工作目录起算。`__file__` 是 Python 给当前模块的源码文件名，`Path(__file__)` 将它包装为路径对象，`resolve()` 找到实际位置。若文件是工程下的 `scripts/tools.py`，`parents[0]` 就是 scripts，`parents[1]` 才是工程根目录。

Path 还负责组合后续候选位置：`Path("/opt/homebrew") / "opt" / "llvm" / "bin" / "clang"` 得到 `/opt/homebrew/opt/llvm/bin/clang`。这里 `/` 是路径拼接操作，不执行文件，也不做数值除法。

**新建 `scripts/tools.py`：**

<a id="code-scripts-tools-py-1"></a>

<!-- write: scripts/tools.py -->
```python
"""Resolve each executable without modifying the process PATH."""  # 查找函数返回所选路径，不改当前进程的 PATH
import os  # 读取环境变量并检查文件执行权限
from pathlib import Path  # 用路径对象保存和拼接目录、文件名
import platform  # 判断当前主机是否为 macOS
import shutil  # 复用标准库的 PATH 查找

ROOT = Path(__file__).resolve().parents[1]  # 当前文件在 scripts 中；第二层父目录就是工程根目录
```

## 同名工具存在多份时，明确采用哪一份

现在选择 Clang。启动文件名是 clang，Homebrew 安装这一组文件的配方却叫 llvm，因此调用为 `tool("clang", "llvm")`。两个参数共同形成上面的候选路径；没有配方时，默认的 `formula=None` 就跳过这一步。

### 已指定 Clang 路径时，先核对这一个文件

假设要让工程使用自己安装的 Clang。运行构建命令前可以将它的路径写进环境变量 `AIRI_CLANG`。调用 `tool("clang", "llvm")` 时，`name` 是字符串 `"clang"`，第一行将它转成大写并加上 `AIRI_`，于是接下来的检查就是 `'AIRI_CLANG' in os.environ`。`os.environ` 是当前进程收到的环境变量映射。检查键是否存在，可以区分这个变量没有设置和设置成了空字符串。

例如，本章最后的失败观察会传入 `AIRI_CLANG=''`。进入 `if` 后，`value` 是空字符串，`not value` 立即成立，函数就在这里报错。传入非空路径时，再用 `is_file()` 检查它是不是文件，用 `os.access(..., os.X_OK)` 检查当前用户能否执行。路径有效时的 `return` 会立刻结束本次查找。

**在 `scripts/tools.py` 末尾开始写 `tool()`。这一段先处理显式设置，下面两段继续写在同一函数内。**

<a id="code-scripts-tools-py-2"></a>

<!-- append: scripts/tools.py -->
```python
def tool(name, formula=None):  # name 是命令名；formula 默认 None，表示没有 Homebrew 配方
    variable = 'AIRI_' + name.upper().replace('-', '_').replace('.', '_')  # ld.lld -> AIRI_LD_LLD
    if variable in os.environ:  # 检查键是否存在，空字符串也算用户做过显式设置
        value = os.environ[variable]  # 从“变量名 -> 字符串”映射取出这一次覆盖值
        candidate = Path(value).expanduser()  # 将路径开头的 ~ 展开为当前用户目录
        if not value or not candidate.is_file() or not os.access(candidate, os.X_OK):  # 空值、非文件或不可执行均拒绝
            raise RuntimeError(f'{variable} must name an executable file: {value!r}')  # !r 保留引号，空值也能看清
        return str(candidate.absolute())  # 返回绝对路径字符串；保留符号链接名，不调用 resolve
```

`absolute()` 在相对路径前补上当前工作目录。这里需要保留文件名，例如 `ld.lld` 可能是指向通用 `lld` 的符号链接，启动时以 `ld.lld` 这个名称进入，链接器据此选择模式。前面 `ROOT` 要找到模块实际所在的工程，才需要跟随链接的 `resolve()`。

### 省略显式路径时，再检查安装目录和 PATH

未设置 `AIRI_CLANG` 时，`tool("clang", "llvm")` 会在 macOS 上先查 Homebrew 的 LLVM 目录。第一次循环将 `/opt/homebrew`、配方 `llvm`、`bin` 和文件名 `clang` 接成 `/opt/homebrew/opt/llvm/bin/clang`。这份文件有效就立刻返回。找不到时，循环才以 `/usr/local` 重试。Linux 会越过这个循环。

**追加 Homebrew 查找，首行与前面的 `if variable in os.environ` 对齐。**

<!-- append: scripts/tools.py -->
```python
    if platform.system() == 'Darwin' and formula:  # macOS 且已给配方名时才进入 Homebrew 搜索
        for prefix in ('/opt/homebrew', '/usr/local'):  # 元组按此顺序提供 Apple Silicon、Intel 两个候选前缀
            candidate = Path(prefix) / 'opt' / formula / 'bin' / name  # Path 的 / 拼成路径，不是数值除法
            if candidate.is_file() and os.access(candidate, os.X_OK):  # 候选必须实际存在且具有执行权限
                return str(candidate)  # 第一个有效候选结束搜索，后面的目录不再尝试
```

走到下面时，Clang 还没有选定。此时沿用上一章的 `shutil.which()`，按 PATH 查找 `clang`。找到就把路径交给调用者，找不到才报告各平台对应的依赖包。等本章最后打印构建参数时，`CC=...` 后面那段路径就来自上述三个返回位置之一。

**继续在 `tool()` 内追加 PATH 查找和最后的报错，完成这个函数。**

<!-- append: scripts/tools.py -->
```python
    path = shutil.which(name)  # 前两种策略未选中时，按 PATH 从左到右寻找命令
    if path is not None:  # which 的失败值为 None，成功值为路径字符串
        return path  # 将 PATH 选中的文件交给后续构建调用
    raise RuntimeError(f'Missing {name}. macOS: brew install llvm lld qemu xorriso mtools make; '  # 相邻字符串字面量会拼成同一消息
                       'Debian/Ubuntu: apt install clang lld llvm qemu-system-x86 ovmf xorriso mtools make; '  # Debian 系工具包名
                       'Arch/CachyOS: pacman -S clang lld llvm qemu-system-x86 edk2-ovmf xorriso mtools make. '  # Arch 系工具包名
                       'Firmware must also match config/deps.lock.json.')  # 工具安装之外，固件还须匹配项目锁
```

## 把三种角色交给同一次 Make 调用

工具分别选好以后，要把它们带到构建执行器。GNU Make 读取 Makefile 中的目标和规则：目标说明这次要形成哪种产物，规则中的变量决定采用哪些工具。调用 `make_command("normal", "kernel")`，意味着选择 normal 配置下的 kernel 目标；随后规则用 CC 编译内核、用 LD 链接，主机观察规则则用 HOST_CC。一个参数列表可以提供三者，不表示三者都在每个目标中执行。

make_command 首先需要启动这次构建的 Make。显式设置 AIRI_GMAKE 就只接受指定路径，无效时停止；没有设置才先找 gmake，失败后改找 make，后者是 Linux 常见的 GNU Make 命令名。取得 Make 路径后，再调用同一个 tool 函数分别选 Clang、LLD 和主机 cc。

这些结果接下来进入 argv 列表。比如前面选中 Homebrew Clang，`f'CC={tool("clang", "llvm")}'` 就形成一个 `CC=/opt/homebrew/opt/llvm/bin/clang` 字符串。它是交给 Make 的一项参数，不会在 Python 中创建名为 CC 的变量。LD 与 HOST_CC 按同样方式形成各自的一项，最后接上目标名。

**追加到 `scripts/tools.py` 末尾：**

<a id="code-scripts-tools-py-3"></a>

<!-- append: scripts/tools.py -->
```python
def make_command(profile='normal', target='all'):  # 两个默认参数分别选择构建配置和 Make 目标
    if 'AIRI_GMAKE' in os.environ:  # 用户明确指定 GNU Make 时，路径错误必须直接报告
        make = tool('gmake', 'make')  # 从显式覆盖取得 GNU Make 文件，不退回另一份 make
    else:  # 没有显式覆盖时允许尝试两种常见命令名
        try:  # 先尝试 Homebrew 常见的 gmake 名称
            make = tool('gmake', 'make')  # 找到后保留这条执行路径
        except RuntimeError:  # gmake 不存在时改试系统的 make
            make = tool('make')  # Linux 的 GNU Make 通常就叫 make
    return [make, '-j4', f'PROFILE={profile}', f'CC={tool("clang", "llvm")}',  # argv 前半：程序、并发数和配置/编译器赋值
            f'LD={tool("ld.lld", "lld")}', f'HOST_CC={tool("cc")}', target]  # argv 后半：链接器、主机编译器和目标；尚未执行
```

现在 `make_command("normal", "kernel")` 的结果已经包含本次构建所需的信息：第零项是 Make 路径，`-j4` 允许最多四项构建任务并行，后面是 PROFILE、CC、LD、HOST_CC 四项赋值，末项是 kernel。Make 运行以后才会按规则使用这些值；本章的打印只让我们看到将交出的调用数据，还没有编译产物。

下面先打印这份调用数据，再给 Clang 设置一个空路径观察拒绝分支。`PYTHONPATH=scripts` 只为这一次 Python 进程增加模块搜索目录，使 `from tools import ...` 找到刚写好的模块；PATH 搜索可执行程序，两者不能互换。Shell 的 heredoc 把两条 PY 标记间的完整程序交给 Python，末条 if 则检查失败退出码。

**在学习目录根目录运行：**

<!-- run -->
```sh
PYTHONPATH=scripts python3 - <<'PY'  # 标准输入中到下一独立 PY 行之前的内容交给 Python，不由 shell 展开
from tools import tool, make_command  # 分别取得可执行路径和完整的 Make 参数列表
print(tool('cc'))  # 打印实际找到的主机编译器路径，尚未运行编译器
print(make_command(target='kernel'))  # 打印内核构建参数，当前未启动 Make
PY
if AIRI_CLANG='' PYTHONPATH=scripts python3 -c 'from tools import tool; tool("clang", "llvm")'; then exit 1; fi  # 显式空路径必须失败；若意外返回成功则以非零中止
```

在本机 Linux 上，第一段打印了以下两行。

```text
/usr/bin/cc
['/usr/bin/make', '-j4', 'PROFILE=normal', 'CC=/usr/bin/clang', 'LD=/usr/bin/ld.lld', 'HOST_CC=/usr/bin/cc', 'kernel']
```

第一行是这次找到的主机编译器。第二行是传给 Make 的列表。正常编译时，第一项会成为要启动的程序，`CC=/usr/bin/clang` 则是一整项参数。macOS 可能显示 Homebrew 下的 `gmake` 和 `clang`，位置不同，仍可以按同样顺序对照每一项。

最后一条命令有意传入空路径，出现 `AIRI_CLANG must name an executable file: ''` 就是命中了前面写的拒绝分支。如果第一段就报同一错误，先检查当前 shell 是否已设置 `AIRI_CLANG`。要恢复自动查找，可以执行 `unset AIRI_CLANG` 后再试。若错误是 `Missing ld.lld`，则是 Clang 已经选定，轮到列表里的链接器时缺少可执行文件。

macOS 缺少依赖时用 `brew install llvm lld qemu xorriso mtools make` 安装，再运行同一段观察。下一步将准备编译之外的输入：CPU 启动时先执行的固件、装入内核的引导程序，以及双方共享的协议声明。
