# PixivHarvest

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

原生 Kotlin + Jetpack Compose 编写的 Android Pixiv 高速批量下载与浏览客户端（纯黑 OLED 极简深色主题）。

## 核心功能

- **账号登录**：支持 Pixiv OAuth 2.0 PKCE 网页登录与 Refresh Token 导入，自动刷新 Token。
- **推荐 / 收藏 / 搜索**：
  - 自动抓取推荐流（可自定义页数 1–20 页），支持筛选插画、漫画、动图与未下载作品。
  - 支持查看个人公开/私密收藏，支持卡片与大图预览一键红心收藏/取消收藏。
  - 支持关键词/标签搜索（最新、热门、最早排序）、实时联想补全，以及 Pixiv 链接 / PID 自动直达解析。
- **高速并发下载与动图转 GIF**：
  - 支持 1–80 线程高并发原图下载，自动保存至系统相册 `/Pictures/pixiv`。
  - 内置纯 Kotlin `AnimatedGifEncoder`，自动将 Ugoira 动图转换为 GIF 保存。
  - 支持一键批量下载、单卡快捷下载、多图作品单页下载（`下P{N}`），以及未下载单张图片「自选」多选批量下载。
  - 顶部实时展示下载进度百分比、剩余数量与下载速度。
- **全屏预览与历史记录**：
  - 全屏大图预览支持动图循环播放、作者主页跳转、点击标签搜索、PID 复制、复制作品链接、收藏与相关推荐瀑布流。
  - 本地 SQLite 持久化下载记录（点击调用系统相册查看）与浏览历史记录（右上角菜单入口）。

## 下载安装

前往右侧 [Releases](../../releases) 下载最新版 `PixivHarvest-v1.15.0.apk` 直接安装（要求 Android 8.0 / API 26 及以上）。

## 本地构建

环境要求：JDK 17、Android SDK 35、Gradle 8.9+。

```bash
gradle assembleDebug
```

## 开源信息与致谢

本项目基于 [MIT License](LICENSE) 开源发布。

项目使用了以下开源组件与字体：
- [Kotlin](https://kotlinlang.org/) & [Jetpack Compose](https://developer.android.com/jetpack/compose)（Apache-2.0）
- [OkHttp](https://square.github.io/okhttp/)（Apache-2.0）
- [Coil](https://coil-kt.github.io/coil/)（Apache-2.0）
- [Google Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)（SIL Open Font License 1.1）

## 免责声明

本项目仅供个人学习与技术交流使用，请遵守 Pixiv 服务条款与作品版权规定。
