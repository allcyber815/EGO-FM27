# Extended Graphics Options (EGO) — FM27

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md)

**让 Football Manager 27 的比赛画面和节奏更符合你的喜好。**

EGO 将高级图形、性能、摄像机和比赛播放选项直接加入 FM27 的原生设置。你可以调整比赛画面，一边观察球场一边比较图形设置，并扩展游戏自带的摄像机和速度控制范围。

[**下载最新版本**](https://github.com/allcyber815/EGO-FM27/releases/latest) · [发布记录](https://github.com/allcyber815/EGO-FM27/releases)

Windows x64 · Steam 和 PC Game Pass · 需要 BepInEx IL2CPP

![在 3D 比赛画面旁打开 EGO 实时预览设置窗口](assets/screenshots/live-preview.webp)

*实时预览：一边观看比赛画面，一边调整图形设置。*

## 图形与性能

EGO 的独立窗口将设置分为九个类别，为高级选项提供帮助说明，并在支持时显示当前实际生效的数值或状态。

- **帧率与渲染：** 独立的比赛内外帧率上限，支持直接输入 1–1000 FPS，以及垂直同步、渲染缩放、FSR 1、抗锯齿、纹理过滤和 LOD。
- **光照与阴影：** 额外光源、阴影贴图分辨率、阴影距离与级联、软阴影、Umbra 及全局光照（GI）调节。
- **球场与草地：** 观众密度、细节和阴影，精细 3D 草地及可见距离，球场纹理、周边城市、环境道具、视频广告牌与天气效果。
- **后处理与色彩：** 曝光、对比度、饱和度、色温、锐化、泛光、景深等。

![EGO 展开窗口中的球场设置及其当前状态](assets/screenshots/graphics-options.webp)

*展开视图：浏览各类设置，同时查看游戏默认值和模组覆盖状态。*

**两种窗口模式：** 使用展开窗口浏览设置，或切换至实时预览以保持球场画面可见。记住当前扩展图形设置，然后在修改前后的设置之间切换，进行 A/B 对比。可按类别或全部重置扩展图形设置，而不会重置游戏原生图形设置。游戏基础选项、球场设置及模组设置不参与 A/B 对比。

**性能提示：** 帧率上限并不保证达到相应帧率，实际性能取决于硬件、场景和设置。球场相关更改需要相应原生资源可用。EGO 还提供需要重启才能生效的崩溃报告选项；全新安装及没有已保存选择的升级默认关闭。禁用 Backtrace 自动报告可能缓解比赛恢复时的卡顿，常规日志和已有报告文件仍会保留。

## 比赛摄像机与播放

![原生比赛设置中的自由摄像机、高度和缩放扩展、300 倍精彩片段间速度及回放速度滑块](assets/screenshots/match-preferences.webp)

*原生比赛设置：EGO 扩展游戏已有控件，而不是替换整个比赛菜单。*

- **扩展摄像机限制：** 支持的原有摄像机模式中，高度最高可调至 45，缩放最高可调至 60。
- **自由摄像机：** 可在球场中自由移动、旋转视角和缩放。
- **精彩片段间速度：** 保留原有速度档位，将游戏原生滑块扩展至最高 300 倍速。
- **回放控制：** 普通回放速度可设为原速的 0.5–10 倍，并可分别控制进球、门线技术及无效进球的回放。

在 **EGO → Match camera and playback** 中启用摄像机限制扩展、自由摄像机和精彩片段间速度扩展，然后重启 FM。之后使用游戏自带的摄像机列表及速度滑块。自由摄像机适用于游戏窗口获得焦点的实时单人比赛。关闭扩展功能之前，请按需切换回原有摄像机，将高度和缩放调回原始 0–10 范围，并将精彩片段间速度调至 40 倍或以下。

## 安装

1. 完全退出 Football Manager 27。
2. 如果尚未安装，请单独安装兼容的 **BepInEx IL2CPP** 加载器。EGO 不包含 BepInEx。
3. 从[最新发布版本](https://github.com/allcyber815/EGO-FM27/releases/latest)下载 ZIP，解压到包含 `fm.exe` 的游戏安装目录。合并现有 `BepInEx` 目录，不要将 ZIP 文件本身放进 `plugins`。
4. 正常启动 FM。在游戏图形设置或比赛内设置的 Miscellaneous（其他）区域打开 **EGO Graphics Options**。

ZIP 内含模组主体和更新器：

```text
BepInEx/
  plugins/EGO/EGO.dll
  patchers/EGO.Updater.dll
```

若要逐项修改游戏原生图形选项，请在游戏画质预设中选择 **Custom（自定义）**。大多数扩展图形选项在修改前遵循游戏默认值；需要重启的项目会在界面中标明。

已有 EGO 用户通常可通过自动更新升级。若旧更新器不支持当前游戏版本或自动更新已关闭，请退出 FM，使用最新 ZIP 同时替换两个 DLL，并保留现有配置。有关从旧版 FM27 In-Match Graphics 模组迁移及详细回退方法，请参阅随附的 `INSTALL.txt`。

## 兼容性

- **平台：** Windows x64；已在 Steam 和 Windows Game Pass 版上测试。
- **参考环境：** FM 27.2.0+2531741（Steam 构建版本 27154886），BepInEx 6.0.0-be.793，PC Game Pass 软件包 0.9.2667.0。两个平台均通过离线兼容性验证；EGO 及其更新器已通过 Game Pass 启动验证。项目维护者确认，先前的 Game Pass 启动问题已通过 ASO 兼容性更新解决。v0.9.5 的完整比赛内验证尚未完成。
- **其他版本：** 按功能检查兼容性。不受支持的原生功能可能单独不可用，而无需禁用整个模组。
- **模组界面语言（v0.9.0）：** 英语、韩语。介绍页面另提供简体中文和西班牙语。

EGO 不替换原始游戏资源。具体功能是否可用取决于游戏版本、加载器及比赛环境。

## 更新、回退与问题反馈

EGO 在 BepInEx 启动期间、主模组加载前检查一次更新。它会验证更新清单的 ECDSA P-256 签名、DLL 大小与 SHA-256，以及游戏和加载器兼容性。检查失败或离线时，已安装的 DLL 保持不变；游戏运行期间不会定期发送更新请求。

在 **EGO → Mod settings** 中选择 Automatic（自动安装）、Notify（仅通知）或 Off（关闭），可请求下次启动时安装、查看已安装版本的更新日志，或恢复上一个兼容版本。回退后会关闭自动更新。若无法打开 EGO，请退出 FM，在 `BepInEx/config/fm27.ego.cfg` 的 `[ModSettings]` 中设置 `RollbackNextLaunch = true`，然后重新启动游戏。

手动卸载时，请退出 FM，仅删除 `BepInEx/plugins/EGO` 目录及 `BepInEx/patchers/EGO.Updater.dll` 文件。除非手动删除，否则配置和回退文件会保留。

若某项功能不可用，请先查看模组内帮助及 `BepInEx/LogOutput.log` 中相关的 EGO 日志。反馈问题时请附上游戏构建版本、购买平台及 BepInEx 版本。

[下载发布版本](https://github.com/allcyber815/EGO-FM27/releases) · [已签名的更新清单](https://github.com/allcyber815/EGO-FM27/releases/latest/download/update.json)

---

EGO 是非官方模组，与 Sports Interactive 或 SEGA 无隶属关系。本仓库提供发布版二进制文件和文档，不包含源代码、游戏文件或 BepInEx 加载器。
