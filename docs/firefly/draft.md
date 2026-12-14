# 草稿与发布

在文章开头的 Frontmatter 中设置 `draft: true`，即可通过 `pnpm dev` 预览草稿。正式构建时会跳过草稿。准备发布时，将它改为 `draft: false`。

```markdown
---
title: 草稿示例
published: 2024-01-11T04:40:26.381Z
tags: [Markdown, 博客, 演示]
category: 示例
draft: false
---
```
