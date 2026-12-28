# XGroup Studio 1.6.24（测试版）

发布日期：2026-12-28

> **这是测试版修复版，不是正式版。** 主要待验证项仍是 Fika 真实双人联机；确认通过后再转为正式版。1.0.0 正式版保留。

## 本版重点

- **修复容器内容不计重插件**：`XGroupContainerWeight` 1.0.0 在 SPT 5.0.0 与 5.0.1 都找不到 `GClass3248`，补丁实际未生效；1.0.1 改为拦截 `EFT.InventoryLogic.ContainerCollection.TotalWeight`，容器自重为 0 时内容不再计入负重。
- **SPT 5.0.1 兼容性**：已实测（48982）服务端 0.6.6、XGroup-Shop 1.2.0 与 XGroup 客户端插件均能加载；5.0.1 仅对应 48982，47965 继续使用 SPT 5.0.0。
- **App 1.6.24**：版本更新，功能与 1.6.23 相同。
- 其它组件版本不变：服务端 0.6.6、LiveMonitor 1.0.12、Shop 1.2.0、Hyperspace 1.2.1、AutoAmmo 1.3.3、InstantSearch 1.0.0、ThermalScope 48982 2.3.2 / 47965 1.5.3、MasterKey 1.2.2。

## 组件版本

- App：1.6.24
- 服务端模组：0.6.6（48982 / 47965）
- XGroupContainerWeight：**1.0.1**
- XGroupLiveMonitor：1.0.12
- XGroup-Shop：1.2.0
- XGroup-Hyperspace：1.2.1
- XGroup AutoAmmo：1.3.3
- XGroup InstantSearch：1.0.0
- XGroup ThermalScope：48982 2.3.2 / 47965 1.5.3
- XGroupMasterKey：1.2.2（随 XGroup-Shop 包）

## 待验证 / 已知限制

- **Fika 真实双人开房、加入、主机模组匹配和存档同步尚未完整测试。**
- 实时写回只影响当前战局客户端内存，不写入存档；逐容器背包状态尚未进战局实机验证。
- ContainerWeight 1.0.1 补丁已确认加载；实际负重效果仍建议在战局中验证。
- 内容不计重插件仅对 Studio 中自重改为 0 的容器生效。
- AutoAmmo 的“保留原版压弹动画”不等于逐发手部压弹动画；原版动画资源/触发仍需另做。
- 自定义分类节点需在 F7 中实机确认。
- 本版为 Windows 10 / 11 x64 测试版；SPT 5.0.1 仅支持 48982。

## 安装

- **整合包（推荐）**：`XGroupStudio-1.6.24-bundle.zip`，内含 App 安装版/便携版、48982 与 47965 两套服务端模组/客户端插件、XGroup-Shop、许可证、校验清单和本说明；按版本二选一，不可混用。
- 安装版：`XGroupStudio-1.6.24-x64-setup.exe`
- 便携版：`XGroupStudio-1.6.24-x64-portable.zip`
- 服务端模组：`SPT_XGroup-Studio_v0.6.6-48982.zip` / `SPT_XGroup-Studio_v0.6.6-47965.zip`
- 容器内容不计重：`XGroup-ContainerWeight-v1.0.1-48982.zip` / `...-47965.zip`
- 从 1.6.23 升级可只更新 App 与 ContainerWeight 1.0.1，或直接使用 1.6.24 整合包。
- 按游戏版本选择 48982 / 47965，不能混用。
- 支持作者：[爱发电](https://ifdian.net/a/F4r574r)
