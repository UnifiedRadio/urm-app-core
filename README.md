# urm-app-core

`urm-app-core` 是 OpenRadio 未来公开的通用客户端核心层。

当前状态：

- 目录已初始化
- 许可已确定为 `Apache-2.0`
- 还未从当前 `urm-app` 正式拆出可运行代码

## 目标定位

本项目承载：

- 通用 UI 壳与页面骨架
- 状态管理
- 与设备无关的通用数据模型
- URC 文件读写
- 通用校验逻辑
- 不依赖 GPL 工具分发的 adapter interface

本项目不应直接承载：

- `CHIRP`
- `qDMR`
- `editcp`
- 任何需要随产品一起分发 GPL 工具的实现

## 许可

- 代码：`Apache-2.0`

## 与当前 `urm-app` 的关系

当前仓库内真实可运行的是 `urm-app`，并且它仍保持 `GPL-3.0-or-later`。

`urm-app-core` 是未来要从 `urm-app` 中拆出的公开核心层，因此本目录当前主要用于：

- 明确项目边界
- 固化许可决策
- 为后续拆仓做准备

## 迁移入口

在正式迁移前，优先参考：

- [../docs/project-topology.md](../docs/project-topology.md)
- [../urm-app/README.md](../urm-app/README.md)
