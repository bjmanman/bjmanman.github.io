# 小小写作岛主页

`https://bjmanman.github.io/` 的极简入口页，连接已有的中文与英文写作博客。

## 本地运行

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

构建结果位于 `dist/`。页面使用原生 HTML、CSS 与少量 JavaScript，通过 Vite 构建。

## 发布

推送到 `main` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages。博客正文仍在独立的 `little-writing-island` 仓库中维护。
