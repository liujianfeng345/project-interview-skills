---
name: project-interview
description: Agent工程师面试准备工具：从项目中提取知识点，生成面试题，产出标准与项目结合的双版本答案。
user-invocable: true
---

# Agent 工程师面试准备

以当前项目为简历项目，自动完成面试准备的四个步骤：
1. **知识点抽取**：浏览项目，提取与 Agent 工程师面试相关的核心技术知识点
2. **知识点拆分**：将知识点清单拆分为多个小文件（每个文件不超过 10 个知识点），便于后续分步处理
3. **面试题生成**：基于每个知识点文件，从互联网搜集真实高频面试题（不足时自行生成）
4. **答案生成**：为每道题提供"标准回答"和"项目结合回答"两种答案

所有产出文件放在 `docs/interview/<时间戳>/` 目录下，按 `knowledge/`、`question/`、`answer/` 子目录分类存放。

---

## 前置条件检查
1. 确认以下子代理定义文件存在：
   - `.claude/agents/knowledge-extractor.md`（knowledge-extractor 代理）
   - `.claude/agents/knowledge-splitter.md`（knowledge-splitter 代理）
   - `.claude/agents/question-generator.md`（question-generator 代理）
   - `.claude/agents/answer-generator.md`（answer-generator 代理）
2. 确认当前目录是一个可读的项目（至少有 README 或源码文件）
3. 确认 `docs/interview/` 目录存在（若不存在，先创建）

---

## 执行流程

### Step 1：生成时间戳并创建目录
- 创建格式为 `YYYY-MM-DD-HHmmss` 的时间戳（例如 `2026-05-01-143000`）
- 创建以下目录：
  - `docs/interview/<时间戳>/knowledge/`
  - `docs/interview/<时间戳>/question/`
  - `docs/interview/<时间戳>/answer/`

### Step 2：项目知识点抽取

**调用子代理 `knowledge-extractor`**，指令应包含：

> 请阅读当前项目的代码，以 Agent 工程师面试官的视角，提取项目中所有与 Agent 工程师面试相关的核心技术知识点。
>
> 你需要自行探索项目结构，识别关键文件（README、核心源码、配置文件、Agent 定义、Prompt 模板等），理解项目的定位、技术栈和核心流程。
>
> 将知识点按分类组织，保存至 `docs/interview/<时间戳>/knowledge_points.md`。
> 每个知识点需包含：编号、名称、分类、项目关联（具体文件/函数/配置）、面试价值（1-5 星）。

主代理等待 `knowledge-extractor` 完成后，验证：
- `docs/interview/<时间戳>/knowledge_points.md` 文件已生成
- 知识点覆盖了核心技术栈、架构设计、关键实现、工程化、难点挑战等维度
- 每个知识点都有具体的项目关联支撑
- 知识点数量合理（建议 10-20 个）
- 若文件缺失、知识点过少或内容敷衍，要求 `knowledge-extractor` 补全

### Step 3：知识点拆分

**调用子代理 `knowledge-splitter`**，指令应包含：

> 请读取 `docs/interview/<时间戳>/knowledge_points.md` 中的知识点清单，将其拆分为多个小文件。
>
> 拆分规则：
> 1. 优先按分类拆分，同一分类的知识点放入同一文件
> 2. 每个文件最多包含 10 个知识点
> 3. 若某分类超过 10 个知识点，按主题相关性再细分
> 4. 若某分类知识点过少（少于 2 个），可与相关分类合并（合并后仍不超过 10 个）
>
> 将拆分后的文件保存至 `docs/interview/<时间戳>/knowledge/` 目录，文件名格式为 `<序号>-<分类名简称>.md`。

主代理等待 `knowledge-splitter` 完成后，验证：
- `docs/interview/<时间戳>/knowledge/` 目录下存在拆分后的知识点文件
- 每个文件的知识点数不超过 10 个
- 知识点内容与原文件一致，无遗漏
- 若拆分不合理（某文件超过 10 个知识点或有知识点遗漏），要求 `knowledge-splitter` 修正

### Step 4：面试题生成

对 `docs/interview/<时间戳>/knowledge/` 目录下的**每个知识点文件**，分别调用子代理 `question-generator`：

> 请基于 `docs/interview/<时间戳>/knowledge/<文件名>.md` 中的知识点，为其生成面试题。
>
> 对每个知识点：
> 1. 使用 WebSearch 从互联网搜集真实的高频面试题（中英文资源均搜索）
> 2. 每个知识点至少收集 3 道题目
> 3. 若网络搜集不足 3 道，自行生成高质量题目并明确标注"【自行生成】"
> 4. 优先使用网络搜集的题目，自行生成作为补充
>
> 将题目保存至 `docs/interview/<时间戳>/question/<文件名>.md`。

**注意**：
- 每次调用只处理一个知识点文件，多个文件需多次调用
- 各次调用独立，互不依赖，可按顺序逐个执行

主代理等待所有 `question-generator` 调用完成后，验证：
- `docs/interview/<时间戳>/question/` 目录下的题目文件与 `knowledge/` 目录下的知识点文件一一对应
- 每个知识点下至少有 3 道题目
- 自行生成的题目已标注"【自行生成】"
- 每题包含题目正文、考察意图和来源标注
- 题目有层次（概念理解 → 实践应用 → 方案设计）
- 若某个知识点题目不足或质量差，要求 `question-generator` 补充

### Step 5：答案生成

对 `docs/interview/<时间戳>/question/` 目录下的**每个题目文件**，分别调用子代理 `answer-generator`：

> 请基于 `docs/interview/<时间戳>/question/<文件名>.md` 中的题目，为每道题生成两种答案：
>
> 1. **标准回答**：通用、理论扎实的回答，展示扎实的技术功底和广泛的知识面
> 2. **项目结合回答**：结合当前项目的具体实现和场景，展示实际应用经验
>
> 对应知识点文件为 `docs/interview/<时间戳>/knowledge/<文件名>.md`，你需要结合知识点和项目代码来支撑项目结合回答，引用具体的文件、函数或设计决策。
>
> 将答案保存至 `docs/interview/<时间戳>/answer/<文件名>.md`。

**注意**：
- 每次调用只处理一个题目文件，多个文件需多次调用
- 各次调用独立，互不依赖，可按顺序逐个执行

主代理等待所有 `answer-generator` 调用完成后，验证：
- `docs/interview/<时间戳>/answer/` 目录下的答案文件与 `question/` 目录下的题目文件一一对应
- 每道题都包含标准回答和项目结合回答两种答案
- 项目结合回答中引用了项目具体内容（文件名、函数名等）
- 所有题目均已回答，无遗漏
- 若遗漏题目，要求 `answer-generator` 补全

---

## 最终报告

向用户展示产出摘要：

```
🎯 Agent 工程师面试准备完成！
📂 产出目录：docs/interview/<时间戳>/
   ├── knowledge_points.md    （原始知识点清单）
   ├── knowledge/             （拆分后知识点，N 个文件）
   ├── question/              （面试题，N 个文件，共 X 道，网络搜集 Y 道，自行生成 Z 道）
   └── answer/                （答案，N 个文件，全部作答完毕，每题含标准回答 + 项目结合回答）
💡 高价值知识点：<前 3 个>
📊 题目来源分布：网络搜集 X% / 自行生成 Y%
📁 拆分文件数：N 个
```

---

## 异常处理

| 场景 | 处理方式 |
|------|----------|
| 项目无 README 或源码 | 提示用户当前目录可能不是项目根目录 |
| `knowledge-extractor` 提取知识点过少或质量差 | 要求其补充，给出具体的补充方向（如：多关注 Agent 架构、工具调用细节等） |
| `knowledge-splitter` 拆分后某文件超过 10 个知识点 | 要求其对超过限制的分类进一步拆分 |
| `knowledge-splitter` 拆分后有知识点遗漏 | 要求其核对原文件，补全遗漏的知识点 |
| `question-generator` 网络搜集题目过少 | 检查是否搜索词覆盖不足，要求增加搜索或提高自行生成题目质量 |
| `question-generator` 某知识点题目不足 3 道 | 要求其对指定知识点补充题目 |
| `answer-generator` 遗漏题目 | 指出遗漏的题号，要求补充 |
| `answer-generator` 项目结合回答缺乏项目细节 | 要求其回顾项目代码，补充具体的文件引用和设计决策说明 |
| 子代理执行超时或出错 | 展示错误信息，询问用户重试或跳过当前阶段 |
| 拆分后文件过多导致处理时间过长 | 可建议用户适当合并某些分类，减少文件数 |

---

## 示例交互

1. 用户输入：`/project-interview`
2. 主代理检查前置条件，创建 `docs/interview/2026-05-01-143000/` 及子目录
3. 主代理调用 `knowledge-extractor`，探索项目提取知识点 → `knowledge_points.md`
4. 主代理调用 `knowledge-splitter`，拆分为多个文件 → `knowledge/*.md`
5. 主代理逐文件调用 `question-generator`，搜集网络题目并补充生成 → `question/*.md`
6. 主代理逐文件调用 `answer-generator`，生成双版本答案 → `answer/*.md`
7. 主代理向用户报告结果

---

## 阶段间数据流

```
[项目源码]
    │
    ▼
Step 2: knowledge-extractor
    │  探索项目，提取技术知识点
    ▼
docs/interview/<timestamp>/knowledge_points.md
    │
    ▼
Step 3: knowledge-splitter
    │  按分类拆分，每文件 ≤10 个知识点
    ▼
docs/interview/<timestamp>/knowledge/
    ├── 01-核心技术栈.md
    ├── 02-架构设计.md
    ├── 03-关键实现细节.md
    ├── 04-工程化与运维.md
    └── 05-难点与挑战.md
    │
    ▼
Step 4: question-generator（逐文件调用）
    │  读取每个知识点文件，WebSearch 搜集 + 自行生成
    ▼
docs/interview/<timestamp>/question/
    ├── 01-核心技术栈.md
    ├── 02-架构设计.md
    ├── 03-关键实现细节.md
    ├── 04-工程化与运维.md
    └── 05-难点与挑战.md
    │
    ▼
Step 5: answer-generator（逐文件调用）
    │  读取每个题目文件，结合项目代码，生成双版本答案
    ▼
docs/interview/<timestamp>/answer/
    ├── 01-核心技术栈.md
    ├── 02-架构设计.md
    ├── 03-关键实现细节.md
    ├── 04-工程化与运维.md
    └── 05-难点与挑战.md
```
