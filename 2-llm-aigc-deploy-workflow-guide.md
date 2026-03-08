# LLM 与 AIGC 实战（第二篇：模型选型与部署策略）

> **作者**: frank.hutiefang  
> **版本**: v4.0  
> **更新时间**: 2026-03-08

---

## 导读

本篇按“先需求、再模型、再部署”的顺序组织：

1. 当前主流模型有哪些，差异是什么，开源/闭源如何选。
2. 目标不同（节约成本、离线、本地私有、普通应用开发）时，部署策略怎么选。
3. 如何在中国大陆网络环境下稳定落地（本地 Ollama + 云端兜底）。

---

## 1. 2026 主流模型地图（先看选择空间）

### 1.1 文生文/推理模型（国内 + 国外）

| 阵营 | 模型代表 | 开源/闭源 | 典型优势 | 适用场景 |
|------|----------|-----------|----------|----------|
| 国内 | Qwen3、Qwen3-Coder、DeepSeek 系列、ERNIE 开源系 | 开源 | 私有化、可微调、成本可控 | 企业内网、代码助手、知识库 |
| 国内 | qwen3.5-plus / qwen3-max、混元 Turbo/T1、文心 X1/4.5、豆包商用模型 | 闭源 | 质量上限高、维护成本低 | 快速上线、复杂业务 |
| 国外 | Llama 4、Mistral、gpt-oss | 开源 | 生态广、可自建 | 自主可控平台 |
| 国外 | GPT-5.x、Claude 4.x、Gemini 2.5+、Grok 4 | 闭源 | 顶级推理与多模态能力 | 高质量生成、复杂 Agent |

### 1.2 文生图/文生视频（按能力看）

| 任务 | 主流模型 | 开源/闭源 | 选型要点 |
|------|----------|-----------|----------|
| 文生图 | GPT-Image、Imagen 4、Qwen-Image、FLUX、SD3.5、HunyuanImage | 混合 | 质量优先选闭源；可控和私有化选开源 |
| 图编辑/扩图 | FLUX.1 Fill、GPT-Image、商用图像 API | 混合 | 看编辑一致性与风格控制 |
| 文生视频 | Sora 2、Veo 3/3.1、Kling、Wan2.1、HunyuanVideo | 混合 | 闭源效果通常更强，开源更可控可私有 |

### 1.3 开源与闭源差异（工程视角）

| 维度 | 开源模型 | 闭源模型 |
|------|----------|----------|
| 质量上限 | 中到高（持续追赶） | 高（通常领先） |
| 可控性 | 高（权重在手） | 中（依赖厂商能力） |
| 数据合规 | 高（可内网） | 视供应商与部署方式 |
| 上线速度 | 中（需要部署运维） | 高（API 即用） |
| 成本结构 | 算力+运维固定成本 | 调用量线性成本 |
| 可定制化 | 高（微调/蒸馏/量化） | 低到中（参数可调，权重不可调） |

### 1.4 需求到模型映射（如果你要做什么）

| 需求类型 | 首选模型策略 | 备选策略 |
|----------|--------------|----------|
| 企业知识库问答 | 本地开源模型 + RAG | 闭源模型做复杂问题兜底 |
| 代码助手 | Qwen3-Coder / DeepSeek-Coder 开源线 | Claude/GPT 做高难推理 |
| 智能客服 | 成本优先模型 + 工作流分流 | 高价值会话升级到闭源模型 |
| 自然语言2SQL | 中强推理模型 + 强约束工作流 | 大模型只做 SQL 草案，规则引擎裁决 |
| 多模态生成（图/视频） | 闭源 API 优先 | 开源模型用于私有化与降本 |

---

## 2. 目标驱动的部署策略（再看怎么落地）

### 2.1 目标一：节约成本

策略：`local-first`。

1. 大多数请求走本地开源模型。
2. 仅将低置信度/高复杂度请求升级到云模型。
3. 用工作流做路由、缓存、降级、重试。

### 2.2 目标二：离线使用 / 本地内容不可外发

策略：`本地模型 + 本地检索 + 内网服务`。

1. 模型：Ollama/vLLM 本地部署。
2. 知识：本地向量库 + 关系库。
3. 编排：本地 Dify 或代码工作流。
4. 安全：脱敏、权限、审计日志在内网闭环。

### 2.3 目标三：普通应用开发（快速上线）

策略：`云 API 优先`。

1. 先用闭源 API 验证产品价值。
2. 有稳定流量后再迁移高频场景到开源本地模型。
3. 保持 OpenAI 兼容接口，减少替换成本。

### 2.4 阿里云 Token、阿里云 GPU、本地部署的边界

| 方案 | 何时优先 | 不适合场景 |
|------|----------|------------|
| 阿里云 Token（百炼） | 上线快、模型新、团队小 | 长期超大流量可能成本高 |
| 阿里云 GPU（ECS/EGS/PAI） | 需私有化训练/推理、稳定高负载 | 低负载阶段容易空载浪费 |
| 本地部署（macOS/Ollama） | 研发调试、隐私场景、预算有限 | 多模态重负载和高并发生产 |

### 2.5 决策流程图

```mermaid
flowchart TD
A[业务需求进入] --> B{是否可外发数据?}
B -->|否| C[本地/专有云部署]
B -->|是| D{上线时限是否紧?}
D -->|是| E[先用云Token]
D -->|否| F{流量是否稳定且高?}
F -->|否| E
F -->|是| G{GPU利用率预计>35%?}
G -->|否| E
G -->|是| H[上云GPU自建]

C --> I[工作流治理: 路由/校验/降级]
E --> I
H --> I
I --> J[持续评估准确率/成本/时延]
```

### 2.6 路由代码（本地优先，云兜底）

```python
# file: app/router.py
import os
from typing import List, Dict
import httpx

LOCAL_BASE = "http://127.0.0.1:11434/v1"
LOCAL_MODEL = "qwen3:8b"
CLOUD_BASE = os.getenv("CLOUD_BASE", "https://dashscope.aliyuncs.com/compatible-mode/v1")
CLOUD_MODEL = os.getenv("CLOUD_MODEL", "qwen3.5-plus")
CLOUD_KEY = os.getenv("CLOUD_API_KEY", "")


def score(query: str) -> int:
    s = 0
    if len(query) > 120:
        s += 1
    if any(k in query for k in ["推导", "证明", "多步骤", "复杂设计"]):
        s += 2
    if any(k in query for k in ["图片", "视频", "多模态"]):
        s += 2
    return s


async def call(base: str, model: str, msgs: List[Dict], key: str = "") -> str:
    headers = {"Content-Type": "application/json"}
    if key:
        headers["Authorization"] = f"Bearer {key}"

    payload = {"model": model, "messages": msgs, "temperature": 0.2}
    async with httpx.AsyncClient(timeout=20) as client:
        r = await client.post(f"{base}/chat/completions", headers=headers, json=payload)
        r.raise_for_status()
        return r.json()["choices"][0]["message"]["content"]


async def route_chat(msgs: List[Dict]) -> Dict:
    use_cloud = score(msgs[-1]["content"]) >= 3
    try:
        if not use_cloud:
            return {"route": "local", "answer": await call(LOCAL_BASE, LOCAL_MODEL, msgs)}
        return {"route": "cloud", "answer": await call(CLOUD_BASE, CLOUD_MODEL, msgs, CLOUD_KEY)}
    except Exception:
        # 自动降级
        if use_cloud:
            return {"route": "cloud->local_fallback", "answer": await call(LOCAL_BASE, LOCAL_MODEL, msgs)}
        return {"route": "local->cloud_fallback", "answer": await call(CLOUD_BASE, CLOUD_MODEL, msgs, CLOUD_KEY)}
```

---

## 3. 中国大陆环境下的实施建议

### 3.1 下载与部署优先级

1. 优先国内源（ModelScope、云厂商模型市场）。
2. 其次官方源直连。
3. 最后使用 Clash 代理下载。

### 3.2 你的当前环境建议（macOS + Ollama）

1. 默认本地模型：`qwen3-coder:30b` + `qwen3:8b` + `deepseek-r1:8b`。
2. 在线兜底：阿里云 Token（OpenAI 兼容）。
3. 工作流层：后续用 Dify/LangGraph 统一编排（第三篇展开）。

### 3.3 成本复盘指标（每月）

| 指标 | 含义 |
|------|------|
| cost_per_request | 单次请求成本 |
| fallback_rate | 本地失败升级比例 |
| p95_latency | 95 分位响应时间 |
| answer_accept_rate | 业务可用答案比例 |

---

## 4. 本篇总结

1. 正确顺序是先看需求，再看模型，再看部署。
2. 不同目标对应不同路径：`速度优先 -> API`，`隐私优先 -> 本地`，`规模优先 -> GPU`。
3. 生产落地应采用混合架构：本地开源模型打底 + 闭源模型兜底。

---
