# 圣诞树 🎄 Grand Luxury Tree v17.6.5

## 直接打开（推荐）

| 版本 | 网址 |
| --- | --- |
| 纯净版（只有圣诞树 + 手势，照片已内置） | https://alwaysge.github.io/christmas-tree/tree.html |
| 完整版（带设置面板，可调密度/音乐/祝福语） | https://alwaysge.github.io/christmas-tree/ |

> 注意：在仓库里点 `tree.html` / `index.html` 看到的是**源代码**，不是网页本身。
> 想在浏览器里玩，请用上面这两个 `github.io` 网址。

## 怎么交互

- **电脑**：鼠标拖动旋转，滚轮缩放
- **手机**：单指拖动旋转，双指捏合缩放
- **手势**（需在弹窗里允许摄像头）：握拳 = 聚合成圣诞树，张开手掌 = 散开成星云，捏合 = 抓取一张照片放大
- **键盘**：`空格` 聚合、`Z` 散开、`X` 抓照片、方向键旋转

## 首次加载

页面依赖 CDN（three.js、MediaPipe 模型、Google 字体），网络慢时会停在 `SYSTEM INITIALIZING`，等一会儿即可。
手势识别要求 https 或 localhost，`github.io` 地址满足条件；直接双击本地 html 文件（file://）可能拿不到摄像头。

## 文件

- `tree.html` —— 纯交互版：界面全部隐藏，6 张照片已 base64 内置
- `index.html` —— 完整版：保留设置面板、音乐、文字调节
