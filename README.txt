# 生活记录 PWA

这是一个可安装到手机主屏幕的 PWA 版本。

## 使用方法
1. 把整个文件夹部署到任意静态网站：
   - Vercel
   - Netlify
   - GitHub Pages
   - Cloudflare Pages
2. 用手机浏览器打开 `index.html` 对应的网址。
3. Android Chrome：会出现“安装”提示，或浏览器菜单中选择“安装应用”。
4. iPhone Safari：点击“分享” -> “添加到主屏幕”。

## 说明
- 已包含 `manifest.webmanifest`
- 已包含 `sw.js`，支持基础离线缓存
- 数据保存在浏览器 `localStorage`
- 当前是 PWA，不是原生 APK / IPA
