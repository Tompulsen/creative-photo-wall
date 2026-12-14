# Creative Photo Wall 构建记录

本记录用于解释参考分析、实现取舍和复现步骤。安卓封装、测试和 GitHub 发布只有在实际完成并记录结果后才可标记为完成。

## 参考视频分析

参考文件为 18.67 秒的 1728 × 1080 网页录屏。画面以深青绿色冬夜为背景，中央是一棵装有星形树顶、缎带和照片相框的圣诞树。雪花粒子、环形轨道和暖金色光效加强空间感。照片以拍立得卡片出现。选中照片后会显示带标题的大图卡片。祝福模式以节日文字和漂浮的祝福卡片作为视觉重点。

录屏展示的六项手势是张开手掌展开照片、握拳收起照片、侧倾手掌搅动雪花、V 字手势打开或切换祝福、捏合选取记忆、单指横扫切换照片。界面还展示摄像头预览和手势状态反馈。

## 实现决策

- 页面采用 HTML、CSS 和原生 JavaScript，不引入前端框架或构建步骤。
- 项目入口放在 `www/index.html`，可直接从本地文件打开基础交互。
- 使用 CSS、SVG 和 Canvas 绘制树形轮廓、缎带、装饰与飘雪，减少对远程图片资源的依赖。
- 照片墙提供树形排列与展开排列。相片以可拖动卡片呈现，可打开查看大图。
- 用户导入照片后，页面尝试将照片数据保存在 IndexedDB。另提供 JSON 导入与导出，方便迁移和备份。
- 摄像头功能由用户主动开启。浏览器端 MediaPipe Hands 从 jsDelivr CDN 加载。摄像头图像帧在页面内送入识别组件，项目没有照片或摄像头画面上传接口。
- 六项手势映射为张开手掌、握拳、侧倾手掌、V 字手势、捏合照片和单指横扫。侧倾手掌通过图像中掌部角度作启发式判断，识别表现会受摄像头角度、距离、光线和手部遮挡影响。
- 鼠标、触屏和键盘操作作为摄像头之外的输入方式。相片和页面内容以桌面与手机屏幕为目标做自适应布局。
- `www/` 作为 Capacitor 的静态资源目录，供后续封装 Android 应用。Android 原生摄像头权限和离线模型资源还需在封装阶段配置。

## 复现阶段

以下步骤记录如何从空白目录重建项目。当前实现没有 npm 构建流程，开发时可编辑 `www/index.html` 并从浏览器打开。

### 1. 建立静态入口

创建 `www/index.html`，设置中文页面标题、深绿和暖金色设计变量，以及桌面和窄屏布局。使用原生 HTML 结构划分标题栏、照片墙、交互提示、底部工具和查看大图层。

### 2. 绘制照片墙

使用 CSS 和 SVG 绘制树形轮廓、星星、缎带和照片卡片。使用 Canvas 绘制轻量雪花动画。定义树形排列和展开排列，并为照片卡片添加指针拖动和点击查看。

### 3. 加入本地照片管理

通过文件选择器或拖放读取图片。将图片数据和标题保存到 IndexedDB。加入 JSON 备份导出与导入，并对无法持久保存、容量不足和照片数量限制提供界面提示。

### 4. 加入输入方式

支持鼠标与触屏指针操作，并为全屏、手势开关和关闭大图提供键盘快捷键。接入 MediaPipe Hands 后，按手部关键点判断张掌、握拳、V 字、捏合、单指横扫和掌部侧倾。让用户主动开启摄像头，并在关闭页面时停止摄像头轨道。

### 5. 准备 Android 封装

仓库已配置 Capacitor 7.4.3，应用 ID 为 `com.tompulsen.creativephotowall`，网页资源目录为 `www/`。准备 Node.js 20 或更新版本、Android Studio Ladybug 或更新版本、Android SDK Platform 35 和 JDK 21，再从项目根目录运行仓库脚本。

```powershell
npm install
npm run android:add
npm run android:sync
npm run android:open
```

`android:add` 只在首次添加平台时执行。尚未完成 Android 平台构建、APK 生成、安装和真机验证。后续在 Android Studio 中检查摄像头权限和 WebView 权限处理。若要求完全离线手势识别，把 MediaPipe 脚本和模型改为随应用分发，并实测许可与包体大小。

### 6. 发布前检查

从浏览器直接打开 `www/index.html`，分别检查鼠标、触屏布局、照片导入、查看大图、备份导入导出和键盘操作。联网并授权摄像头后，逐项检查六种手势及识别失败时的替代操作。检查小屏、浏览器存储被禁用和网络不可用时的提示。Android 完成后，在 Android Studio 中重新同步并安装到设备验证。

本次未运行网页或 Android 实测，也未运行 Skill Creator 的 `quick_validate.py`，因为环境中没有可用的 Python 解释器。已手动检查 skill frontmatter、仓库路径和说明内容。上述发布前检查是后续验证清单，不表示已经执行。

## 本次完成记录

记录日期为 2026-12-14。

- 分析了用户提供的圣诞树记忆交互录屏，整理出树形照片布局、飘雪、祝福模式和六项手势参考。
- 完成原生 HTML、CSS 与 JavaScript 的静态照片墙页面，加入本地照片导入、卡片拖动、查看、IndexedDB 存储、JSON 备份和响应式界面。
- 加入张开手掌、握拳、侧倾加雪、V 字祝福、捏合照片和单指横扫六项手势。MediaPipe 在浏览器端运行，资源从 CDN 加载。侧倾识别采用掌部角度启发式判断。
- 配置 Capacitor 7.4.3、`www/` Web 目录、应用 ID `com.tompulsen.creativephotowall` 和 Android 相关脚本。安卓平台构建和真机验证未完成。
- 添加中文 README、此构建记录和仓库内的 `skills/creative-photo-wall/SKILL.md`。该 skill 文件尚未安装到 `~/.codex/skills`。
- 生成 npm 锁文件。为处理 npm 审计报告中的高危 `tar` 漏洞，在 `package.json` 加入 `tar` `^8.0.2` override。最终 npm 审计报告为 0 个漏洞。
- 于 2026-12-14 创建公开仓库 [Tompulsen/creative-photo-wall](https://github.com/Tompulsen/creative-photo-wall)，默认分支为 `main`。提交 `027aee2` 已推送，远端仓库与分支状态已核验。

## 隐私和限制

- 浏览器运行时会从 CDN 下载 MediaPipe 脚本和模型。手势识别需要互联网。
- 摄像头只有在用户点击手势按钮并授权后才会开启。离开页面时停止视频轨道。
- MediaPipe 在浏览器端处理当前摄像头画面。项目没有将图片或摄像头画面发送到服务端的接口。仍需注意 CDN 会接收资源请求。
- 浏览器存储可能因 `file://` 来源策略、隐私设置、配额或用户清理而不可用或消失。遇到这种情况时，只在当前页面内暂存并使用 JSON 备份。
- JSON 备份包含图片数据，不会加密。应保存在安全位置。
- 侧倾手势依靠掌部图像角度的启发式识别，对摄像头朝向和光线较敏感。
- Android WebView 的摄像头权限、CDN 网络访问和离线模型分发需要在 Capacitor 封装阶段单独验证。

## GitHub 发布步骤

准备公开发布时，先确认账户、仓库可见性和 `.gitignore`，避免提交个人照片、备份、构建缓存和本地密钥。然后检查 GitHub CLI 已登录，再创建并推送仓库。GitHub 仓库路径通常不能包含空格，因此仓库 slug 可用 `creative-photo-wall`，项目显示名称保留为 `Creative Photo Wall`。

```powershell
git init
git add README.md docs skills www
git commit -m "Create Creative Photo Wall"
gh auth status
gh repo create creative-photo-wall --public --source=. --remote=origin --push
gh repo view --web
```

本次使用 GitHub CLI 的设备登录完成 GitHub 认证，并在 `gh repo view` 确认仓库公开、默认分支为 `main`，随后检查远端 `main` 与本地提交一致。Android 安装包、签名密钥和版本标签是后续单独步骤。
