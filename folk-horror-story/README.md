# 中式民俗怪谈短篇小说 · 项目总纲

## 项目概述

| 维度 | 内容 |
|------|------|
| **项目名称** | 中式民俗怪谈短篇小说 |
| **目标字数** | ≥6000字（8-12节，500-800字/节，高潮+结尾留1000字） |
| **发布平台** | 番茄小说 |
| **创作环境** | OpenClaw 全流程闭环 |
| **核心原则** | 每步有模板、步步可回溯、修改可追溯、AI可自检 |

## 工作流总览

```
素材阶段 → 大纲阶段 → 写作阶段
  ↓           ↓           ↓
素材卡      outline    writer
自动化收集  Skill      Skill
```

## 项目目录结构

```
folk-horror-story/
├── README.md                       # 本文档
├── materials/                      # 共享素材库
│   ├── card-template-v1.md         # 素材卡模板
│   ├── keywords.md                 # 自动收集关键词列表
│   ├── index.md                    # 素材库总索引
│   └── cards/
│       ├── quick/                  # 一轮快速素材（15条）
│       └── deep/                   # 二轮精选素材（5条）
├── reference/                      # 共享参考资料
│   ├── platform-rules.md           # 番茄小说审核红线
│   ├── story-structure-analysis.md # 参考作品分析
│   └── structural-models.md        # 三个核心结构模型
├── skills/                         # 共享 OpenClaw Skills
│   ├── folk-horror-outliner/
│   └── folk-horror-writer/
└── stories/                        # 每篇故事独立目录
    └── 香烧完了/                    # 当前故事
        ├── outline/
        │   ├── outline-full.md
        │   └── outline-checklist.json
        └── drafts/
            ├── section-01 ~ 10
            ├── draft-full-merged-clean.md
            └── revision-log.md
```

## 审核红线速查

1. 永远框在「民间传说」叙述框架内，保留自然解释余地
2. 不涉及真实政治/历史人物，不丑化真实宗教
3. 不过度描写血腥暴力，恐怖靠氛围不靠画面
4. 不美化犯罪/自杀

详见 `reference/platform-rules.md`

## 核心结构模型

- **模型A（五幕递进）**：铺垫→触发→升级→高潮→余韵 —— 最稳
- **模型B（双线叙事）**：现在线↔过去线 交叉引爆 —— 进阶
- **模型C（规则解谜）**：发现规则→误解→真正规则→已晚/解法 —— 流行向

详见 `reference/structural-models.md`

## 已完成

- [x] 创建项目骨架
- [x] 准备关键词列表（50+条）
- [x] 生成15张MQ速记卡
- [x] 生成5张MC精选卡
- [x] 创建 folk-horror-outliner Skill
- [x] 创建 folk-horror-writer Skill（含标题设计）
- [x] 完成第一篇故事《香烧完了》
  - MC-012 借寿 | 模型A | 10节 ~6620字
  - 5条伏笔全部兑现 | 平台安全6/6通过

## 待完成

- [ ] 网络恢复后补充自动收集素材
- [ ] 用剩余MC卡生成新故事
