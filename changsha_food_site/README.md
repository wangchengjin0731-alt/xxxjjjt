# 长沙有点辣｜长沙美食指南

这是可直接部署的静态网站版本，页面交互脚本内嵌在 HTML 中，不依赖单独的 `.js` 文件；图片整理在 `assets/` 中。

## 文件结构

```text
changsha_food_site/
├── deepseek_html_20261202_32f10f (1).html
├── deepseek_css_20261202_e1ab5e.css
├── assets/
│   └── food-*.webp
├── README.md
└── _headers
```

## 本地预览

直接在浏览器打开 `deepseek_html_20261202_32f10f (1).html` 即可预览；也可以在项目目录运行：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000`。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库。
2. 将 `deepseek_html_20261202_32f10f (1).html` 重命名为 `index.html`，然后上传本目录中的全部文件和 `assets` 文件夹。
3. 进入仓库 `Settings → Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择 `main` 分支和 `/ (root)`，保存。
6. 等待 GitHub Pages 发布完成。

## 部署到 Cloudflare Pages

推荐使用 Git 集成：

1. 将 `deepseek_html_20261202_32f10f (1).html` 重命名为 `index.html`，再把本目录全部内容推送到 GitHub。
2. Cloudflare 控制台进入 `Workers & Pages → Create → Pages → Connect to Git`。
3. 选择刚才的 GitHub 仓库。
4. Framework preset 选 `None`。
5. Build command 留空，Build output directory 填 `/`（或按界面要求填 `.`）。
6. 保存并部署。

也可以使用 Cloudflare Pages Direct Upload：将本目录中的**文件和 assets 文件夹内容**整体上传。不要把压缩包本身当成网站目录上传。

## 重要说明

- `index.html` 必须位于部署根目录。
- HTML 中引用的 CSS 文件和 `assets/` 必须保持当前相对路径。
- 本项目是纯静态站点，不需要 Node.js 构建、npm install 或后端服务。
