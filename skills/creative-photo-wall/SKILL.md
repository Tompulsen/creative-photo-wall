---
name: creative-photo-wall
description: 在 Creative Photo Wall 或相近的本地照片墙项目中设计、实现和维护静态照片交互、可选手势识别与 Capacitor 安卓封装时使用。
metadata:
  short-description: 帮助实现照片墙、手势交互与安卓封装
---

# Creative Photo Wall

为本地优先的照片墙设计、实现或维护界面与交互。适用于 Creative Photo Wall 仓库及相近的静态个人照片墙项目。

## 项目约定

- 在本仓库中先阅读根目录的 `README.md`、`docs/BUILD_LOG.md`、`package.json` 和 `capacitor.config.json`，再检查 `www/` 中实际页面。区分已实现功能和文档中的计划。
- 当前网页以 HTML、CSS 和原生 JavaScript 构成，入口是 `www/index.html`。保留直接从本地打开基础交互的能力，只有用户明确要求时才引入框架或构建步骤。
- 支持鼠标、触屏和键盘操作，让摄像头不可用时仍可管理照片。按当前界面和代码说明快捷键，不假设每个变体完全相同。
- 照片以浏览器本地存储为主，并提供 JSON 导出和导入。说明 IndexedDB 在 `file://`、不同浏览器、配额和隐私设置下的限制。避免将含照片数据的备份放进公开提交。

## 手势与摄像头

参考交互包含六种手势。张开手掌展开照片墙，握拳将照片收回树形排列，侧倾手掌加大飘雪，V 字手势打开祝福，捏合照片以打开或拖动，单指横扫翻看相片。侧倾识别基于图像中的掌部角度作启发式判断，实际结果受摄像头角度、距离、光线和遮挡影响。更新交互时，让界面提示与代码行为保持一致，并保留触屏和鼠标替代方式。

摄像头功能需要用户主动启用并授予权限。MediaPipe 脚本和模型从 jsDelivr 加载时需要网络。浏览器端识别不等于摄像头资源永远不离开设备，明确说明 CDN 资源请求，并检查应用代码没有将照片或视频帧发送给服务端。关闭识别或离开页面时应停止媒体轨道。若目标是完全离线识别，应将所需模型资源随应用分发并验证许可和体积。

## 安卓封装

项目使用 Capacitor 7，网页目录由 `capacitor.config.json` 的 `webDir` 指定，Android 命令位于 `package.json`。先核对仓库里的脚本和版本，再运行相应的依赖安装、平台添加、同步或 Android Studio 打开命令。准备 Node.js 20 或更新版本、Android Studio（含 Android SDK Platform 35）和 JDK 21。Android WebView 的摄像头运行权限、CDN 网络访问和离线模型行为需要在真机上分别确认。

在构建记录中区分配置、已构建、已安装和真机验证状态。没有实际运行的 Android 构建不能描述为已产出 APK。

## 发布记录

公开 GitHub 前核对仓库 slug、可见性、许可证和 `.gitignore`。不得提交个人照片、JSON 备份、签名密钥或本地构建产物。创建并推送仓库后，查看远程仓库和默认分支，再在 `docs/BUILD_LOG.md` 记录完成状态。若外部仓库尚未创建或没有核验，不要把发布步骤写成已完成。
