---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 35 items, 6 important content pieces were selected

---

**Technology News**
1. [Beating Optimized CUDA With Ordinary Rust and Portable SIMD](#item-tech-news-1) ⭐️ 8.0/10
2. [Mathematician Hong Wang Awarded 2027 Ruth Lyttle Satter Prize](#item-tech-news-2) ⭐️ 8.0/10
3. [Shellvetica Implements a Reactive Shell Environment Inside a Font File](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic Reaches Near-Total AI Code Generation and Abandons Long-Term Roadmaps](#item-tech-news-4) ⭐️ 7.0/10
5. [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Serving Z.ai&\#x27;s GLM-5.4 on vLLM](#item-tech-blog-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Beating Optimized CUDA With Ordinary Rust and Portable SIMD](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

A technical exploration demonstrates that ordinary Rust utilizing portable SIMD can match or exceed optimized CUDA performance. The approach treats GPU warps as CPU vector units, providing an alternative mental model to the traditional CUDA SIMT thread structure. The Rust implementation currently relies on the nightly feature gate \#\!\[feature\(portable\_simd\)\].

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**「Background」** Low-level GPU programming has traditionally relied on models like CUDA, where execution is structured around individual threads operating as single-instruction, multiple-thread \(SIMT\) lanes.

**「Community Discussion」** Commenters noted that treating a GPU warp as a CPU vector unit simplifies programming models compared to traditional SIMT lanes. Community ports and comparisons further indicated that standard C++26 std::simd achieves comparable speeds to the Rust implementation while offering broader standardization, whereas the Rust version remains restricted to the nightly toolchain.

<details><summary>References</summary>
<ul>
<li>Beating optimized CUDA by 18% with ordinary Rust - VectorWare</li>

</ul>
</details>

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#Hardware`, `#Performance`

---

<a id="item-tech-news-2"></a>
### [Mathematician Hong Wang Awarded 2027 Ruth Lyttle Satter Prize](https://www.ams.org/news?news_id=7731) ⭐️ 8.0/10

The American Mathematical Society has awarded the 2027 Ruth Lyttle Satter Prize to mathematician Hong Wang. She is recognized for her contributions to harmonic analysis and geometric measure theory, notably her work with Joshua Zahl published in 2025 that proved the three-dimensional Kakeya conjecture.

telegram · zaihuapd · Dec 23, 03:01

**「Background」** The Ruth Lyttle Satter Prize recognizes outstanding mathematical research by a woman published during the preceding six years. The Kakeya conjecture, originally posed in 1917, is a long-standing problem concerning the smallest possible volume of space that can contain a unit line segment pointing in every direction.

**Tags**: `#mathematics`, `#research`, `#awards`, `#harmonic analysis`

---

<a id="item-tech-news-3"></a>
### [Shellvetica Implements a Reactive Shell Environment Inside a Font File](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica is a creative technical project that implements a functional, reactive shell and data model directly within a font file. Commenters noted that users can type and modify commands, such as changing file redirection or text arguments, which causes the output to immediately update.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**「Background」** OpenType fonts use advanced layout tables and scripting mechanisms to shape and position glyphs dynamically based on text input. Creative developers have previously leveraged these font-rendering features to implement complex logic, such as running executable code or virtual machines entirely inside font files.

**「Community Discussion」** Readers expressed admiration for the project&\#x27;s ingenuity in pulling this off without WebAssembly or HarfBuzz, with some pointing out specific syntax rules like avoiding normal newlines for multi-line execution. Others compared it to prior font-based execution experiments like llama.ttf.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/b/aywPi3pg7k3v5cK9">Shellvetica превращает обычный шрифт в командную... | Дзен</a></li>

</ul>
</details>

**Tags**: `#fonts`, `#shell`, `#creative coding`, `#reactivity`

---

<a id="item-tech-news-4"></a>
### [Anthropic Reaches Near-Total AI Code Generation and Abandons Long-Term Roadmaps](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Anthropic&\#x27;s Claude Code team has transitioned to generating nearly 100% of their merged code via AI, up from low single digits when the tool launched in February 2025. Team lead Boris Cherny reported that he has not written a line of code by hand in over a year. Consequently, the team has abandoned traditional multi-month roadmaps in favor of rapidly iterating on their development process.

rss · Simon Willison · Dec 23, 10:29

**「Background」** Software engineering teams traditionally rely on fixed multi-month or annual product roadmaps to plan features and coordinate architectural milestones. The rapid evolution of coding agents like Claude Code has begun to compress development cycles and alter internal engineering workflows at major AI labs.

**「Impact」** Engineering teams adopting advanced AI coding agents may need to abandon rigid long-term planning and shift toward agile process iteration to keep pace with automated code generation capabilities.

**Tags**: `#artificial intelligence`, `#software engineering`, `#code generation`, `#industry trends`

---

<a id="item-tech-news-5"></a>
### [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 7.0/10

Alex Garcia demonstrates how to use OpenTelemetry support in Datasette along with local and exporter plugins to debug and fix a slow SQL query on a large dataset.

rss · Simon Willison · Dec 22, 23:58

**Tags**: `#OpenTelemetry`, `#Datasette`, `#SQL Performance`, `#Observability`, `#Software Engineering`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving Z.ai&\#x27;s GLM-5.4 on vLLM](https://vllm.ai/blog/2026-12-23-glm54-day0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 23, 00:00

**「Background」** Serving Z.ai&\#x27;s GLM-5.4—a 754-billion-parameter multimodal Mixture-of-Experts model featuring a 1-million-token context and a looped middle decoder block—presents immense systems challenges. Conventional serving engines cannot natively handle the model&\#x27;s complex architecture, which executes 28 layers twice per token to yield 106 total compute layers from 78 stored layers while reusing weights and top-k selections.

**「Solution」** The authors explain that vLLM implements day-0 support by unrolling the model&\#x27;s stored layers into a slot schedule where second-cycle slots point to identical weights without duplicating parameters. For dual-bank sparse attention, later-cycle layers attend simultaneously to a prefix bank from the first pass and a window bank of the most recent 128 tokens, merging results in a compact latent space before up-projection. Hardware-specific adaptations optimize this architecture further, such as utilizing FlashInfer sparse attention and latency-specialized TP decode kernels on NVIDIA Blackwell, ROCm-native attention and AITER grouped GEMMs on AMD Instinct MI350, and quantized lightning indexers with joint softmax merging on Huawei Ascend. Additionally, disaggregated serving leverages PCP×DCP prefill layouts, NIXL over NVLink, and DFlash2 speculative decoding to maximize throughput and minimize latency.

**「Takeaway」** The vLLM integration demonstrates that extraordinarily complex, looped model architectures can achieve high-performance, day-0 multi-hardware serving and bit-identical reinforcement learning rollouts through careful scheduling and fused kernel design.

**Tags**: `#vLLM`, `#Model Architecture`, `#Inference Optimization`, `#Hardware Acceleration`, `#Sparse Attention`

---