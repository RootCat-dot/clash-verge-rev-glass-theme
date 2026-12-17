# Clash Verge Rev Glass Theme

一套为 Clash Verge Rev 制作的深色透明磨砂玻璃 CSS 主题，内置背景壁纸。

基于 [camy-x/clash-verge-rev-glass-theme](https://github.com/camy-x/clash-verge-rev-glass-theme) 二改，CSS 与壁纸已替换为本仓库版本。

## 背景图预览

![wallpaper](assets/wallpaper.jpg)

## 安装

1. 打开 Clash Verge Rev，进入“设置 → Verge 基础设置 → 主题设置 → CSS 注入”。
2. 将“主题模式”切换为“深色”。
3. 打开 CSS 注入编辑器，全选删除旧内容，粘贴本仓库 `injection.css` 的全部内容。
4. 保存 CSS 编辑器，再保存主题设置。
5. 如果界面没有立即刷新，重启 Clash Verge Rev。

背景图默认通过 jsDelivr CDN 在线加载 `assets/wallpaper.jpg`，无需代理或本地文件，复制 CSS 即可使用。

## 更换背景图

把自己的图片上传替换 `assets/wallpaper.jpg`，或修改 `injection.css` 顶部的 `--cv-wallpaper` 为其他图片直链。

背景太亮或太暗时，调整 `injection.css` 顶部的 `--cv-scrim`，最后一个数值越大背景越暗。

## 许可证

CSS 与文档使用 MIT License，见 [LICENSE](LICENSE)。壁纸不包含在 MIT 许可证内。
