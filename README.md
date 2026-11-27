# EAI 研究手记

使用 Quarto 构建的研究周报网站，独立于 Obsidian Vault。

```sh
~/Applications/quarto/bin/quarto preview
~/Applications/quarto/bin/quarto render
```

修改 `weekly/111/index.qmd` 等网站发布副本，推送 main 后 GitHub Actions 会构建并部署。`references.bib` 存放已发布引用的文献元数据；新增引用时需要更新。Vault 目前不会自动导入，发布副本不会回写 Vault。交互图位于第 111 期的 HTML 原始区块，采用 HTML/SVG，无需 JavaScript。
