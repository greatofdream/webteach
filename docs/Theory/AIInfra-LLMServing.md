# LLM 推理与 Serving 学习路线

本文把 LCPU Session 07《Inference & LLM Serving》涉及的材料按学习顺序整理成一条路线。目标不是重看视频，而是用文本材料建立：

```text
算账 → 技术主线 → 工程实现 → 论文细节 → 源码
```

## 阅读原则

- 先公式，后代码：否则源码里的变量名会淹没重点。
- 论文只读方法和 evaluation：很多计算都在 evaluation 里。
- 不从头读到尾：书和长文都按主题查。
- 录播只用来补现场直觉，不作为主线。

---

## 第 0 阶段：前置/扩展（可选）

### Stanford CS336: Language Modeling from Scratch

课程主页：https://cs336.stanford.edu/

课件：https://github.com/stanford-cs336/lectures

完整逐讲总结（Lecture 1—19）见 [CS336](/DeepLearning/LLM/CS336)。

CS336 是训练视角的课程，不是专门的 serving 课程。如果只补 serving 前置，优先看：

- Lecture 2：PyTorch、resource accounting（FLOPs、显存、算术强度）
- Lecture 5：GPU
- Lecture 6：Kernels
- Lecture 7—8：Parallelism
- Lecture 10：Inference（KV cache、speculative sampling、dynamic serving）
- Lecture 19：Dan Fu 嘉宾课（inference 全栈）

如果已经能算显存和带宽，可以跳过前几讲，直接看 Lecture 10。

---

## 第一阶段：建立算账能力

### 1. Transformer Inference Arithmetic — kipply

https://kipp.ly/transformer-inference-arithmetic/

先建立基本直觉：

- 权重占多少显存
- KV Cache 怎么算
- Prefill / Decode 的 FLOPs
- 内存带宽为什么是瓶颈
- batch size 如何影响吞吐
- 算术强度和 Roofline

这是最快补“推理计算”的材料。

### 2. 《深入理解 AI Infra》第 1—3 章

https://github.com/bojieli/ai-infra-book

系统化建立账本：

- 第 1 章：一次推理的显存、计算、带宽估算
- 第 2 章：模型架构如何决定资源需求
- 第 3 章：请求到达、多轮、Agent 负载

把 kipply 的零散公式变成完整账本。

### 3. How to Scale Your Model — 选读

https://jax-ml.github.io/scaling-book/

不用从头读，重点看：

- Roofline
- 算术强度
- 推理的 compute-bound / memory-bound
- TP / PP / DP / EP
- 通信量估算

这本偏 TPU/JAX，但数学通用。

---

## 第二阶段：Serving 技术主线

### 4. CMU 15-779 Lecture 15

**LLM Serving Part 1: Batching, PagedAttention, RadixAttention**

https://www.cs.cmu.edu/~zhihaoj2/15-779/slides/15-LLM-serving-part1.pdf

重点：

- Prefill / Decode
- Continuous Batching
- PagedAttention
- RadixAttention
- 前缀复用

这是最像“上课”的一讲。

### 5. CMU 15-779 Lecture 16

**LLM Serving Part 2: Speculative Decoding**

https://www.cs.cmu.edu/~zhihaoj2/15-779/slides/16-LLM-serving-part2.pdf

重点：

- 投机解码
- draft model
- 验证过程
- 接受率与加速比

课程 schedule：

https://www.cs.cmu.edu/~zhihaoj2/15-779/schedule.html

### 6. 《深入理解 AI Infra》第 8—9 章

第 8 章：推理优化

- 请求执行与资源需求
- 批处理与调度
- KV Cache 分配、复用、释放
- 压缩与卸载
- 推测解码

第 9 章：分布式推理

- PD 分离
- AF 分离
- 专家放置
- KV 分布与请求路由
- 扩缩容与故障恢复

到这里，Session 07 的核心计算基本齐了。

---

## 第三阶段：工程全链路

### 7. Inside vLLM

https://www.aleksagordic.com/blog/vllm

或 vLLM 官方博客：

https://vllm.ai/blog/anatomy-of-vllm

按这个顺序读：

```text
LLM Engine / Engine Core
→ Scheduler
→ PagedAttention
→ Continuous Batching
→ Chunked Prefill
→ Prefix Caching
→ Speculative Decoding
→ Disaggregated P/D
→ TP / PP / SP
→ 多 GPU / 多节点
→ 指标与 Roofline
```

这篇是“从请求进来到线上服务”的完整工程链路，比 Session 07 更细。

### 8. 《vLLM 与 SGLang：大模型高效推理双引擎实战》

作者：李明飞  
电子工业出版社，2026 年

放在这里读，不要一开始读。重点看：

- PagedAttention
- RadixAttention
- 调度器
- KV Cache 管理
- PD 分离
- vLLM / SGLang 的差异
- 生产部署

它适合把前面的原理落到具体框架。

---

## 第四阶段：论文精读

### 9. Orca

**Continuous Batching 的源头**

https://www.usenix.org/conference/osdi22/presentation/yu

重点看 iteration-level scheduling。

### 10. PagedAttention / vLLM

**KV Cache 分页**

https://arxiv.org/abs/2309.06180

重点看：

- KV Cache 碎片化
- block 管理
- 逻辑 block 与物理 block
- 显存浪费计算

### 11. SGLang / RadixAttention

**前缀复用**

https://arxiv.org/abs/2312.07104

重点看：

- Radix Tree
- prefix cache
- 多轮对话和 Agent 场景的收益

### 12. DistServe

**PD 分离与 goodput**

https://arxiv.org/abs/2401.09670

重点看：

- TTFT / TPOT 的相互干扰
- Prefill / Decode 资源配比
- KV 传输代价
- 什么情况下 PD 分离不划算

### 13. Splitwise

**PD 分离的硬件与资源视角**

和 DistServe 对照读。

### 14. Sarathi-Serve

**Chunked Prefill**

https://arxiv.org/abs/2403.02310

重点看：

- 长 prompt 为什么阻塞 decode
- token budget 怎么分
- 吞吐与 TPOT 的取舍

### 15. FlashAttention

如果关心算子层，再读。

https://arxiv.org/abs/2205.14135

重点：

- HBM 读写量
- IO-aware
- 为什么 attention 经常是 memory-bound

### 16. DeepSeek-V3/R1 推理系统概览

放在论文之后读，用来对照真实系统：

- PD 分离
- EP / 专家并行
- 专家负载均衡
- KV Cache 管理
- 每 token 成本

https://github.com/deepseek-ai/open-infra-index

---

## 第五阶段：源码

### 17. vLLM 源码

https://github.com/vllm-project/vllm

按这个顺序：

```text
Scheduler
→ KVCacheManager / BlockManager
→ ModelRunner
→ Worker / Executor
```

不要一上来读整个仓库，只跟一条请求的生命周期。

### 18. nano-vLLM / mini-SGLang

最后用最小实现验证理解：

- 调度器怎么选请求
- KV block 怎么分配
- prefill / decode 怎么切换
- 请求完成怎么回收

---

## 最短路线

如果时间有限，只走这 6 步：

```text
1. kipply：Transformer Inference Arithmetic
2. CMU 15-779 Lecture 15
3. 《深入理解 AI Infra》第 8 章
4. Inside vLLM
5. PagedAttention 论文 + DistServe 论文
6. vLLM Scheduler / KV Cache 源码
```

这 6 步已经能覆盖 Session 07 的大部分内容，而且比看 3 小时视频快。

---

## 扩展书单

| 书 | 适合 |
|---|---|
| Hands-On LLM Serving and Optimization | 生产部署、GPU 负载、成本优化 |
| AI Inference Engineering | 推理工程基础、指标、KV Cache、服务架构 |
| LLM Inference Engineering | NVIDIA GPU 底层、kernel、profiling、量化 |

---

## 附录：Session 07 原始材料

- 活动页：https://lcpu.dev/news/2026-infra-seminars-07/
- B 站录播：https://www.bilibili.com/video/BV1gY4d6GEwR
- 课程日历：https://infra.seminars.lcpu.dev/schedule

Session 07 的公开 PDF 讲义目前没有发布，录播只建议在卡住时按主题查。
