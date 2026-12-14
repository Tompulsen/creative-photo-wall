# 留光 · Creative Photo Wall

一面以冬日圣诞树为灵感的本地照片墙。照片会以相框卡片围绕树形轮廓排列，支持导入、拖动、查看和备份。页面使用原生 HTML、CSS 与 JavaScript，没有前端框架。

GitHub 仓库：[Tompulsen/creative-photo-wall](https://github.com/Tompulsen/creative-photo-wall)（公开，MIT）。

## 本地打开

在 Windows 文件资源管理器中双击 `www/index.html`，或在浏览器中打开这个文件。主画面和鼠标、触屏操作可以离线使用。

不同浏览器对 `file://` 页面上的 IndexedDB 和摄像头权限支持不同。页面会尝试在当前浏览器保存照片。如果浏览器不允许本地文件持久化，页面会显示暂存提示。关闭页面后，暂存内容可能消失，请先导出 JSON 备份。若摄像头在本地文件模式下不可用，可在本机 HTTP 服务中打开项目，并通过浏览器的摄像头权限提示授权。

仓库附有本地 HTTP 服务。安装 Node.js 20 或更新版本后，在项目根目录运行 `npm start`，再打开 `http://localhost:4173`。按 `Ctrl+C` 停止服务。

## 操作方式

| 输入 | 操作 |
| --- | --- |
| 点击或轻触照片 | 选中照片或打开大图 |
| 拖动照片 | 调整照片位置 |
| 导入照片按钮或拖入图片 | 添加本地图片 |
| `F` | 切换全屏 |
| `G` | 开启或关闭摄像头手势 |
| `Esc` | 关闭大图 |

参考视频中的六种手势交互如下。摄像头手势需要主动开启。

| 手势 | 效果 |
| --- | --- |
| 张开手掌 | 展开照片墙 |
| 握拳 | 把照片收回树形排列 |
| 侧倾手掌 | 搅动或调整飘雪效果 |
| V 字手势 | 打开或切换节日祝福 |
| 捏合照片 | 选取、拖动或打开照片 |
| 单指横扫 | 翻看当前照片 |

鼠标和触屏操作不需要摄像头或网络。当前摄像头识别使用浏览器端 MediaPipe Hands，脚本和识别模型从 jsDelivr CDN 加载，所以手势识别需要互联网连接。首次启用时，浏览器会请求摄像头权限。应用不会请求麦克风权限。识别通过 MediaPipe 在浏览器本地进行，页面代码不包含上传摄像头画面或照片的服务接口。

倾手角度、摄像头位置、光线和手部遮挡都会影响侧倾识别。摄像头或 CDN 不可用时，仍可用鼠标、触屏和键盘操作。

## 照片和备份

添加 JPG、PNG、WebP 等图片。照片会在浏览器中读取，并尝试保存在当前浏览器配置的 IndexedDB 中。浏览器存储受设备可用空间和浏览器清理策略影响。照片墙当前最多显示 16 张照片。

使用导出功能生成包含照片数据的 JSON 文件。导入 JSON 可以恢复照片。备份文件本身包含照片内容，请保存在私人位置，不要将个人照片备份提交到公开仓库。定期导出备份可以降低浏览器数据清理造成的损失。

## 安卓应用准备

网站内容放在 `www/`，并已配置为 Capacitor 的 `webDir`。项目依赖和应用 ID 已写入 `package.json` 与 `capacitor.config.json`。从项目根目录准备 Android 平台并打开 Android Studio。

```powershell
npm install
npm run android:add
npm run android:sync
npm run android:open
```

`android:add` 只需在首次添加 Android 平台时运行。配置中的应用 ID 是 `com.tompulsen.creativephotowall`。发布前应确认它归自己所有且符合 Android 应用包命名要求。

准备 Node.js 20 或更新版本、Android Studio Ladybug 或更新版本、Android SDK Platform 35 和 JDK 21。Android Studio 通常带有可选择的内置 JDK。安装 Android 平台后，在 Android Studio 中构建并运行应用。

摄像头手势在 Android WebView 中运行前，需要配置并实测原生摄像头权限和 WebView 权限请求处理。当前手势脚本依赖 jsDelivr，离线使用应用时应将 MediaPipe 脚本与模型纳入应用资源，或明确保留联网要求。Capacitor 封装和安卓安装包尚需单独配置、构建和真机验证。

## 项目结构

```text
www/index.html              静态照片墙页面和交互逻辑
docs/BUILD_LOG.md           参考分析、实现决策和复现记录
skills/creative-photo-wall/ Codex 可复用 skill
```

`skills/creative-photo-wall/SKILL.md` 是随公开仓库发布的 skill 文件。它目前只是项目中的文件，尚未安装到用户的 `~/.codex/skills`。
