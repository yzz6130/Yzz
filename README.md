# Bury.Myself. / YZZ — 个人主页导航

简洁的单文件暗色毛玻璃导航页，零外部依赖，可直接部署到 **GitHub Pages**。

## 文件说明

- `index.html`：网站主页面（所有样式、图标与交互已内联，无路径依赖）
- `.nojekyll`：禁用 GitHub Pages 默认的 Jekyll 处理，直接按纯静态文件托管

## 部署到 GitHub Pages

1. 在 GitHub（[@yzz6130](https://github.com/yzz6130)）新建一个 **Public** 仓库：
   - 推荐命名 **`yzz6130.github.io`**（部署后访问地址为 `https://yzz6130.github.io/`）
   - 或任意名称如 `links`（部署后访问地址为 `https://yzz6130.github.io/links/`）
2. 将本目录下的 `index.html`、`.nojekyll`（和本 `README.md`）推送或上传到仓库的 `main` 分支根目录。
3. 打开仓库的 **Settings → Pages**：
   - **Source** 选择 `Deploy from a branch`
   - **Branch** 选择 `main`，目录选择 `/ (root)`，点击 **Save**
4. 等待约 1 分钟，即可通过上方地址访问。

## 本地命令行上传示例

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yzz6130/yzz6130.github.io.git
git push -u origin main
```
