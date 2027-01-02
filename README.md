# XGroup Studio

**X集团多功能编辑器与 XGroup 系列模组** — 面向 SPT 5.0 / EFT 48982、47965 的桌面管理工具、服务端模组和 BepInEx 客户端插件。

当前测试版：**2.0.0-test.31**

## 下载

- 官网：<https://xgroup-studio.pages.dev/>
- GitHub Releases：<https://github.com/FarStarFS/XGroupStudio/releases>
- 当前发布：<https://github.com/FarStarFS/XGroupStudio/releases/tag/v2.0.0-test.31>

## 组件

- XGroup Studio 桌面 App
- SPT_XGroup-Studio 服务端模组
- SPT_XGroup-Shop 商人模组（含 XGroupMasterKey）
- SPT_XGroup-SpaceRing
- XGroupAutoAmmo
- XGroupThermalScope
- XGroupInstantSearch
- XGroup超时空物品支援
- XGroupFikaHyperspaceSync
- XGroupArmorSkin
- XGroupContainerWeight
- XGroupLiveMonitor

## 环境

- 主目标：EFT 1.3.5.1.48982 / SPT 5.0.1
- 兼容：EFT 1.2.0.0.47965 / SPT 5.0.0
- 联机：Project Fika 3.0.0（第三方，按原许可分发）

48982 与 47965 的服务端模组、数据和客户端插件不可混用。

## 安装

1. 退出游戏和 SPT 服务端。
2. 将整合包 `/SPT5.0/48982` 或 `/SPT5.0/47965` 下的 `BepInEx`、`SPT_Runtime` 合并到游戏根目录。
3. 安装并打开 XGroup Studio，配置游戏根目录。
4. 启动对应版本的 SPT 服务端，再进入游戏。

独立模组压缩包只需把其中的 `BepInEx` 或 `SPT_Runtime` 合并到游戏根目录。

## Fika 支持

- XGroupStudio、XGroupMasterKey 和 Hyperspace 已有 Fika 集成。
- `XGroupFikaHyperspaceSync` 依赖 Fika 3.0.0；没有 Fika 时它不会加载，游戏本体不受影响，只是 Hyperspace 联机同步不可用。
- 整合包已包含 Fika 3.0.0 客户端/服务端原始发布包和同步插件；单独安装 Hyperspace 时，同步插件位于 `可选-Fika同步` 目录，确认已有 Fika 再复制。

## 许可

- XGroup 原创部分：CC BY-NC-ND 4.0，详见 `LICENSE`、`NOTICE`。
- 第三方组件保留各自许可，详见 `THIRD-PARTY-NOTICES.md`。
- Project Fika 为第三方作品，采用其原包许可，版权归 Project Fika 原作者。

## 支持

[爱发电](https://ifdian.net/a/F4r574r)
