# MoringLotus.github.io

中文个人主页，使用 Jekyll 3.10 和 Markdown。查看[桌面截图](_preview/1440.png)和[手机截图](_preview/390.png)。

## 修改主页

- 编辑 `index.md` 中第二行分隔线之后的简介。初始内容来自[公开简介](https://github.com/MoringLotus/MoringLotus)。
- 在 `_projects/` 复制一篇 Markdown，调整标题、排序数字、语言、仓库名和正文。仓库名是 GitHub 地址的最后一段。卡片整体可点击，正文用纯文本即可。
- 在 `_config.yml` 修改 GitHub 地址、时区和文章路径。布局、样式和莲花插图分别位于 `_layouts/`、`assets/site.css` 和 `_includes/lotus.svg`。
- 没有项目或文章时，对应栏目与导航自动隐藏。首篇文章构建后，首页会显示按日期倒序排列的文章列表。

## 新文章示例

文件名采用 `_posts/YYYY-MM-DD-英文短名.md`，例如 `_posts/2026-01-15-first-note.md`。将日期改为实际发文日，使用上海时区。未来日期的文章默认要等日期到达后重新构建才会显示。

```markdown
---
title: "第一篇笔记"
---
这里写导语。

## 实验过程

1. 记录问题。
2. 整理结果。
```

下面两种方式任选其一。请从已有主页代码的分支开始，当前为 `MoringLotus/personal-homepage`，以后若已合入主分支可从 `main` 开始。

### 在 GitHub 网页端发文

1. 打开仓库，选择上述分支，进入 `_posts`，点击 **Add file → Create new file**。
2. 输入文件名（例如 `2026-01-15-first-note.md`），粘贴示例并改写标题和正文，保留两行 `---`。
3. 点击 **Preview** 检查 Markdown，再点击 **Commit changes**，填写说明并选择创建新分支。
4. 将新分支的拉取请求指向已有主页代码的分支，检查差异。网页预览只呈现 Markdown，完整主题可在本地查看。

### 使用本地 Git 发文

首次使用需安装 Git、Ruby（建议 3.3 或更新版本）和 Bundler。已有仓库可跳过克隆，进入仓库根目录操作。

```sh
git clone https://github.com/MoringLotus/MoringLotus.github.io.git
cd MoringLotus.github.io
git fetch origin
git switch -c post/first-note origin/MoringLotus/personal-homepage
bundle install
```

用编辑器新建上述示例文件并保存。执行以下命令，在浏览器打开 <http://127.0.0.1:4000/>，检查文章标题、正文及返回链接。修改配置后需要重启服务。

```sh
bundle exec jekyll serve
```

按 Ctrl+C 停止服务，按实际文件名执行以下命令，然后在 GitHub 创建拉取请求。

```sh
bundle exec jekyll build --safe --strict_front_matter
git add _posts/2026-01-15-first-note.md
git commit -m "添加第一篇笔记"
git push -u origin post/first-note
```

## 部署到 GitHub Pages

仅在决定上线时操作。由维护者确认发布分支（例如 `main`）包含审核后的源码。在仓库 **Settings → Pages** 中选择 **Deploy from a branch**、发布分支及 **/(root)**。构建结果可在 **Actions** 查看，成功后访问 <https://moringlotus.github.io/>。后续进入发布分支的文章会随站点重新构建。无需提交本地生成的 `_site/`。
