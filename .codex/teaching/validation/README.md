# 开发教程的写作与运行记录

主线有 81 个检查点。2026 年 12 月的五章试点见 [学习曲线与重写试点](tutorial-explanation-20261208.md)，10 月的启动、硬件、图形和 Linux 试点见 [教程体系重构](tutorial-system-20261027.md)。逐节点 JSON 保存正文、读者资料、累计源码和当时的运行范围。

## 第一轮路线记录（2026-10-16）

当时主线共有 45 个检查点，包括 00–10、K11–K33、L01–L08、T01–T03。[P5](P5.json)、[P6](P6.json) 汇总当时的内核与图形运行。K33 从正文隔离重建后，启动并运行了用户 shell 的存储 I/O 路径。

2026-10-16的最终核对覆盖45个main与15个GUI的675种依赖闭合组合。较早图形路线按声明可能需要推进到K11/K13，已有较新主线文件不会退回旧版本。00–02实现字节保持；45份HISTORY源码快照已生成，已编辑快照和已有学习目录的拒绝覆盖在一次性夹具中通过，未编辑用户学习目录。

这一次的个人主机 SSH 返回 255，详细错误见各阶段的 `artifacts/linux-*/connection.log`，`remote.json` 保留 `verified=false`。当时的主机运行覆盖 Mac 的环境拒绝分支。

[初次路线重构](route-rebuild.md)是P1历史记录，GUI早期节点记录位于[gui分支](https://github.com/Airo-dynamic/Airi-OS-Test/blob/gui/.codex/teaching/validation/gui.md)。新阶段各自保存运行证据，不复用旧成功。字节一致、工具通过和参考实现运行不表示真实读者已经掌握。
