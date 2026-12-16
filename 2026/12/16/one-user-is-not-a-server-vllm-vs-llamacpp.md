# One User Is Not a Server: vLLM vs llama.cpp

**Published on:** 2026/12/16

**Tags:** ai, llm, vllm, llama-cpp, inference, performance, kv-cache, moe

---

A post went around LinkedIn this week. A team moved from a 27B dense model to a 35B MoE with about 3B active parameters, on a machine with 16 GB of VRAM and 16 GB of RAM, and the speed went from about 30 tokens per second to between 120 and 200. The post called it brutal, said this is how you integrate AI into a development team without a GPU cluster, and offered local AI solutions to companies in the first comment.

I asked one question: what's your concurrency, can it generate for at least 4 users?

The answer was honest. With that setup, one user. They squeezed the machine as far as it goes. They could cut the context in half, to 35,000 tokens, and add 2 users in parallel.

That answer is the whole post. 200 tokens per second for one person is a nice number for a workstation. It says nothing about a server, and a team needs a server. The reason is not the model and not the GPU. It's how the inference engine manages memory and schedules requests, and that is the difference between llama.cpp and vLLM.

## What one user's tokens per second measures

Decode, the part that writes the answer one token at a time, is limited by memory bandwidth, not by compute. To produce one token, the GPU reads the weights it needs from VRAM, does a small amount of math with them, and writes one token. For one user, the GPU spends most of each step waiting for memory.

That's why an MoE is so fast for one person. If only about 3B parameters are active per token, the GPU reads about 3B parameters per step instead of 27B. Fewer bytes per token, more tokens per second. The math is real, and the speedup is real.

But a step that reads the weights once can serve many sequences at once. If 16 users are generating, the engine reads the weights once and produces 16 tokens, one for each user, in about the same time it took to produce one. That's batching, and it's where the throughput of a server comes from. Single-user tokens per second tells you how fast your card reads weights. It doesn't tell you how many people the machine can serve, how long they wait for the first token, or what happens when the tenth request arrives.

The numbers that matter for a team are different:

| What you measure | What it answers |
|---|---|
| Tokens per second, one stream | How fast it feels for one person alone |
| Aggregate tokens per second at N concurrent requests | How much work the machine does for the team |
| Time to first token, p95, at N concurrent | How long people wait before anything happens |
| Time between tokens, p95, at N concurrent | Whether streaming stays smooth under load |
| Requests in the queue | When the machine stops keeping up |

`llama-bench` measures the first row. That's the number most of these posts publish. The other four rows are the product.

## The number nobody reports: prefill

Every request has two phases. Prefill reads the whole prompt and builds its KV cache. Decode then writes the answer, one token at a time. "Tokens per second" in these posts is always decode. Prefill doesn't appear anywhere, and for a development team it's the phase you feel the most.

A coding agent doesn't send "hello". It sends a system prompt, tool definitions, the files it opened and the history of the session, and it sends that again on every turn. 30,000 tokens of prompt is normal. Before the first token of the answer appears, the engine has to prefill all of it. If that takes 10 seconds, it doesn't matter that the answer then streams at 200 tokens per second. The developer stares at a spinner for 10 seconds on every step of the agent.

On my card, with a new prompt and no prefix cache hit, 4,170 tokens take 832 ms to the first token, about 5,000 tokens per second of prefill. That took two patches to the sparse attention kernel of vLLM on AMD: RDNA4 tile sizes ([#72068](https://github.com/vllm-project/vllm/pull/72068)) and an early exit that I sent upstream ([#73048](https://github.com/vllm-project/vllm/pull/73048)). Before them it was 1,378 ms. Prefill also gets slower per token as the prompt gets longer, because attention grows with the context. And on a machine that keeps part of the experts in system RAM, prefill pays the slow path for every expert it touches, on every token of the prompt. Ask for that number before you buy the setup.

This is also where the engine matters again. With prefix caching, the 30,000 tokens that didn't change since the last turn are already in the KV cache and only the new part gets prefilled. With chunked prefill, one user's long prompt doesn't freeze everyone else's stream.

Decode numbers have their own makeup. With speculative decoding, a small draft predicts several tokens and the model checks them in one step. How many it accepts depends on how predictable the text is. In one test on my card, the same model, the same flags and the same drafter gave 221 tokens per second on JSON and 67 on prose. Both numbers are real. Publish only the first one and you've published an ad, not a measurement.

A number without the method behind it is not a benchmark. A useful report says at least:

- The hardware, the engine and its version, and the model with its exact quantization.
- Input and output length of the requests, and what kind of text they were.
- How many requests ran at the same time.
- Time to first token and time between tokens, p50 and p95, not only a mean.
- Aggregate tokens per second at that concurrency.
- Whether speculative decoding was on, and its acceptance rate.
- Whether the run was warm. The first run after a new kernel config on my card has time to first token spikes from JIT compilation, so I always run it twice.
- The command, so someone else can repeat it.

None of the posts I'm answering here had any of that. One number, one user, no prompt length, no command.

Here's what the opposite looks like. The early exit in [#73048](https://github.com/vllm-project/vllm/pull/73048) came with its method: a test, inputs captured from the served model, kernel times as the median of interleaved rounds, the output checked to be bitwise identical to `main`, and the cases where it was slower, not only the ones where it was faster. I tested it on one R9700. An engineer at AMD then [ran it on MI300X and MI355X](https://github.com/vllm-project/vllm/pull/73048#issuecomment-7776098522): 1,284 cases, all bitwise identical, a geometric mean of 1.8x to 1.9x on FP8 padded prefill, and a slowdown of up to 17% on FP8 full-selection prefill on the MI355X, a case I hadn't covered. The report came with a fix: scan the selection from the end, before the query load. I ran the fix on the R9700 and [posted the tables](https://github.com/vllm-project/vllm/pull/73048#issuecomment-7782365689). It also removed a regression on RDNA4 that I hadn't seen, BF16 full selection at 0.77x, now 0.98x to 1.01x. One case on my card is still slower with the fix, and it's in the tables too.

Neither of us would have found the other's regression with a single number. That's what a benchmark is for.

## Where llama.cpp puts the KV cache

Every sequence that is generating needs a KV cache: the keys and values of every token it has seen so far. That memory, not the weights, decides how many users fit.

`llama-server` serves parallel requests with slots. You give it a total context with `-c` and a number of slots with `-np`, and by default it splits the context evenly. `-c 70000 -np 2` gives two slots of 35,000 tokens each. That's exactly what the answer on LinkedIn described: half the context, two users.

The split is fixed. A user who sends a 2,000-token prompt still holds a 35,000-token slot. A user who needs 50,000 tokens can't get them, even when the other slot is empty. Adding users means dividing the same memory into smaller pieces, and every piece is sized for the worst case.

To be fair to llama.cpp: it does batch. Continuous batching has been on by default for a long time, newer builds can share one KV buffer across slots (`--kv-unified`), and with a few slots it can be fast. What it doesn't have is the rest of a server around the batch.

## Where vLLM puts it

vLLM manages the KV cache like an operating system manages RAM. That's PagedAttention. After the weights load, vLLM takes the rest of the VRAM (up to `--gpu-memory-utilization`) as one pool of small blocks, 16 tokens each by default. A sequence gets blocks as it grows and gives them back when it ends. Nobody reserves a worst case.

<div class="cde-window">
<div class="cde-window-title"><div class="cde-window-btns"><div class="cde-window-btn">&#9866;</div></div><span>Same memory, two ways to hand it out</span><div class="cde-window-btns"><div class="cde-window-btn">&#9634;</div><div class="cde-window-btn">&#10005;</div></div></div>
<div class="cde-window-body">
<div class="mermaid">
flowchart LR
    subgraph lcpp ["llama.cpp: fixed slots"]
    direction TB
    S1["Slot 1: 35K reserved<br/>user uses 2K"]
    S2["Slot 2: 35K reserved<br/>user needs 50K: no"]
    S3["User 3: waits"]
    end
    subgraph vllm ["vLLM: one pool of blocks"]
    direction TB
    P["KV pool, 16-token blocks"]
    U1["User 1: 2K, 125 blocks"] --> P
    U2["User 2: 50K, 3,125 blocks"] --> P
    U3["Users 3 to 16:<br/>blocks as they grow"] --> P
    SP["Shared system prompt:<br/>cached once, reused"] --> P
    end
</div>
</div>
</div>

The pool is only the start. Around it, vLLM has the parts that make it a server:

- **Continuous batching.** The scheduler decides at every step which sequences run. A new request joins the batch at the next step, and a finished one leaves. Nobody waits for the slowest answer in the batch.
- **Automatic prefix caching.** Blocks are indexed by a hash of their content. When 16 developers send the same system prompt and the same files from the repository, the engine computes that prefix once and the others reuse the blocks. With coding agents, that prefix is most of the prompt.
- **Chunked prefill.** A 100,000-token prompt is processed in pieces between decode steps, so one person pasting a big file doesn't freeze the stream for everyone else.
- **Preemption and a queue.** When the pool is full, the engine stops or swaps the lowest-priority sequence and queues new requests, instead of failing them.
- **Metrics.** KV cache usage, running and waiting requests, time to first token and time between tokens, on a Prometheus endpoint. You can see the machine filling up before people complain.
- **Kernels for the batch.** CUDA or HIP graphs for decode, and fused MoE kernels that you can tune per GPU. On my R9700 I went further and wrote HIP kernels for the decode step of my model. More on that below.

With that, a context limit stops being "per user". People, agents and queued jobs all draw from the same pool, and each one takes what its request needs.

## My numbers, and how I got them

Everything here runs on one AMD Radeon AI PRO R9700 with 32 GB. Everything is public, so you can check it instead of believing me:

- The model: [BarraHome/Qwen4-35B-A3B-W4A16-Kosken](https://huggingface.co/BarraHome/Qwen4-35B-A3B-W4A16-Kosken). The routed experts are INT4 and the dense layers and the LM head are INT8. The card has the quantization scripts, the NLL against another public quant and the exact `vllm serve` flags.
- The kernels: [koskenai/kosken-rdna4-hip](https://github.com/koskenai/kosken-rdna4-hip), MIT. They're HIP decode kernels for this model on RDNA4. The MoE block (router, top 8 of 256 experts, INT4 experts, shared expert) runs in 4 kernel launches instead of about 16, and the hyper-connection mix runs in 3 instead of 5 to 7. vLLM isn't rebuilt: a plugin sends decode-size batches to the kernels and leaves prefill on the stock code.
- The image: [ghcr.io/koskenai/vllm-openai-rocm-rdna4](https://github.com/orgs/koskenai/packages/container/package/vllm-openai-rocm-rdna4), vLLM ROCm with the plugin. With every switch at 0, it behaves like the base image.
- The bench: `tools/spec_bench.py` in the same repository. It uses 5 prompts and 512 output tokens per request, and it reports decode tokens per second.

Decode with one request and MTP with 4 speculative tokens:

| | chat | greedy |
|---|---|---|
| vLLM ROCm `v0.35.0.post5002`, stock | 82.4 | 84.7 |
| Same image with the kernels | 164.3 | 171.5 |

The mean NLL on about 25,000 tokens of text and code is 1.0448 stock and 1.0462 with the kernels, and two runs of the same code differ by up to 0.003. Twice the speed and the same output. Notice what that row is, though: one request, decode only. It's exactly the kind of number this post complains about, and that's why it comes with the bench, the prompts and the NLL.

What makes it a server is the rest:

| | |
|---|---|
| Max context per request | 256K tokens |
| KV pool, FP8 | about 290K tokens, one pool for everyone |
| Concurrent requests | up to 16 |
| Prefix caching and chunked prefill | on |

One user can take 256K tokens of context, or 16 users and agents can split the 290K pool however their requests come in. With fixed slots, 16 users on the same memory would get about 18K tokens each, whether they need 2K or 100K.

<!-- TODO Alberto: add the 16-user run (aggregate tok/s, TTFT p50/p95, TPOT p95) on post5005. -->

There's no llama.cpp column in these tables, on purpose. To compare two engines, both have to get the same work: the same model, a quantization made for each engine and for the card, kernels tuned for the shapes, and speculative decoding on both sides. I put weeks into the vLLM side. I don't have a llama.cpp run with that work behind it. A table with one tuned side and one stock side would be the same kind of number I'm criticizing here.

The difference I can defend is in the design, not in a race: how each engine hands out the KV cache, how it schedules many requests and what it reports while it does it.

To measure your own setup, run a load test at the concurrency you plan to serve, not a single stream:

```bash
vllm bench serve \
  --model <model> \
  --max-concurrency 16 \
  --num-prompts 200 \
  --random-input-len 4000 \
  --random-output-len 500
```

The same client works against `llama-server`, because both expose an OpenAI-compatible API.

## The MoE trap

"Only 3B active" is true per token. It's not true per step when there's more than one user.

Each token picks its own experts. One token in a layer reads 8 experts. 16 tokens from 16 users pick different experts, and the step has to read all of them. Qwen4-35B-A3B has 256 experts and picks 8 per token. Assuming the router spreads tokens evenly, a batch of B tokens reads about 256 × (1 − (1 − 8/256)^B) experts per layer:

| Tokens in the step | Experts read per layer | Share of all experts |
|---|---|---|
| 1 | 8 | 3% |
| 4 | about 31 | 12% |
| 16 | about 102 | 40% |
| 32 | about 163 | 64% |

Real routing is not uniform, so take the numbers as an order of magnitude. The direction is what matters. The advantage that made the single-user demo so fast shrinks as users arrive.

Now look at where those experts live. A 35B model doesn't fit in 16 GB of VRAM, so llama.cpp keeps part of the experts in system RAM (`--n-cpu-moe` or `-ot`) and reads them over the CPU's memory bus. For one user that works, because each step touches a few experts. With more users, each step touches more experts, a bigger share of them sits in slow RAM, and the step slows down for everyone. This is a good trick for running a big model on a small machine. It's also the reason that machine is a workstation and not a server.

## About the other comments

"vLLM isn't worth it on consumer hardware or a single GPU." The number of GPUs isn't the line. My numbers are from one GPU. The line is whether the weights and a useful KV pool fit in VRAM. If they don't, vLLM is the wrong tool, and so is selling the machine as shared infrastructure.

"A dense model and an MoE aren't comparable, the dense one reasons better." That can be true, and it's a question about the model. Engine and model are separate decisions. Whatever model you pick, the engine decides how many people can use it at once.

"40 to 50 tokens per second with the model split between a 96 GB card and RAM." For one user, fine. Then ask what happens at 8 concurrent requests, and measure it.

## When llama.cpp is the right tool

I'm not against llama.cpp. It runs on a laptop, on a Mac, on a CPU, on a card that's too small for the model. GGUF has a quantization for every memory budget. For one developer at their desk, for trying ten models in an afternoon, for a machine with no datacenter GPU, it's the best tool there is.

The problem starts when a single-user decode number is sold as a team solution. If you sell local AI to a company, the questions your customer will hit in the first week aren't "how fast does it write for me". They're "why does the agent wait ten seconds before every step" and "what happens when the whole team is on it at 10 in the morning". Those are prefill, concurrency and the KV cache. Measure them, publish how you measured them, and then publish the other number.

---

*AI was used for research and drafting assistance on this post. Written by a human.*
