# christmas-tree v17.6 · GitHub Pages 部署说明

这个文件夹就是可以直接发布的静态网站，里面只有一个入口文件 `index.html`（单文件自包含，无需构建、无需依赖目录）。

发布成功后，网址格式是：

```
https://<你的 GitHub 用户名>.github.io/<仓库名>/
```

例如仓库叫 `christmas-tree`，用户名是 `yourname`，网址就是 `https://yourname.github.io/christmas-tree/`。

---

## 方法 A：网页上传（最快，不用装任何软件）

1. 打开 github.com 并登录，点右上角 **+** → **New repository**。
2. Repository name 填 `christmas-tree`；可见性选 **Public**（免费开 Pages 需要公开仓库）；**不要**勾选 “Add a README file”；点 **Create repository**。
3. 进入新仓库，点 **Add file** → **Upload files**，把本文件夹里的 `index.html` 拖进去；下方点 **Commit changes**。
4. 打开仓库的 **Settings** → 左侧 **Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)**，点 **Save**
5. 等 1–3 分钟，刷新 Pages 设置页，顶部会出现 “Your site is live at …” 的网址，点开即可访问。

## 方法 B：命令行（本机已装 git）

在存放 `index.html` 的目录里依次执行：

```bash
git init
git add index.html
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree.git
git push -u origin main
```

推送成功后，同样到仓库 **Settings → Pages** 里按方法 A 第 4 步开启发布。

---

## 三个容易踩的坑

- **入口文件名必须是 `index.html`**：GitHub Pages 只把根目录的 `index.html` 当首页，用 `christmas-tree-v17.6.html` 打开根路径会 404（但可以通过 `/christmas-tree-v17.6.html` 直接访问）。
- **必须是 Public 仓库**：私有仓库开 Pages 需要付费套餐。
- **发布有延迟**：第一次 1–3 分钟生效，之后每次更新文件约 30 秒–1 分钟，期间可能还是旧页面，刷新几次即可。

## 需要改的地方

- 标题文字在 `<h1>` 里：`Merry <em>Christmas</em>`。
- 副标题中文在 `.sub` 里：`圣诞快乐 · 愿你所念皆有回响`。
- 底部版本号在 `.ver` 里：`christmas-tree · v17.6`。
- 树的颜色、彩灯密度等参数集中在 `<script>` 顶部：`TREE_H`、`TREE_R`、`STRANDS`、`SEG`、`palette`。
