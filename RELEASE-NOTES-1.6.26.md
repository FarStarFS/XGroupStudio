# XGroup Studio 1.6.26（测试版）

发布日期：2026-12-28

> **这是测试版，不是正式版。** 真实双人 Fika 联机、战局内实时写回和容器扩容效果仍未完整验收；确认通过后再转正式版。1.0.0 正式版保留。
>
> **旧的联机测试版已下架：** v1.6.6、v1.6.23、v1.6.24、v1.6.25 已从 Releases 移除，请使用 1.6.26。1.0.0 正式版仍保留。

## 本版重点

- **跳蚤市场等级限制解除**：市场页新增「跳蚤市场等级限制」开关；服务端 0.6.7 将 `globals.config.RagFair.MinUserLevel` 设为 0，并关闭 `RagfairMinUserLevelByCategory`，同时解除最低等级与物品/分类等级门槛。可关闭恢复进入页面时的原等级；需重启服务端并完全重启客户端。不改任务、商人好感、黑名单、FIR 或存档。
- **容器调整重做（MGMod 风格）**：只列出跳蚤市场「装备 → 容器」分类中的容器（武器箱、物品箱、医疗箱、钥匙包等，当前 38 个），不再列出背包、弹挂、安全箱。可对主网格扩容（宽/高 1–50 格）、无重量、允许任意物品（Filter 使用 Item 根模板），并支持恢复默认；旧版 AddFilter/RemoveExcluded 字段服务端继续兼容。
- **联机大厅示例占位符改为通用地址**：主机地址、Force IP、Force Bind IP 的示例由作者测试地址改为 `192.168.1.50`；旧联机测试版已下架。
- **继承 1.6.25 / 1.6.24 修复**：配置读取失败会显示具体缺失文件/原因；ContainerWeight 1.0.1；SPT 5.0.1（仅 48982）兼容。
- **Fika 5.0.1 说明（第三方）**：Fika 3.0.0 在 SPT 5.0.1 下主持并开启 VOIP 时可能卡在加载；Fika 官方后续代码已修复，等待新版本。临时可在 `BepInEx\config\com.fika.core.cfg` 将 `Allow VOIP` 改为 `false`；关闭后单人主持已在 5.0.1 实测可进入，真实双人联机仍待验证。

## 组件版本

- App：1.6.26
- 服务端模组：0.6.7（48982 / 47965）
- XGroupContainerWeight：1.0.1
- XGroupLiveMonitor：1.0.12
- XGroup-Shop：1.2.0
- XGroup-Hyperspace：1.2.1
- XGroup AutoAmmo：1.3.3
- XGroup InstantSearch：1.0.0
- XGroup ThermalScope：48982 2.3.2 / 47965 1.5.3
- XGroupMasterKey：1.2.2（随 XGroup-Shop 包）

## 待验证 / 已知限制

- **Fika 真实双人开房、加入、主机模组匹配和存档同步尚未完整测试。**
- 跳蚤市场等级解除只验证了服务端 settings API 状态切换；低等级进入跳蚤市场、购买行为仍建议实机确认。
- 容器扩容/允许任意物品已做服务端 API 测试；游戏内主网格扩容与 Filter 实际效果仍建议实机确认；容器修改只作用于主网格（首格）的扩容与 Filter，自重作用于整个容器。
- 容器调整只覆盖跳蚤市场「装备 → 容器」分类，常见容器数量随 SPT 数据变化；不含背包、弹挂、安全箱。
- 实时写回只影响当前战局客户端内存，不写入存档；逐容器背包状态尚未进战局实机验证。
- ContainerWeight 1.0.1 补丁已确认加载；实际负重效果仍建议在战局中验证。
- Fika 3.0.0 在 SPT 5.0.1 下开启 VOIP 可能卡加载（请关闭 `Allow VOIP` 或等待 Fika 新版本）。
- 本版为 Windows 10 / 11 x64 测试版；SPT 5.0.1 仅支持 48982。

## 安装

- **整合包（推荐）**：`XGroupStudio-1.6.26-bundle.zip`，内含 App 安装版/便携版、48982 与 47965 两套服务端模组/客户端插件、XGroup-Shop、许可证、校验清单和本说明；按版本二选一，不可混用。
- 安装版：`XGroupStudio-1.6.26-x64-setup.exe`
- 便携版：`XGroupStudio-1.6.26-x64-portable.zip`
- 服务端模组：`SPT_XGroup-Studio_v0.6.7-48982.zip` / `SPT_XGroup-Studio_v0.6.7-47965.zip`
- 容器内容不计重：`XGroup-ContainerWeight-v1.0.1-48982.zip` / `...-47965.zip`
- 从 1.6.25 升级需要更新 App 和服务端模组（0.6.7）；其他组件版本不变，或直接使用 1.6.26 整合包。
- 按游戏版本选择 48982 / 47965，不能混用。
- 支持作者：[爱发电](https://ifdian.net/a/F4r574r)
