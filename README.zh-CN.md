# tix-web

[English](README.md) | **简体中文**

**Tix** 生态系统的浏览器端 SaaS 控制台与平台管理后台。

关于前端分层架构、与 `tix-server` 的协议契约、实时流状态同步及 UI 复用策略，请参阅 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 概述

`tix-web`（`github.com/zakotixera/tix-web`）为 SaaS 租户与平台运维人员提供免安装的浏览器访问入口，对接 **`tix-server`** 的控制平面服务（`tix-control` 或 `tix-allinone`）：

- **租户工作台：** 账号与会话管理、任务编排与定时调度、实时执行日志查看、交互式验证弹窗、即时锁单/收银台交接视图以及多渠道通知路由配置。
- **集群与管理后台：** 多租户工作空间 RBAC 权限管理、套餐权益与配额监控、实时节点拓扑（`shared_worker`、`dedicated_worker`、`client_edge`）、防篡改审计链检索、动态特性开关灰度以及平台级紧急熔断开关控制。

## 架构亮点

- **严格纯协议边界：** 仅通过版本化的 `tix-shared/protocol` REST（`Envelope[T]`、分页模型）与全双工 WebSocket（`Frame`）与 `tix-control` 控制平面通信——零 Go 运行时耦合，绝不直连 `tix-worker` 工作节点或第三方外部平台接口。
- **契约驱动的类型安全：** 直接从 `tix-server/api/openapi/` 生成类型化 API 客户端与数据模型，在构建与 CI 阶段提前拦截前后端契约漂移。
- **实时全双工状态同步：** 对 WebSocket `Frame` 增量事件（任务状态跃迁、节点心跳指标、交互验证请求、锁单提醒、实时日志）执行一致性状态合并与断线自动重连。
- **可选桌面端 UI 复用：** 将协议客户端与核心组件包从浏览器路由解耦，便于在 `tix-desktop` 启用 `MyGo` WebView 模式时共享前端资产。

## 当前状态

> 仓库已初始化。前端架构边界与协议契约已在 [ARCHITECTURE.md](ARCHITECTURE.md) 中定义，后续将推进 TypeScript 工作空间脚手架与界面开发。

## 关联仓库

- `tix-server` — 提供 `tix-control` 控制平面 API（`api/openapi/`）与全双工 WebSocket 网关的服务端仓库。
- `tix-shared` — 定义权威线协议结构（`protocol.Envelope`、`protocol.Frame`、`errx`、`domain/*`）的共享库。
- `tix-desktop` — 跨平台桌面客户端（可选复用共享前端组件包）。
- `tix-deploy` — 静态资源打包、反向代理/TLS 入口与容器化部署清单。
- `tix-docs` — 组织级架构蓝图（`docs/architecture/repository-family.md`）。

## 开源许可

基于 [Apache License, Version 2.0](LICENSE) 许可发布。
