# s1mirror.github.io

这个仓库是 `s1mirror` 的 GitHub Pages 用户站点，上线后地址是 https://s1mirror.github.io 。

目前只放了一行占位文字，别的什么都没放。以后要加东西，直接往这个目录里丢文件就行：`index.html` 是首页，新建 `xxx.html` 就能通过 `https://s1mirror.github.io/xxx.html` 访问，子目录同理。

`.nojekyll` 是故意留的，让 GitHub 跳过 Jekyll 构建，以后放以 `_` 开头的文件和目录不会被吞掉。

## 上线步骤

仓库必须在 GitHub 上叫 `s1mirror.github.io`（公开），Pages 才会自动启用。在网页上新建仓库时不要勾选 README / .gitignore / license，建好后：

```bash
git remote add origin https://github.com/s1mirror/s1mirror.github.io.git
git push -u origin main
```

推完等一两分钟，打开 https://s1mirror.github.io 就能看到。之后每次改动 `git add -A && git commit -m "..." && git push` 即可自动更新。
