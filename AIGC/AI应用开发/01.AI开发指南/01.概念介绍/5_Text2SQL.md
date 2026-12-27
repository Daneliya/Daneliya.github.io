---
url: /AIGC/AI应用开发/01.AI开发指南/01.概念介绍/5_Text2SQL.md
---

# Text2SQL

> Text2SQL（又称 NL2SQL）是指**把自然语言问题自动转换为可在关系型数据库上执行的 SQL 查询**的技术。它的目标是让不懂 SQL 的人也能用日常语言查数据，同时保证生成的 SQL 能准确反映用户意图并返回预期结果。

## 一、为什么需要 Text2SQL

在传统数据分析流程中，业务人员提出一个问题，往往需要经过「提需求 → 数据开发写 SQL → 执行 → 反馈」的链路，沟通成本高、响应慢。Text2SQL 把这条链路直接交给大模型：

```text
用户提问："工程部门员工的姓名和工资是多少？"
      ↓
数据库 Schema + 用户问题 → 大模型
      ↓
SELECT name, salary FROM employees WHERE department = '工程'
      ↓
执行 SQL → 返回结果
```

它是连接**自然语言**与**结构化数据**的桥梁，典型应用包括 BI 自助问数、企业知识库问答、客服数据查询、数据库运维辅助，以及 Agent 的数据分析工具。

## 二、技术发展脉络

| 阶段 | 代表思路 | 特点 |
| --- | --- | --- |
| 规则驱动 | 人工编写语法规则与启发式模板 | 仅适用于固定、简单的场景，泛化能力差 |
| 深度学习 | Seq2SQL、SQLNet（LSTM / Transformer，Seq2Seq） | 端到端学习自然语言到 SQL 的映射，灵活性提升 |
| 预训练模型 | BERT / T5 等 PLM + 任务微调 | 把问题与 Schema 编码为统一表示，多表连接、嵌套查询更好，但跨领域仍需大量标注数据 |
| 大语言模型 | LLM + Prompt / RAG / Agent | 零样本、少样本表现优异，无需针对每个库重训，成为当前主流方案 |

## 三、核心实现流程

一个最小可运行的 Text2SQL 系统通常只有四步：

1. **提取 Schema**：读出数据库的表名、列名、类型、注释、主外键等元信息；
2. **构造 Prompt**：把 Schema、角色说明、输出约束、少量示例与用户问题组装成提示词；
3. **生成 SQL**：调用大模型，要求只输出可执行 SQL 本身；
4. **执行与反馈**：在受控权限下执行 SQL，若报错则把错误信息回灌给模型修正。

以 Python + SQLite + OpenAI 兼容接口为例，核心骨架如下：

```python
import sqlite3
from openai import OpenAI

client = OpenAI(api_key="你的 API Key", base_url="https://api.deepseek.com")

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 1. 提取 Schema
cursor.execute("SELECT sql FROM sqlite_master WHERE type='table'")
schema = "\n".join(row[0] for row in cursor.fetchall())

# 2. 构造 Prompt
question = "工程部门员工的姓名和工资是多少？"
prompt = f"""
这是一个数据库的 schema：
{schema}
根据 schema 输出一条 SQL 回答以下问题。
只输出 SQL 语句本身，不要 Markdown 格式、反引号或额外说明。
问题：{question}
"""

# 3. 生成 SQL
resp = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": prompt}],
)
sql = resp.choices[0].message.content.strip()

# 4. 执行 SQL
print(cursor.execute(sql).fetchall())
```

### Schema 提取的两种常见方式

* **`sqlite_master`**：直接拿到完整建表语句，含约束与外键，代码只需两行，适合快速原型；
* **`PRAGMA table_info(table)`**：逐表读取列名与类型后自行拼接，可定制输出格式、去掉无关字段，适合表很多、需要精简 Schema 的场景。

表结构复杂时，还可以先根据问题做**表/字段召回**（向量检索或关键词匹配），只把相关的几张表喂给模型，既省 token 又减少干扰。

## 四、Prompt 设计要点

Prompt 是 Text2SQL 准确率的关键。一个完整的提示通常包含六类要素：

1. **角色与说明**：如「你是一个 SQL 专家，请根据表结构生成查询」；
2. **数据结构（Schema）**：表名、列名、字段类型、字段含义、主外键关系，相当于翻译的「词典」；
3. **示例（Few-shot）**：若干「问题 → SQL」样例，帮助模型对齐字段命名与业务口径；
4. **输出约束**：明确「只输出 SQL，不要解释、不要代码块」，便于程序直接执行；
5. **领域知识**：对业务术语的解释（如「活跃用户」「最近」的定义）；
6. **用户问题**：本次要回答的自然语言问题。

常见优化技巧还包括：给复杂查询提前提示可能需要的 `JOIN`、`GROUP BY`；生成后做语法/权限校验；执行报错时把错误信息反馈给模型做多轮自我修正。

## 五、主要挑战与优化路径

即便使用大模型，生产环境仍会遇到三类典型问题：

* **查询意图理解偏差**：涉及多表关联、模糊时间范围或业务口径时，生成的 SQL 逻辑不正确；
* **数据幻觉**：模型捏造不存在的表名或字段名，输出看似合理却无法执行；
* **结果不稳定**：同一问题多次提问，生成的 SQL 不完全一致。

对应有三条主流优化路径：

| 路径 | 做法 | 代表工具 |
| --- | --- | --- |
| 提示工程 | 注入完整 Schema、字段注释、few-shot 示例与输出约束 | 自研 Prompt 模板 |
| 模型微调 | 用 Text2SQL 语料（如 Spider / CSpider 类数据集）微调模型，强化 SQL 语法与映射能力 | DB-GPT-Hub、LLaMA-Factory |
| RAG / Agent 增强 | 检索相关表结构与示例，或用 Agent 做任务分解、规划、工具调用与反思修正 | Vanna、DB-GPT |

其中 **RAG** 负责在生成前检索与问题最相关的 Schema 片段和历史样例；**Agent** 则把「理解问题 → 选表 → 生成 SQL → 执行 → 校验/重试 → 汇总回答」串成可规划、可反思的多步流程，准确率与可解释性都优于单次直出。

## 六、安全与工程实践

Text2SQL 让模型直连数据库，必须把安全边界放在设计前面：

* **只读账号**：给生成 SQL 的执行连接分配最小权限，禁止 `DROP`、`DELETE`、`UPDATE`、`TRUNCATE` 等写操作；
* **SQL 审计**：执行前做语法解析与白名单校验，限制可访问的表、行数上限和查询超时；
* **防止注入**：用户问题只作为文本进入 Prompt，不作为 SQL 拼接片段；示例数据用参数化占位符；
* **结果可解释**：向用户展示生成的 SQL 与涉及的表，便于人工核对；
* **评测与回归**：用固定问题集持续评估执行正确率，避免 Prompt 或模型升级导致效果回退。

## 七、小结

Text2SQL 的本质可以概括为一句话：**给模型一份「数据库说明书」（Schema）+ 一个问题 → 模型帮你写出 SQL**。代码实现不难，真正决定效果的是 Schema 质量、Prompt 设计、检索增强与执行反馈，以及贯穿始终的权限控制。

> 引用来源：[【2026最新收藏版】Text-to-SQL技术深度解析+Agent实战（知乎，慕容千语）](https://zhuanlan.zhihu.com/p/2037908943268222238)、[一文搞懂 Text2SQL：用大模型让自然语言直接查数据库（掘金，黄敬峰）](https://juejin.cn/post/7683051207535050758)\
> 本站为个人知识库，仅供学习使用，不作商业用途；版权归原作者所有，如有侵权请联系删除。
