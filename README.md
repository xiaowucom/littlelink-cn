# LittleLink 中文版 · 个人链接主页

> 正在持续更新中

自托管的个人链接主页：把网站、博客、社交账号收进一个页面，手机上打开就能找到你。

基于 [LittleLink v3.11.0](https://github.com/sethcottle/littlelink) 二开，MIT 协议。原项目版权归 Seth Cottle 所有。

**本版已按小吾的个人网站（xiaowu.live）改好**：名字、简介、联系方式（QQ 2721263404、微信 Muno1314、邮箱 2721263404@qq.com）都是他本人的；链接里个人网站、赚钱统计、GitHub、邮箱是真实链接，其余社交账号没有真实地址的先留了“待开通”占位，不编假链接。头像是自制 SVG（墨绿圆角方块 +「吾」字），不要用官方图片。目前是预览版，等他满意了再上线替换 xiaowu.live。

## 演示

部署后访问服务器首页即可查看。

## 和原版不一样的地方

- **默认中文**：界面文案、按钮、提示全部中文，附中文示例链接。
- **视觉重做**：现代简约风——暖灰底色、白色圆角卡片、柔和配色、清晰层级，和原版完全不一样。
- **手机优先**：链接按钮 60px 高、方便点按；窄屏下自动收紧边距。
- **链接搜索框**：输入关键词即时筛选链接，支持中文、拼音、英文关键词。
- **轻量**：纯静态，无框架、无 JS 构建、无数据库；只保留示例用到的 12 个图标，字体改用系统字体，整个站只有几个文件。

## 快速上手

1. 打开 `index.html`，把头像换成你自己的（`images/avatar.svg`，墨绿圆角方块 +「吾」字，自制 SVG）。
2. 把 `<h1>` 里的名字和简介改成你的。
3. 在 `<nav class="link-list">` 里增删链接：复制一段 `<a class="link-btn">…</a>`，改链接、标题、副标题，并在 `data-search` 里加上搜索关键词。
4. 图标放在 `images/icons/`，只放用得到的；图标底色在 `css/brands.css` 里按 `.chip-xxx` 加。

## 文件结构

```
index.html          首页
privacy.html        隐私说明页
css/
  reset.css         基础重置
  style.css         全部视觉样式
  brands.css        图标底色
images/
  avatar.svg        头像（自制 SVG，墨绿圆角方块 +「吾」字）
  icons/            示例用到的 13 个图标
LICENSE.md          MIT 协议（原项目）
```

## 部署

纯静态站，复制到任意 Web 服务器目录即可，例如 Nginx：

```
server {
    listen 80;
    server_name _;
    root /var/www/littlelink-cn;
    index index.html;
}
```

## 协议

MIT 协议，见 [LICENSE.md](LICENSE.md)。
