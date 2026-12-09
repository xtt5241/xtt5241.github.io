# 学术主页（GitHub Pages）

jemdoc 风格的单页静态学术主页，零依赖，由 GitHub Pages 托管。

- **线上地址**：https://xtt5241.github.io/
- **仓库**：https://github.com/xtt5241/xtt5241.github.io （用户站仓库，main 分支根目录）

## 本地预览

```bash
cd ~/Desktop/学术主页
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 发布前要改的地方（搜索 `TODO`）

| 位置 | 内容 |
|---|---|
| `index.html` `<title>` / meta | 姓名、描述、关键词 |
| 头部 `.name` | 中英文姓名 |
| 头部 `.role` / `.affil` | 身份、院系 |
| 头部链接 | 邮箱（`mailto:`）、Google Scholar / 知网 / ORCID |
| `Biography` | 导师、本科学校、研究方向表述 |
| `Publications & Patents` | 作者列表里加粗你自己 |
| `Education` | 起止年份、专业、本科经历 |
| 照片 | 把 `assets/photo.jpg` 放进 `assets/`，把 `src="assets/avatar.svg"` 改成 `src="assets/photo.jpg"` |
| 页脚 | 更新日期 |

改完用 `grep -n TODO index.html` 确认没有遗漏。

## 日常更新

```bash
cd ~/Desktop/学术主页
git add -A
git commit -m "update homepage"
git push
```

推送到 `main` 后 GitHub Pages 会自动重新构建，1～2 分钟生效。

Pages 配置：Settings → Pages → Source 为 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。

## 站点变更记录

- 2026-12-09：学术主页上线根域名 `https://xtt5241.github.io/`。
  原 Next.js 博客仓库已重命名为 **`xtt5241-blog-legacy`** 并设为 **私有**（内容完整保留，只是不再发布）。
  博客页面中的站内 Blog 链接已从学术页移除。

### 如果以后想恢复博客

1. 把学术页仓库改名（例如 `academic`），或在账号下另选承载仓库；
2. 把 `xtt5241-blog-legacy` 改回 `xtt5241.github.io`、设为 Public；
3. 重新开启 Pages（博客原来用 GitHub Actions 构建）。

## 备选方案

- **并入博客**：把本目录内容放到 Next.js 的 `public/` 下随博客构建，但会受构建流程约束。
- **现成模板**：`academicpages/academicpages.github.io`（Jekyll）、`alshedivat/al-folio`（Jekyll），功能多但需要 Ruby 构建。

## 文件结构

```
index.html          # 唯一页面，所有内容都在这里
assets/style.css    # 样式
assets/avatar.svg   # 占位头像，换成 photo.jpg 后删掉
.nojekyll           # 告诉 GitHub Pages 跳过 Jekyll 处理
README.md           # 本文件
```
