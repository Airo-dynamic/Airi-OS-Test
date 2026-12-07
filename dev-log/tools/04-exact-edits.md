# T04 · 只替换已确认的源码窗口

从 T03 的学习目录继续。运行 `learn export` 时，工具根据前面各章的修改，先在内存中拼出要写到新目录的所有文件。许多章只改先前文件里的几行。比如第 K15 章要在 `kernel/main.c` 的 `[LESSON]` 日志和文字会话初始化之间插入一句 `airi_memory_init(info)`。如果前面增添了其他代码，行号会变，包含这两行的旧文本仍能确定插入位置。

这一次先写一个主机 Python 程序，核对 T01 的 `scripts/course.py` 是否按这种方式编辑。程序会交给它一份很短的章节，按顺序写入、追加，再替换。既然同一个文件里可能出现两处相同的文字，我们还会观察这种情况下编辑器在哪一步拒绝，已经应用的前一项是否会留在读者的文件集合里。

<a id="exact-window-model"></a>
## 写出三个动作，再读一次修改后的内容

第一项名为 `test_order()`，它要创建一份内存中的 `x.c`，内容是 `one\n`。`append` 再追加 `two\n`，于是文件成为 `one\ntwo\n`。最后给 `replace` 旧文本 `one\n` 和新文本 `new\n\n`。完成后应是 `new\n\ntwo\n`。中间的空行来自新文本中的第二个换行，`two` 留在它后面。

先新建 `tests/course_edits_test.py`。这份文件要调用学习目录已有的解析器。Python 给当前脚本设置的 `__file__` 是这份测试文件的路径。`Path(__file__).resolve().parents[1]` 取它的第二层父目录，也就是工程根目录，再拼接 `scripts` 作为额外模块搜索位置，`import course` 就能读取当前工程里的 `course.py`。

`edit()` 和 `replace()` 负责把实际文字放进 Markdown 代码围栏。两种形式都先放一行指明动作和文件名的标记。`write` 和 `append` 随后各有一个围栏，`replace` 则在 `before` 和 `after` 两个标签下分别保存旧文本和新文本。传入的内容已经带末尾换行，构造时直接接关闭围栏。这样等一下交给编辑器的就和真实教程使用的是同一种输入。

<!-- write: tests/course_edits_test.py -->
```python
"""Exercise exact teaching edits without starting a guest or changing a learner tree.""" # 仅验证作者编辑协议。
from pathlib import Path # 从测试文件位置找到同一份工程脚本。
import sys # 将当前工程scripts加入模块搜索位置。
import unittest # 每个正常和错误场景都保留具体断言。
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / 'scripts')) # 不依赖运行时所在目录。
import course # 使用真实编辑器，不在测试内重写解析算法。

def edit(mode, name, code): # 生成一个完整write或append动作。
    return f'<!-- {mode}: {name} -->\n```c\n{code}```\n' # code含末尾换行，围栏外不补源码字节。

def replace(name, before, after): # 旧窗口与新窗口有各自明确标签。
    return f'<!-- replace: {name} -->\n<!-- before -->\n```c\n{before}```\n<!-- after -->\n```c\n{after}```\n' # 空after直接关闭围栏，表示删除。

```

接下来写 `CourseEdits`。`unittest` 会调用名字以 `test_` 开头的方法，`self.assertEqual()` 用来比较编辑后的字典。第一项走完 `one`、`two`、`new`，确认替换只动了前一行。第二项用空新文本删除 `one\n`，留下 `two\n`。第三项给旧的 `write`、`append` 各一个空块，应当依次留下两个换行。把类的开头和这三项追加到同一文件。

<!-- append: tests/course_edits_test.py -->
```python
class CourseEdits(unittest.TestCase): # 每项使用新的内存字典，不操作真实源码目录。
    def test_order(self): # 写入、追加、替换按文章次序组合。
        state = {} # 章节起点还没有文件。
        course.apply(edit('write', 'x.c', 'one\n') + edit('append', 'x.c', 'two\n') + replace('x.c', 'one\n', 'new\n\n'), state) # 新文本中的空行须保留。
        self.assertEqual(state, {'x.c': 'new\n\ntwo\n'}) # 追加部分不在替换窗口内，保持原样。
    def test_delete(self): # 删除只能拿走声明的旧窗口。
        state = {'x.c': 'one\ntwo\n'} # 两段已经存在。
        course.apply(replace('x.c', 'one\n', ''), state) # 空新文本合法。
        self.assertEqual(state['x.c'], 'two\n') # 第二段和末尾换行保留。
    def test_empty_legacy(self): # 旧write/append空块行为继续兼容。
        state = {} # 不借最终工程文件。
        course.apply(edit('write', 'x.c', '') + edit('append', 'x.c', ''), state) # 旧动作每个空块生成一个换行。
        self.assertEqual(state['x.c'], '\n\n') # 与旧检查点逐字节相同。
```

<a id="exact-edit-parser"></a>
## 找到同样的文字两次时，编辑器停在哪里

看完三个成功动作后，现在考虑 `x.c` 里没有唯一位置的情况。测试依旧把一份 Markdown 字符串交给 T01 的 `course.apply()`。它调用 `edits(document)`，其中 `position` 指向当前扫描位置。普通正文和展示代码会被跳过，读到行首的 `replace` 标记时，才用 `BLOCK.match(document, position)` 得到动作和路径。

紧随标记的 `before` 指出接下来是旧围栏。`source_block()` 跳过围栏之前的空行，用 `FENCE.match()` 从当前位置取出其中的源码。`match[1]` 保留结尾换行，`match.end()` 指向围栏之后，正好让 `edits()` 确认接下来是否有 `after`。例如正常测试中的第三项会由 `yield` 交出 `('replace', 'x.c', 'one\n', 'new\n\n')`。生成器先留在新围栏结束的位置，直到 `apply()` 的循环请求下一个编辑。缺少标签或完整围栏时，这个动作无法交出，异常会回到测试。

`apply()` 对每个替换先用 `find(before)` 取得第一次命中的下标，再从下一字符继续查。对正常用例 `one\ntwo\n`，这两次分别得到 0 和 -1，于是 `replace(before, code, 1)` 生成 `new\n\ntwo\n`。对失败用例 `a\na\na\n`，要找的两行 `a\na\n` 会分别从 0 和 2 开始。第二次搜索如果从第一处的结束位置开始，就会跨过位置 2。下面几行来自 T01 已有的替换处。

```python
            first = pending[name].find(before)  # 精确查找，不去空白、不猜相似函数。
            if first < 0 or pending[name].find(before, first + 1) >= 0:  # 第二次从下一字符查找，也拒绝重叠匹配。
                reason = 'missing' if first < 0 else 'ambiguous'  # 区分旧版本不符和缺少唯一定位。
                raise RuntimeError(f'Replacement requires one match in {name}: {reason}')  # 不选择第一个凑合继续。
            pending[name] = pending[name].replace(before, code, 1)  # 只改变唯一的已声明窗口。
```

<a id="exact-edit-observation"></a>
### 前一项做完以后，下一项失败会留下什么

`test_missing_and_overlap()` 每次先用 `write` 创建 `new.c`，然后才去替换 `x.c`。这两次修改一开始都在 `pending` 中尝试。`apply()` 用 `state.copy()` 得到这张临时字典，两张字典起初引用相同的源码字符串。字符串不可修改，拼接或替换会得到一个新的字符串，赋给 `pending[name]` 只改变临时表的对应项。成功走完所有编辑时，函数最后用 `state.clear()` 和 `state.update(pending)` 交回整个版本。

如果第一项已经给 `pending` 填了 `new.c`，第二项才发现 `x.c` 有零处或多处匹配，异常发生在合并之前。测试以三份实际输入核对这一点。它用 `self.assertRaisesRegex()` 确认收到的是 `RuntimeError`，并检查异常文字中的 `requires one match`，然后比较眼下的原表与起点。其他失败也沿这条路返回，例如 `append` 或 `replace` 所需文件还没有创建，路径不是可接受的相对路径，或者旧文本只有空白。空的 `after` 可以删除已定位的文字，旧章的空 `write` 和 `append` 各生成一个换行，这两种情况已经由上一段测试分别核对。

把下面几项继续追加到 `CourseEdits` 里面。最后一项 `test_literals()` 同时输入展示代码和实际写入的源码，二者内部都含有看似编辑标记的字面量。`edits()` 应当跳过展示围栏，已经读取的实际源码也整块交回给调用者。因此结果中只有真正写入的 `x.c`，其中的注释仍是原文字。文件末尾的 `unittest.main()` 会在运行这份脚本时依次调用这些测试方法。

<!-- append: tests/course_edits_test.py -->
```python
    def test_missing_and_overlap(self): # 唯一定位同时排除缺失、多处和重叠命中。
        for contents, before in [('other\n', 'old\n'), ('old\nold\n', 'old\n'), ('a\na\na\n', 'a\na\n')]: # 最后一个窗口相互重叠。
            state = {'x.c': contents}; original = state.copy() # 保存本章开始前的完整状态。
            with self.assertRaisesRegex(RuntimeError, 'requires one match'): # 不能选中第一处凑合继续。
                course.apply(edit('write', 'new.c', 'created\n') + replace('x.c', before, 'new\n'), state) # 前一个动作也不能在整章失败后残留。
            self.assertEqual(state, original) # 失败原子性覆盖全部文件。
    def test_requires_start(self): # 替换和追加都需要已创建文件。
        for document in [replace('x.c', 'old\n', 'new\n'), edit('append', 'x.c', 'new\n')]: # 两个错误入口共享起点规则。
            with self.assertRaisesRegex(RuntimeError, 'before creation'): # 不读取仓库中的终点补洞。
                course.apply(document, {}) # 空状态不能凭空产生文件。
    def test_paths(self): # 新动作沿用已有目录保护。
        for name in ['/tmp/x.c', '../x.c', 'a//b.c']: # 绝对、越界和非规范路径都不接受。
            with self.assertRaisesRegex(RuntimeError, 'Unsafe teaching path'): # 在写磁盘之前拒绝。
                course.apply(edit('write', name, 'text\n'), {}) # 输入仍完整，失败仅来自路径。
    def test_format(self): # 编辑标记损坏不能静默遗漏。
        for document in ['<!-- replace: x.c -->\n```c\nold\n```\n', '<!-- write: x.c -->\n```c\nopen\n', '<!-- write: x.c --> trailing\n']: # 分别缺标签、未关闭和标记尾随正文。
            with self.assertRaises(RuntimeError): # 三者都必须明确失败。
                course.apply(document, {}) # 原状态仍为空。
    def test_whitespace_before(self): # 空白不能承担唯一定位。
        with self.assertRaisesRegex(RuntimeError, 'must contain source'): # 不用一行空行选中任意位置。
            course.apply(replace('x.c', '\n', 'new\n'), {'x.c': '\n'}) # 即使只有一次也拒绝空定位。
    def test_literals(self): # 展示围栏里的协议文字不是编辑指令。
        document = '```text\n<!-- write: ignored.c -->\n```\n' + edit('write', 'x.c', '/* <!-- replace: literal --> */\n') # 正文展示和源码字符串都含类似标记。
        state = {} # 实际只应产生一个文件。
        course.apply(document, state) # 解析器按行走过围栏，不递归解释源码。
        self.assertEqual(state, {'x.c': '/* <!-- replace: literal --> */\n'}) # 字面量完整保留。

if __name__ == '__main__': # 直接运行测试文件时才启动unittest。
    unittest.main() # 任一断言失败交回非零退出码。
```

在学习目录根运行下面的命令。最后的 `unittest.main()` 会进入刚才写好的各个方法。

<!-- run -->
```sh
python3 tests/course_edits_test.py  # 在当前工程运行九个正常和拒绝场景，不启动内核或远程主机
```

正常运行显示 `Ran 9 tests`，末尾是 `OK`。若 `test_missing_and_overlap` 在比较字典时失败，先看 `new.c` 是否留在原表。正确的路径中，缺少 `before` 时 `find()` 返回 `-1`，异常发生在 `state.clear()` 以前，原字典仍只有 `x.c`。这项观察发生在内存中。随后如果用 `learn export` 落到磁盘，T02 的导出还会为目标目录做单独的存在检查。

回到对 `kernel/main.c` 的编辑，动作标记以下的旧源码连同行尾、空格和旁注一起定位。后续格式化已有示例时，应从真实起点同步更新这段旧文本；如果只改 `before` 中的排版，编辑器会读到不匹配的字符串。最新的源码仍由 `after` 决定。
