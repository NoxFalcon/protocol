# NoxFalcon Protocol

NoxFalcon 多端（`engine` / `talon`）共享的 Protobuf 协议契约仓库，默认开发分支为 `dev`。

## 目录结构

- `noxfalcon/talon/v1/talon.proto`：`talon <-> engine` WebSocket 二进制帧与基础控制契约（`v1`）

## 子模块接入示例

```bash
git submodule add -b dev git@github.com:NoxFalcon/protocol.git proto
```

更新子模块到 `dev` 最新提交：

```bash
git submodule update --remote proto
```
