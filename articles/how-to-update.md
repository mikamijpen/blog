# 如何新增文章与部署

## 1. 更新每日记录
- 当年的记录直接编辑 `daily/daily-2026.md`，建议把最新日期写在最上面。
- 新的一年到来时，在 `daily/` 下新建 `daily-2027.md`，并在 `daily/index.json` 最前面加一条记录：

```json
{
  "title": "2027 每日记录",
  "file": "daily-2027.md"
}
```

## 2. 新增收录文章
1. 在 `articles/` 文件夹下新建一个 `.md` 文件，例如 `my-note.md`。
2. 打开 `articles/index.json`，在数组里添加一条记录：

```json
{
  "title": "我的新文章标题",
  "file": "my-note.md",
  "date": "2026-12-21"
}
```

## 3. 推送到 GitHub Pages
在 `blog` 目录执行 `git add .`、`git commit -m "update"`、`git push`，在 GitHub 仓库的 **Settings -> Pages** 选择 `main` 分支根目录即可。