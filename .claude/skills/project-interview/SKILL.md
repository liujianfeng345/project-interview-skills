---
name: project-interview
description: Agent工程师面试准备工具：从项目中提取知识点，生成面试题，产出标准与项目结合的双版本答案。
user-invocable: true
---

# Agent 工程师面试准备

以当前项目为简历项目，自动完成面试准备的三个步骤：
1. **知识点抽取**：浏览项目，提取与 Agent 工程师面试相关的核心技术知识点
2. **面试题生成**：基于知识点，从互联网搜集真实高频面试题（不足时自行生成）
3. **答案生成**：为每道题提供"标准回答"和"项目结合回答"两种答案

所有产出文件放在 `docs/interview/<时间戳>/` 目录下。

---

## 前置条件检查
1. 确认以下子代理定义文件存在：
   - `.claude/agents/knowledge-extractor.md`（knowledge-extractor 代理）
   - `.claude/agents/question-generator.md`（question-generator 代理）
   - `.claude/agents/answer-generator.md`（answer-generator 代理）
2. 确认当前目录是一个可读的项目（至少有 README 或源码文件）
3. 确认 `docs/interview/` 目录存在（若不存在，先创建）

---

## 执行流程

### Step 1：生成时间戳并创建目录
- 创建格式为 `YYYY-MM-DD-HHmmss` 的时间戳（例如 `2026-05-01-143000`）
- 创建目录 `docs/interview/<时间戳>/`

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

### Step 3：面试题生成

**调用子代理 `question-generator`**，指令应包含：

> 请基于 `docs/interview/<时间戳>/knowledge_points.md` 中的知识点清单，为每个知识点搜集并生成面试题。
>
> 对每个知识点：
> 1. 使用 WebSearch 从互联网搜集真实的高频面试题（中英文资源均搜索）
> 2. 每个知识点至少收集 3 道题目
> 3. 若网络搜集不足 3 道，自行生成高质量题目并明确标注"【自行生成】"
> 4. 优先使用网络搜集的题目，自行生成作为补充
>
> 将题目按知识点组织，保存至 `docs/interview/<时间戳>/questions.md`。

主代理等待 `question-generator` 完成后，验证：
- `docs/interview/<时间戳>/questions.md` 文件已生成
- 每个知识点下至少有 3 道题目
- 自行生成的题目已标注"【自行生成】"
- 每题包含题目正文、考察意图和来源标注
- 题目有层次（概念理解 → 实践应用 → 方案设计）
- 若某个知识点题目不足或质量差，要求 `question-generator` 补充

### Step 4：答案生成

**调用子代理 `answer-generator`**，指令应包含：

> 请基于 `docs/interview/<时间戳>/questions.md`，为每道面试题生成两种答案：
>
> 1. **标准回答**：通用、理论扎实的回答，展示扎实的技术功底和广泛的知识面
> 2. **项目结合回答**：结合当前项目的具体实现和场景，展示实际应用经验
>
> 你需要回顾项目代码来支撑项目结合回答，引用具体的文件、函数或设计决策。
>
> 将答案按题目组织，保存至 `docs/interview/<时间戳>/answers.md`。

主代理等待 `answer-generator` 完成后，验证：
- `docs/interview/<时间戳>/answers.md` 文件已生成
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
   ├── knowledge_points.md   （X 个知识点，Y 个分类）
   ├── questions.md           （X 道面试题，网络搜集 Y 道，自行生成 Z 道）
   └── answers.md             （全部作答完毕，每题含标准回答 + 项目结合回答）
💡 高价值知识点：<前 3 个>
📊 题目来源分布：网络搜集 X% / 自行生成 Y%
```

---

## 异常处理

| 场景 | 处理方式 |
|------|----------|
| 项目无 README 或源码 | 提示用户当前目录可能不是项目根目录 |
| `knowledge-extractor` 提取知识点过少或质量差 | 要求其补充，给出具体的补充方向（如：多关注 Agent 架构、工具调用细节等） |
| `question-generator` 网络搜集题目过少 | 检查是否搜索词覆盖不足，要求增加搜索或提高自行生成题目质量 |
| `question-generator` 某知识点题目不足 3 道 | 要求其对指定知识点补充题目 |
| `answer-generator` 遗漏题目 | 指出遗漏的题号，要求补充 |
| `answer-generator` 项目结合回答缺乏项目细节 | 要求其回顾项目代码，补充具体的文件引用和设计决策说明 |
| 子代理执行超时或出错 | 展示错误信息，询问用户重试或跳过当前阶段 |

---

## 示例交互

1. 用户输入：`/interview`
2. 主代理检查前置条件，创建 `docs/interview/2026-05-01-143000/`
3. 主代理调用 `knowledge-extractor`，探索项目提取知识点
4. 主代理调用 `question-generator`，搜集网络题目并补充生成
5. 主代理调用 `answer-generator`，生成标准答案和项目结合答案
6. 主代理向用户报告结果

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
Step 3: question-generator
    │  读取知识点，WebSearch 搜集题目 + 自行生成补充
    ▼
docs/interview/<timestamp>/questions.md
    │
    ▼
Step 4: answer-generator
    │  读取题目，结合项目代码，生成双版本答案
    ▼
docs/interview/<timestamp>/answers.md
```
