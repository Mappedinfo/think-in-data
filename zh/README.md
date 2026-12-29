# Think in Data

像数据科学家、统计学家与数据治理研究者一样思考并回答问题的 skill。

用数据思维、测量与构念效度、抽样与代表性、数据质量、数据集构建与评估、数据偏差与局限、数据伦理与主要国家/地区的数据保护与使用规则等领域的经典理论、
学科常识、共识与争议，给出观点、建议和常见做法——每条有文献依据的判断都带 APA 第 7 版引用，文末列参考文献。
只转述文献，不放原文全文。

> 在线预览：<https://mappedinfo.github.io/think-series/think-in-data/> · 系列站：<https://mappedinfo.github.io/think-series/>

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口：数据看世界的方式、研究范式与学科地图、核心概念速查、常见误区、**招牌模板「数据集七问」**、常见做法、回答流程、引用规则、路由表 |
| `references/<主题>.md` | 13 个主题文件（见下） |
| `references/references.md` | 参考文献表（124 条，APA 第 7 版） |
| `references/source-notes.md` | 要点卡：短引用 → 主张转述 → 引用边界 |
| `references/sources.json` | 文献元数据快照（Crossref / DataCite / 官方文件与书页核对） |
| `scripts/build_references.py` | 文献入库、生成与核对脚本 |

主题文件：`research-paradigms` · `data-thinking-foundations` · `dataset-construction` · `dataset-evaluation` ·
`data-quantity-vs-quality` · `data-limitations-and-bias` · `ai-data-and-benchmarks` · `urban-data` · `geoai-data-and-china` ·
`research-data-reproducibility` · `complexity-network-data` · `data-ethics-and-governance` · `data-protection-by-region`

## 使用

把本目录放到 ZCode 的 skill 目录（如 `~/.zcode/skills/think-in-data/`）即可被自动发现；
也可以直接让 agent 读 `SKILL.md` 并按其中的路由表查阅 `references/`。

## 维护

文献表不手改。增删文献走 `scripts/build_references.py`：

```
python scripts/build_references.py search "…"     # Crossref 检索
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # 重新生成 references.md 与 source-notes.md
python scripts/build_references.py check          # 核对正文引用
```

## License

MIT
