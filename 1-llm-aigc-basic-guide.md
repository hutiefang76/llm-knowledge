# LLM 与 AIGC 基本知识科普（含图示 + 组件对标）

比喻优先级按要求执行：**1）大数据组件 > 2）Java语言 > 3）Spring Cloud组件**。  
说明：以下是工程类比，不是严格的一一等价关系。

## 1. LLM 与 AIGC 是什么

LLM（大语言模型）本质是一个条件概率模型：给定上文，预测下一个 token。  
AIGC 是更大集合，覆盖文本、图片、音频、视频、代码生成。LLM 是 AIGC 的核心子集之一。

核心公式：

\[
P(x_t|x_{<t})
\]

## 2. 底层结构与算法（文字 + 图）

1. 输入文本先做分词（Tokenizer）和向量化（Embedding）。
2. 进入 Transformer（多头注意力 + 前馈网络 + 残差连接 + LayerNorm）。
3. 训练阶段用海量语料进行 next-token prediction（交叉熵 + 反向传播）。
4. 对齐阶段常用 SFT / RLHF / DPO，让输出更有用、可控。
5. 推理阶段按解码策略（greedy / top-k / top-p / temperature）逐 token 生成。
6. 企业系统通常增加 RAG（检索增强）与 Tool Calling（工具调用）降低幻觉。

```mermaid
flowchart TB
subgraph T[训练链路]
A[语料/日志/文档] --> B[清洗去重脱敏]
B --> C[分词与向量化]
C --> D[Transformer预训练]
D --> E[SFT/RLHF/DPO对齐]
E --> F[评测与模型发布]
end

subgraph I[在线推理链路]
U[用户问题] --> P[Prompt编排]
P --> R[RAG检索]
R --> M[LLM生成]
M --> G[安全与事实校验]
G --> O[最终回答]
end

F --> M
```

## 3. Transformer 关键名词解释（专业版 + 工程类比）

### 3.1 双层解释表

| 名词 | 专业解释 | 工程类比（恰当时才使用） | 边界说明 |
|---|---|---|---|
| Transformer | 以自注意力为核心的深层网络结构，用于建模长距离上下文依赖 | 类似 Spark/Flink 的分层计算 DAG：每层处理后继续传给下一层 | 只是“分层处理”相似，数学机制完全不同 |
| Token | 模型处理文本的离散单位，是词表中的最小索引单元 | 类似日志处理中的“切分单元”（字段/片段） | Token 不等于汉字或单词 |
| Tokenizer | 把原始文本编码成 token 序列的规则系统 | 类似 ETL 的解析器（Parser）先把原始数据结构化 | 仅在“预处理入口”层面相似 |
| Embedding | 将离散 token 映射到连续向量空间，使语义可计算 | 类似 Spark ML 把类别特征映射为数值向量 | Embedding 是可训练参数，不只是静态编码 |
| Attention（注意力） | 对上下文位置计算相关性权重，再加权聚合信息 | 类似检索/排序系统对候选内容打分后加权汇总 | 注意力是端到端可学习，不是手写打分规则 |
| Multi-Head Attention（多头注意力） | 并行多个注意力子空间，分别学习不同关系模式 | 类似 Flink 并行多个算子视角（语义/语法/主题）后再合并 | “多视角并行”相似，算子语义不同 |
| FFN（前馈网络） | 在每个位置上独立做非线性特征变换，提升表达能力 | 类似 Spark 的逐行 Map 变换（每条记录独立加工） | FFN 参数共享于各位置，不是业务 Map 函数 |
| Residual（残差连接） | 子层输出与输入相加，缓解深层训练退化 | 类似软件工程中的“保留原始链路结果再叠加增强” | 只是结构思想相近，不是容错机制 |
| LayerNorm（层归一化） | 对隐藏状态做归一化，稳定训练与推理数值范围 | 类似特征标准化步骤，避免某些维度数值主导 | LayerNorm 在网络内部逐层执行 |
| Causal Mask（因果掩码） | 强制当前位置只能看历史 token，不能看未来 token | 类似流式处理只基于已到达事件计算，不能读未来数据 | 只在“时间方向约束”上相似 |
| Context Window（上下文窗口） | 单次推理可使用的最大 token 长度 | 类似 Flink/Spark 一次任务可处理的有效窗口上限 | 超窗后通常需要截断或检索补充 |
| RAG | 检索外部知识后再生成回答，缓解模型知识过期和幻觉 | 类似“ES/Hive 查证 + 服务层生成说明” | RAG 不能替代推理能力本身 |
| Tool Calling | 模型按协议调用外部系统完成动作或取数 | 类似微服务编排里调用下游服务 API | 需要权限、幂等、审计，不能直接放开 |

### 3.2 一层 Transformer Block 做什么（专业但直观）

```mermaid
flowchart LR
X[输入向量] --> A[多头注意力: 先做上下文关联]
A --> B[残差 + LayerNorm: 稳定训练]
B --> C[FFN: 逐位置非线性加工]
C --> D[残差 + LayerNorm]
D --> Y[输出向量]
```

一句话：  
多头注意力负责“看关系”，FFN 负责“做加工”，残差和 LayerNorm 负责“保稳定”。

## 4. 一次请求如何执行（时序图）

```mermaid
sequenceDiagram
participant User as 用户
participant GW as API Gateway
participant Orchestrator as 编排层
participant RAG as 检索层
participant LLM as 模型服务
participant Tool as 外部工具

User->>GW: 提问
GW->>Orchestrator: 鉴权/路由
Orchestrator->>RAG: 检索知识
RAG-->>Orchestrator: 返回片段
Orchestrator->>LLM: 问题+上下文
LLM->>Tool: 可选工具调用
Tool-->>LLM: 返回结果
LLM-->>Orchestrator: 草稿答案
Orchestrator-->>GW: 规则过滤/格式化
GW-->>User: 最终输出
```

## 5. 按优先级的组件对标表（重点）

| LLM/AIGC环节 | 对标1：大数据组件（优先） | 对标2：Java语言 | 对标3：Spring Cloud |
|---|---|---|---|
| 数据接入 | Kafka/Flume 采集 | Producer-Consumer 模式 | Spring Cloud Stream |
| 数据清洗治理 | Spark/Flink ETL | Stream API + Optional + 校验 | Config + Gateway Filter |
| 分词/切块 | ETL 解析算子 | 编译器词法分析类比 | Gateway 预处理过滤 |
| 预训练计算 | Spark 并行计算 / YARN/K8s 调度 | 并发 + ForkJoin + NIO | 通常由任务服务编排 |
| 模型版本管理 | HDFS/Hive Metastore 版本资产 | Maven 坐标类比 | Config/Nacos 管理配置版本 |
| 在线推理服务 | 类流式计算服务端点 | Netty/HTTP 线程模型 | Gateway + LoadBalancer |
| RAG 检索 | ES/HBase/Hive 联查 | DAO/Repository 查询组装 | OpenFeign 调检索服务 |
| 工具调用（Agent） | UDF + 外部系统联动 | SPI/反射式插件调用 | OpenFeign + CircuitBreaker |
| 安全与合规 | Ranger/Atlas 权限与血缘 | AOP + Bean Validation | Gateway 限流 + Security |
| 观测与压测 | Prometheus/Grafana + 日志平台 | JFR/JVM 指标分析 | Sleuth/Zipkin + Micrometer |

## 6. 行业里有哪些工作（按工程链路）

1. 数据工程：语料采集、清洗、脱敏、质量治理。
2. 模型算法：预训练、对齐、评测、压缩量化。
3. 平台工程：分布式训练平台、推理服务平台、MLOps。
4. 检索工程：向量库、RAG召回、重排、知识更新。
5. 应用工程：Agent、Copilot、行业工作流编排。
6. 安全与治理：内容安全、越权防护、审计合规。
7. 产品与方案：AI产品经理、解决方案架构师、交付工程师。

## 7. 一句话总结

把 LLM 看成“下一词预测引擎”，把 AIGC 看成“模型 + 数据 + 检索 + 工具 + 安全”的系统工程。落地时可优先用大数据思维建设数据与计算底座，再用 Java 工程化固化逻辑，最后用 Spring Cloud 做服务化编排与治理。

## 参考资料（权威）

1. Transformer: https://arxiv.org/abs/1706.03762  
2. GPT-3: https://arxiv.org/abs/2005.14165  
3. Scaling Laws: https://arxiv.org/abs/2001.08361  
4. Chinchilla: https://arxiv.org/abs/2203.15556  
5. RLHF/InstructGPT: https://arxiv.org/abs/2203.02155  
6. DPO: https://arxiv.org/abs/2305.18290  
7. RAG: https://arxiv.org/abs/2005.11401  
8. Switch Transformer (MoE): https://arxiv.org/abs/2101.03961
