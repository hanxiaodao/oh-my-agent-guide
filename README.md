# Oh My Agent Guide

AI Agent 学习笔记与配套交互网页仓库，通过 **GitHub Pages + Docsify** 零构建发布。

## 目录

- [Stanford CS329Z](stanford-cs329z/README.md)

## 使用说明

### 1. 新增笔记
1. 在对应专题目录下新建 `.md` 文件。
2. 在 `_sidebar.md` 和对应专题的 `README.md` 中添加链接。

### 2. 添加配套网页（与笔记一起看）
将 `.html` 文件放到专题的 `pages/` 目录下，在 Markdown 笔记里支持两种查看方式：

- **方式 A：新标签页打开完整网页**（加 `':ignore'` 绕过 Docsify 路由）
  ```markdown
  [打开交互演示](pages/demo.html ':ignore' target="_blank")
  ```
- **方式 B：直接嵌入笔记正文边读边看**
  ```html
  <iframe class="embed-frame" src="stanford-cs329z/pages/demo.html"></iframe>
  ```

### 3. 本地预览
在仓库根目录运行任意静态服务器即可预览（例如 `python -m http.server 8000`），然后打开 `http://localhost:8000`。
