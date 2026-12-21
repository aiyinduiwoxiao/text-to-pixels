# AGENTS.md

本文件给在本仓库工作的编码代理提供简明说明。

## 项目

拼字（Minechar）是一个单 HTML 像素编码工具：把待编码文本转成字节，按指定顺序填入容器文字的字形像素，生成 PNG 封装字图。

- 主程序：`拼字.html`
- 静态入口：`index.html`（跳转到 `拼字.html`）
- 无构建步骤、无外部依赖、纯前端。
- 说明与路线图：`README.md`

## 浏览器测试

需要真实浏览器操作时，使用本机已装的 `agent-browser` CLI，并使用具名会话：

```bash
agent-browser session id --scope worktree --prefix task
agent-browser --session <name> open "file://$PWD/拼字.html"
agent-browser --session <name> eval "document.title"
agent-browser --session <name> close
```

不要使用未命名的默认会话。

## 验证

- 修改内联 JS 后，可抽出 `<script>` 内容运行 `node --check`。
- 浏览器烟测应覆盖：页面加载、容量估算、生成、PNG 下载、全图光栅解码回环。
- 解码内容只允许按纯文本处理，不得 `eval` 或写入 `innerHTML`。

## 许可与提交

- HTML/CSS/JS 代码：AGPL-3.0-or-later。
- 文档与文字：CC BY-SA 4.0。
- 修改源文件时保留文件开头的版权与 GNU 许可证声明。
- Git 提交使用约定式提交：`type` 英文，冒号后中文，例如 `docs: 补充路线图`。
