# HyperVideo

**Android 本地视频播放器** · Android 8.0+ · Kotlin / Jetpack Compose / Media3

从收藏夹打开一节课，播完就接着看这个收藏夹里的下一节。中途想插看一段演示，也可以让剩下的课按原顺序接着播。

**[下载 APK](https://github.com/HarmoSODA/HyperVideo-release/releases/latest)**　·　**[Vibe Coding 案例｜换了收藏夹，下一条该播什么？](CASE-STUDY.md)**　·　[版本记录](https://github.com/HarmoSODA/HyperVideo-release/releases)

<p align="center">
  <img src="assets/library.png" width="29%" alt="首页资料库，三段测试视频按网格排列">
  &nbsp;
  <img src="assets/queue.png" width="29%" alt="播放列表显示来源、当前项和待播顺序">
  &nbsp;
  <img src="assets/favorites.png" width="29%" alt="收藏页和底部迷你播放条">
</p>
<p align="center"><sub>本地资料库　 /　 播放队列　 /　 收藏与迷你播放条</sub></p>

## 试试跨列表插播

1. 从发布页的 **Assets** 下载 `.apk` 文件。首次打开后，在「本地视频」添加一个有三段视频的文件夹。
2. 假设文件夹里依次是 A、B、C。只把 C 加入一个新收藏夹，回到原文件夹播放 A。
3. 在 A 播完前收起播放器，从新收藏夹点 C，选择「下一部插播」。打开播放列表，顺序应为 **A → C → B**。C 提前了，B 还在，末尾也不会再出现一次 C。

想知道为什么有些重复项反而要保留？[查看三种方案和六组实测结果 →](CASE-STUDY.md)

## 常用功能

| 想做什么 | 可以怎么做 |
| --- | --- |
| 整理视频 | 批量导入、添加文件夹或按需授权读取相册。用搜索、排序和自定义收藏夹整理内容，原文件留在原处。 |
| 看清一个动作 | 调整播放速度、镜像或双指缩放，用 A–B 区间循环反复看一小段。支持多音轨和内嵌、外挂字幕。 |
| 下次接着看 | 从「最近播放」恢复进度。自动小窗和后台播放可分别设置，画中画支持情况取决于设备和系统。 |
| 隔开观看记录 | 在「设置」启用隐私空间，从首页顶部下拉进入。隐私播放使用独立队列，不写入普通观看历史和续播记录。 |

**隐私边界**　隐私空间只控制 HyperVideo 内的可见性。原视频仍在原位置，其他有权限的应用仍可能读取它。

## 关于这个项目

我是 Dirtyalphabet。我用 Codex 辅助开发 HyperVideo，负责定义播放规则、设计验收场景和判断结果。这个仓库提供安装包、版本说明和[产品复盘](CASE-STUDY.md)，应用源码未公开。

遇到问题可[提交 Issue](https://github.com/HarmoSODA/HyperVideo-release/issues)。请附应用版本、设备型号、系统版本、操作步骤、预期和实际结果。需要日志时可从「设置 → 关于 → 导出运行日志」获取，分享前请隐去个人信息。
