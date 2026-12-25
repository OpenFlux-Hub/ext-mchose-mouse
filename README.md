# OpenFlux MCHOSE Mouse Extension

> **OpenFlux Hub** 设备扩展包（Extension SDK v1）— MCHOSE 迈从无线鼠标与磁吸底座 WebHID 驱动

## 扩展元信息

| 字段 | 值 |
| :--- | :--- |
| 仓库 | `OpenFlux-Hub/ext-mchose-mouse` |
| Extension ID | `mchose-mouse` |
| 类型 | `device` |
| SDK API Version | `1` |
| 权限 | `webhid`, `storage`, `notify` |
| 提供能力 | `cap:profile.slot@1`, `cap:battery.status@1` |

## 架构说明

- 独立自包含扩展仓库，覆盖无线鼠标本体与伴随磁吸底座通信协议；共享宿主依赖（`react`、`lucide-react`、`@openflux/ui-kit`）由运行时统一注入。
- 与主程序底座完全解耦，打包为 `.afext` 后经由 6 项 `verify-ext` 安全门禁校验与 Ed25519 签名分发，按需安装、独立启停、卸载零残留。

## 当前状态

> 仓库已完成初始化，待扩展源码与签名包验收后正式推送发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 官方扩展索引：[OpenFlux-Hub/extension-registry](https://github.com/OpenFlux-Hub/extension-registry)
- 开源协议：MIT License
