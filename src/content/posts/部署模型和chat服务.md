---
title: "[AI-homelab] 从部署 Qwen3-4B 到理解 KV Cache 与显存优化"
published: 2026-12-25
pinned: true
description: "在 Kubernetes 集群中使用 Ollama 部署 Qwen3-4B，从一次推理速度异常的排查经历出发，逐步理解向量、注意力机制与 KV Cache 的工作原理，并通过实际的对话实验和推理日志，验证前缀缓存机制与显存占用的计算方法，最终通过量化 KV Cache 解决显存不足导致的推理性能问题。"
tags: [AI-infra,nvidia,Kubernetes]
category: 容器
draft: false
---

# 获取并部署LLM
这里使用Ollama来拉取模型，在宿主机上执行此命令
```bash
ollama pull qwen3:4b-instruct
```

之后，通过[Ollama 配置文件](https://github.com/chunyiw8080/my-ai-homelab/tree/master/ollama)，可以使用 Kubernetes 拉起模型服务，此时宿主机本身就是 Kubernetes 节点，经过[为kubernetes集群配置nvidia-gpu支持](https://white-festa.net/posts/%E4%B8%BAkubernetes%E9%9B%86%E7%BE%A4%E9%85%8D%E7%BD%AEnvidia-gpu%E6%94%AF%E6%8C%81/)的操作可以直接调用GPU资源。  

Ollama 将会模型下载到 `/usr/share/ollama/.ollama/models`。部署时，需要将宿主机上的 `/usr/share/ollama/.ollama` 只读挂载到 Pod 内的 `/root/.ollama`。

# 测试对话
可以直接在命令行中使用curl命令进行一次交互
```bash
curl http://<CLUSTER-IP>:11434/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3:4b-instruct",
    "messages": [
      {
        "role": "user",
        "content": "你好，请介绍一下你自己。"
      }
    ],
    "stream": false
  }'
```

# Token输出速度很慢怎么办
在这台配备 RTX 5060 Ti 的主机上，Qwen3-4B 最初的输出速度只有 10.64～12.12 tokens/s。这种情况下可以先检查模型是否完整加载到了 GPU 上。

通过kubectl执行以下命令可以检查模型的加载情况
```bash
kubectl exec -it -n ollama ollama-0 -- ollama ps
```
得到以下结果
```
NAME                  SIZE     PROCESSOR          CONTEXT
qwen3:4b-instruct     4.2 GB   20%/80% CPU/GPU    8192
```
同时，Ollama Pod 的日志中出现了 `offloaded 32/37 layers to GPU`。意味着 37 个transformer层中只有 32 层加载到了 GPU 上，其余部分由 CPU 处理。

## 为什么只有32层加载到了GPU上？
进一步检查ollama Pod在最近一次加载模型时的日志，发现
```
projected to use 3617 MiB of device memory
vs. 4287 MiB of free device memory

cannot meet free memory target of 1024 MiB,
need to reduce device memory by 354 MiB

context size set by user to 8192 -> no change
```
从日志来看，模型预计需要 3617 MiB 显存，当时可用的显存有 4287 MiB。全部加载后只剩下 670 MiB，距离预留 1024 MiB 空闲显存的目标还差 354 MiB。为了减少显存占用，部分层留在了 CPU 上。同时，我将 Ollama Pod 的 CPU 上限设为了 2 核，这也影响混合推理的速度。

## 如何解决这一问题？
如果无法进一步降低桌面的显存占用，可以尝试量化 KV Cache。Ollama 默认使用 FP16 存储 KV Cache。在启用 Flash Attention 的情况下，可以在 manifest 中加入以下环境变量。
```yaml
env:
  - name: OLLAMA_KV_CACHE_TYPE
    value: "q8_0"
```
改用 `q8_0` 后，KV Cache 的占用从理论上的 1152 MiB 降到了 612 MiB，节省了 540 MiB，足以弥补前面 354 MiB 的缺口。这次模型成功完整加载到了 GPU 上。

# 什么是KV cache？
这就引申出一个问题，KV Cache 到底是什么？

在以往的计算机体系中，KV表示键值对，即key-value。这里的key和value都具有实际的意义，例如`age: 18`是一个有事实含义的键值对。然而在LLM的kv cache中，数据可能在概念上更接近下面的样子：
```json
{
  "token_position": 1,
  "key": [0.123, -0.456, 0.789, 0.234],
  "value": [-0.321, 0.654, 0.987, -0.123]
}
```
| 对比项 | Cloudflare KV | LLM KV Cache |
|---|---|---|
| Key | 字符串 | 数值向量 |
| Value | 字符串、JSON、二进制等 | 数值向量 |
| 查询方式 | 精确匹配 | 注意力相关性计算 |
| 数据来源 | 开发者写入 | 神经网络计算产生 |
| 存储位置 | 分布式存储系统 | 显存或系统内存 |
| 生命周期 | 持久化 | 通常随推理上下文存在 |
| 人类可读性 | 通常可以直接理解 | 很难直接理解 |

## 大语言模型中的向量到底是什么？
从我们熟悉的数学向量开始理解，在数学中，向量是一个具有方向和大小的值，向量的方向不一定非要是东南西北，也可以是一个抽象性的方向；假如有四台服务器：
| 服务器 | CPU | 内存 | 向量 |
|---|---:|---:|---|
| A | 2C | 4G | (2,4) |
| B | 4C | 8G | (4,8) |
| C | 8C | 2G | (8,2) |
| D | 1C | 8G | (1,8) |

将它们画在坐标系中：
```
    内存
      ↑
   8G |  D●       B●
      |          /
   6G |         /
      |        /
   4G |     A●
      |     /
   2G |   /                  C●
      | /
    0 +--------------------------→ CPU
      0   1  2     4           8
```
从这里可以发现，向量A和向量B的方向是相同的，因为两台服务器的配置大小不同，但是它们的 CPU 和内存比例完全相同。  
所以在这个人为定义的坐标系中，可以定义：
- 向量的方向可以反映服务器的资源配比。
- 向量的大小可以反映资源规模。
- 向量之间的夹角可以反映资源配比的相似程度。

假设我们要用向量描述一个单词，可以做如下定义
| 维度 | 表示的特征 |
|---|---|
| X | 与动物的相关性 |
| Y | 与计算机技术的相关性 |
| Z | 与食物的相关性 |

再给几个词进行人为打分：
| 单词 | 动物 | 计算机技术 | 食物 |
|---|---:|---:|---:|
| 猫 | 0.98 | 0.01 | 0.02 |
| 狗 | 0.95 | 0.02 | 0.03 |
| Kubernetes | 0.01 | 0.99 | 0.00 |
| Docker | 0.01 | 0.96 | 0.01 |
| 苹果（水果） | 0.01 | 0.02 | 0.98 |

那么猫和狗就可以被表示为：
```
cat = [0.98, 0.01, 0.02]
dog = [0.95, 0.02, 0.03]
```
Kubernetes 和 Docker 可以表示为：
```
kubernetes = [0.01, 0.99, 0.00]
docker     = [0.01, 0.96, 0.01]
```

这就是使用向量描述语义的一种直观方式。在这个例子中，三个维度都是我们人为指定的，但是在真实的大模型中的特征空间，是神经网络通过大量训练数据自行学习得到的。  

例如Qwen3 4B，其隐藏层维度为 2560，一个 Token 的隐藏状态可能类似：
```
[
     0.01235,
    -0.73824,
     0.23581,
    -0.01923,
     0.87523,
     ...
     # 一共 2560 个数值
]
```
输入时，每个 Token 先被映射成一个 2560 维的 embedding 向量；经过 Transformer 各层处理后，每一层输出的隐藏状态同样是 2560 维，但它是上下文相关的——同一个 Token 在不同句子里，对应的隐藏状态向量并不相同。  
即使是训练这个模型的工程师，通常也无法直接说出某一个维度对应什么语义。这是因为从训练得到的表示是分布式、叠加的：一个语义特征往往分散在多个维度上，而同一个维度也可能参与编码多个不相关的概念。单个维度本身通常不构成一个可解释的特征。  
但是这些向量之间的距离、夹角、投影以及经过特定矩阵变换后的结果，能够参与有意义的语义计算。这就是所谓的分布式表示（Distributed Representation）。

## 向量点积
这里又涉及到注意力机制，在Transformer 的注意力机制里，每个 token 的隐藏状态会线性投影成 Query、Key、Value
```
score(i,j) = (q_i · k_j) / sqrt(d_k)
```
- `q_i · k_j` 就是点积，衡量第 i 个 token 的 Query 和第 j 个 token 的 Key 有多“匹配”；
- 除以 `sqrt(d_k)` 是防止高维点积数值过大，导致 softmax 饱和；
- 然后 `softmax` 得到注意力权重，再对 Value 加权求和。

因此，在大模型中，点积最核心的用途是给注意力打分：计算当前 token 的 Query 和历史 token 的 Key 有多匹配。  
举个例子：
- 问：小明住在北京，小红住在上海，小明住在哪里？
- 可以抽象为：K北京=[0.9,0.1]，K上海=[0.1,0.9]，Q查询=[0.95,0.05]
- Q · K北京 = 0.95×0.9 + 0.05×0.1 = 0.855 + 0.005 = 0.86
- Q · K上海 = 0.95×0.1 + 0.05×0.9 = 0.095 + 0.045 = 0.14
- 北京分数远大于上海，经过 softmax 后，北京位置的注意力权重会明显更高。
- 核心逻辑：点积大 → 注意力分数高 → 权重高

整个过程中，模型不需要知道 X 轴叫做什么，Y 轴叫做什么。它在训练过程中学会了怎样产生 Q、K、V，让这些向量之间的数学关系有助于预测下一个 Token。

## 为何需要KV cache？
假设模型已经处理了 100 个 Token，现在需要继续生成下一个 Token，由于因果注意力机制的存在，前面 100 个 Token 的 Key 和 Value 不会因为后续 Token 的加入而发生变化。因此，完全可以将这些计算结果保存下来，在下一次推理时直接复用。  
每次生成时，模型只需要计算当前 Token 的 Query、Key 和 Value，使用当前的 Query 与已有的 Key 进行注意力计算，并将新的 Key 和 Value 追加到缓存中，而历史 Token 的 Query 在后续生成过程中不再需要，因此没有必要缓存。  
这就是 KV Cache，本质上是一种空间换时间的优化手段。

举个例子：
1. 使用 `qwen3:4b-instruct` 模型，先问了一个问题：“在kubernetes中，deployment工作负载通常用来运行哪种应用？”
```
2026-12-25T20:31:07.282222525+08:00 slot       select: id  0 | task -1 |  - skipping, slot is empty
2026-12-25T20:31:07.282224107+08:00 slot       select: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
2026-12-25T20:31:07.282259146+08:00 srv   find_better:  - looking for better prompt, base f_keep = -1.000, f_sim = 0.000
2026-12-25T20:31:07.282266765+08:00 srv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 8192 tokens, 8589934592 est)
2026-12-25T20:31:07.282363375+08:00 slot   operator(): id  0 | task 0 | new prompt, n_ctx_slot = 8192, n_keep = 4, task.n_tokens = 22
2026-12-25T20:31:07.282364952+08:00 slot   operator(): id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
2026-12-25T20:31:11.730735926+08:00 slot print_timing: id  0 | task 0 | prompt eval time =      64.58 ms /    22 tokens (    2.94 ms per token,   340.67 tokens per second)
2026-12-25T20:31:11.730753308+08:00 slot print_timing: id  0 | task 0 |        eval time =    4383.74 ms /   483 tokens (    9.09 ms per token,   109.95 tokens per second)
2026-12-25T20:31:11.730755605+08:00 slot print_timing: id  0 | task 0 |       total time =    4448.32 ms /   505 tokens
2026-12-25T20:31:11.730758889+08:00 slot      release: id  0 | task 0 | stop processing: n_tokens = 504, truncated = 0
```
2. 在同一会话中追问：“在kubernetes中，daemonset工作负载通常用来运行哪种应用？”
```
2026-12-25T20:31:11.737397737+08:00 slot       select: id  0 | task -1 |  - checking sim = 0.953 (504/529) > 0.100
2026-12-25T20:31:11.737408942+08:00 slot       select: id  0 | task -1 | selected slot by LCP similarity, f_sim_best = 0.953 (> 0.100 thold), f_keep = 1.000
2026-12-25T20:31:11.737410893+08:00 srv   find_better:  - looking for better prompt, base f_keep = 1.000, f_sim = 0.953
2026-12-25T20:31:11.737492264+08:00 slot   operator(): id  0 | task 484 | new prompt, n_ctx_slot = 8192, n_keep = 4, task.n_tokens = 529
2026-12-25T20:31:11.737499682+08:00 slot   operator(): id  0 | task 484 | cached n_tokens = 504, memory_seq_rm [504, end)
2026-12-25T20:31:16.828097916+08:00 slot print_timing: id  0 | task 484 | prompt eval time =      75.77 ms /    25 tokens (    3.03 ms per token,   329.93 tokens per second)
2026-12-25T20:31:16.828142642+08:00 slot print_timing: id  0 | task 484 |        eval time =    5014.73 ms /   509 tokens (    9.87 ms per token,   101.30 tokens per second)
2026-12-25T20:31:16.828170161+08:00 slot print_timing: id  0 | task 484 |       total time =    5090.51 ms /   534 tokens
2026-12-25T20:31:16.828175544+08:00 slot      release: id  0 | task 484 | stop processing: n_tokens = 1037, truncated = 0
```
3. 在不同会话中，询问：“在kubernetes中，如果我想在每个节点上执行一些任务，并在任务完成后，pod自动销毁，应该用什么类型的工作负载？”
```
2026-12-25T20:31:16.831536898+08:00 slot       select: id  0 | task -1 |  - checking sim = 0.216 (8/37) > 0.100
2026-12-25T20:31:16.831546649+08:00 slot       select: id  0 | task -1 | selected slot by LCP similarity, f_sim_best = 0.216 (> 0.100 thold), f_keep = 0.008
2026-12-25T20:31:16.872139507+08:00 srv   find_better:  - looking for better prompt, base f_keep = 0.008, f_sim = 0.216
2026-12-25T20:31:16.872141706+08:00 srv   find_better:    - prompt with length    1037, lcp =       8, f_keep = 0.008, f_sim = 0.216
2026-12-25T20:31:16.872143679+08:00 srv        update:  - cache state: 1 prompts, 77.484 MiB (limits: 8192.000 MiB, 8192 tokens, 109637 est)
2026-12-25T20:31:16.872171365+08:00 slot   operator(): id  0 | task 994 | new prompt, n_ctx_slot = 8192, n_keep = 4, task.n_tokens = 37
2026-12-25T20:31:16.872172606+08:00 slot   operator(): id  0 | task 994 | cached n_tokens = 8, memory_seq_rm [8, end)
2026-12-25T20:31:27.901619500+08:00 slot print_timing: id  0 | task 994 | prompt eval time =      18.85 ms /    29 tokens (    0.65 ms per token,  1538.54 tokens per second)
2026-12-25T20:31:27.901640446+08:00 slot print_timing: id  0 | task 994 |        eval time =   11010.55 ms /  1084 tokens (   10.17 ms per token,    98.36 tokens per second)
2026-12-25T20:31:27.901644218+08:00 slot print_timing: id  0 | task 994 |       total time =   11029.40 ms /  1113 tokens
2026-12-25T20:31:27.901650787+08:00 slot      release: id  0 | task 994 | stop processing: n_tokens = 1120, truncated = 0
```
4. 新建会话，询问完全不相关的内容：“奈须蘑菇是谁？有什么代表作品？”
```
2026-12-25T20:31:27.904465756+08:00 slot       select: id  0 | task -1 |  - checking sim = 0.176 (3/17) > 0.100
2026-12-25T20:31:27.904486737+08:00 slot       select: id  0 | task -1 | selected slot by LCP similarity, f_sim_best = 0.176 (> 0.100 thold), f_keep = 0.003
2026-12-25T20:31:27.929507295+08:00 srv   find_better:  - looking for better prompt, base f_keep = 0.003, f_sim = 0.176
2026-12-25T20:31:27.929509926+08:00 srv   find_better:    - prompt with length    1037, lcp =       3, f_keep = 0.003, f_sim = 0.176
2026-12-25T20:31:27.929511495+08:00 srv   find_better:    - prompt with length    1120, lcp =       3, f_keep = 0.003, f_sim = 0.176
2026-12-25T20:31:27.929513859+08:00 srv        update:  - cache state: 2 prompts, 161.169 MiB (limits: 8192.000 MiB, 8192 tokens, 109637 est)
2026-12-25T20:31:27.929545087+08:00 slot   operator(): id  0 | task 2079 | new prompt, n_ctx_slot = 8192, n_keep = 4, task.n_tokens = 17
2026-12-25T20:31:27.929564918+08:00 slot   operator(): id  0 | task 2079 | cached n_tokens = 3, memory_seq_rm [3, end)
2026-12-25T20:31:31.395760444+08:00 slot print_timing: id  0 | task 2079 | prompt eval time =      11.15 ms /    14 tokens (    0.80 ms per token,  1255.38 tokens per second)
2026-12-25T20:31:31.395783862+08:00 slot print_timing: id  0 | task 2079 |        eval time =    3455.00 ms /   389 tokens (    8.90 ms per token,   112.30 tokens per second)
2026-12-25T20:31:31.395788266+08:00 slot print_timing: id  0 | task 2079 |       total time =    3466.15 ms /   403 tokens
2026-12-25T20:31:31.395795039+08:00 slot      release: id  0 | task 2079 | stop processing: n_tokens = 405, truncated = 0
```
5. 实验结果

| 指标 | 第一次 | 第二次 | 第三次 | 第四次 |
|---|---:|---:|---:|---:|
| 提问内容 | Deployment | DaemonSet | 每节点执行任务 | 人物及作品 |
| 会话 | A | A | B | C |
| 输入 Token | 22 | 529 | 37 | 17 |
| **缓存命中** | **0** | **504** | **8** | **3** |
| 实际处理的输入 Token | 22 | 25 | 29 | 14 |
| **缓存命中率** | **0%** | **95.27%** | **21.62%** | **17.65%** |
| Prefill 耗时 | 64.58 ms | 75.77 ms | 18.85 ms | 11.15 ms |
| Decode 耗时 | 4383.74 ms | 5014.73 ms | 11010.55 ms | 3455.00 ms |
| 输出 Token | 483 | 509 | 1084 | 389 |
| 生成速度 | 109.95 tokens/s | 101.30 tokens/s | 98.36 tokens/s | 112.30 tokens/s |
| 日志总耗时 | 4448.32 ms | 5090.51 ms | 11029.40 ms | 3466.15 ms |

6. 结合这几次实验，可以观察到两个现象。
- 多轮对话可以复用历史上下文。第二次提问复用了上一轮保留的全部 504 个 Token。
- 不同会话也可能复用 KV Cache。日志中的 LCP 指最长公共前缀。第三次提问与之前的请求有 8 个相同的起始 Token，第四次只有 3 个。这种跨请求复用相同 Token 前缀的机制叫作前缀缓存（Prefix Caching）。

7. 为什么第二次提问的缓存命中率高达 95.27%，总耗时却和第一次差不多？

第二次提问的输入有 529 个 Token，约为第一次的 24 倍。其中 504 个 Token 复用了上一轮的缓存，Prefill 阶段只需处理剩下的 25 个 Token，和第一次的 22 个很接近。

再看第二次请求的耗时。处理输入（Prefill）只用了 75.77 ms，逐个生成 509 个输出 Token（Decode）却用了 5014.73 ms，占日志总耗时的 98.51%。前缀缓存省去了重复处理历史输入的工作，这次回答仍然需要逐个 Token 生成。

# 如何计算KV cache所需的显存
说完基础概念，让我们回到正题。  
对于Qwen3 这类 Transformer 模型，计算公式为：
$$
\boxed{KV_{cache}=2\times L\times H_{kv}\times D_{head}\times S\times B\times P}
$$
参数：
| 参数 | 含义 | 当前模型取值 |
|---|---|---:|
| 2 | Key 和 Value 两份缓存 | 2 |
| $L$ | Transformer 层数 | 36<sup>[1](#note-layers)</sup> |
| $H_{kv}$ | KV Attention Head 数量 | 8 |
| $D_{head}$ | 每个 Head 的维度 | 128 |
| $S$ | 上下文长度 | 8192 |
| $B$ | 并发数 | 1 |
| $P$ | 每个元素占用的字节数，FP16 为 2 | 2 |

可以在 Ollama Pod 中使用以下命令查看模型参数。
```bash
kubectl exec -it -n ollama ollama-0 -- ollama show --verbose qwen3:4b-instruct
```
计算可得：
- 每个 Token 占用的 KV Cache：`2 * 36 * 8 * 128 * 2 = 147456(bytes) = 144(KiB/token)`
- 8192 Token的总占用：`144 * 8192 = 1179648(KiB) = 1152(MiB) = 1.125(GiB)`

# 计算总显存需求
可以使用以下公式：
$$
\boxed{\text{所需可用显存} \approx \text{GPU 上的模型权重} + \text{KV Cache} + \text{计算缓冲区} + \text{运行时开销} + \text{空闲显存预留}}
$$
其中模型权重可以通过检查日志获取
```bash
kubectl -n ollama logs ollama-0 | grep -E 'offloaded|CUDA0.*buffer size'
```
输出
```
load_tensors: offloaded 37/37 layers to GPU
load_tensors:        CUDA0 model buffer size =  2375.91 MiB # 模型权重
llama_kv_cache:      CUDA0 KV buffer size =   612 MiB^ # 这里是已经完成q8_0量化后的KV cache大小
init_rotation:      CUDA0 rotation buffer size =     2.81 MiB
sched_reserve:      CUDA0 compute buffer size =    83.01 MiB
```
上面日志中的 612 MiB 是量化后的 KV Cache 大小。按量化前的 FP16 估算，部署前建议预留的显存为：`2375.91 MiB + 1152 MiB + 350 MiB + 1024 MiB = 4.79 GiB`

# 量化KV cache以降低显存需求
- Ollama 默认使用 FP16 存储 KV Cache，每个元素占 2 字节。将 `OLLAMA_KV_CACHE_TYPE` 设为 `q8_0` 后，计入缩放因子，每个元素平均占 1.0625 字节，KV Cache 占用减少约 46.88%。<sup>[2](#note-q8)</sup>
- 从 FP16 量化到 `q8_0` 会有一定的精度损失，通常对回答质量影响较小。
- 量化后，检查日志可以发现 `CUDA0 KV buffer size = 612.00 MiB`

量化后，日志显示 `offloaded 37/37 layers to GPU`。在上面的四次对话中，我测得的生成速度为 98.36～112.30 tokens/s。

# 注解
<span id="note-layers">[1]</span> llama.cpp 统计 GPU Offload 层数时会把输出层也算进去，所以日志显示 `offloaded 37/37 layers to GPU`。计算 KV Cache 大小时，只需要计入 36 个 Transformer 层。

<span id="note-q8">[2]</span> `q8_0` 每 32 个元素组成一个量化块，包含 32 个 Int8 数值和一个 FP16 缩放因子。因此，量化后的 KV Cache 占用为 `1152 MiB × 34 / 64 = 612 MiB`。

| 项目 | FP16 | Q8_0 |
|---|---:|---:|
| 每 32 个元素的数据大小 | 64 Bytes | 32 Bytes |
| 缩放因子 | 0 Bytes | 2 Bytes |
| 平均每个元素 | 2 Bytes | 1.0625 Bytes |
| KV Cache 总占用 | 1152 MiB | 612 MiB |