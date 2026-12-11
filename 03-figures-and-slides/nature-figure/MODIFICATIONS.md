# 本地改版说明

本目录基于 [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-figure) 中的 `nature-figure`（Apache-2.0，见 `LICENSE`）修改。

改动内容（优先级高于本 skill 的其他所有文件，详见 `SKILL.md` 的 "Local overrides"）：

1. **只导出 PNG。** 交付和保存的图件只有 `.png`（默认 600 dpi，白底），不输出 SVG、PDF、TIFF、EPS。基于 PDF 的质检只在临时目录里跑，不作为输出。
2. **图内除图例外不加辅助文字。** 只保留图例、坐标轴标签、刻度标签和色标标签；不加标题、子图字母、自由文字和箭头、显著性星号、`n =`、直接标注和数值标签等。这类信息放进图例或图外的图注文字。

相应改动了 `SKILL.md`、`static/core/stance.md`、`scripts/validate_figure.py` 等文件。
