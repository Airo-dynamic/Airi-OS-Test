# 图形支线：从主机像素走到 guest 显示

从 K11 已经能运行的串口会话出发，先用一个主机程序画矩形，再画字，最后把同样的终端文字放进窗口。等到 Files 能打开 `main.lua`，后面的章节便沿这份文件完成编辑、保存、切主题和鼠标选择。G23 由 macOS 的 Cocoa 提供窗口和键鼠，G24 再让 QEMU 内核把真实启动信息画到设备的帧缓冲。

做到任一 G 检查点都可以暂停，回到主线继续 K12 和 K13。做 G24 时两条线在同一学习目录会合，需要 G23 的绘图和 K13 的统一运行入口。

自己的带敲目录从 K11 已有工程继续，按下面的章节加入 frontend 文件和可选构建片段。主线维护内核入口、文本模型与根 Makefile；图形章节消费这些接口，逐步形成 Day/Night、粉色身份、斜切标题和应用交互。你停在某个 G 检查点时，这个目录只应具有截至该处写出的能力。

参考工程另用 Git 保存图形历史：`gui` 从主线 00 的同一提交分出，只新增图形自有路径，因此可以合入任一已发布主线阶段。合并取得的是参考实现；构建仍须具备相应 K11 接口，G24 还要 K13。它与在学习目录逐章写入是两种取得代码的方式，共用下表的依赖关系。

| 顺序 | 实现与反馈 |
|---|---|
| [G11 像素](11-pixels.md) → [G12 字体](12-fonts.md) → [G13 控件](13-themed-controls.md) | 生成PPM，观察地址、裁剪、字形覆盖与同内容双主题 |
| [G14 内存服务](14-services.md) → [G15 窗口](15-windows.md) → [G16 文档显示](16-files-editor-view.md) | 从文件快照走到Terminal/System/Files/Editor |
| [G17 编辑与保存](17-editing.md) → [G18 应用与设置](18-applications.md) → [G19 曲线](19-series.md) | 修改同一文档，保存失败保留输入，切主题保留工作 |
| [G20 命中与选区](20-pointer-routing.md) → [G21 窗口操作](21-window-actions.md) → [G22 指针反馈](22-pointer-feedback.md) | 先用确定的事件序列观察，再接真实输入 |
| [G23 原生窗口](23-native-window.md) | Cocoa接收真实键鼠；纯C观察程序仍可独立运行 |
| [G24 接入guest](24-guest-display.md) | 额外需要K13；显示真实启动信息与文本会话 |
| [G26 图形回归](26-theme-validation.md) | 七个应用、双主题、失败状态与画布边界 |

G11–G22 的观察程序可在 Linux 或 macOS 生成 PPM 或给出状态输出。G23 在 macOS 链接 Cocoa，并用 `--snapshot` 先生成 Editor 图片，随后可在图形会话打开窗口。完成 G24 后用 `./airios run --graphics` 在 QEMU 显示 guest。完成 G26 后，`./airios ui-test` 先回归共享逻辑，macOS 再生成成对的主题截图，`./airios test --graphics` 检查实际 guest 输入和画面。普通 `./airios run` 仍显示串口。

主机参考文件保存在本进程内存中，Tasks使用参考记录，Run仍报告执行服务未接入。文件系统、用户任务和持久性由内核主线实现后，才通过服务适配接入这些画面。截图中的正常交互不能证明guest已经具有这些服务。

如果先查看完整成果，在已经合入 GUI 的参考工程运行 `./airios ui-preview`；这会使用完整参考实现。若要导出某个组合停点，则使用教程工具选择主线终点和 G 检查点，输出到尚不存在的新目录。参考预览或导出不会替你推进自己的带敲目录；继续学习时仍从实际完成的检查点开始。[视觉规范](../../docs/design.md)保留最终设计，[路线入口](https://github.com/Airo-dynamic/Airi-OS-Test/blob/main/dev-log/README.md)记录如何组合或暂停。
