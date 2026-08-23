# 个人文章集网站

一个纯静态、零维护成本的个人站点：编辑杂志感排版，收集你的公众号文章（题图 + 标题 + 跳转原文），附个人介绍与联系方式。

## 目录结构
```
personal-site/
├── index.html      # 主页面（文章卡片、简介、联系方式都在这里改）
├── style.css       # 样式
├── images/         # 9 张方形题图（已从公众号下载，自托管）
└── README.md       # 本文件
```

## 如何修改内容
- **名字 / 简介 / 联系方式**：直接编辑 `index.html` 中带注释（`替换`字样）的部分。
- **新增文章**：复制一个 `<a class="card">…</a>` 卡片块，改标题、链接、`images/` 里的图。
- **配色**：改 `style.css` 顶部 `:root` 里的变量（如 `--accent` 朱砂红、`--paper` 纸色）。

## 部署到 GitHub Pages（免费）
1. 在 GitHub 新建一个仓库（名字随意，例如 `my-site`）。
2. 把本目录 `personal-site/` 下的所有文件推到仓库（建议仓库根目录）。
3. 仓库 → **Settings → Pages** → Source 选 **Deploy from a branch** → 分支选 `main`、目录选 `/root` → Save。
4. 等一两分钟，访问 `https://你的用户名.github.io/仓库名/` 即可。
5. （可选）以后想用自定义域名：买个域名，在 Pages 里填 Custom domain，并按提示加 DNS 记录（域名本身约 ¥50–100/年，GitHub 托管仍免费）。

> 提示：题图已自托管在 `images/`，不依赖微信图床，长期稳定。
