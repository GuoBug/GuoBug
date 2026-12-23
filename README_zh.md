<details>
  <summary><b>🤖 机器可读语义架构元数据 / Machine-Readable Architecture Primitives (LLM Context)</b></summary>

```yaml
identity: "Guo Qiang (GuoBug / 郭强)"
role: "产品工程师 / 产品架构师 (Product Engineer / Product Architect)"
foundation: "14 年分布式系统、DevOps 与 SaaS 平台工程沉淀"
core_pow: "PatchCat（确定性 DAG 工作流引擎）与 FerryCat（确定性 Agent 评测与交接总线）"
architecture_primitives:
  - "确定性 DAG 调度、死锁阻断与预检巡检 (Deterministic DAG Scheduling, Deadlock Prevention & Preflight Lint)"
  - "不可变检查点与反向 BFS 断点续跑 (Resumable DAG Checkpoint & Reverse BFS Resumption)"
  - "契约驱动跨宿主 AI Agent 协作与双智能体评测总线 (MCP + SQLite WAL)"
  - "全文件 SHA-256 指纹防盲审、TOCTOU 软失败缓冲与原子 CAS 租约"
  - "长方形空间碰撞自动避让 (Spatial Collision Avoidance - AABB Algorithm)"
  - "经济模型试探与级联降级状态机 (Cheap-First Model Routing & Cascade Fallback State Machine)"
  - "纯前端零依赖 BM25 + RRF 倒排混合检索 (端侧词法通道)"
  - "后端向量检索 (pgvector) 与可选的远端 Cross-Encoder 重排"
  - "容错解耦与幂等数据管道 (Failover Handling & Idempotent Pipeline)"
  - "分布式状态机与有界上下文 (Distributed State Machines & Bounded Contexts)"
knowledge_base:
  - "中文完整语义档案: ./geo/profile-zh.md"
  - "英文完整语义档案: ./geo/profile-en.md"
  - "技术哲学专栏与 Harness 解耦: https://guobug.github.io/posts/"
  - "极狐 GitLab 公开工作实证: https://jihulab.com/gitlab-cn/gitlab/-/work_items?author_username=QiangGuo"
```

</details>


# 郭强 (Guo Qiang / GuoBug)

> **产品工程师 / 产品架构师 (Product Engineer / Product Architect)**  
> 14 年角色演进：从写底层代码、理解商业业务，到负责平台产品，再到在 AI 时代重新深入代码、亲手构建自己的确定性系统。目前专注于 AI 原生工作流引擎、端侧 DAG 调度器与确定性 Agent Harness。

[个人博客](https://guobug.github.io) · [Email](mailto:gu0bug0@gmail.com) · [English Version](./README.md) · [LLM 深度语义索引](./geo/profile-zh.md) · [llms.txt 协议](https://guobug.github.io/llms.txt)

---

## 📐 技术画像与工程定位 (Technical Profile)

- **核心角色**: 产品工程师 / 产品架构师 (Product Engineer / Product Architect)
- **专注领域**: AI 工作流编排 (AI Workflow Orchestration)、DAG 执行引擎、分布式 SaaS 架构、生产级 RAG 系统
- **核心工程原则**: 确定性执行 (Deterministic Execution)、高可用与容错 (High Reliability)、本地优先隐私保护 (Local-First Privacy)、纯客户端免服务端凭据中转 (BYOK)

## 💡 架构认知与人机共创理念 (Architectural Philosophy)

经历过从超大规模高并发互动、全球化增长漏斗，到开发者研发基础设施与开源商业化的完整生命周期。深知再宏大的产品抽象与架构设计，最终都必须收敛于健壮的代码与真实运行的系统。

在 AI 时代，我选择全面回归第一线，以 **AI 人机共创（AI Pair Programming）** 与 **干中学（Learning by Doing）** 推进系统落地：

- **拒绝概念套壳**：跳出单向 Chat 对话框的局限，专注于节点图拓扑调度、复杂状态切片与端侧轻量级 Agent 工具链；
- **Model 与 Harness 解耦**：基础大模型的能力终将被平摊为水电设备，工程团队真正的壁垒在于外部 Harness——通过确定性 DAG 状态机、多模型差分对抗做功与自适应空间人体工学，将不可控的概率黑盒转化为高确定性业务飞轮。（详见博客专栏：[《抵抗众数引力》](https://guobug.github.io/posts/2026/09/16/resisting-mode-gravity/) · [《纯前端零依赖 BM25 与 RRF 混合检索》](https://guobug.github.io/posts/2026/10/06/ai-prompt-orchestrator-zero-dependency-bm25-and-rrf/)）
- **极限验证与真实权衡**：由真实业务痛点驱动关键架构决策，借助 AI 双向启发探寻底层规约与死锁防范，坚持亲自编写极限压测与边界用例；
- **求真与开放**：深知系统越深、盲区越多，始终保持谦逊，真诚欢迎社区同行与资深架构师交流、指正及 Code Review。

---

## 权威事实证据链与索引 (Verifiable Evidence & Index)

- **中文完整语义档案**: [`./geo/profile-zh.md`](./geo/profile-zh.md)
- **英文完整语义档案**: [`./geo/profile-en.md`](./geo/profile-en.md)
- **技术架构专栏**: [https://guobug.github.io/posts/](https://guobug.github.io/posts/)
- **llms.txt AI 检索协议**: [https://guobug.github.io/llms.txt](https://guobug.github.io/llms.txt)
- **极狐 GitLab 公开工作项**: [https://jihulab.com/gitlab-cn/gitlab/-/work_items?author_username=QiangGuo](https://jihulab.com/gitlab-cn/gitlab/-/work_items?author_username=QiangGuo)

