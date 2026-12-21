# HyperVideo

**Android 本地视频播放器** · Android 8.0+ · Kotlin / Jetpack Compose / Media3

从收藏夹打开一节课，播完自动接着放同一个收藏夹的下一节。中途想插看别处的一段演示，剩下的课仍按原顺序继续。

**[下载已发布的 APK](https://github.com/HarmoSODA/HyperVideo-release/releases/latest)**　·　[v2.1.021 更新说明](release-notes/v2.1.021.md)　·　[版本记录](https://github.com/HarmoSODA/HyperVideo-release/releases)　·　[产品复盘](CASE-STUDY.md)

<p align="center">
  <img src="assets/library.png" width="30%" alt="首页资料库、收藏标记和独立搜索按钮">
  &nbsp;
  <img src="assets/queue.png" width="30%" alt="播放列表显示来源、当前项和待播顺序">
  &nbsp;
  <img src="assets/favorites.png" width="30%" alt="收藏页和底部迷你播放条">
</p>
<p align="center"><sub>本地资料库　/　播放队列　/　收藏与迷你播放条</sub></p>

## v2.1.021 操作指南

截图来自 v2.1.021 的模拟器演示，播放列表展示的是队列操作，未显示播放画面。可下载的版本以 [Releases](https://github.com/HarmoSODA/HyperVideo-release/releases) 中附带 APK 的条目为准。

- **导入**　点首页或「本地视频」右上角的 **＋**，选择视频或文件夹。
- **搜索**　点悬浮底栏右侧的放大镜，在当前页面输入关键词。进入设置时，底栏只保留三个页签。
- **查看新版本**　打开「设置 → 关于 → 手动查看新版本」，通过外部应用访问 GitHub。此版本已移除应用内联网检查、下载和安装更新的功能。

## 为什么做

用手机相册播放本地视频时，我常遇到下面这些问题。

- **播完不知道下一条放什么** 系统播放器按文件夹或文件名找下一条。同一个视频既在课程目录里，又在「考前复习」收藏夹里，播放器分不清我想接着看哪一组。
- **插看一段，原来的顺序就乱了** 想临时看另一段，只能清空当前列表，或者让同一个视频重复播放。
- **不想留下观看记录的视频没地方放** 想隐藏的视频照样出现在最近播放和续播列表里。
- **看演示时来回调播放参数很麻烦** 想用手势调亮度和音量，放慢动作，再把画面左右镜像。


## 一分钟体验跨列表插播

1. 在 [Releases](https://github.com/HarmoSODA/HyperVideo-release/releases/latest) 的 **Assets** 下载 `.apk` 并安装。首次打开后，点「本地视频」右上角的 **＋ → 选择文件夹**，添加一个有三段视频的文件夹。
2. 假设文件夹里依次是 A、B、C。只把 C 加入一个新收藏夹，然后回到文件夹播放 A。
3. A 播完前收起播放器，从新收藏夹点 C，选择「下一部插播」。打开播放列表，顺序应为 **A → C → B**：C 提前播放，B 仍然保留，末尾也不会多出一个 C。

为什么不直接把重复项全部删掉？[复盘里有三种方案在六组用例上的实测对比 →](CASE-STUDY.md)

## 主要功能

| 场景 | 功能 |
| --- | --- |
| 整理视频 | 批量导入、添加文件夹或按需授权读取相册视频。支持搜索、排序和自定义收藏夹，原文件留在原处。 |
| 连续观看 | 按打开时所在的列表建立队列。换列表时可选「下一部插播」「清空并播放」或「继续当前队列」，队列支持拖动排序和移除。 |
| 反复看一个动作 | 倍速、镜像、双指缩放、A–B 区间循环。支持多音轨和内嵌、外挂字幕。 |
| 下次接着看 | 「最近播放」保留进度。自动小窗和后台播放可以分别开关，画中画是否可用取决于设备和系统。 |
| 隔开观看记录 | 在「设置」启用隐私空间，从首页顶部下拉进入。隐私播放使用独立队列，不写入观看历史、续播记录和磁盘缩略图。 |

> **隐私边界**　隐私空间只影响视频在 HyperVideo 内是否可见。原视频仍在原位置，其他有权限的应用依然可以读取。

## Vibecoding 实践

HyperVideo 是我用 AI 编码工具（综合运用Codex、Cursor、Antigravity等工具）做的个人项目。我负责定需求、写方案、拆阶段和验收测试，AI 负责读写代码实现功能。

| 环节 | 我做的事 | 留下的材料 |
| --- | --- | --- |
| 需求 | 从自己的使用场景出发，写清楚哪些状态不能丢、遇到冲突时该问用户什么 | 分阶段开发方案、交互状态表 |
| 交给 AI | 每个阶段注明可以改哪些模块、要先跑通哪些用例，用仓库规则约束 AI 的改动范围 | 带输入输出样例的任务描述 |
| 验收 | 每个阶段必须编译、单元测试和 Lint 全部通过才进入下一阶段，最后上真机走一遍 | 阶段验收记录、边界用例表 |
| 发布 | 编写面向用户的更新说明，结合社区里收集的用户痛点决定下一版的优先级 | [版本记录](https://github.com/HarmoSODA/HyperVideo-release/releases)、[产品复盘](CASE-STUDY.md) |

截至 2.0.200，项目约有 2.1 万行 Kotlin，共用模块有 48 项 JVM 单元测试。完整的规则设计、AI 任务描述和测评过程见 **[产品复盘：换了收藏夹，下一条该播什么？](CASE-STUDY.md)**

## 版本节奏

| 版本 | 日期 | 重点 |
| --- | --- | --- |
| [2.0.200](https://github.com/HarmoSODA/HyperVideo-release/releases/tag/v.2.0.200) | 2026-12-04 | 隐私空间；按来源排队和跨列表插播；文件夹失去权限后可重新授权 |
| [2.0.100](https://github.com/HarmoSODA/HyperVideo-release/releases/tag/v.2.0.100) | 2026-11-27 | 倍速与镜像；播放设置和播放列表改为统一的动画面板 |
| [1.3.514](https://github.com/HarmoSODA/HyperVideo-release/releases/tag/v1.3.514) | 2026-11-26 | 重排首页和本地视频入口；批量导入；自定义收藏分类；关于页与更新检查 |
| [1.2.10](https://github.com/HarmoSODA/HyperVideo-release/releases/tag/v1.2.10) | 2026-11-26 | 播放器横竖屏切换 |
| [1.1.0](https://github.com/HarmoSODA/HyperVideo-release/releases/tag/v1.1.0) | 2026-11-26 | 首个公开版本，支持应用内更新和切换更新源 |

## 反馈

欢迎[提交 Issue](https://github.com/HarmoSODA/HyperVideo-release/issues)。请写明应用版本、设备型号、系统版本、操作步骤，以及预期结果和实际结果。需要日志时，可在「设置 → 关于 → 导出运行日志」中导出，分享前请删去个人信息。

## 关于本仓库

这是 HyperVideo 的发行版仓库，只提供安装包、版本说明和产品复盘，应用源码未公开。
