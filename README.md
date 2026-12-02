# Easy Data × AI

> 我的「Easy Data × AI」课程学习笔记仓库
>
> 课程：[datawhalechina/easy-data-x-ai](https://github.com/datawhalechina/easy-data-x-ai) · [在线阅读](https://datawhalechina.github.io/easy-data-x-ai/)
> 主办：Datawhale 开源社区 · 课程协议：CC BY-NC-SA 4.0

这个仓库只放我自己的学习产出：每个 Task 一篇笔记，包含知识点重述、我的理解、踩坑记录和自检清单。**不复制教程原文**，引用处均标注出处。

---

## 学习进度

| 任务 | 范围 | 状态 | 笔记 |
| --- | --- | --- | --- |
| Task01 | 环境准备与课前导读（F0 / F1 / F2） | ✅ 已完成 | [Task01-环境准备与课前导读](notes/Task01-环境准备与课前导读.md) |
| Task02 | 场景识别与 API 工程化（P1 + D1） | ✅ 已完成 | [Task02-场景识别与API工程化](notes/Task02-场景识别与API工程化.md) · [思维导图](notes/Task02-思维导图.md) |
| Task03 | Agentic RAG 与 AI 应用数据层（P2 + D2） | ✅ 已完成 | [Task03-AgenticRAG与数据层](notes/Task03-AgenticRAG与数据层.md) |
| Task04 | AI Native 数据层实战 + SQL × AI（D2 实战 + I3） | ✅ 已完成 | [Task04-AI原生数据层与AIFunctions](notes/Task04-AI原生数据层与AIFunctions.md) |
| Task05 | 记忆系统设计 + File SQL for AI Agent（P3 + I4） | ✅ 已完成 | [Task05-记忆系统与FileSQL](notes/Task05-记忆系统与FileSQL.md) |
| Task06 | Agentic RAG 实战 + AI 列（D3 + I5） | ✅ 已完成 | [Task06-AgenticRAG实战与AI列](notes/Task06-AgenticRAG实战与AI列.md) · [思维导图](notes/Task06-思维导图.md) · [AI 提效 SOP 与习题](notes/Task06-AI提效SOP与习题.md) |

> 后续 Task 按群公告节奏补充。

---

## 目录结构

```text
Easy-Data-x-AI/
├── README.md                              # 本文件：仓库说明与进度
└── notes/
    ├── Task01-环境准备与课前导读.md          # 环境准备 + F0/F1/F2 学习笔记
    ├── Task02-场景识别与API工程化.md         # P1 场景识别 + D1 API 工程化（含分节心得 / 结构速览）
    ├── Task02-思维导图.md                    # Task02 复盘思维导图（Mermaid + 纯文本）
    ├── Task03-AgenticRAG与数据层.md          # P2 Agentic RAG + D2 数据层
    ├── Task04-AI原生数据层与AIFunctions.md   # D2 数据层实战 + I3 SQL × AI
    ├── Task05-记忆系统与FileSQL.md           # P3 Agent 记忆系统 + I4 File SQL
    ├── Task06-AgenticRAG实战与AI列.md        # D3 Agentic RAG 实战 + I5 AI 列（含分节心得 / 结构速览）
    ├── Task06-思维导图.md                    # Task06 主线全流程思维导图（Mermaid + 纯文本）
    ├── Task06-AI提效SOP与习题.md             # 道法术器分层 SOP + 20 道习题 + 9 道实操题
    └── Task06-飞书打卡答案.md                # Task06 Normal 模式飞书打卡 10 项填写稿
```

---

## Task01 一句话结论

这门课反复讲的是同一件事：**AI 产品的上限由数据决定，模型只是放大器**。

- F0（OpenClaw）示范：Agent「越用越好用」不是因为模型变强，而是因为每次交互的经验被写回了 workspace 里的 md 数据。
- F1 给出公式：`AI 产品能力上限 = 数据质量 × 模型能力`，幻觉/知识截止/个性化盲区是同一个根因——缺数据。
- F2 扩展为：`Agent 能力上限 = 模型能力 × 数据质量 + 流程编排`，RAG / MCP / Skill / Memory 本质都是「什么数据、在什么时机进入上下文」。

---

## Task02 一句话结论

做 Agent 之前先问一句「数据在哪」，**Tool Use 是模型从「只能说」变成「能做事」的分界线**。

- P1 给了判断尺子：数据可得性（最重要）、任务可定义性、流程编排（先 Workflow 再 Agent）。90% 的 AI 功能失败不是模型不行，而是立项时没人问数据在哪。
- D1 把工程讲透：对话本质是消息列表，模型没有记忆；流式输出首 Token 延迟比总生成时间重要；Tool Use 中模型只负责声明调用，真正执行和拿数据的是你的代码。
- 道与术呼应：代码连接的是管道，数据才是水。管道再精良，没水也白搭。

---

## Task03 一句话结论

**RAG 的 R 是 Retrieval，不是 Vector**；「AI 答得不好」是症状不是诊断，绝大多数问题在数据层。

- P2 先破除误解：向量搜索只是 Retrieval 的一路，全文、过滤、图谱、API 都算 R。传统 RAG 和 Agentic RAG 的差别不是复杂度，而是有没有环（DAG vs 闭环）。
- P2 给出可操作的归因框架：数据层（检索不到 / 检索到错的）、模型层（幻觉）、业务层（合规与风格），配合四步决策树；实践中 60%~80% 的问题在数据层，真正是幻觉的只有 10%~20%。
- D2 把判断落成工程：切分四策略（固定 overlap / 语义分块 / 动态 overlap / 父子 chunk）、Embedding 选型的四个维度，以及最关键的混合搜索——向量管语义、全文管精确、关系过滤管范围。
- 对比实验说明这不是「好一点」：纯向量把 E-4013 排在 E-4012 前面，混合搜索才把正确答案顶到第一，错误码搞错就是「对和错」。

---

## Task04 一句话结论

数据层的及格线是**一条查询里同时做向量、全文、关系过滤**；SQL × AI 的边界是「越靠近数据、集合越小、输出越结构化」，越值得把模型搬进 SQL。

- D2 把「桥对面放什么」讲透了：切分四策略（固定 overlap / 语义分块 / 动态 overlap / 父子 chunk）决定数据能不能被找对，混合检索决定找得对不对；三个厨房的比喻说明真正贵的不是服务器，而是那套说不清的合并逻辑。
- d2_5 的实验很诚实：四种分块策略 Recall@3 都是 80%，说明小语料上换策略看不出差别，选型只能靠自己的 20–50 条真实 query 跑 Recall@K。
- I3 改变了 SQL 的印象：AI 函数是「长得像 SQL 函数的远程网络调用」——请求数按行数膨胀、超时导致重复推理重复计费、ROLLBACK 撤不回已发生的推理，所以要用「事务内固化输入 + 事务外调模型」。
- D2 与 I3 合起来：数据层是地基（存得对、查得准），SQL 是入口（让业务用最熟的方式调用模型），两者对齐的是同一件事——把数据放在离使用最近的地方。

---

## Task05 一句话结论

**Agent 失忆不是模型问题，是数据问题**；记忆系统真正的难点不是「存进去」，而是「忘得对」。

- P3 把记忆拆成 CoALA 四类：短期（便利贴）、语义（百科全书）、情景（日记本）、程序（操作手册），其中只有程序记忆能被 Agent 自己改写——这正好接上 P4 的 Skill。
- 读取不是按时间线翻日记，而是语义检索 + 遗忘打分：`最终排名 ≈ 语义相关度 × 遗忘分数`，遗忘分数 = 初始权重 × 时间衰减（艾宾浩斯 R(t)=e^(-λt)，1 小时只剩 44%）。
- 淘汰要有三级：降权（默认，只影响排序）→ 归档（分数 <0.3 或超 30 天未访问）→ 硬淘汰（分数 <0.1 或写入 7 天内从未被用到），硬删必须主库/向量/缓存三级联，否则留下「幽灵记忆」。
- 多 Agent 的默认答案是隔离：三层命名空间（用户 > Agent > 项目）+ 三档可见性（私有 / 组内共享 / 用户级共享），共享必须显式授权，不能靠默认放开。
- I4 的 File SQL 不是「让 SQL 读文件」这么简单，价值全在工程约束：文件是**语句级临时关系**，扩表名要在同一条语句里现算；Schema 在编译期扫描推断，用确定性换扫描成本；文件指纹 `device+inode+size+mtime_ns` 一变就必须报 `FILE_CHANGED`，因为指纹不等于快照。
- 两边其实是同一个道理：**记忆的边界是「什么该进上下文」，File SQL 的边界是「什么能进查询」**——都是先划清能力边界，再谈能力。

---

## Task06 一句话结论

**「混合检索更好」不是观点，是实验结果；而 Agentic RAG 的「Agentic」不在用大模型，在能根据中间结果改变下一步。**

- D3 同一批查询只换检索策略：纯向量在版本号（4.2.1 vs 4.1.0）、错误码（E-4012 vs E-4013）、季度（Q3 vs Q2）、函数名这四类精确查询上全部失手，混合检索全部命中；而纯语义查询两者都命中——说明混合检索是在语义之上补精确匹配，不是取舍。
- 但收益要连代价一起读：Hit@1 0.72→0.88（+16pp），代价是 P95 +10.0%、平均上下文 Token +37.3%。所以正确姿势不是默认全开，而是按查询类型路由（精确标识符多走混合，纯语义+紧延迟走向量）。
- D3 真正落地在六段链路：`analyze_query` 把精确实体从语义模型手里抢回来当过滤条件 → `build_retrieval_plan` 路由 → 权限过滤先于 RRF 融合 → `grade_evidence` 生成前过滤 → `validate_answer` 做**声明级**校验（引用必须支持结论，不只是格式合规）→ 失败最多补搜一次，否则稳定拒答。
- I5 把模型调用从「应用里的函数」升格成「数据库里的列」：用户只维护 `content`，数据库维护 `language` / `tags` / `emb`。生命周期拆成 T1（写源数据、旧值失效、登记）→ 异步执行（不属于任何事务）→ T2（验版本、同组整体发布、更新索引）。
- I5 最值得抄的设计是「同组结果整体发布」——三列全成功才一起生效，杜绝「新语言 + 旧标签 + 旧向量」这种从未存在过的数据状态；最硬的约束是版本校验——旧请求晚回不能覆盖新版本，DELETE 后迟到结果不能复活数据，未完成/失败/旧源数据的结果不能通过任何索引被搜出。
- 两篇的共同前提：**模型调用是不可靠的外部世界，数据库才是确定性的边界**。D3 管「数据怎么可靠地读进模型」，I5 管「模型结果怎么可靠地写回数据」。

---


## 本地环境（我的实际配置）

| 项 | 版本 / 状态 | 说明 |
| --- | --- | --- |
| OS | Windows | 教程对 Windows 单独给了 PowerShell 命令 |
| Python | 系统为 3.13.11，建了 3.11 虚拟环境 | 教程 CI 固定 3.11，`pyseekdb` 要求 3.11+ |
| Node | v24.16.0 | 仅文档站（VitePress）需要，跑示例代码不需要 |
| Docker | 未安装 | D2 起需要 seekdb Server 模式；Windows 不能用 Embedded |

复现命令（仓库根目录，PowerShell）：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r code/requirements-test.txt
python -m pip check
$env:PYTHONPATH = "code/D3;code"
python code/D3/d3_5_evaluate.py     # 零 Key、零数据库的自检入口
```

---

## 引用与版权

- 课程内容版权归 Datawhale 及课程作者所有，采用 [CC BY-NC-SA 4.0](http://creativecommons.org/licenses/by-nc-sa/4.0/) 协议。
- 本仓库笔记为个人学习总结，非官方材料；标注「教程原话」处引用自课程，其余为个人理解。
- 若引用有误或表述不当，欢迎提 Issue 指正。
