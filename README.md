# ThinkingLearning

AI Agent 学习技能包集合 - 为 AI Agent 设计的自包含学习系统。

## 设计理念

每个技能包目录都是**自包含**的，可以直接复制到任何支持 Skills 的 AI Agent 中使用。

**核心原则**：
- AI 是学生的学习伙伴和引路人
- 讲解与提问并重，循序渐进
- 引导思考，确保真正学会

## 技能包列表

### [first-principles-skills](first-principles-skills/) - 第一性原理学习系统

基于李善友教授13节课程，通过循序引导式教学 + 费曼学习法训练第一性原理思考方式。

**教学方式**：讲解铺垫 → 苏格拉底式提问 → 费曼检验 → 总结强化

**触发词**：开始学习、开始第N课、我的理解、查看进度、复习、测试

**目录结构**：
```
first-principles-skills/
├── SKILL.md                   # 核心配置（入口文件）
├── courses/                   # 13节课程内容
├── references/                # 参考文档（提问模板、费曼方法等）
└── templates/                 # 用户数据模板
```

**学习数据**存储在同级目录 `first-principles-study/{user_id}/`

### [chinese-pos-expression-audit](chinese-pos-expression-audit/) - 中文表达词性审查

用名词、动词、形容词、副词四类词的组合关系审查中文句段，逐处指出读者可能误解的搭配，并给出保留原意的最小改法。

**审查方式**：单句内部核对主谓动宾与定语状语 → 检查抽象表述有没有具体参照 → 核对句间前提是否成立、是否给读者提供了新信息

**触发场景**：从词性找表达问题、核对主谓动宾和修饰范围、检查动作或比喻是否搭配、打磨说理文 / 规范 / 教程

**目录结构**：
```
chinese-pos-expression-audit/
├── SKILL.md                   # 核心配置（入口文件）
├── agents/openai.yaml         # Codex 技能列表显示信息
└── references/                # 六份课程整理稿，按疑点查阅
```

**来源**：`references/` 整理自李笑来写作课六讲的转写稿；`SKILL.md` 的审查流程与输出格式在此基础上重新编排。

### [translate-en-to-zh](translate-en-to-zh/) - 英译中：语境翻译与校译

立足全文语境与段落论证关系，将英文文章、段落或引语译成自然准确的中文，支持对照英文校译、多译本比较与原句含义辨析。

**工作方式**：通读原文把握主旨与段落功能 → 按意群重组中文并辨析概念、比喻、语气与歧义 → 先单读中文做词性表达审查（优先联动 `chinese-pos-expression-audit`），再对照英文逐意群复核忠实度

**触发场景**：英译中、去除翻译腔、辨析抽象概念与文化比喻、对照英文校译或比较中译本、打磨公众号等中文译稿

**目录结构**：
```
translate-en-to-zh/
├── SKILL.md                   # 核心配置（入口文件）
├── agents/openai.yaml         # Codex 技能列表显示信息
└── references/                # 翻译取舍与校译对照案例，按难点查阅
```

**来源**：提炼自英文长文多轮翻译、语义辨析与中文词性审查的实战校译经验；中文审校阶段优先联动同级 [chinese-pos-expression-audit](chinese-pos-expression-audit/)，单独部署时可退回内置词性自检清单独立使用。

## 如何使用

### 在 Claude Code 中使用

1. 将技能包目录添加到 Claude Code 的 skills 配置中
2. 使用触发词开始学习，如：`开始第1课`

### 部署到其他 Agent

1. 复制整个技能包目录到目标项目
2. 需要记录学习数据的技能包，在同级目录创建对应的 `*-study/` 目录
3. 配置 Agent 读取 `SKILL.md` 作为行为准则

## 技能包规范

每个技能包应包含：

| 文件/目录 | 作用 |
|----------|------|
| `SKILL.md` | 核心配置，定义角色、行为、触发词（必需） |
| `references/` | 参考文档 |
| `courses/` | 课程内容（按需） |
| `templates/` | 用户数据模板（按需） |
| `agents/openai.yaml` | Codex 技能列表的显示信息（可选，其他 Agent 可忽略） |

## 项目结构

```
ThinkingLearning/
├── first-principles-skills/   # 第一性原理技能包
│   ├── SKILL.md
│   ├── courses/
│   ├── references/
│   └── templates/
├── chinese-pos-expression-audit/   # 中文表达词性审查技能包
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── translate-en-to-zh/        # 英译中语境翻译与校译技能包
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── first-principles-study/    # 用户学习数据（gitignore）
├── .gitignore
└── README.md
```

## 许可

个人学习使用。
