# 学术主页（GitHub Pages）

jekdoc 风格的单页静态学术主页，零依赖，直接由 GitHub Pages 托管。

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

## 发布到 GitHub Pages

你已经有用户站 `xtt5241.github.io`（Next.js 博客），学术页不能再占用同名仓库。
推荐单独建一个 `academic` 仓库，发布在 `https://xtt5241.github.io/academic/`：

1. 在 GitHub 新建公开仓库 `academic`（不要勾选 README / .gitignore）。
2. 本目录已经 `git init` 并完成首次提交，直接推送：

```bash
cd ~/Desktop/学术主页
git remote add origin git@github.com:xtt5241/academic.git
git push -u origin main
```

3. 仓库 **Settings → Pages → Build and deployment → Source** 选 `Deploy from a branch`，
   Branch 选 `main`，目录选 `/ (root)`，保存。
4. 等 1～2 分钟，访问 `https://xtt5241.github.io/academic/`。

之后每次改完 `git add -A && git commit -m "update" && git push` 即可，Pages 会自动重新发布。

## 备选方案

- **并入现有博客**：把本目录内容放到博客仓库 Next.js 的 `public/academic/` 下，随博客一起构建。
  缺点是受博客构建流程约束，升级博客框架时容易出问题。
- **根域名**：如果想把学术页放在 `xtt5241.github.io/` 根路径，需要把它合并进现有博客站点，
  或者换自定义域名 + 子域名（如 `academic.example.com`）。不推荐为此改动现有博客。
- **用现成模板**：`academicpages/academicpages.github.io`（Jekyll，功能多）、`alshedivat/al-folio`（Jekyll，样式新）。
  功能比本页多，但依赖 Ruby 构建，维护成本高。对单页主页来说没必要。

## 文件结构

```
index.html          # 唯一页面，所有内容都在这里
assets/style.css    # 样式
assets/avatar.svg   # 占位头像，换成 photo.jpg 后删掉
.nojekyll           # 告诉 GitHub Pages 跳过 Jekyll 处理
README.md           # 本文件
```
