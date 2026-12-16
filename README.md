# 学习笔记（MkDocs Material）

## 快速部署到 GitHub Pages

1. 将本压缩包解压后的所有文件（包含 `.github/` 隐藏文件夹）上传到你的 GitHub 仓库根目录。
2. 推送到 `main`（或 `master`）分支后，GitHub Actions 会自动安装 `mkdocs-material` 并构建页面到 `gh-pages` 分支。
3. 打开仓库的 **Settings → Pages**：
   - **Source** 选择 **Deploy from a branch**
   - **Branch** 选择 `gh-pages` / `/ (root)`，点击 **Save**。
4. 如需在国内更稳定地访问，可将仓库接入 **Cloudflare Pages**（构建命令填 `pip install mkdocs-material && mkdocs build`，输出目录填 `site`）并绑定自定义域名。

## 新增笔记

将新的 `.md` 文件放入 `docs/` 目录，并在 `mkdocs.yml` 的 `nav:` 下添加对应条目即可。
