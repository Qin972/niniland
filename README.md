# 🎀 niniland 工作台

个人日常工作台 PWA（雅思 · 健身 · 自媒体 · 求职 · 充电 · 饮食 · 理财 · 复盘一体化）。

纯静态单页应用，无需服务器、无后端。可直接「添加到主屏幕」当作手机 App 使用（PWA）。

## 文件说明
- `index.html` — 主程序
- `manifest.webmanifest` — PWA 清单（名称 / 全屏 / 图标）
- `sw.js` — Service Worker（离线缓存，联网自动拉最新版）
- `icon.svg` — 桌面图标（原创小猫戴蝴蝶结）
- `.nojekyll` — 让 GitHub Pages 原样托管，不走 Jekyll

## 部署到 GitHub Pages（零命令行也可，见下）
1. 在 GitHub 新建仓库（公开，建议名 `niniland`）。
2. 把本文件夹全部内容推上去（或直接在网页拖入）：
   ```
   git remote add origin https://github.com/你的用户名/niniland.git
   git branch -M main
   git push -u origin main
   ```
3. 仓库 **Settings → Pages → Source** 选 `main` 分支、`/(root)`，点 Save。
4. 约 1 分钟后访问 `https://你的用户名.github.io/niniland/`。
5. 手机用 Safari 打开 → 底部「分享」→「添加到主屏幕」，即变成全屏 App。

## 数据说明
- 所有数据存在浏览器本地（localStorage），电脑 / 手机各自独立、互不同步。
- 用 App 右上角「📤 导出 / 📥 导入」可在设备间手动同步。
- 卸载 / 清缓存会丢失该设备的个人数据；官方内置素材库不会丢。
