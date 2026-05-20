# AIGC降重 — 中文学术论文去AI化工具链

面向本/硕/博中文学术论文，降低PaperPass、格子达等检测系统的AIGC评分。

## 核心策略

**破坏性微操作（Destructive Micro-Editing）：** 不添加新内容，只破坏AI生成的句子结构，使检测器无法匹配模式。

## 三阶段管道

| 阶段 | 功能 | 输入 | 输出 |
|------|------|------|------|
| Phase 1 | 自动分析 | .docx论文 | 段落风险评分排名 |
| Phase 2 | 破坏性微操作 | 高风险段落 | 去模板化的v3精准版 |
| Phase 3 | 外科手术执行器 | PaperPass报告 + 论文 | 精准替换后的vN定稿 |

## 安装

将 `SKILL.md` 放到 Claude Code 的 skills 目录下：

```
.claude/plugins/cache/superpowers-marketplace/superpowers/<version>/skills/aigc-reduction/SKILL.md
```

## 触发方式

在 Claude Code 中输入 `/aigc-reduction` 或包含关键词：AIGC降重、PaperPass、降低AIGC率、论文去AI

## 适用场景

- PaperPass AIGC检测率 > 20%
- 论文包含特征：对称句式、模板连接词（首先/其次/综上所述）、并列枚举、教科书式定义
- 多次改写后AIGC率仍未达标
