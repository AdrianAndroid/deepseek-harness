# 学习笔记（Learning Notes）

本目录用于存放对 DeepSeek Harness 的分析与学习文档，供个人阅读与复盘使用。

与 `docs/` 的区别：

- `docs/` 是项目官方文档（会参与 i18n、doc-sync 等门禁检查），面向贡献者。
- `learning/` 是个人学习笔记，不追求与上游同步，不参与官方文档规范。

## 约定

- 每个主题一个文件，命名 `NN-<topic>.md`，编号仅表示阅读顺序。
- 结论尽量标注来源文件（如 `docs/architecture.md`），便于回查。
- 分析基于分支 `learn`，commit `da0d984253`（dsh 0.2.3-alpha.4）。

## 索引

| 编号 | 文档 | 内容 |
|---|---|---|
| 00 | [00-ops.md](00-ops.md) | 远程操作手册：机器/SSH、Node 与 direnv、构建、dsh 运行、new-api 凭证位置、Chrome 自动化、坑与健康检查 |
| 01 | [01-architecture.md](01-architecture.md) | 整体架构：Cordis 插件模型、profile/bundle 组合、包分层、turn 流程、扩展点 |
