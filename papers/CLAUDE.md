# Paper 阅读工作流规范

本规范用于指导 paper 阅读、总结和管理的标准化流程。

---

## 目录结构

```
papers/
├── CLAUDE.md                 # 本规范文档
├── reading-plan.md           # 阅读计划（带标签分类）
├── 2025-04/                  # 按月份创建子目录
│   ├── author-year-title.md  # paper 总结文件
│   └── ...
├── 2025-05/
│   └── ...
└── topic-index.md            # [可选] 主题索引
```

**规则：**
- 按月创建子目录，格式 `YYYY-MM/`
- 如果 ScholarAIO 输出的文件没有按月份存放，手动移动到对应目录

---

## 文件命名规范

```
格式: <第一作者姓氏>-<年份>-<简短标题>.md

示例:
- sarkar-2021-hierarchical-games.md
- huang-2023-gameformer.md
- song-2020-pip.md

语言标记:
- 中文总结加后缀 `-zh`: sarkar-2021-hierarchical-games-zh.md
- 英文总结加后缀 `-en` 或不加
```

---

## Paper 总结模板

```markdown
# 标题（中文或英文）

> **论文**: 完整标题
> **作者**: 作者列表
> **年份**: 202X
> **会议/期刊**: 会议名
> **arXiv**: 编号（如有）
> **DOI**: DOI（如有）

---

## 1. 问题背景/研究动机

## 2. 核心贡献

## 3. 方法概述

## 4. 关键结果

## 5. 个人启发/笔记

## 6. 相关论文
- [论文名](链接) - 关系说明

---

## 一句话总结

> 用一句话概括论文核心贡献
```

---

## 阅读计划文件格式 (reading-plan.md)

```markdown
# 阅读计划

## 待读
- [ ] [tag] 论文标题 - 作者 (年份) - arXiv链接
- [ ] [ad] GameFormer - Huang (2023)

## 阅读中
- [ ] [tag] 论文标题

## 已总结
- [x] [ad] Sarkar 2021 - 文件路径: 2025-04/sarkar-2021-hierarchical-games-zh.md

## 标签说明
- [ad] = autonomous driving
- [nlp] = natural language processing
- [vlm] = vision language model
- [rl] = reinforcement learning
```

---

## 快速整理流程

1. **下载/生成**：ScholarAIO 自动生成 summary
2. **重命名**：按 `<作者>-<年份>-<标题>.md` 格式重命名
3. **移动**：放入对应月份的目录（如 `2025-04/`）
4. **更新计划**：在 `reading-plan.md` 中标记状态
5. **[可选]补充**：添加个人笔记、相关论文链接

---

## 历史

- 2025-04-23: 创建初始规范
