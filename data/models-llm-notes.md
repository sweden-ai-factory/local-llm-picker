# models-llm.json: sources, method and caveats

Checked on 2026-11-19. 52 entries: 48 chat/vision models and 4 embedding/reranker models.

## How the data was checked

- **Parameters, layers, KV heads, head dims, context.** Read from each repo's `config.json` and the Hugging Face API safetensors count (`https://huggingface.co/api/models/<repo>`), then cross-checked against the model card. Gated repos (Apertus 1.5, Muse Spark Open) were checked through the model card, through an ungated mirror (unsloth) or through the previous version's config (see the uncertain-fields table).
- **Licences.** Read from the repo's `LICENSE` file, not the HF licence tag. Several "MIT-like" licences now carry revenue or model-as-a-service (MaaS) clauses (see the licence table).
- **Ollama tags.** Each tag was fetched on ollama.com and returned HTTP 200. Tags marked "cloud" only run on Ollama's servers, so those entries have `ollama_tag: null`.
- **GGUF repos.** Each repo exists and contains `.gguf` files (checked through the HF API).
- **Ranking context.** I used the Artificial Analysis Intelligence Index v5.0.1 (open-weights page), LMArena text (arena.ai), benchmark tables in the model cards, and cross-model tables in competitors' cards (Inkling 2 Small, MiniMax M3.1 Flash, DeepSeek V4.1, Muse Glimmer). Vendor numbers are marked as vendor numbers in `good_for` where it matters.

## Field conventions the builder should know

- **`params_total_b`** is the parameter count of the released checkpoint (HF safetensors count, rounded). It includes vision/audio encoders, MTP heads, per-layer embeddings (Gemma E-models) and n-gram/Engram tables (Qwen3.8 Flash-Next, DeepSeek V4.1). That makes it a cautious figure for memory. Model-card headline numbers are often smaller; `notes` gives them. For checkpoints where HF miscounts packed FP4 (MiniMax M3.1 Flash: HF shows 220B; Inkling 2 Small) or shows no count (Mistral Large 4), I used the card or Ollama figure.
- **Lookup tables that can live on SSD.** These are Qwen3.8 Flash-Next (51B n-gram), DeepSeek V4.1 Flash (~196B Engram) and the Gemma 4 E2B/E4B per-layer embeddings. llama.cpp can keep the first two on SSD through mmap with `--ple` (build b12233 or newer, PR #31185). If the picker wants to model this, subtract them from resident memory. Values: Flash-Next 51B; DeepSeek V4.1 about 196-211B (card says 196B; 763-552 = 211 incl. vision/MTP); Gemma E2B about 2.8B and E4B about 3.5B.
- **`params_active_b`.** For MoE models this is the active count per token from the card. For Gemma 4 E2B/E4B it is Google's "effective" count (2.3B / 4.5B). For EmbeddingGemma 2 it is the 270M text-only path.
- **Natively low-precision checkpoints.** For these the original files are already about 1 byte/param (FP8) or about 0.5 byte/param (FP4/INT4), and GGUF quants below that cost quality without saving much:
  - FP8: Ministral 3, Devstral Small 2, Mistral Small 4, Mistral Medium 3.5, GLM-5.3, GLM-5.3-Flash, Ling 3.1.
  - FP4/INT4: gpt-oss (MXFP4), Kimi K2.7 Code (INT4 QAT), Kimi K3.1 Pro (MXFP4 QAT), MiniMax M3.1 Flash (NVFP4 QAT experts), Inkling 2 Small (trained in NVFP4), DeepSeek V4.1 (FP4 experts), MiMo V2.6 (FP4 experts).
  - Nemotron 3.5 Bolt "24GB" is natively 2-bit (IQ2 QAT).
  - Gemma 4 has official QAT Q4_0 GGUFs.
- **`kv_bytes_per_token_fp16`.** This is how much the KV cache grows for each extra token of context at FP16 (K and V both counted). It covers only layers whose cache grows with context:
  - Sliding-window layers add a fixed amount once the context is longer than the window. That amount is in `arch_detail.kv_note`, for example Gemma 4 31B about 840 MB and Olmo 3 7B about 1.6 GB.
  - Linear-attention, Mamba and conv layers have a fixed-size state and are not counted.
  - Indexer keys of sparse-attention models (DSA/MSA) are small and not counted; `kv_note` says so.
  - Embedding models have `null` because they keep no cache.
  - Always use this field rather than recomputing it from `arch_detail`. For MLA models `kv_heads`/`head_dim` are `null` because the GQA formula does not apply.
- **`modalities`.** Some models take all four inputs, so I used 4-element arrays such as `["text","image","audio","video"]` (Nemotron 3 Nano Omni, MiMo V2.6 Flash, Muse Spark Open, EmbeddingGemma 2). The brief's example list did not include this combination.
- **`released`.** Year and month of public release. Where only the HF repo creation date was available I used it. Repo creation can be weeks earlier than the announcement: Mistral Large 4's repo dates from 30 Sep but its open weights came out on 29 Oct; Gemma 4's repo dates from early March but the launch was 2 Apr. Where I found the announcement date I used it (Gemma 4, Qwen3.5 small, Mistral Medium 3.5, Mistral Large 4, Muse Spark Open).
- **`thinking`.**
  - `optional`: the chat template can switch thinking off.
  - `always`: only the effort level can be changed (low/medium/high etc.), so expect thinking tokens.
  - `none`: no thinking mode in this checkpoint.
- **`tier`.**
  - `frontier-class`: within about 20% of the best open model on the AA index (score 27 or more).
  - `strong`: capable, not frontier.
  - `efficient`: the usual pick per GB of memory in its size class.
  - `tiny`: 4B or fewer active parameters (Gemma E4B counts as tiny).
- **`good_for` / `weak_at`.** Plain-language lines for beginners, with no benchmark names or scores. The evidence behind each claim is listed in "Evidence behind good_for / weak_at" below. `weak_at` is never null in this file.
- **`quality_index` / `quality_index_source`.** A single 0-100 capability number (Artificial Analysis Intelligence Index v5.0.1, or an estimate on that scale), with `null` for embedding models. See the section "Quality index" below; it also explains why values under about 8 should not be used to rank models against each other.

## KV cache formulas

GQA: `bytes/token = layers_with_growing_cache × 2 (K,V) × kv_heads × head_dim × 2 bytes`.
MLA: `bytes/token = layers_with_own_cache × (kv_lora_rank + rope_dim) × 2 bytes`.

| id | formula | bytes/token |
|---|---|---|
| qwen3.5-2b | 6 full of 24 × 2 × 2 × 256 × 2 | 12,288 |
| qwen3.5-4b, qwen3.5-9b | 8 of 32 × 2 × 4 × 256 × 2 | 32,768 |
| qwen3.8-27b | 16 of 64 × 2 × 4 × 256 × 2 | 65,536 |
| qwen3.6-35b-a3b | 10 of 40 × 2 × 2 × 256 × 2 | 20,480 |
| qwen3.8-flash-next | 12 of 48 × 2 × 2 × 256 × 2 (+~0.8 KB indexer, not counted) | 24,576 |
| qwen3.5-122b-a10b | 12 of 48 × 2 × 2 × 256 × 2 | 24,576 |
| qwen3.5-397b-a17b | 15 of 60 × 2 × 2 × 256 × 2 | 30,720 |
| gemma-4-e2b | 3 own-cache global layers × 2 × 1 × 512 × 2 (7 global, last 20 layers share KV) | 6,144 |
| gemma-4-e4b | 4 own-cache global × 2 × 2 × 512 × 2 (last 18 layers share KV) | 16,384 |
| gemma-4-12b | 8 global × 2 × 1 × 512 × 2 | 16,384 |
| gemma-4-26b-a4b | 5 global × 2 × 2 × 512 × 2 | 20,480 |
| gemma-4-31b | 10 global × 2 × 4 × 512 × 2 | 81,920 |
| lfm3-1.7b | 6 full × 2 × 4 × 128 × 2 | 12,288 |
| granite-4.2-3b | 40 × 2 × 8 × 64 × 2 | 81,920 |
| granite-4.2-8b | 40 × 2 × 8 × 128 × 2 | 163,840 |
| granite-4.2-30b | 64 × 2 × 8 × 128 × 2 | 262,144 |
| ministral-3-3b | 26 × 2 × 8 × 128 × 2 | 106,496 |
| ministral-3-14b, devstral-small-2-24b | 40 × 2 × 8 × 128 × 2 | 163,840 |
| olmo-3-7b | 8 full × 2 × 32 × 128 × 2 | 131,072 |
| olmo-3.1-32b | 16 full × 2 × 8 × 128 × 2 | 65,536 |
| eurollm-9b | 42 × 2 × 8 × 128 × 2 | 172,032 |
| eurollm-22b | 54 × 2 × 8 × 128 × 2 | 221,184 |
| apertus-1.5-8b | 32 × 2 × 8 × 128 × 2 | 131,072 |
| apertus-1.5-70b | 80 × 2 × 8 × 128 × 2 | 327,680 |
| nemotron-3.5-lightning, nemotron-3-nano-omni | 6 attention blocks × 2 × 2 × 128 × 2 | 6,144 |
| nemotron-3.5-super-vl, nemotron-3.5-bolt | 8 attention × 2 × 2 × 128 × 2 | 8,192 |
| nemotron-3-ultra | 12 attention × 2 × 2 × 128 × 2 | 12,288 |
| muse-glimmer-30b | 13 global × 2 × 2 × 128 × 2 | 13,312 |
| muse-spark-open | 16 global × 2 × 16 × 64 × 2 | 65,536 |
| gpt-oss-20b | 12 full × 2 × 8 × 64 × 2 | 24,576 |
| gpt-oss-120b | 18 full × 2 × 8 × 64 × 2 | 36,864 |
| mistral-medium-3.5-128b | 88 × 2 × 8 × 128 × 2 | 360,448 |
| step-3.7-flash | 12 full × 2 × 8 × 128 × 2 | 49,152 |
| minimax-m3.1-flash | 60 × 2 × 4 × 128 × 2 (sparse attention reads blocks; cache is full) | 122,880 |
| inkling-2-small | 8 global × 2 × 8 × 128 × 2 | 32,768 |
| mimo-v2.6-flash | 9 full × 4 heads × (192 K + 128 V) × 2 | 23,040 |
| mistral-small-4-119b | MLA 36 × (256 + 64) × 2 | 23,040 |
| glm-5.3 | MLA 78 × (512 + 64) × 2 | 89,856 |
| glm-5.3-flash | MLA 11 DSA layers × (512 + 0 RoPE) × 2; 34 KDA layers fixed | 11,264 |
| ling-3.1-flash-1019 | MLA 9 × (512 + 64) × 2; 63 KDA layers fixed | 10,368 |
| mistral-large-4 | MLA 63 own-cache layers (of 72) × (512 + 64) × 2 | 72,576 |
| kimi-k2.7-code | MLA 61 × (512 + 64) × 2 | 70,272 |
| kimi-k3.1-pro | MLA 24 DSA layers × (512 + 64) × 2; 69 KDA layers fixed (upper bound; `mla_use_nope` may drop the 64) | 27,648 |
| deepseek-v4.1-flash-1017 | DeepSeek reports 890 B/token with FP4 (E2M1 + E4M3 scale per 16 = 4.5 bits); FP16 equivalent = 890 × 16 / 4.5 | 3,164 |

Gemma 4 global layers set `attention_k_eq_v` (K reused as V). I counted K and V separately, which is what most runtimes allocate. A runtime that stores only one could halve those Gemma numbers. Treat the DeepSeek V4.1 figure as approximate: the llama.cpp PR implementation may not reach the lab's compression.

## Sources and uncertain fields per model

All HF links are `https://huggingface.co/<hf_repo>` (model card, `config.json`, `LICENSE`). Extra sources are listed where used.

| id | extra sources | uncertain or estimated |
|---|---|---|
| qwen3.5-2b / 4b / 9b | Qwen announcement 2 Mar 2026 (via Artificial Analysis article 5 Mar 2026) | none |
| qwen3.8-27b | eweek / datanorth coverage of the Aug 2026 release | release day (5 vs 14 Aug) |
| qwen3.6-35b-a3b | model card | active params given as "3B" (not more precise) |
| qwen3.8-flash-next | unsloth.ai/docs/models/qwen3.8-flash-next | Ollama tag naming (no `latest`); runtime memory with tables on SSD |
| qwen3.5-122b-a10b, qwen3.5-397b-a17b | model cards | none |
| gemma-4-e2b / e4b / 26b-a4b / 31b | Gemma 4 launch coverage (2 Apr 2026); model card property table | KV with k_eq_v (see above) |
| gemma-4-12b | model card (12B Unified added 23 May) | whether llama.cpp/Ollama pass audio input to the encoder-free 12B; not tested |
| lfm3-1.7b | model card, LICENSE | none |
| granite-4.2-3b / 8b / 30b | model cards (release date 25 Aug 2026) | none |
| ministral-3-3b / 14b | model cards | none |
| olmo-3-7b, olmo-3.1-32b | model cards | none |
| eurollm-9b, eurollm-22b | model cards | 9B-2512 repo is dated Jan 2026, so `released` is 2026-01 |
| apertus-1.5-8b / 70b | model card (config gated); arch from swiss-ai/Apertus-8B-Instruct-2509 and -70B-Instruct-2509 | layers/KV heads inferred from 1.0 ("same architecture" per card); llama.cpp support unknown |
| nemotron-3.5-lightning-30b-a3b | model card (release 11 Aug 2026) | context 1M (card) vs 262K (config default) |
| nemotron-3-nano-omni-30b-a3b | model card; nvidia.com NVIDIA Open Model Agreement | audio/video support in llama.cpp not verified |
| nemotron-3.5-super-vl / bolt-74b | model cards | Bolt 2-bit quality not independently measured |
| nemotron-3-ultra-550b-a55b | model card (release 4 Jun 2026) | none |
| muse-glimmer-30b | model card (release Aug 2026) | none |
| muse-spark-open-816b-a42b | model card (license text and overview are in the README; config via unsloth mirror) | none |
| gpt-oss-20b / 120b | model cards | none |
| devstral-small-2-24b | model card | context (256K card vs 393K config) |
| mistral-small-4-119b | model card | none |
| mistral-medium-3.5-128b | model card; release 29 Apr 2026 per press coverage | none |
| mistral-large-4 | model card; open-weights release 29 Oct 2026 per TNW / letsdatascience; Ollama page (1.05T) | total params (card "~1T", Ollama/AA 1.05-1.1T) |
| step-3.7-flash | model card | active "approximately 11B"; thinking classed `always` because the template only offers effort levels |
| minimax-m3.1-flash | model card; unsloth.ai/docs/models/minimax-m3.1-flash | llama.cpp PR #31192 merge status may change |
| glm-5.3-flash | model card; llama.cpp PR #27754 (closed, superseded by merged #27773) | none |
| glm-5.3 | model card; active 40B from AA and Inkling 2 comparison table (not in Z.ai card) | active params |
| mimo-v2.6-flash | model card, chat template | which of -RL / -MOPD is the better default (I chose -RL) |
| qwen3-embedding-0.6b / 8b, qwen3-reranker-0.6b | model cards | "first on MTEB multilingual at release" refers to June 2025 |
| embeddinggemma-2 | model card | none |
| inkling-2-small | model card; unsloth.ai/docs/models/inkling-2 | `thinking` (numeric effort 0-0.99; no documented off switch); release day (repo 4 Nov, public listing 12 Nov) |
| deepseek-v4.1-flash-1017 | model card of DeepSeek-V4.1-Flash (architecture, 890 B/token); unsloth.ai/docs/models/deepseek-v4.1-flash | FP16 KV figure is derived; llama.cpp needs PR #30817 |
| ling-3.1-flash-1019 | model card; AA open-weights page | llama.cpp support (only bartowski GGUFs as evidence); context 1M (card) vs 262K (config) |
| kimi-k2.7-code | model card; Ollama page (30% fewer thinking tokens) | none |
| kimi-k3.1-pro | model card, LICENSE; AA open-weights page (index 46) | KV (NoPE flag); no GGUF yet |

## Evidence behind `good_for` / `weak_at`

The two fields use plain words. The table gives the measurement behind each claim; "card" means the lab's own model card.

| id | plain claim | evidence |
|---|---|---|
| qwen3.5-9b | "one of the smartest models that runs on an ordinary laptop" | Artificial Analysis Intelligence Index (v4 at the time) 32 for the 9B in reasoning mode, top of its size in March 2026 |
| qwen3.8-27b | "strongest model that fits on one 24 GB graphics card, very good at fixing real code by itself" | AA v5.0.1 20.1, the highest open model under 40B; SWE-bench Pro 61.7%, Terminal-Bench 2.1 73.0 (card) |
| qwen3.6-35b-a3b | "quick coding helper" | 3B active parameters; SWE-bench Verified 73.4% (card) |
| qwen3.8-flash-next | "excellent at fixing code by itself while still replying quickly" | SWE-bench Pro 62.5%, SWE-bench Multilingual 81.0 (card); 6B active parameters; AA v5.0.1 28.6 |
| gemma-4-31b | "text that people rate highly in blind comparisons; strong at maths and science" | third among open models on LMArena text at launch (Google, press); MMLU-Pro 85.2, AIME 2026 89.2, GPQA 84.3 (card) |
| gemma-4-31b weak_at | "clearly weaker than Qwen at programming tasks it does on its own" | SWE-bench Pro 36.9 vs 50.2 for Qwen3.6-27B, MCP Atlas 54.2 vs 62.5 (Meta's Muse Glimmer card) |
| gemma-4-26b-a4b | "replies about as quick as a small model" | 3.8B active parameters; Google says it "runs almost as fast as a 4B" |
| muse-glimmer-30b | "uses many tools, recovers from its own mistakes, reads long documents" | MCP Atlas 75.5, tau3-Banking 23.5, AA-LCR 80.0, highest of the three in Meta's table |
| muse-glimmer-30b weak_at | "weaker than Qwen at terminal commands and operating a computer" | Terminal-Bench 2.1 51.7 vs 60.7, OSWorld-Verified 65.9 vs 75.6 (same table) |
| gpt-oss-20b / 120b | "careful step-by-step reasoning for maths"; "contest-style maths and programming puzzles" | 120B: Codeforces Elo 2622; AIME 2025 0.93 and LiveCodeBench 0.88 in AA sub-scores |
| gpt-oss-120b weak_at | "weak at fixing bugs in large real-world codebases" | SWE-bench Pro 16.2% |
| nemotron-3.5-super-vl weak_at | "scores lower on general intelligence tests than others of its size" | AA v5.0.1 13.6 vs 28.6 for Qwen3.8 Flash-Next (similar memory class) |
| nemotron-3.5-lightning | "memory use stays low in very long conversations" | 6 of 52 blocks keep a growing cache (6 KB/token) |
| minimax-m3.1-flash | "operating a computer, long tool-using jobs and security work" | OSWorld 2.0 61.7, BankerToolBench 76.2, CyberGym 82.2 (card) |
| glm-5.3-flash | "close to Z.ai's flagship at programming and tool use" | AA v5.0.1 27.8 vs 31.7 for GLM-5.3; Z.ai: beats GLM-5.2 at a tenth of the price |
| glm-5.3 | "among the best open models at terminal work" | Z.ai reports open-model best on Terminal-Bench 3.0 and Agents' Last Exam |
| mimo-v2.6-flash | "people rate its chat answers highly for the cost" | arena.ai text price/score frontier, 1448 |
| inkling-2-small | "close to the best open models, especially strong at hard programming problems" | AA v5.0.1 30.6; FrontierCode v2.0 25.4%, DeepSWE 72.1% (card) |
| deepseek-v4.1-flash-1017 | "one of the best open models for long solo programming sessions" | DeepSWE v1.1 77.0, Terminal-Bench 4.0 42.3, the highest open scores in the cross-model tables of MiniMax and Thinking Machines |
| ling-3.1-flash-1019 | "science problems and office-style jobs" | SciCode 57%, CritPt 26%, AutomationBench-AA 68%, AA-Briefcase 1524 (card); AA v5.0.1 29.6 |
| kimi-k3.1-pro | "the most capable open model at present" | AA v5.0.1 46.5, highest open-weights score on 19 Nov 2026 |
| kimi-k2.7-code | "thinks more briefly than the Kimi model it is built on" | about 30% fewer thinking tokens than K2.6 (Moonshot, via Ollama page) |
| nemotron-3-ultra weak_at | "weaker at programming than the top Chinese models" | SWE-bench Verified 70.7%, Terminal-Bench 2.1 56.4 vs 80%+ and 88 for the leaders |
| step-3.7-flash | "searching with pictures, reading dense reports and app screens" | first on SimpleVQA (Search) 79.2, V* (Python) 95.3 (card) |
| eurollm-22b | "translates well between all official EU languages" | the lab reports translation on par with or above Gemma-3-27B, Qwen-3-32B and Apertus-70B |
| qwen3-embedding-8b | "was the top multilingual search model when released" | first on the MTEB multilingual leaderboard, June 2025 |

**Claims that rest on anecdote, not benchmarks:**
- **gemma-4-12b**, "often recommended for writing and chat": third-party local-LLM guides (e.g. PromptQuorum's 2026 creative-writing guides).
- **gemma-4-26b-a4b**, "a good chat model": extends the Gemma 4 31B LMArena result to the smaller sibling.
- **gpt-oss-20b**, "users often find its creative writing flat": community experience on r/LocalLLaMA since 2025.
- **gemma-4-12b** weak_at, "less capable than Qwen at programming on its own": measured for the 31B (above) and assumed for the 12B.
- **nemotron-3.5-bolt-74b-a9b** weak_at: states that no independent 2-bit vs BF16 comparison was found.

## Quality index

**What it is.**
- Artificial Analysis Intelligence Index **v5.0.1**, read on **19 Nov 2026** from artificialanalysis.ai/leaderboards/models (data embedded in the page) and the per-model pages.
- v5.0.1 combines nine evaluations: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.0, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 (hard), Terminal-Bench-Science 0.1.
- The scale runs to 100. The best model overall scores 65 (Claude Fable 5.2 at max effort) and the best open model 46.5 (Kimi K3.1 Pro).

**Mode.** Each value is for the mode people normally run: thinking on at the model's default effort.
- DeepSeek V4.1 uses "high" (its template default), not "max", which would give 32.6.
- GLM-5.3 uses "max" (its default), Mistral Large 4 "high" (its default) and Qwen3.8 "xhigh" (its default).
- Ministral 3 is the Instruct model without thinking.
- Where AA lists only one variant (Gemma 4 reasoning, gpt-oss "high", Muse Spark "xhigh", Muse Glimmer "high"), that variant is used even if the local default differs.

**Coverage.** 39 of 48 chat models have a value.

| source | count | method |
|---|---|---|
| `artificial-analysis` | 25 | AA's published v5.0.1 score |
| `estimated-from-aa-subscores` | 10 | AA has run some, but not all, of the nine evaluations. I fitted a linear regression of the v5.0.1 index on the sub-scores it has (usually AA-Briefcase, AutomationBench-AA, HLE-Diamond, GDP.pdf and Terminal-Bench 4.0) across all 125 models AA has scored. Leave-one-out error is about ±1.8 points with five sub-scores, ±2.8 with three (Gemma 4 26B-A4B) and ±3.8 with four (Nemotron 3.5 Bolt). This is a fourth source value, added because it is better evidence than a sibling guess. |
| `estimated-from-sibling` | 4 | Qwen3.5 4B and 2B are anchored on the Qwen3.5 9B estimate, Nemotron 3 Nano Omni on Nemotron 3.5 Lightning. Each is adjusted by the difference in their AA HLE, long-context and CritPt sub-scores. Gemma 4 12B is the mean of its scored siblings E4B (4.8) and 31B (4.4). |
| `null` | 9 | No AA data, or too little to estimate (see below) |

**Left null.**
- Gemma 4 E2B: the sibling estimate came out above E4B, which is implausible.
- Olmo 3 7B and Olmo 3.1 32B: only older sub-scores, and no scored Olmo sibling.
- EuroLLM 9B and 22B: no AA record.
- Apertus 1.5 8B and 70B: AA has only unscored Apertus 1.0 records.
- Devstral Small 2 and Step 3.7 Flash: AA model pages exist but show "N/A" with no sub-scores.

**Read this before ranking with it.**
- v5.0.1 is built to separate frontier models. Everything older or smaller is squeezed into roughly 2-8 points.
- At that level the order is noisy. LFM3 1.7B (6.0) scores above Gemma 4 31B (4.4) and Mistral Medium 3.5 (4.6), partly because the AA-Omniscience part rewards declining to answer.
- Suggested use in the picker: rank by `quality_index` only when the gap is more than about 3 points. Below about 8, treat models as "similar" and fall back to `tier`, size and the `good_for` text.
- Estimates carry at least ±2 points of error.

| id | quality_index | source |
|---|---|---|
| kimi-k3.1-pro | 46.5 | AA |
| glm-5.3 | 31.7 | AA (max) |
| inkling-2-small | 30.6 | AA |
| ling-3.1-flash-1019 | 29.6 | AA |
| minimax-m3.1-flash | 29.1 | AA |
| qwen3.8-flash-next | 28.6 | AA (xhigh) |
| deepseek-v4.1-flash-1017 | 28.6 | AA (high) |
| glm-5.3-flash | 27.8 | AA |
| mimo-v2.6-flash | 26.7 | AA |
| mistral-large-4 | 26.1 | AA (high) |
| muse-spark-open-816b-a42b | 24.9 | AA (xhigh) |
| qwen3.8-27b | 20.1 | AA (xhigh) |
| kimi-k2.7-code | 15.2 | AA sub-scores |
| nemotron-3.5-super-vl-120b-a12b | 13.6 | AA |
| nemotron-3-ultra-550b-a55b | 11.8 | AA (reasoning) |
| qwen3.5-397b-a17b | 11.7 | AA sub-scores |
| qwen3.6-35b-a3b | 9.5 | AA sub-scores |
| nemotron-3.5-bolt-74b-a9b | 8.6 | AA sub-scores |
| qwen3.5-122b-a10b | 7.6 | AA sub-scores |
| muse-glimmer-30b | 6.3 | AA (high) |
| qwen3.5-9b | 6.2 | AA sub-scores |
| lfm3-1.7b | 6.0 | AA |
| nemotron-3.5-lightning-30b-a3b | 5.5 | AA |
| granite-4.2-30b | 5.5 | AA |
| gemma-4-26b-a4b | 5.3 | AA sub-scores |
| granite-4.2-8b | 5.1 | AA |
| gemma-4-e4b | 4.8 | AA (reasoning) |
| granite-4.2-3b | 4.7 | AA |
| gemma-4-12b | 4.6 | sibling |
| mistral-medium-3.5-128b | 4.6 | AA |
| qwen3.5-4b | 4.4 | sibling |
| gemma-4-31b | 4.4 | AA (reasoning) |
| nemotron-3-nano-omni-30b-a3b | 4.3 | sibling |
| mistral-small-4-119b | 4.3 | AA (reasoning) |
| gpt-oss-120b | 3.8 | AA (high) |
| qwen3.5-2b | 3.5 | sibling |
| ministral-3-14b | 3.5 | AA sub-scores |
| gpt-oss-20b | 2.9 | AA sub-scores (high) |
| ministral-3-3b | 2.7 | AA sub-scores |

## Selection rationale

**Rule applied.** Official releases only, from labs with a track record. One entry per downloadable size people actually run. A model is dropped when the same lab shipped a newer one in the same size class. Fine-tunes, merges and abliterated or "uncensored" repos are excluded. These dominate HF trending in Nov 2026: Qwen3.8-27B-Uncensored, Heretic, OBLITERATED, DavidAU merges, Arete-27B (Nous), DaisyRose-27B (RadixArk).

- **Tiny (≤4B).** Qwen3.5 2B/4B (best general small VLMs), Gemma 4 E2B/E4B (audio input, on-device), LFM3 1.7B (fast agent/tool model), Granite 4.2 3B (enterprise, Apache), Ministral 3 3B (EU, vision).
- **Small (7-14B).**
  - General: Qwen3.5 9B, Gemma 4 12B.
  - EU and enterprise: Ministral 3 14B, Granite 4.2 8B.
  - Fully open: Olmo 3 7B.
  - German/Swedish: EuroLLM 9B, Apertus 1.5 8B.
- **Mid (20-40B).**
  - Best single-GPU: Qwen3.8 27B.
  - Fast MoE: Qwen3.6 35B-A3B, Gemma 4 26B-A4B, Nemotron 3.5 Lightning.
  - Conversation and knowledge: Gemma 4 31B.
  - Agents: Muse Glimmer 30B.
  - Reasoning: gpt-oss 20B.
  - Coding: Devstral Small 2.
  - Enterprise: Granite 4.2 30B.
  - Fully open: Olmo 3.1 32B.
  - EU languages: EuroLLM 22B.
  - Video and audio: Nemotron 3 Nano Omni.
- **Large (70-130B backbone).**
  - Qwen3.8 Flash-Next (best coding per active parameter, restrictive licence) and Qwen3.5 122B (Apache alternative).
  - gpt-oss 120B.
  - Nemotron 3.5 Super VL and Bolt (Bolt is the only 74B that fits 24 GB).
  - Mistral Small 4 (Apache) and Medium 3.5 (revenue-capped).
  - Apertus 1.5 70B (fully open EU).
- **Very large MoE (200B-2.8T).** Every model at or near the top of the Artificial Analysis open-weights list as of 19 Nov 2026:
  - Kimi K3.1 Pro 46, DeepSeek V4.1 Flash 33, GLM-5.3 32, Inkling 2 Small 31, Ling 3.1 Flash 30.
  - MiniMax M3.1 Flash and GLM-5.3-Flash (about 28-29 in Inkling's AA v5 table).
  - The main Western/EU flagships: Mistral Large 4, Muse Spark Open, Nemotron 3 Ultra.
  - Kimi K2.7 Code as the coding specialist.
  - Smaller "flash" models that a 256-512 GB workstation can hold: Step 3.7 Flash, MiMo V2.6 Flash, Qwen3.5 397B.
- **Embeddings (4).** Qwen3-Embedding 0.6B and 8B (standard text embedders, Apache, in Ollama), EmbeddingGemma 2 (new multimodal embedder, Apache) and Qwen3-Reranker 0.6B (reranking for RAG).

**German and Swedish.**
- Swedish appears in the official language lists of EuroLLM 9B/22B (all 24 EU languages), Mistral Large 4 (all EU languages) and Apertus 1.5 (broad multilingual coverage).
- Qwen3.5/3.8 (201 languages) and Gemma 4 (140+) also cover both.
- German is in the tested lists of Granite 4.2, Ministral 3, Mistral Small 4, LFM3 and the Nemotron models. Nemotron 3.5 Lightning officially supports only six languages, without Swedish.

## Licence quick reference for enterprises

| Licence | Models | What a large company must check |
|---|---|---|
| Apache-2.0 / MIT / OpenMDW-1.1 / NVIDIA Open Model Agreement | Qwen3.5, Qwen3.6, Qwen3.8-27B, Gemma 4, Granite, Ministral, Devstral Small 2, Mistral Small 4, Olmo, EuroLLM, Apertus, gpt-oss, Muse Glimmer, Step 3.7, Inkling 2, GLM-5.3-Flash, MiMo, DeepSeek V4.1, Ling, all Nemotron, all embeddings | Nothing beyond notices (and NVIDIA's litigation clause) |
| GLM-5.3 License | GLM-5.3 | Only MaaS providers above US$10B revenue |
| Kimi K3.1 Pro License, Muse Model License, Qwen3.8-Max License (not included) | Kimi K3.1 Pro, Muse Spark Open | MaaS businesses above US$20M revenue need a deal; attribution in the UI |
| Kimi K2.7 Code modified MIT | Kimi K2.7 Code | UI attribution above 100M MAU or US$20M/month |
| Qwen Community License 1.0 | Qwen3.8 Flash-Next | Any MaaS or AI coding/office-assistant business needs a licence, regardless of size |
| Mistral Ecosystem Open-Weight | Mistral Large 4 | Any MaaS business needs a commercial licence |
| MiniMax Community | MiniMax M3.1 Flash | Notice required for any commercial use; written authorisation above US$20M/yr |
| Mistral modified MIT | Mistral Medium 3.5 (and Devstral 2 123B, excluded) | Banned for companies above US$20M **monthly** revenue |
| LFM Open License v1.0 | LFM3 1.7B | Banned for commercial use above US$10M annual revenue |

## Notable models left out, and why

- **Superseded in the same size class.**
  - Qwen3.6-27B and Qwen3.5-27B were replaced by Qwen3.8-27B (same architecture).
  - Kimi K3 was replaced by K3.1 Pro (same size, newer post-training). Note that K3 still has a working GGUF (unsloth/Kimi-K3-GGUF).
  - Kimi K2.6 was replaced by K2.7 Code (coding) and K3. DeepSeek V4-Flash was replaced by V4.1-Flash.
  - GLM-5.2 and GLM-5.1 were replaced by GLM-5.3. GLM-4.7-Flash (30B-A3B) was replaced in its class by Qwen3.6 35B-A3B and Nemotron 3.5 Lightning.
  - MiniMax M3, M2.7 and M2.5 were replaced by M3.1 Flash. Mistral Large 3 was replaced by Large 4.
  - Devstral 2 123B was replaced by Mistral Medium 3.5, which has the same architecture and licence and merges coding into it.
  - Nemotron 3 Super and Nano were replaced by 3.5 Super VL and Lightning. Nemotron 3 Nano 4B was replaced by Bolt E4B and Gemma 4 E4B.
  - Step 3.5 Flash was replaced by 3.7 Flash. MiMo V2.5 was replaced by V2.6. Inkling (952B) and Inkling-Small (266B, Jul 2026) were replaced in practice by Inkling 2 Small.
  - Apertus 1.0 was replaced by 1.5. Granite 4.0/4.1 were replaced by 4.2. Gemma 3 was replaced by Gemma 4.
- **Too big or impractical, or excluded to stay within 55 entries.**
  - DeepSeek V4-Pro-0813 (1.6T/49B, MIT): V4.1-Flash scores higher on agentic benchmarks with a third of the backbone.
  - Qwen3.8-2.4T-A95B: custom Qwen3.8-Max licence, 2.4T weights, no local Ollama tag.
  - MiMo V2.6 Pro (1T, MIT).
  - Tencent Hy4-preview (780B, Apache).
- **Too new or no confirmed local runtime.**
  - Tencent Hy4-flash (220B/12B incl. 64B Engram, released 17 Nov 2026, Tencent Hy License with MaaS clauses above US$50M). Its only GGUF is AngelSlim's "for end-to-end testing"; it is worth adding once llama.cpp support lands.
  - Microsoft Aion 1.0 Instruct 2.3B (18 Nov 2026, MIT): a Windows on-device preview with custom code, 32K context and no quantized builds yet.
  - OVHcloud Olala mini (7B-A1B, announced for 19 Nov).
  - Baidu ERNIE 5.5 Flash: only a base model has been posted.
  - Step 5 Preview (604B): a preview under the StepFun licence.
- **New lab, little track record.** Reflection Beam 1.0 (501B/23B, Apache, Oct 2026, AA index 18, text only) is a credible candidate later. Ricursive Ripple-65B preview and Nex-N2.6 were also left out.
- **Non-commercial licences, which fail the enterprise use case.** Cohere Command A Plus, North and tiny-aya (CC-BY-NC), and jina-embeddings-v5 / jina-reranker-v3.5 (CC-BY-NC).
- **Derivatives of included models.** NVIDIA Nemotron 3.5 Bolt E4B (post-trained Gemma 4 E4B for voice assistants), MiMo-V2.6-Distill-Qwen-9B and the tencent DSpine variants.
- **Obsolete families.** Meta Llama has had no release since Llama 4 (Apr 2025); Meta's open line is now Muse (meta-models org). Microsoft Phi's last release was Phi-4-reasoning-vision-15B (Jan 2026), and it has seen little uptake (about 9K downloads). SmolLM3 (Jul 2025) is old. AI Sweden's Hugging Face org shows no widely used release since 2024, so for Swedish use EuroLLM or Mistral Large 4.
- **Other embedders.** BGE-M3 (MIT, `ollama bge-m3`) is still a widely used multilingual default and a fine substitute. Nemotron 3.5 Embed/Rerank 8B (Oct 2026) is newer, but its runtime support is less clear.

## GGUF sources

- **unsloth** is the usual first stop: dynamic "UD" quants, fast coverage of new architectures, and run guides at unsloth.ai/docs that state required llama.cpp PRs and memory per quant.
- **bartowski** offers imatrix quants with a wide range of sizes.
- **ggml-org** is the llama.cpp maintainers' org. A ggml-org GGUF is a good sign that mainline llama.cpp supports the architecture.
- **lmstudio-community** provides LM Studio's curated quants.
- **mradermacher** covers niche models (used here for EuroLLM 9B).
- **Labs' own GGUFs** come from Google (QAT), IBM, Mistral, Liquid, NVIDIA, Meta (Muse Glimmer), Qwen (embeddings) and StepFun. Prefer these when they exist, especially QAT builds.

## The landscape in November 2026, in short

**Dominant families per tier.**
- Tiny and small: Qwen3.5 and Gemma 4, with Granite 4.2 and LFM3 as enterprise/agent niches.
- Mid: Qwen3.8-27B leads single-GPU use. Gemma 4, Nemotron 3.5 Lightning and Meta's new Muse Glimmer are the alternatives.
- Large: NVIDIA Nemotron 3.5, Mistral Small 4 / Medium 3.5, Qwen3.5 122B and Qwen3.8 Flash-Next.
- Very large: Chinese labs hold most of the top AA positions (Moonshot, DeepSeek, Z.ai, inclusionAI, MiniMax, Xiaomi). Thinking Machines' Inkling 2 Small is the top Apache-licensed entrant.

**Architecture trend.** Almost every 2026 model limits KV growth: linear-attention hybrids (Qwen, Kimi, GLM-5.3-Flash, Ling), Mamba hybrids (Nemotron), sliding-window hybrids (Gemma, Muse, Inkling), MLA/sparse attention (GLM, Mistral, DeepSeek). As a result, model weights rather than the KV cache usually decide whether a model fits, even at 128K+ context. Native FP4/FP8 and QAT weights are now common.

**Released in the last three weeks (29 Oct to 19 Nov 2026).**
- Mistral Large 4 open weights (29 Oct).
- Kimi K3.1 Pro weights (2 Nov).
- Inkling 2 Small (4-12 Nov).
- Tencent Hy4-flash (17 Nov).
- Microsoft Aion 1.0 2.3B preview (18 Nov).
- Shortly before that: DeepSeek V4.1-Flash-1017 and MiniMax M3.1 Flash (17 Oct), LFM3 (23 Oct) and Ling-3.1-flash-1019 (27 Oct).

**Runtime caveat.** Several frontier models need an unmerged llama.cpp PR: DeepSeek V4.1 (#30817), MiniMax M3.1 Flash (#31192) and Inkling 2 (#32187). Kimi K3.1 Pro has no GGUF at all. Ollama offers most models above about 200B only as "cloud" tags. llama.cpp builds are numbered around b12xxx and the project has started tagging vX.Y.Z releases.

## Maintainer details moved out of the UI notes (2026-11-23)

On 2026-11-23 the user-visible text fields of models-llm.json were rewritten in plain English for beginners (`notes`, `good_for`, `weak_at`, `license_note`).
The previous wording held maintainer detail that no longer appears in the UI: llama.cpp PR and build numbers, exact field semantics,
repo names and per-file quant sizes (Unsloth, ggml-org, Comfy-Org and others), benchmark names and scores, and source attributions.
It is kept below verbatim, per model id, so nothing is lost. Only fields whose content changed beyond spelling or a final full stop are listed.

### `qwen3.5-2b` (Qwen3.5 2B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Native vision-language model (vision encoder is in the checkpoint). Hybrid Gated DeltaNet architecture: use a 2026 llama.cpp/Ollama build with Qwen3.5 support. Ships a multi-token-prediction head; unsloth also publishes -MTP-GGUF files for speculative decoding.

### `qwen3.5-4b` (Qwen3.5 4B)

- Previous `good_for`: Small model meant for simple assistants that use tools, read images and work through long documents.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Thinking is on by default; disable it per request for quick answers. 262K native context, extensible to about 1M with YaRN. Needs a llama.cpp/Ollama build with Qwen3.5 support.

### `gemma-4-e2b` (Gemma 4 E2B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: 5.1B stored weights include per-layer embeddings (PLE); compute per token is about 2.3B ("effective"). params_active_b holds the effective count. Google publishes QAT Q4_0 GGUFs (google/gemma-4-E2B-it-qat-q4_0-gguf); Ollama has gemma4:e2b-it-qat. First Gemma under Apache 2.0.

### `gemma-4-e4b` (Gemma 4 E4B)

- Previous `good_for`: Offline assistant for laptops and phones that takes voice, pictures and text; NVIDIA built a voice assistant on it.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: 8B stored weights include per-layer embeddings; about 4.5B effective compute (params_active_b). Official QAT Q4_0 GGUF: google/gemma-4-E4B-it-qat-q4_0-gguf; Ollama gemma4:e4b-it-qat. NVIDIA-Nemotron-3.5-Bolt-E4B is an NVIDIA post-train of this model.

### `lfm3-1.7b` (LFM3 1.7B)

- Previous `weak_at`: Companies earning over $10M a year must pay for a licence
- Previous `license_note`: Free commercial use only for organisations under US$10M annual revenue; larger companies need a paid licence from Liquid AI.
- Previous `notes`: Official GGUF from Liquid AI; works in llama.cpp, Ollama and LM Studio. Reasoning is on by default and Liquid says disabling it can be inconsistent. Liquid does not recommend it for agentic coding; use retrieval for knowledge questions. 16 listed languages including German (Swedish not listed).

### `granite-4.2-3b` (Granite 4.2 3B)

- Previous `good_for`: Small business model for answering questions from your own documents and producing tidy structured output.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: IBM ships official GGUF, FP8, MXFP4 and NVFP4 builds. 128K native context (IBM states long-context extension to 512K). Thinking modes: full, off and low-effort.

### `ministral-3-3b` (Ministral 3 3B Instruct)

- Previous `good_for`: Tiny European model that reads images and writes well in the main European languages.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official checkpoint is FP8 (about 1 byte per parameter); official GGUF from Mistral. A separate Ministral-3-3B-Reasoning-2512 adds thinking.

### `qwen3.5-9b` (Qwen3.5 9B)

- Previous `good_for`: One of the smartest models that runs on an ordinary laptop, and it also reads images and video.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Thinking on by default; disable it for chat. Needs a llama.cpp/Ollama build with Qwen3.5 support. MTP GGUFs available from unsloth for faster decoding.

### `gemma-4-12b` (Gemma 4 12B Unified)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Encoder-free ("unified") design: image patches and audio go straight into the decoder. Added a month after the first Gemma 4 sizes. Official QAT builds: google/gemma-4-12B-it-qat-q4_0-gguf and Ollama gemma4:12b-it-qat.

### `ministral-3-14b` (Ministral 3 14B Instruct)

- Previous `good_for`: Good at European languages and at reading images, from France's Mistral; a separate reasoning version exists.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official checkpoint is FP8; official GGUF from Mistral. Ministral-3-14B-Reasoning-2512 is the thinking variant. Listed languages include German, French, Dutch, Italian, Spanish, Portuguese.

### `granite-4.2-8b` (Granite 4.2 8B)

- Previous `good_for`: Dependable business assistant for searching your documents and using tools, tested in German and eleven other languages.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official GGUF, FP8, MXFP4 and NVFP4 builds from IBM. Granite 4.2 is a plain dense transformer (Granite 4.0 was a Mamba hybrid). Release date on the card: 25 Aug 2026.

### `olmo-3-7b` (Olmo 3 7B Instruct)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Olmo-3-7B-Think is the reasoning variant. No GQA means a larger KV cache than most 7B models.

### `eurollm-9b` (EuroLLM 9B Instruct (2512))

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Standard Llama architecture, so any llama.cpp build runs it. No official GGUF; mradermacher (community quantizer) has one. Not in the Ollama library; import the GGUF.

### `apertus-1.5-8b` (Apertus 1.5 8B)

- Previous `good_for`: Swiss fully open model trained only on data whose owners did not opt out, covering very many languages.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Gated repo (automatic approval after accepting terms). 1.5 adds image and audio input via a new apertus1p5 architecture; llama.cpp support for 1.5 is unconfirmed. Apertus 1.0 (text only, 65K context) has unsloth GGUFs: unsloth/Apertus-8B-Instruct-2509-GGUF.

### `qwen3.8-27b` (Qwen3.8 27B)

- Previous `good_for`: Strongest model that fits on one 24 GB graphics card, and very good at fixing real code by itself.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Same architecture as Qwen3.5/3.6 27B, so existing Qwen3.5 support in llama.cpp applies. Thinking on by default (reasoning_effort, preserve_thinking). 262K native, about 1M with YaRN. Official FP8 at Qwen/Qwen3.8-27B-FP8. Supersedes Qwen3.6-27B. The many "Qwen3.8-27B uncensored/abliterated" repos are community edits, not Qwen releases.

### `qwen3.6-35b-a3b` (Qwen3.6 35B-A3B)

- Previous `good_for`: Quick coding helper that stays fast even when part of it has to run on the main processor.
- Previous `weak_at`: Needs memory for its full size, and is behind Qwen3.8 27B
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Still the newest Qwen in the 35B-A3B slot (no Qwen3.8 at this size). Reported 73.4% SWE-bench Verified. Qwen advises keeping at least 128K context to preserve thinking quality. Ollama also has a 35b-a3b-coding tag.

### `gemma-4-31b` (Gemma 4 31B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official QAT Q4_0 GGUF: google/gemma-4-31B-it-qat-q4_0-gguf (QAT keeps quality close to BF16 at 4-bit); Ollama gemma4:31b-it-qat. The 50 sliding layers make the KV cache front-loaded: about 0.84 GB is needed even for short chats.

### `gemma-4-26b-a4b` (Gemma 4 26B-A4B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official QAT GGUF: google/gemma-4-26B-A4B-it-qat-q4_0-gguf; Ollama gemma4:26b-a4b-it-qat. Card total 25.2B for the language model plus ~0.55B vision encoder.

### `nemotron-3.5-lightning-30b-a3b` (Nemotron 3.5 Lightning 30B-A3B)

- Previous `weak_at`: Officially supports only six languages, Swedish not among them
- Previous `license_note`: Permissive NVIDIA licence: commercial use allowed with no revenue or user caps; keep the licence and notices.
- Previous `notes`: NVIDIA also ships an NVFP4 checkpoint for Blackwell GPUs. Config default is 262K; the card states up to 1M. ggml-org publishes a GGUF too, which indicates mainline llama.cpp support. Supported languages: English, Spanish, French, German, Italian, Japanese.

### `muse-glimmer-30b` (Muse Glimmer 30B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Meta's new open line after Llama (Meta now publishes under the meta-models org). Distilled from Muse Spark. Reasoning strength low/medium/high/xhigh is set in the system prompt; there is no documented off switch. Official GGUF at meta-models/Muse-Glimmer-30B-GGUF; ~1.8B perception encoder included.

### `gpt-oss-20b` (gpt-oss 20B)

- Previous `weak_at`: Always thinks before answering; users often find its creative writing flat
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Experts ship natively in MXFP4 (about 4.25 bits per weight), so the original checkpoint is ~13 GB and GGUF quants barely shrink it. Reasoning effort low/medium/high; uses the "harmony" chat format. No newer OpenAI open-weight LLM as of Nov 2026.

### `devstral-small-2-24b` (Devstral Small 2 24B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official checkpoint is FP8. Card states 256K context (config allows 393K; Ollama lists 384K). Apache 2.0, unlike the larger Devstral 2 123B (revenue-capped licence).

### `granite-4.2-30b` (Granite 4.2 30B)

- Previous `good_for`: IBM's largest Granite: reliable at using tools and answering from company documents, with IBM support on offer.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official GGUF, FP8, MXFP4 and NVFP4 builds. Full-attention KV cache is the largest in this tier (256 KB per token).

### `olmo-3.1-32b` (Olmo 3.1 32B Instruct)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Olmo-3.1-32B-Think is the reasoning variant (Ollama olmo-3.1:32b-think).

### `eurollm-22b` (EuroLLM 22B Instruct (2512))

- Previous `good_for`: EU-funded model that translates well between all official EU languages, including Swedish and German.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Llama architecture; any llama.cpp build works. The lab reports translation on par with or above Gemma-3-27B, Qwen-3-32B and Apertus-70B (older rivals). Not in the Ollama library.

### `nemotron-3-nano-omni-30b-a3b` (Nemotron 3 Nano Omni 30B-A3B)

- Previous `license_note`: Commercial use allowed with no revenue caps; keep NVIDIA notices; rights end if you sue claiming the model infringes.
- Previous `notes`: Total includes vision and audio encoders (31B language model). FP8 (33 GB) and NVFP4 checkpoints exist. Ollama nemotron-3-nano:30b is the text-only Nano, not this Omni model. Check that your runtime handles audio/video input; text and images are the safest path.

### `qwen3.8-flash-next` (Qwen3.8 Flash-Next (125B-A6B))

- Previous `good_for`: Early look at Qwen's next design: excellent at fixing code by itself while still replying quickly.
- Previous `weak_at`: Licence needs a separate deal for companies selling AI access or coding assistants
- Previous `license_note`: Commercial use allowed, but any company running a hosted model API or an AI coding/office-assistant product needs a separate licence from Qwen; show the model name above 100M MAU or US$20M monthly revenue.
- Previous `notes`: params_total_b counts everything in the checkpoint: 125B backbone + 51B n-gram embedding table + 4B MTP. The n-gram table is a lookup and can stay on SSD via mmap (llama.cpp --ple, build b12233 or newer, PR #31185); Unsloth lists about 64 GB RAM+VRAM for 4-bit when doing so. MTP speculative decoding needs Unsloth's llama.cpp fork. Ollama has no "latest" tag; use the explicit tag. Experimental qwen4_exp architecture.

### `qwen3.5-122b-a10b` (Qwen3.5 122B-A10B)

- Previous `good_for`: Largest freely licensed Qwen that fits a 128 GB computer, balanced across images, code and many languages.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official GPTQ-Int4 checkpoint exists (Qwen/Qwen3.5-122B-A10B-GPTQ-Int4) for vLLM/SGLang. For enterprises that cannot accept the Qwen Community licence of Flash-Next, this is the Apache alternative in the same memory class.

### `gpt-oss-120b` (gpt-oss 120B)

- Previous `weak_at`: Weak at fixing bugs in large real-world codebases by itself
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Native MXFP4 experts: the original checkpoint is ~61 GB and fits a single 80 GB GPU or a 96-128 GB Mac/Strix Halo. Reasoning effort low/medium/high; harmony chat format.

### `nemotron-3.5-super-vl-120b-a12b` (Nemotron 3.5 Super VL 120B-A12B)

- Previous `weak_at`: Scores lower on general intelligence tests than others of its size
- Previous `license_note`: Permissive NVIDIA licence: commercial use allowed with no revenue or user caps; keep the licence and notices.
- Previous `notes`: NVFP4 checkpoint targets DGX Spark and Blackwell GPUs. Native MTP head for speculative decoding. ggml-org also publishes a GGUF (mainline llama.cpp support).

### `nemotron-3.5-bolt-74b-a9b` (Nemotron 3.5 Bolt 74B-A9B)

- Previous `license_note`: Permissive NVIDIA licence: commercial use allowed with no revenue or user caps; keep the licence and notices.
- Previous `notes`: QAT-native: the "24GB" release uses IQ2 2-bit weights trained for that precision (~24.6 GB). Use the official 24GB GGUF or Ollama tag (25 GB); do not apply your own 2-bit quant to the BF16 weights. BF16 reference weights are ~150 GB. LiLiCorr DFlash drafter available for speculative decoding.

### `mistral-small-4-119b` (Mistral Small 4 119B)

- Previous `good_for`: Freely licensed European all-rounder that can answer instantly or reason first, with quick replies for its size.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official checkpoint is FP8 (~119 GB); NVFP4 version also published. Merges Mistral's Instruct, Magistral (reasoning) and Devstral lines into one model. reasoning_effort "none" or "high". Despite the name it is a large model.

### `mistral-medium-3.5-128b` (Mistral Medium 3.5 128B)

- Previous `weak_at`: Licence forbids use by companies earning over $20M a month
- Previous `license_note`: Not usable by companies (or employees of companies) with more than US$20M global monthly revenue without a commercial licence from Mistral. Check before enterprise use.
- Previous `notes`: Official checkpoint is FP8. Dense 128B is slow on unified-memory machines (all 128B weights are read per token). Mistral fixed a config entry that hurt long-context quality after release; re-download older copies. Supersedes Devstral 2 123B (same architecture, same licence).

### `apertus-1.5-70b` (Apertus 1.5 70B)

- Previous `good_for`: Largest fully open European model, with public training data, many languages, and image and audio input.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Gated repo (automatic approval). llama.cpp support for the 1.5 multimodal architecture is unconfirmed; Apertus-70B-Instruct-2509 (1.0, text-only) has community GGUFs. Mainly useful where data provenance and EU AI Act transparency matter.

### `step-3.7-flash` (Step 3.7 Flash)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Card: 196B language model + 1.8B vision encoder (HF total includes 3 MTP layers). StepFun publishes its own GGUF (stepfun-ai/Step-3.7-Flash-GGUF), FP8 and NVFP4. llama.cpp named as a supported backend. Step 5 Preview (604B) exists but is a preview under a custom StepFun licence.

### `minimax-m3.1-flash` (MiniMax M3.1 Flash)

- Previous `license_note`: Commercial use needs a one-time notice to MiniMax and a "Built with MiniMax M3.1-Flash" credit; products above US$20M yearly revenue need prior written authorisation.
- Previous `notes`: Quantization-aware trained: NVFP4 routed experts, MXFP8 elsewhere (HF's 220B parameter count reflects packed FP4 storage; card says ~428B). llama.cpp needs PR #31192 (not mainline at time of writing); Unsloth: ~249 GB for UD-Q4_K_XL, ~129 GB for 1-bit. Ollama has only a cloud tag. Supersedes MiniMax M3.

### `glm-5.3-flash` (GLM-5.3-Flash)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the copyright notice.
- Previous `notes`: Main repo is FP8 (~321 GB); BF16 in zai-org/GLM-5.3-Flash-BF16. llama.cpp support (glm5next) merged upstream around 1 Oct 2026 via PR #27773. Very small KV cache makes long agent sessions cheap. Ollama has only a cloud tag.

### `mimo-v2.6-flash` (MiMo-V2.6-Flash)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the copyright notice.
- Previous `notes`: Two post-trained variants: -RL (main) and -MOPD. FP4-packed experts with FP8 elsewhere in the official checkpoint. ggml-org GGUF indicates mainline llama.cpp support. Bigger sibling MiMo-V2.6-Pro (1T/42B) left out to save space.

### `qwen3.5-397b-a17b` (Qwen3.5 397B-A17B)

- Previous `good_for`: Largest freely licensed Qwen, with wide general knowledge and about 200 languages, for very large computers.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Official GPTQ-Int4 checkpoint available. The newer Qwen3.8-2.4T-A95B is left out (custom Qwen3.8-Max licence, 2.4T weights).

### `inkling-2-small` (Inkling 2 Small)

- Previous `good_for`: Freely licensed model close to the best open models, and especially strong at hard programming problems.
- Previous `weak_at`: Mainly English, and needs a test build of the usual local software
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Pre-trained and post-trained natively in NVFP4 (~394 GB checkpoint); an MXFP8 copy exists. llama.cpp needs PR #32187 (inkling2 architecture), per Unsloth; UD-IQ1_S is ~172 GB, UD-Q4_K_XL ~354 GB. Numeric reasoning_effort 0.0-0.99 (default 0.9); whether 0.0 fully disables thinking is not documented. "Small" is relative: the first Inkling is 952B. Released 4-12 Nov 2026.

### `inkling-2-mini` (Inkling 2 Mini)

- Previous `good_for`: Small model built for coding agents and tool use that also reads images, and fits on a single 32 GB machine.
- Previous `weak_at`: Behind Qwen3.8 27B at following long, detailed instructions, and it can get stuck in long reasoning loops
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices. The lab also publishes an acceptable-use policy (for example no automated decisions about people's rights), which is worth reading.
- Previous `notes`: Released 20 Nov 2026 and listed in Ollama. The checkpoint is already compressed (mixed NVFP4 and MXFP8, about 20 GB), so higher precision settings add nothing. The 3.4B "active" figure on the card understates the work: the looped middle layers run three times, so the card gives 5.4B effective parameters per token, which is what the speed estimate uses. The card says the lab's quality index is 20.1 (version 5.0, lab-reported). Limit the output length: the card warns of long reasoning loops, and reasoning cannot be switched off completely. Apple silicon with 32 GB or more, a DGX Spark, or a GPU with 32 GB are the lab's suggested hardware. It is the smaller sibling of Inkling 2 Small and less capable on most of the lab's tests.

### `deepseek-v4.1-flash-1017` (DeepSeek-V4.1-Flash (1017))

- Previous `good_for`: One of the best open models for long solo programming sessions, using very little memory for long chats.
- Previous `weak_at`: Needs a test build of the usual local software
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the copyright notice.
- Previous `notes`: 552B backbone + ~196B Engram lookup tables (params_total_b counts both). Active 8B in prefill, 16B in decode. Weights are FP8 with FP4 experts. Unsloth: run with llama.cpp PR #30817 (deepseek41 branch); Engram tables can sit on SSD; about 305 GB RAM+VRAM for 4-bit, ~122 GB for 1-bit. No Jinja chat template; DeepSeek ships a Python encoder. Ollama is cloud-only. Reasoning effort 1-100.

### `ling-3.1-flash-1019` (Ling-3.1-flash (1019))

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the copyright notice.
- Previous `notes`: Card: 560B total, 25B active (HF count includes the MTP layer). Official checkpoint is FP8. Config default context is 262K; the card states 1M. llama.cpp support status not confirmed beyond the existence of bartowski GGUFs.

### `glm-5.3` (GLM-5.3)

- Previous `good_for`: Z.ai's flagship for long, multi-step programming jobs, and among the best open models at terminal work.
- Previous `license_note`: Commercial use allowed; only model-as-a-service businesses with more than US$10B annual revenue must pass a Z.ai security review first.
- Previous `notes`: Main repo is FP8 (~753 GB); BF16 in zai-org/GLM-5.3-BF16. reasoning_effort low/high/max (default max); pass clear_thinking=true for plain chat. Licence changed from MIT (GLM-5.2) to the GLM-5.3 License, which only restricts MaaS firms above US$10B revenue. Ollama is cloud-only.

### `muse-spark-open-816b-a42b` (Muse Spark Open 816B-A42B)

- Previous `weak_at`: Licence requires showing a "Built with Muse Spark Open" credit
- Previous `license_note`: Commercial use allowed; you must show "Built with Muse Spark Open" and follow Meta's usage policy; model-as-a-service providers above US$20M revenue need a separate agreement.
- Previous `notes`: Gated: manual approval on Hugging Face. Card says 816B (HF safetensors total 822B incl. the 1.8B perception encoder and embeddings). BF16 and NVFP4 checkpoints; Meta quotes 700 GB VRAM for NVFP4. ggml-org also has a GGUF (mainline llama.cpp support). Ollama is cloud-only. AA index about 25, below the Chinese flagships.

### `nemotron-3-ultra-550b-a55b` (Nemotron 3 Ultra 550B-A55B)

- Previous `good_for`: The most transparent very large model: its weights, training data and methods are all public.
- Previous `license_note`: Permissive NVIDIA licence: commercial use allowed with no revenue or user caps; keep the licence and notices.
- Previous `notes`: NVFP4 checkpoint available. Tiny KV cache for its size. Default deployment 256K context, up to 1M. Languages: English, French, Spanish, Italian, German, Japanese, Hindi, Korean, Brazilian Portuguese, Chinese. Ollama is cloud-only.

### `mistral-large-4` (Mistral Large 4 (1T-A52B))

- Previous `good_for`: European flagship fluent in over 160 languages, all EU ones included; Mistral highlights law, finance and security.
- Previous `license_note`: Commercial use allowed, including inside products; any company that runs a model-as-a-service business needs a separate commercial licence (no revenue threshold). Internal use is exempt.
- Previous `notes`: Open weights published 29 Oct 2026 (HF repo created 30 Sep; preview earlier). About 1.05T total, 49B active excluding embeddings. Trained in Mistral's EU datacentres. NVFP4 checkpoint for Blackwell; ggml-org GGUFs exist (mainline llama.cpp). Embedded DSpark draft head. Reasoning effort low/medium/high. AA index 26.

### `kimi-k2.7-code` (Kimi K2.7 Code)

- Previous `license_note`: Commercial use allowed; products above 100M monthly users or US$20M monthly revenue must display "Kimi K2.7 Code" in the UI.
- Previous `notes`: Native INT4 weights (quantization-aware training, group size 32), so a Q4 GGUF is close to lossless: Unsloth says UD-Q8_K_XL is 595 GB, only 10 GB more than UD-Q4_K_XL. Kimi K2 architecture is supported in mainline llama.cpp. Ollama is cloud-only.

### `kimi-k3.1-pro` (Kimi K3.1 Pro)

- Previous `good_for`: The most capable open model at present, best for complex multi-step tasks, programming and pictures.
- Previous `license_note`: Commercial use allowed; model-as-a-service businesses above US$20M revenue per 12 months need a separate agreement; products above 100M MAU or US$20M monthly revenue must show the model name. Internal use exempt.
- Previous `notes`: Weights released 2 Nov 2026 (API 23 Oct). MXFP4 weights from quantization-aware training (~1.5 TB). Replaces the full-attention MLA layers of Kimi K3 with sparse-attention layers, so existing Kimi K3 llama.cpp support does not cover it. For local use today, Kimi K3 has unsloth/Kimi-K3-GGUF. reasoning_effort low/high/max. Ollama is cloud-only.

### `qwen3-embedding-0.6b` (Qwen3 Embedding 0.6B)

- Previous `good_for`: Small, fast way to make documents searchable by meaning in many languages; runs fine without a graphics card.
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Supports instruction-prefixed queries and Matryoshka output sizes (up to 1024 dims). Official GGUF from Qwen.

### `qwen3-embedding-8b` (Qwen3 Embedding 8B)

- Previous `weak_at`: Slow and heavy for indexing large document collections
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: Up to 4096-dim output with Matryoshka truncation. Pair with Qwen3-Reranker for best RAG quality. Newer multimodal siblings exist (Qwen3-VL-Embedding-2B/8B, Jan 2026).

### `embeddinggemma-2` (EmbeddingGemma 2)

- Previous `weak_at`: Each item you index can be at most about 6,000 words
- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: 740M total = 270M text backbone + 170M vision + 300M audio encoders that load only when needed (params_active_b = text-only). 768-dim output, Matryoshka 128-768. Ollama also has embeddinggemma-2:270m (text only). 100+ languages.

### `qwen3-reranker-0.6b` (Qwen3 Reranker 0.6B)

- Previous `license_note`: Permissive: commercial use is allowed for companies of any size; keep the licence and notices.
- Previous `notes`: This is a reranker, not an embedder: it scores query-passage pairs. llama-server supports it with --reranking. 4B and 8B versions exist for higher accuracy.

## Update 2026-12-11

Checked on 2026-12-11 with the same method as above (Hugging Face API safetensors counts, `config.json`, model cards and `LICENSE` files, the Artificial Analysis leaderboard data, llama.cpp on GitHub, ollama.com tag pages, OpenRouter). The file now has 61 entries: 56 chat/vision models and 5 embedding/reranker models. Research for the very large models and for the small/mid candidates was split into two passes; their notes follow below, after the three entries written directly in this pass.

### What changed

**Added (10).**

| id | size | why it was added |
|---|---|---|
| `nanbeige4.3-3b` | 4.17B stored, 22 layers run twice (6.8B effective) | Requested. AA v5.0.2 14.9, far above every other model under 5B (LFM3 1.7B 6.0, Gemma 4 E4B 4.8). Apache-2.0. |
| `qwen4-35b-a3b` | 56.8B stored incl. 20.5B n-gram table, 3B active | Requested. AA 22.9 (default effort "high"); replaces `qwen3.6-35b-a3b`. |
| `nanbeige4.3-33b` | 33.1B dense | Sibling (teacher) of the 3B, released 24 Oct and missed in the November pass. AA 20.4; best open model up to 45B on AA's Terminal-Bench 4.1 (29.3%). |
| `ling-3.2-air` | 127.9B, 5.5B active | AA 23.4, MIT; best freely licensed model in the ~120-180B class. |
| `bienenelfe-1.1` | 75.1B, 3.44B active | Aleph Alpha's German/English model (23 Nov), Apache-2.0, EU lab; fills the German-language specialist slot. No AA score. |
| `hy4-flash` | 220.3B incl. 63.4B Engram table, 11.3B active | AA 24.3. Left out in November for lack of llama.cpp support; mainline support landed on 25 Nov. |
| `ling-3.2-flash` | 572.6B, 25B active | AA 32.7; replaces `ling-3.1-flash-1019`. |
| `hy4-774b` | 774.4B, 49B active | AA 34.6, third-best open model. Open weights public on 20 Nov. Mainline llama.cpp does not support this final checkpoint yet (included on the same logic as Kimi K3.1 Pro). |
| `ergo-1.1t` | 1,105.6B, 55B active | AA 38.0, second-best open model (Amazon, 1 Dec). Mainline llama.cpp since 2 Dec. |
| `mistral-multimodal-embed-1b` | 1.24B | Mistral's text-to-image/video embedder (Apache-2.0, 36 languages incl. German and Swedish). |

**Removed (2), each superseded in the same family and size class.**
- `qwen3.6-35b-a3b` → `qwen4-35b-a3b`. Same lab, same 35B-A3B shape (40 layers, 10 of them full attention with 2 KV heads, 256 experts with 8 routed + 1 shared), same Apache-2.0 licence and the same KV cost per token (20,480 B). Qwen4 scores 22.9 on AA against an estimated 9.5, adds a 1M-token context, and its lab API is cheaper ($0.06/$0.36 vs $0.375/$2.25 per MTok). Its `api_open` entry was removed too.
- `ling-3.1-flash-1019` → `ling-3.2-flash`. Same lab, same 560B-A25B design (63 Kimi Delta Attention + 9 MLA layers), same MIT licence, AA 32.7 vs 29.6, now also reads images and video. Its `api_open` entry and its `overrides.json` entry were removed.

Nothing else was removed. Older entries stay where they remain a sensible choice.

**Code touched because of the removal.** The Learn chapters on speed and on mixture-of-experts models (`src/learn.js`) used `qwen3.6-35b-a3b` as their example; they now use `qwen4-35b-a3b`. Because Qwen4 has a lookup table that can stay on disk, the two "read per token" figures there now divide by the resident parameter count (`params_resident_b`, falling back to `params_total_b`), matching how the weights figure next to them is already computed. README: model counts updated to about 55 text and vision models and 37 media models.

### Quality index in this update

- Artificial Analysis now publishes **Intelligence Index v5.0.2** ("Terminal-Bench 4.1 replaces Terminal-Bench 4.0, and FrontierCode-AA 2.0 is regraded"). v5.0.1 is no longer shown.
- For the 20 existing entries that appear on the 2026-12-11 page, v5.0.2 equals the stored v5.0.1 value within 0.15 (for example Kimi K3.1 Pro 46.5 → 46.6, DeepSeek V4.1 Flash high 28.6 → 28.7, Qwen3.8 Flash-Next 28.6 → 28.5, Mistral Large 4 high 26.1 → 26.1, Gemma 4 31B 4.4 → 4.4). The new values were therefore stored as `artificial-analysis` without adjustment.
- New values (default mode): Ergo 38.0, Hy4 34.6, Ling 3.2 Flash 32.7, Hy4 Flash 24.3, Ling-3.2-air 23.4, Qwen4 35B-A3B 22.9 (High; Xhigh 24.7, Low 22.8, non-reasoning 13.7), Nanbeige4.3-33B 20.4, Nanbeige4.3-3B 14.9. Bienenelfe 1.1 is not on AA (`null`).
- Not changed in this update, for the next full refresh: AA now publishes Gemma 4 26B-A4B (Reasoning) at 4.0, where the file has the sub-score estimate 5.3; AA now lists Inkling 2 Mini at 20.1 (same value, so its source could become `artificial-analysis`); AA marks Qwen3.8 27B as deprecated and no longer shows it on the leaderboard page (the stored 20.1 is a 19 Nov reading); Ling 3.1 Flash is no longer shown.

### Conventions used for the new entries

- **Looped models.** Nanbeige4.3 3B runs its 22 layers twice per token (`num_loops: 2`). `params_active_b` = 6.8, computed as 2 × 3.15B non-embedding parameters + 0.51B output head (the card only says "3B non-embedding"); this follows Inkling 2 Mini, whose effective count also counts repeated passes. The KV figure counts both passes because llama.cpp's `src/models/nanbeige.cpp` (master, read 2026-12-11) gives every pass its own cache slot ("each slot still has its own KV index"). Tier `tiny` by stored size (4.17B), like Gemma 4 E4B.
- **Lookup tables on SSD.** Qwen4 35B-A3B: 10,000,000 × 2,048 = 20.48B n-gram parameters at layer 2, so `params_resident_b` 36.3 (56.82 − 20.48). Unsloth's guide keeps it on SSD with `--ple <file>` or `-ot per_layer_token_embd=CPU`; Ollama's default `qwen4:35b-a3b` download (36-37 GB) keeps it in memory. Hy4 flash: 63.4B Engram table, `params_resident_b` 156.9.
- **Natively low-precision checkpoints (new).** Ergo (MXFP4 experts, 625,993,710,592 bytes / 1,105.55B params = 4.53 bits → `native_bits` 4.5), Ling 3.2 flash and air (FP8 → 8.2), Bienenelfe 1.1 (FP8 with 128×128 blocks, 72.7B FP8 + 2.4B BF16 parameters → 8.2).
- **Namespaced Ollama tag.** Nanbeige publishes under ollama.com/nanbeige. There is no `latest` tag, so the entry uses `nanbeige/Nanbeige4.3-3B:q6_k`, the lab's recommended tier (tags bf16, q8_0, q6_k, q4_k_m checked).
- **Embedding entries.** `mistral-multimodal-embed-1b` has `context_max: null` (Mistral sets no text length limit and truncation is off) and, like the other embedders, no `api_open` entry.

### KV formulas (new entries)

| id | formula | bytes/token |
|---|---|---|
| nanbeige4.3-3b | 22 layers × 2 loop passes × 2 × 8 × 128 × 2 (full GQA; 90,112 if a runtime shared one cache across passes) | 180,224 |
| qwen4-35b-a3b | 10 of 40 × 2 × 2 × 256 × 2 (+~0.6 KB indexer key, not counted) | 20,480 |
| nanbeige4.3-33b | 52 × 2 × 8 × 128 × 2 | 212,992 |
| ling-3.2-air | MLA 7 × (512 + 64) × 2; 35 KDA layers fixed | 8,064 |
| bienenelfe-1.1 | 4 own-cache sparse layers (10 sparse, 6 reuse another layer's cache) × 2 × 4 × 128 × 2; 40 sliding layers (513 tokens) ~42 MB fixed | 8,192 |
| hy4-flash | MLA 12 sparse layers × (512 + 64) × 2; 30 sliding layers ~17.7 MB fixed | 13,824 |
| ling-3.2-flash | MLA 9 × (512 + 64) × 2; 63 KDA layers fixed | 10,368 |
| hy4-774b | MLA 78 × (512 + 64) × 2 (indexer keys ~5 KB, not counted) | 89,856 |
| ergo-1.1t | 16 full of 64 × 2 × 8 × 128 × 2; 48 sliding layers (512 tokens) ~101 MB fixed | 65,536 |
| mistral-multimodal-embed-1b | embedding model, no cache | null |

### `qwen4-35b-a3b` (Qwen4 35B-A3B)

**Sources:** https://huggingface.co/Qwen/Qwen4-35B-A3B (README, `config.json`, `LICENSE` = Apache 2.0 text), HF API (created 2026-12-03, safetensors 56,823,261,843 BF16), https://huggingface.co/blog/qwen4 (published 4 Dec 2026), https://unsloth.ai/docs/models/qwen4 (updated 8 Dec), https://ollama.com/library/qwen4 and /tags, https://huggingface.co/api/models/unsloth/Qwen4-35B-A3B-GGUF/tree/main?recursive=true, https://huggingface.co/api/models/ggml-org/Qwen4-35B-A3B-GGUF/tree/main, AA leaderboard data.

- **Architecture (card + config):** 40 layers in 10 × (3 Gated DeltaNet + 1 Qwen Sparse Attention); QSA 16 Q / 2 KV heads, head_dim 256, RoPE on 64 dims; indexer MQA 4 heads / 1 key head, dim 128, compress ratio 4, budget 2,048 tokens; 256 experts, 8 routed + 1 shared, expert dim 512; gated residual with 4 branches; 1 MTP layer (2B). Card: "35B with 3B activated, plus 20B n-gram embedding and 2B MTP". The HF blog says "~3.8B active"; the entry keeps the card's 3B (my own count of the per-token weights, including the output head, also gives about 2.9-3B).
- **Context:** 1,048,576 native (card and config). **Modalities:** text, image, video (27-layer ViT). **Thinking:** `reasoning_effort` xhigh / high (default) / low / off, so `optional`.
- **Local runtimes:** llama.cpp mainline (Unsloth: support from PR #33626 onward; HF blog: day-0 support), Ollama `qwen4:35b-a3b` (36-37 GB; bf16 114 GB; nvfp4 and MLX tags; none cloud-only), LM Studio, MLX. Unsloth UD-Q4_K_XL = 24.72 GB main file + 11.52 GB n-gram table file (IQ4_NL); Unsloth memory table: 4-bit 21-25 GB, 8-bit 41 GB, with the table on SSD. ggml-org Q4_K_M ≈ 32.9 GB in three shards.
- **Evidence for `good_for`** ("replies quickly, scores above Qwen3.8 27B overall, strong at office tasks with tools"): 3B active; AA v5.0.2 22.9 vs Qwen3.8 27B 20.1 (v5.0.1); AA-Briefcase 1491 (Inkling 2 Mini 1263, Nanbeige4.3-33B 1162), AutomationBench-AA 56.4%. Qwen's own numbers (via Unsloth): DeepSWE v1.1 61.8 vs Qwen3.8 Flash-Next 58.7, APEX-Agents v1.1 59.0, GPQA 86.9. The benchmark image on the card (`score.png` on Alibaba's CDN) could not be downloaded (TLS error), so the card's own chart was not read.
- **Evidence for `weak_at`** ("behind Nanbeige4.3 33B and Qwen3.8 Flash-Next at long command-line programming jobs"): AA Terminal-Bench 4.1 11.1% at high (21.2% at xhigh, Qwen's figure) vs Nanbeige4.3-33B 29.3% and Qwen3.8 Flash-Next 24.2%.
- **Uncertain:** active parameters (card 3B vs blog 3.8B); the speed benefit of keeping the n-gram table on SSD is not measured independently.

### `nanbeige4.3-3b` (Nanbeige4.3 3B)

**Sources:** https://huggingface.co/Nanbeige/Nanbeige4.3-3B (README, `config.json`; created 2026-12-08; safetensors 4,169,800,704 BF16; no `LICENSE` file, Apache-2.0 from the card metadata), https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF (README; files BF16 8.34 GB, Q8_0 4.43 GB, Q6_K 3.72 GB, Q4_K_M 2.79 GB), https://ollama.com/nanbeige/Nanbeige4.3-3B/tags (bf16, q8_0, q6_k, q4_k_m), https://raw.githubusercontent.com/ggml-org/llama.cpp/master/src/models/nanbeige.cpp, AA leaderboard data. Sibling repos: -FP8, -INT8, -INT4, -Dflash2 (draft model for speculative decoding).

- **Architecture:** `NanbeigeForCausalLM` (custom code in Transformers), 22 layers, hidden 3,072, 48 Q / 8 KV heads, head_dim 128, full attention, `num_loops: 2`, vocab 166,144 (untied output head), context 524,288 (card and config).
- **Local runtimes:** llama.cpp mainline has a `nanbeige` architecture with loop support (README: "Requires llama.cpp >= v0.4.0"); Ollama (lab namespace), LM Studio. The lab's Q6_K and Q4_K_M files were made with "sensitivity-aware mixed precision" and "QAD + Online RL-QAT under quantized KV cache" (q8_0/q5_1 and q5_1/q5_1 K/V); the lab recommends Q6_K for 8-16 GB devices. The released safetensors are BF16, so no `native_bits` override.
- **Evidence for `good_for`:** AA v5.0.2 14.9 (AutomationBench-AA 58.2%, AA-Omniscience accuracy 19.1%) vs LFM3 1.7B 6.0 and Gemma 4 E4B 4.8. Lab table (thinking mode): Terminal-Bench 2.1 68.57, SWE-bench Pro 67.85, Toolathlon-verified 64.80, BrowseComp 48.83, average 50.67 vs 30.72 for Qwen3.5 9B and 39.25 for Spark X2.6-4B.
- **Evidence for `weak_at`:** card language tags `en`, `zh` only (no German or Swedish tests); the card recommends output budgets of 65,536 (agent tasks) to 131,072 tokens (reasoning), and AA notes very long outputs for its 33B sibling.
- **Lab:** the card's contact address is at kanzhun.com; the entry uses "Nanbeige", as AA does.

### `bienenelfe-1.1` (Bienenelfe 1.1, Aleph Alpha)

**Sources:** https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1 (README, `config.json`, `LICENSE` Apache 2.0, `RESPONSIBLE_USE.md`; created 2026-11-20; safetensors 75,112,665,344 = 72.72B F8_E4M3 + 2.39B BF16; 77.5 GB), https://aleph-alpha.com/en/blog/bienenelfe-1-1/ (dated 23 Nov 2026), https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1-GGUF (README; IQ1_M 16.58 GB, IQ2_XXS 18.94, IQ2_XS 21.34, Q3_K_M 35.98, IQ4_XS 40.18, Q4_0 42.63, Q4_K_M 45.51, Q5_K_M 53.39, Q6_K 61.77, Q8_0 79.95 GB), https://github.com/ggml-org/llama.cpp/pull/32891 (GitHub API: open, not merged, last updated 2026-12-11), ollama.com/library/bienenelfe (404).

- **Architecture (card + config):** `Kolibri1_1ForCausalLM`, 50 layers (2 dense + 48 MoE), hidden 2,560, 48 Q / 4 KV heads, head_dim 128, 4:1 sliding-window (512 + current token) to sparse ("indexed") attention; `kv_source_layers` shows layers 9, 14 and 49 reuse layer 4's cache and 34, 39, 44 reuse layer 29's, so 4 sparse layers (4, 19, 24, 29) own a growing cache; RoPE only in the sliding layers; 384 routed experts, 6 selected + 1 shared; `kv_cache_qat: true`. Card: 75B total, 3.44B active (3,439,874,304), context 262,144 native, up to 1,048,576 by extrapolation (lab recommends ≤262,144 for complex tasks). Reasoning effort low/medium/high, or `none` / `enable_thinking=false`. Tool calling yes.
- **Languages:** German and English only, by design ("depth over breadth"); German-tailored tokenizer. Signatory of the EU GPAI Code of Practice.
- **Evidence for `good_for`** (lab table, Aleph Alpha's own benchmark mix, unquantized model in vLLM): Overall (DE) 74.2 vs Qwen3.6 35B-A3B 67.4, Gemma 4 26B-A4B 66.1, gpt-oss-120b 65.1, Nemotron 3.5 Lightning 62.4, Mistral Small 4 58.3; behind Qwen3.8 27B (79.2) and Qwen3.8 Flash-Next (81.8). Overall 73.2 (EN 72.2). Blog: "the strongest model in its weight class (3-4B active parameters) in both English and German", 3.4× less GPU time per task than Bienenelfe 1.0. KV 8,192 B/token supports "little memory for long texts".
- **Evidence for `weak_at`:** language list (card); llama.cpp PR #32891 still open, and the GGUF card says "llama.cpp can't load Bienenelfe 1.1 until ggml-org/llama.cpp#32891 merges". (The blog says it "now ships with official GGUF quantizations and a llama.cpp implementation", which refers to that PR.)
- **Name:** the architecture is called Kolibri 1.1 and STACKIT's price list shows "Aleph Alpha Kolibri 1.1"; third-party pages describe Kolibri 1.1 with the same date and figures. Aleph Alpha's own pages use Bienenelfe 1.1. Treated as the same model; not confirmed by the lab.
- **Quality index:** `null`. AA has no record; the lab reports AA-Omniscience accuracy 17.3 and hallucination rate 38.9 from its own runs, too few sub-scores for the regression estimate used elsewhere.
- **Bienenelfe 1 (2 Oct 2026)** was not in the November file and is not added now; 1.1 replaces it.

### Very large models (research pass notes)

Checked on 2026-12-11. Everything below was read today from the Hugging Face API (`/api/models/<repo>?expand[]=safetensors&expand[]=createdAt`, `/commits/main`), each repo's `config.json`, `model.safetensors.index.json`, README and LICENSE, the llama.cpp GitHub API (PRs, releases, master source files), ollama.com library pages, the Artificial Analysis (AA) leaderboard and provider pages (data embedded in the pages), OpenRouter's models and per-provider endpoints APIs, and the EU host catalogues listed under prices.

#### Recommendation

| id | action | why |
|---|---|---|
| `ergo-1.1t` | **add** | AA v5.0.2 38.0, second-best open model. Mainline llama.cpp support merged 2 Dec (in v1.1.1, 4 Dec); ggml-org GGUF. |
| `ling-3.2-flash` | **add, replacing `ling-3.1-flash-1019`** | Same 560B-A25B KDA+MLA design, AA 32.7 vs 29.6, adds image/video input. Same MIT licence. |
| `ling-3.2-air` | **add** | AA 23.4 at 128B / 5.5B active, MIT. Second only to Qwen3.8 Flash-Next in the ~120-180B class, and the best freely licensed model there. Caveat: llama.cpp RoPE bug (below). |
| `hy4-flash` | **add** | The blocker from last time is gone: mainline llama.cpp has supported `hy_v4_flash` (text and vision) since 25 Nov; bartowski GGUFs made with mainline b12843. Engram table is read lazily from disk by llama.cpp. |
| `hy4-774b` | **add** (same logic as Kimi K3.1 Pro: near the top of the AA list) | AA 34.6, third-best open model. But no mainline llama.cpp support for the final `HYV4VLForConditionalGeneration` checkpoint; GGUFs need a closed/unmerged PR branch. |
| `ernie-5.5-flash-preview` | **hold (not added)** | AA 31.3 and Apache-2.0, but Baidu calls it an intermediate post-training checkpoint with an official release to follow, and llama.cpp support is still two open PRs (#31925, #33875). Re-check when either the final release ships or a PR merges. |

ERNIE was not added; it is listed under "Left out this round" at the end of this update.

The older sections above were left as they were; the convention changes this implies (new natively low-precision checkpoints, new SSD lookup tables, new licences, Hy4 flash and Hy4 no longer left out) are listed in this update.

#### Quality index (AA Intelligence Index v5.0.2, read 2026-12-11)

Source: https://artificialanalysis.ai/leaderboards/models (embedded data). Each model has a single AA variant (all reasoning, default settings). Top open-weights list today: Kimi K3.1 Pro 46.55, **Amazon Ergo 38.02**, **Tencent Hy4 34.57**, **Ling 3.2 Flash 32.66**, DeepSeek V4.1 Flash 1017 (Max) 32.40, **ERNIE 5.5 Flash Preview 31.29**, Inkling 2 Small 30.68, MiMo-V2.6-Pro 29.94, MiniMax-M3.1-Flash 29.06, DeepSeek V4.1 Flash 1017 (High) 28.74, ... **Tencent Hy4 Flash 24.30**, **Ling-3.2-air 23.44**. Existing entries move by ≤0.15 between v5.0.1 and v5.0.2 (Kimi 46.5 → 46.55, DeepSeek High 28.6 → 28.74). Ling 3.1 Flash is no longer on the leaderboard page.

Not in scope but worth a look: **Qwen4 35B A3B** scores 24.71 (Xhigh) / 22.94 (High) on v5.0.2, above Ling-3.2-air and Hy4 flash; mainline llama.cpp added it in v1.1.1 (4 Dec).

---

#### `ergo-1.1t` (Amazon Ergo 1.1T-A55B)

**Sources:** https://huggingface.co/Amazon-FMR/Ergo (README, config.json, LICENSE.md, chat_template.jinja), https://huggingface.co/Amazon-FMR/Ergo-bf16, https://huggingface.co/Amazon-FMR/Ergo-mxfp8, https://huggingface.co/Amazon-FMR/Ergo-dspark, https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html, transformers reference `configuration_ergo.py` / `modeling_ergo.py` at commit b14a23d (linked from the llama.cpp PR), https://github.com/ggml-org/llama.cpp/pull/33485, https://huggingface.co/ggml-org/Ergo-GGUF, https://huggingface.co/antirez/ergo-gguf, https://ollama.com/library/ergo and /tags.

- **Release:** card "Release date December 1, 2026"; Bedrock launch 1 Dec; HF repo created 23 Nov (private), first public commit "Amazon Ergo release" 1 Dec 17:33 UTC.
- **Params:** HF safetensors 1,105,550,933,760 (MXFP4 repo and BF16 repo identical). Card: 1.1T total, 55B active, 256 routed experts (8 active) + 1 shared, 1 dense layer.
- **Architecture:** 64 layers, 64 query heads, 8 KV heads, head_dim 128, `global_attention_every_n_layers` 4, `local_attention_window` 512. Per `configuration_ergo.py`, layer i is full attention when (i+1) % 4 == 0, so 16 full-attention layers (no position embeddings) and 48 sliding-window layers (RoPE).
- **KV:** 16 × 2 × 8 × 128 × 2 = **65,536 B/token**. Sliding-window layers: 48 × 512 × 2 × 8 × 128 × 2 = 100,663,296 B ≈ 101 MB fixed.
- **Context:** 1,048,576 (card and config). Max output 128K.
- **Modalities:** text only (card limitation "cannot read images"; Bedrock input Text).
- **Thinking:** `always`. Card: "Fixed reasoning effort: Amazon Ergo always reasons." Bedrock accepts reasoning_effort low/medium/high/xhigh/max, and "none" returns 400. The chat template does have an undocumented `enable_thinking=false` branch (pre-fills an empty reasoning block); not used for the classification because the lab says it always reasons.
- **Tool use:** yes (template tool definitions; Bedrock client-side tools).
- **Precision:** main repo MXFP4 routed experts, rest BF16/F32; 625,993,710,592 bytes → 4.53 bits/param → override `native_bits: 4.5`. MXFP8 (1.17 TB) and BF16 (2.22 TB) repos also published. Ergo-dspark is a separate 3.24B BF16 speculative-decoding draft model.
- **Licence (LICENSE.md, Amazon Ergo Open-Weights License):** free; use, modify, redistribute, sell. Conditions: include the licence; follow the attached Acceptable Use Policy (no illegal use, disinformation, privacy violations, violence, CSAM, harassment, security attacks, IP infringement, spam, circumventing safety measures; not intended for under-18s; licensee must disclose risks to end users; not validated for EU AI Act high-risk uses; human oversight for consequential decisions). §3: if the licensee or affiliates run a Model-as-a-Service business and aggregate gross revenue exceeds US$20M in any 12 months, a separate written agreement with Amazon is needed before offering the model in that business; internal use, research, non-MaaS commercial use and use as a feature of one's own product are exempt. §4: no reverse engineering of training data. Licensor is Amazon Media EU S.à r.l. for EEA/CH/UK licensees. No country exclusions, no attribution/UI-credit clause.
- **Local runtime:** llama.cpp PR #33485 "model: support Amazon-FMR/Ergo" merged 2026-12-02; release v1.1.1 (2026-12-04) lists Ergo and contains the merge commit (GitHub compare: v1.1.1 is ahead of 9b4a75c). ggml-org/Ergo-GGUF: 7 shards, MXFP4 experts + BF16 rest, ~622 GB, "Requires a llama.cpp build that includes PR 33485". PR test: 8× RTX PRO 6000, tg128 23.3 t/s. antirez/ergo-gguf: one 368 GB IQ2_XXS/Q2_K file for the separate DwarfStar (ds4) runtime with SSD streaming, not llama.cpp. Open follow-ups: #33735 (per-layer expert count), #34342 (FP16 overflow guard in ReLU² FFN) — possible backend-specific issues. No unsloth or bartowski GGUF yet. Ollama: `ergo:cloud` only → `ollama_tag: null`.
- **Evidence for good_for ("second only to Kimi K3.1 Pro ... long programming jobs on its own"):** AA v5.0.2 38.02 (second open). AA sub-scores: Terminal-Bench 4.1 49.0% (second open after Kimi 68.2%), AA-Briefcase 1630 (Kimi 1666), FrontierCode 2.0 28.8% (second open after Hy4 31.2%), AA-Omniscience non-hallucination 77.4% (highest among open models scoring above 25 on the index). Card: FrontierSWE v2 31.5 (best open in Amazon's table), DeepSWE 74.2, Terminal-Bench 4.0 46.2, FMR-Bench AI SWE 65.4 (internal).
- **Evidence for weak_at ("text only, weaker at science and general knowledge"):** card limitations ("lower relative scores on general knowledge and scientific reasoning benchmarks", text only). AA HLE-Diamond 20.5% vs Hy4 32.7%, Inkling 2 Small 28.7%, Kimi 37.3%; AA-Omniscience accuracy 34.0% vs Hy4 50.0%.
- **Uncertain:** whether all llama.cpp backends handle the ReLU² FP16 overflow (PR #34342 open).

#### `ling-3.2-flash` (Ling-3.2-flash)

**Sources:** https://huggingface.co/inclusionAI/Ling-3.2-flash (README, config.json, chat_template.jinja, safetensors index), https://huggingface.co/Xylolabs/Ling-3.2-flash-GGUF, https://github.com/ggml-org/llama.cpp/pull/29151, https://github.com/ggml-org/llama.cpp/pull/33360, https://github.com/ggml-org/llama.cpp/issues/33079.

- **Release:** HF repo created and first commit 2026-12-07 (open weights). OpenRouter has served it since 2026-11-13 (slug `inclusionai/ling-3.2-flash-20261113`). `released: 2026-12`.
- **Params:** HF 572,572,234,288 (FP8 E4M3 570.6B + BF16 1.9B). Card: 560B total, 25B active; checkpoint includes MTP weights and the 27-block vision tower.
- **Architecture:** `BailingMoeV3VLForConditionalGeneration`; text config 72 layers, `layer_group_size` 8 → card "63 KDA + 9 Gated MLA (7:1)", 4 dense layers, 512 routed experts (8 active) + 1 shared, kv_lora_rank 512, qk_rope_head_dim 64.
- **KV:** MLA 9 × (512 + 64) × 2 = **10,368 B/token**; 63 KDA layers fixed state.
- **Context:** card 1M (YaRN factor 4 via override args); config `text_config.max_position_embeddings` 262,144 with no rope scaling. Entry uses 1,048,576 as for Ling 3.1.
- **Modalities:** text, image, video (card).
- **Thinking:** optional (`enable_thinking` false → "detailed thinking off"; default on). Tool use: yes (ling3 parser).
- **Precision:** FP8 block-wise; 574,656,388,192 bytes = 8.03 bits/param → override `native_bits: 8.2` (project convention for FP8, same as Ling 3.1).
- **Licence:** HF metadata and README front matter "license: mit". The repo has **no LICENSE file**, so the MIT text itself could not be read. Same treatment as before (permissive, keep copyright notice).
- **Local runtime:** the `bailingmoe3` architecture (Ling 3.0 VL, KDA + MLA + vision) has been in mainline llama.cpp since PR #29151 (merged 2026-09-24). Open issue #33079: Ling 3.x **VL** GGUFs made with the mainline converter rotate RoPE with half-split pairs while the model uses adjacent pairs, causing repetition loops after ~5-15K tokens (reports on HIP, Vulkan, NVIDIA). Converter fix PR #33360 is open; existing VL GGUFs must be re-converted. Xylolabs/Ling-3.2-flash-GGUF (created 2026-12-09) was converted with PR #33360 applied and "runs on stock llama.cpp b13072"; text only (no mmproj). Sizes: Q4_K_M 345.8 GB, IQ4_XS 317.9 GB, IQ3_M 264.1 GB, Q8_0 599.6 GB. No unsloth/bartowski/ggml-org GGUF yet. No Ollama library page (ling, ling3.2, ling-3.2 → 404).
- **Evidence for good_for ("long professional documents, scanned pages with tables and formulas, reports"):** card: OmniDocBench 1.5 92.1 (highest of seven compared), GDP.pdf all-pass 24.8% (from 12.6%), AA-Briefcase Elo 1534. AA sub-scores: GDP.pdf 24.8% (third open after Kimi 31.4%, Inkling 25.2%), AA-Briefcase 1534 (fifth open), Terminal-Bench-Science 19.0% (third open).
- **Evidence for weak_at ("hardest programming problems"):** AA FrontierCode 2.0 17.4% vs Inkling 2 Small 25.4%, DeepSeek V4.1 (Max) 28.2%, Hy4 31.2%. (Card DeepSWE 72.1 is good, so the claim is limited to the hardest problems.)
- **Replaces** `ling-3.1-flash-1019` (also remove its `api_open` entry and its `native_bits` override).

#### `ling-3.2-air` (Ling-3.2-air)

**Sources:** https://huggingface.co/inclusionAI/Ling-3.2-air (README, config.json, chat_template.jinja, commits), https://huggingface.co/bartowski/Ling-3.2-air-GGUF, https://huggingface.co/Xylolabs/Ling-3.2-air-GGUF, https://github.com/ggml-org/llama.cpp/issues/33079.

- **Release:** repo created and first commit 2026-11-23; OpenRouter since 2026-11-25.
- **Params:** HF 127,920,654,544. Card: 124B total, 5.5B active (HF adds MTP layer and vision tower).
- **Architecture:** same `BailingMoeV3VL` design as Ling-3.0-flash-VL: 42 layers, `layer_group_size` 6 → card "35 KDA + 7 Gated MLA (5:1)", 2 dense layers, 512 experts (8 active) + 1 shared, kv_lora_rank 512, rope 64, `num_nextn_predict_layers` 1.
- **KV:** MLA 7 × (512 + 64) × 2 = **8,064 B/token**.
- **Context:** card recipe 262,144; config `text_config` 262,144; on 2026-12-07 the lab added top-level YaRN (factor 4) with `max_position_embeddings` 1,048,576 (commit "Add YaRN rope scaling for 1M context"). The card never states 1M, existing GGUFs predate the change and OpenRouter serves 262K, so the entry uses **262,144**. Switch to 1,048,576 if you prefer the config.
- **Modalities:** text, image, video. **Thinking:** optional (default on). **Tool use:** yes.
- **Precision:** FP8; 129,263,339,472 bytes = 8.08 bits/param → `native_bits: 8.2`.
- **Licence:** "license: mit" in metadata/README; no LICENSE file in the repo.
- **Local runtime:** bartowski/Ling-3.2-air-GGUF made with mainline b12600, 63 GGUF files + mmproj (bf16/f16); Q4_K_M 80.39 GB, Q8_0 135.63 GB, bf16 255.09 GB. **Affected by issue #33079** (repetition loops after ~5-15K tokens; the issue names bartowski Q4_K_M explicitly; a tester's patched build fixed an AIME run that looped unpatched). bartowski's repo was last changed 2026-11-23, so not re-converted. Xylolabs/Ling-3.2-air-GGUF re-uploaded Q4_K_M on 2026-12-08 but does not say whether it includes the fix. Once PR #33360 merges, GGUFs need re-conversion (or a runtime fix like the diff in #33079). No Ollama page.
- **Evidence for good_for ("freely licensed, quick, multi-step tasks with tools, fits 128 GB"):** MIT; 5.5B active; AA AutomationBench-AA 60.8% (Qwen3.8 Flash-Next 55.9%), AA-Briefcase 1336; card AutomationBench-AA 61% (from 15.7% for Ling-3.0-flash-VL), Terminal-Bench 4.0 27%; Q4_K_M 80 GB.
- **Evidence for weak_at ("hard programming problems and expert-level questions"):** AA FrontierCode 2.0 8.1% vs Qwen3.8 Flash-Next 27.1%; HLE-Diamond 10.6% vs 16.3%; AA-Omniscience accuracy 24.0%.
- **Similar-size check:** reads differently from `qwen3.8-flash-next` (coding, restrictive licence) and `qwen3.5-122b-a10b` (Apache, images/multilingual).

#### `hy4-774b` (Hy4 770B-A49B)

**Sources:** https://huggingface.co/tencent/Hy4 (README, config.json, LICENSE, commits), https://technode.com/2026/11/20/tencent-releases-hy4-model-weights-with-million-token-context/, https://github.com/ggml-org/llama.cpp/pull/33997, https://github.com/ggml-org/llama.cpp/pull/32517, https://github.com/ggml-org/llama.cpp/pull/28127, https://huggingface.co/AngelSlim/Hy4-GGUF, https://huggingface.co/Xylolabs/Hy4-GGUF, https://huggingface.co/ChuckMcSneed/Hy4-GGUF, https://ollama.com/library/hy4 and /tags.

- **When the weights became public: Friday 20 Nov 2026.** HF repo created 2026-10-29 (private); the earliest commit in its history is 2026-11-20 03:05 UTC; TechNode's article of 20 Nov says Tencent released the weights "on Friday", following the hosted launch on 4 Nov (OpenRouter slug `tencent/hy4-20261104`). Xylolabs/Hy4-GGUF was created 2026-11-20. (AngelSlim/Hy4-GGUF shows createdAt 2026-11-16, presumably private until the release.)
- **Params:** HF 774,434,002,142 (BF16). Card: 770B backbone, 49B active (text) + 1.23B ViT, plus 3.3B DFly2 drafter (770 + 1.23 + 3.3 ≈ 774.5).
- **Architecture:** 78 layers, all `deepseek_sparse_attention` (Gated DSA with MLA: kv_lora_rank 512, qk_rope 64), IndexCache: 21 "full" indexers, 57 "shared"; 256 experts (8 active) + 1 shared; iHC residual streams.
- **KV:** MLA 78 × (512 + 64) × 2 = **89,856 B/token**. Indexer keys 21 × 128 × 2 = 5,376 B/token at FP16, not counted.
- **Context:** 1,048,576 (card, config). **Modalities:** text + image (card "text and image understanding"; adapter also handles video frames; Ollama lists Text, Image). **Thinking:** optional (`reasoning_effort` "no_think" or "high", default high). **Tool use:** yes (hy_v4 parser).
- **Precision:** BF16, 1,548,929,595,126 bytes (2.0 bytes/param), no override. Tencent also publishes tencent/Hy4-FP8.
- **Licence:** Tencent Hy License 1.0 (Apache-2.0 text plus §10). §10.2: anyone operating a MaaS business (remote access to inference or fine-tuning with user-supplied inputs/parameters; excludes feature-limited end-user products and pure relaying) needs a separate written licence (email is enough) (a) if worldwide gross revenue exceeds US$50M in any 12 months, or (b) before using it in a product or service with more than 100M MAU. §10.3: purely internal use is exempt. §4: derivative licences may not remove §10. No attribution-in-UI clause, no country exclusions. Note: TechNode's article says "Apache 2.0", which matches the Aug preview but not this LICENSE file. LICENSE is byte-identical in Hy4 and Hy4-flash.
- **Local runtime:** mainline llama.cpp has `hy_v4` (preview architecture, PR #28127, Sep), but conversion of the final `HYV4VLForConditionalGeneration` checkpoint is only in PR #32517 (closed without merge, superseded by #32960 for flash only) and PR #33997 (open; its author says he will not finish it and calls the model "benchmaxxed", which is anecdote). Xylolabs/Hy4-GGUF (Q8_0 818.5 GB, Q6_K 638.3, Q4_K_M 464.1, IQ3_S 328.0, IQ2_XXS 219.4, mmproj) requires the PR #32517 branch. AngelSlim/Hy4-GGUF (Tencent's compression team, linked from the card "for end-to-end testing") lists IQ2 (309.6 GiB) and STQ1_0 (214.7 GiB, needs an extra patch) plus mmproj; its README also builds from the PR #32517 head. Ollama: `hy4:cloud` only.
- **Evidence for good_for ("broad general knowledge, very hard programming problems, reads images"):** AA-Omniscience accuracy 50.0% (highest open model, Kimi 48.9%), FrontierCode 2.0 31.2% (highest open), HLE-Diamond 32.7% (second open), CritPt 39% (second open). Card: base MMLU-Pro 73.9, SimpleQA 57.2; finance expert study 3.04/4, first among open models in Tencent's comparison.
- **Evidence for weak_at ("test version of llama.cpp; confident when it does not know"):** runtime status above; AA-Omniscience non-hallucination 10.9% (Ergo 77.4%, Kimi 62.7%), AA-Omniscience index 5.4.
- **Uncertain:** whether to keep `gguf_repo` pointing at Xylolabs (more sizes, KL measurements) or AngelSlim (lab-linked, fewer sizes).

#### `hy4-flash` (Hy4 flash 220B-A11B)

**Sources:** https://huggingface.co/tencent/Hy4-flash (README, config.json, LICENSE, commits), https://github.com/ggml-org/llama.cpp/pull/32960, https://github.com/ggml-org/llama.cpp/pull/33644, https://github.com/ggml-org/llama.cpp/pull/33194, llama.cpp master `src/models/hy-v4-flash.cpp` (line ~236), `src/llama-model-loader.cpp` (`lazy_read`), `src/llama-model.cpp` (prefetch for `per_layer_tok_embd`), https://huggingface.co/bartowski/Hy4-flash-GGUF, https://huggingface.co/AngelSlim/Hy4-flash-GGUF, https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1.

- **Release:** repo created 2026-11-17, commits from 17 Nov 13:19 UTC; OpenRouter since 2026-11-16. `released: 2026-11`.
- **Params:** HF 220,251,201,958 (BF16). Card: 155.5B backbone + 63.5B Engram (embedding table 63.4B) + 0.43B ViT + 0.85B DFly2. Active: text 11.3B + vision 0.43B (llama.cpp PR rounds to "12B active").
- **Architecture:** 42 layers: 12 sparse-attention (DSA) + 30 sliding-window (512 tokens) layers, all MLA (kv_lora 512, rope 64); pattern 2 × sparse → 10 × (3 × SWA → sparse). LatentMoE: 512 experts, 16 active + 1 shared. Engram on 4 layers (bigram + trigram, 8 hash heads each, ~10.3M rows per head).
- **KV:** MLA 12 × (512 + 64) × 2 = **13,824 B/token**. SWA: 30 × 512 × 576 × 2 = 17,694,720 B ≈ 17.7 MB fixed. Compressed indexer key 12 × 128 × 2 / 4 = 768 B/token, not counted. Card: KV is 1/6 of Hy4's (89,856 / 13,824 = 6.5, consistent).
- **Context:** 1,048,576. **Modalities:** text + image. **Thinking:** optional (`reasoning_effort` "high" default or "no_think"). **Tool use:** yes.
- **Precision:** BF16 (440,520,833,910 bytes); tencent/Hy4-flash-FP8 also published. No `native_bits`.
- **Lookup table on SSD → override `params_resident_b: 156.9`** (220.25 − 63.4 table). In llama.cpp master, `hy-v4-flash.cpp` creates the Engram table (`per_layer_token_embd`) with `TENSOR_READ_LAZY`, the same flag used for Gemma 4, Qwen3.8 Flash-Next (`qwen4exp`) and DeepSeek V4.1; the loader maps lazy tensors from the file and reads them on demand ("lazy tensors read on demand from disk ... stay out of RAM"), with batched prefetch for `per_layer_tok_embd`. Lazy mode is AUTO and applies to tensors over 4 GiB when mmap is available. No lab or Unsloth page documents SSD speed for this model, so tokens/s with the table on disk is unmeasured.
- **Local runtime:** PR #32960 "model : add hy_v4_flash on the DSA iSWA cache" merged 2026-11-25 (text and vision; tested Q2_K_XL; included in v1.1.1). Vision fixes for converted mmproj files were in PR #33194 (closed); bartowski includes mmproj bf16/f16 made with mainline b12843. bartowski Q4_K_M 141.90 GB, IQ1_S 70.90 GB; Engram and some indexer tensors use 32-wide quant types, so sizes are closer together than usual. AngelSlim/Hy4-flash-GGUF (Tencent, "for end-to-end testing") still points to the closed PR #32517 branch; its Q4_K_M ran 48 tok/s decode on an M5 Max 128 GB. External DFly2 drafter support is PR #33656 (open). No Ollama library page (`hy4-flash` → 404).
- **Licence:** Tencent Hy License 1.0, as for Hy4.
- **Evidence for good_for ("web research, documents and slides ... low running cost"):** card recommends it for "deep search, document processing, slide creation, simple frontend demos, and computer use"; WorkIndex 42.1 vs 39.7 for Hy4 preview at 1/13 of the cost per task; blind user study 2.79/4 vs 2.81 for Claude Haiku 5.5. AA AutomationBench-AA 61.0%; API $0.07 / $0.281.
- **Evidence for weak_at ("makes up answers"):** AA-Omniscience non-hallucination 7.6% (the lowest of the models in this update; Ergo 77.4%), AA-Omniscience index −24.7. Card itself recommends Hy4 over flash for long-horizon software engineering (AA Terminal-Bench 4.1 17.2% vs Hy4 37.9%).
- **Card vs config discrepancy:** card lists Engram layers 1, 11, 21, 31; config `engram_layer_ids` is [2, 12, 22, 32]. Irrelevant for memory.

#### `ernie-5.5-flash-preview` (ERNIE 5.5 Flash Preview): not added (hold)

**Sources:** https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview (README, config.json, LICENSE, safetensors index), https://ernie.baidu.com/release/ernie-5-5-flash-preview/ (dated 11 Nov 2026), https://github.com/ggml-org/llama.cpp/pull/31925, https://github.com/ggml-org/llama.cpp/pull/33875, https://huggingface.co/Xylolabs/ERNIE-5.5-Flash-Preview-GGUF.

- **Release:** blog and API 11 Nov 2026; HF repo created and weights uploaded 2026-11-23.
- **Params:** HF 299,559,241,286; card 280B total, 14B active. The ~19.5B difference is very likely the DSpark draft head, which the card says is included in the weights and which llama.cpp PR #33875 describes as three full transformer layers (`model.mtp.{0,1,2}`) plus heads; not verified tensor by tensor.
- **Architecture:** 43 layers (1 dense + 42 MoE); 37 Heavily Compressed Attention (HCA) layers (head dim 512, 1 KV head, one cache entry per 128 tokens, 128-token sliding window) + 6 MLA-DSA layers (kv_lora 512 + rope 64, top-2048 sparse selection); 512 experts, top-10 + 1 shared; latent MoE; mHC.
- **KV:** 6 × (512 + 64) × 2 = 6,912 + HCA 37 × 2 × 1 × 512 × 2 / 128 = 592 → **7,504 B/token** (upper bound; 7,208 if K and V share one vector as in DeepSeek V4). HCA window: 37 × 128 × 2 × 512 × 2 ≈ 9.7 MB fixed. FP4 indexer keys not counted. Baidu serves with an FP8 KV cache.
- **Context:** 1,048,576. **Modalities:** text only. **Thinking:** card table "On by default; turn off with enable_thinking: false; reasoning_effort low/medium/high (default high)" → optional (the deployment section also says "always thinks", which contradicts the table). **Tool use:** yes.
- **Precision:** block-wise FP8 with MXFP4 routed experts (W4A8 quantization-aware training); 165,882,599,176 bytes / 299.56B = 4.43 bits → override `native_bits: 4.4`. FP8 and BF16 repos also exist.
- **Licence:** LICENSE file is the unmodified Apache-2.0 text (99.5% match with apache.org, only a header line added). The card notes the Base model is under a separate "ERNIE 5.5 Flash Base Model License Agreement".
- **Local runtime:** not in mainline llama.cpp. PR #31925 (open since 9 Nov) and PR #33875 (open, supersedes it, adds DSpark). Xylolabs GGUFs (MXFP4-BF16 162.2 GB, Q3_K_M 138.5, IQ3_XXS 127.2, Q2_K 108.2, IQ2_XXS 82.8, IQ1_M 73.0) require the PR #31925 branch. No Ollama page.
- **Evidence for good_for ("quick at multi-step office and tool-using jobs"):** AA AutomationBench-AA 70.6% (third open after Kimi 73.3% and MiniMax M3.1 Flash 72.5%); card MCP-Atlas 84.6, Toolathlon-Verified 75.0, AutomationBench 61.9; AA output speed 164 tok/s; 14B active.
- **Why hold:** Baidu says "an intermediate checkpoint from post-training ... some capabilities may still fall short" and plans an official release; no merged llama.cpp support. Same treatment as Step 5 Preview last time.

---

#### KV formulas (for the table in "KV cache formulas")

| id | formula | bytes/token |
|---|---|---|
| ergo-1.1t | 16 full of 64 × 2 × 8 × 128 × 2 (48 layers 512-token window, ~101 MB fixed) | 65,536 |
| ling-3.2-flash | MLA 9 × (512 + 64) × 2; 63 KDA layers fixed | 10,368 |
| ling-3.2-air | MLA 7 × (512 + 64) × 2; 35 KDA layers fixed | 8,064 |
| hy4-774b | MLA 78 × (512 + 64) × 2 (indexer keys ~5.4 KB not counted) | 89,856 |
| hy4-flash | MLA 12 sparse layers × (512 + 64) × 2; 30 SWA layers ~17.7 MB fixed | 13,824 |
| ernie-5.5-flash-preview | MLA 6 × (512 + 64) × 2 + HCA 37 × 2 × 512 × 2 / 128 | 7,504 |

#### Licence table additions

| Licence | Models | What a large company must check |
|---|---|---|
| Amazon Ergo Open-Weights License | Amazon Ergo | MaaS businesses above US$20M revenue (12 months) need a separate agreement; Acceptable Use Policy; no training-data reconstruction |
| Tencent Hy License 1.0 | Hy4, Hy4 flash | MaaS businesses above US$50M revenue (12 months) or with a >100M-MAU product need a licence (email); internal use exempt |
| MIT (metadata only, no LICENSE file) | Ling 3.2 flash / air | Nothing beyond notices |
| Apache-2.0 | ERNIE 5.5 Flash Preview | Nothing beyond notices |

#### Prices (checked 2026-12-11)

- Ergo: Bedrock https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (Global $1.00/$3.00/$0.03; US $1.10/$3.30/$0.033; no in-Region or EU profile). Third party: https://openrouter.ai/api/v1/models/amazon/ergo-1.0/endpoints (Chutes $0.765/$2.385/$0.0256 after a 10% discount; Relace $0.80/$2.50/$0.03 undiscounted; median $1.00/$3.00 over 15 standard listings). Ollama cloud shows $1.10/$0.033/$3.30 (not used).
- Ling-3.2-flash: lab price $0.075/$0.22/$0.015 from https://artificialanalysis.ai/models/ling-3-2-flash/providers (host InclusionAI; Computrix page is JavaScript only, so second-hand). DeepInfra $0.30/$0.90/$0.06 (FP4) and Makora same (FP8) at https://openrouter.ai/api/v1/models/inclusionai/ling-3.2-flash/endpoints.
- Ling-3.2-air: Featherless $0.50/$1.00/$0.05 (FP8, US) at https://openrouter.ai/api/v1/models/inclusionai/ling-3.2-air/endpoints; no lab price found.
- Hy4: Tencent $0.417/$1.2505/$0.021 (50% discount shown; list $0.834/$2.501/$0.042) and Together $0.834/$2.501/$0.042 at https://openrouter.ai/api/v1/models/tencent/hy4/endpoints. Tencent Cloud TokenHub pages need sign-in.
- Hy4 flash: Tencent, DeepInfra and Fireworks all $0.07/$0.281/$0.003 at https://openrouter.ai/api/v1/models/tencent/hy4-flash/endpoints; Pearl Research $0.05/$0.20/$0.003 (small provider, in note); Fireworks spot $0.035/$0.1405 excluded.
- ERNIE: Baidu $0.28/$1.13/$0.028 at https://openrouter.ai/api/v1/models/baidu/ernie-5.5-flash-preview/endpoints (only provider).
- EU/CH: none for any of the six. Checked https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/, the Scaleway public catalogue API, https://cloud.ionos.com/managed/ai-model-hub, https://berget.ai/models, https://regolo.ai/pricing/, https://www.infomaniak.com/en/hosting/ai-services/prices, and OpenRouter provider data-centre lists (`/api/v1/providers`). Nebius Token Factory prices redirect to a sign-in page. No currency conversion was needed.

### Small and mid-size candidates, embeddings and prices (research pass notes)

All facts below were read on 2026-12-11 from the pages and APIs named. Artificial Analysis (AA) values come from the data embedded in https://artificialanalysis.ai/leaderboards/models (Intelligence Index v5.0.2: Terminal-Bench 4.1 replaces 4.0, FrontierCode-AA 2.0 regraded) and the per-model pages.

#### Recommendations at a glance

| Candidate | Verdict | One-line reason |
|---|---|---|
| Nanbeige4.3-33B | **add** (`nanbeige4.3-33b`) | AA 20.4, the best open model up to 45B on AA's terminal-agent test; plain Llama design that mainline llama.cpp runs |
| Mistral Multimodal Embed 1B | **add** (`mistral-multimodal-embed-1b`) | Best photo/video search model up to 4B in Mistral's table, 36 languages, Apache-2.0, EU lab; Python only |
| MiniCPM5-15B-A2.5B | do not add | AA 10.9, below Nanbeige4.3-3B (14.9) at about 3x the memory; no official Ollama entry |
| Molmo3 8B / 4B | do not add (watch) | Spatial/3D specialist; its special outputs need Python; Ollama build is Mac-only; research-use guidance |
| Flint 1.1 (Recursive) | do not add yet (watch) | No independent scores (not on AA); lab's second model in 7 weeks; niche covered by Qwen4 35B-A3B |
| Microsoft Aion 1.0 Instruct 2.3B | do not add | Still no mainline llama.cpp support (PR open), no Ollama, weak benchmarks |
| NVIDIA Nemotron 3.5 Rerank 1B | do not add | No GGUF/llama.cpp/Ollama; card lists Linux + NVIDIA GPUs; keep Qwen3 Reranker 0.6B |
| Tencent WeMM-Embedding-Omni | do not add (watch) | Four days old; GGUFs need Tencent's own runtime and a pinned llama.cpp commit |
| Aleph Alpha Bienenelfe 1.1 (75B-A3.4B) | outside this pass's size range; added in the same update as `bienenelfe-1.1` | German/English specialist from an EU lab; official GGUF, but llama.cpp needs the open PR #32891 |

No override files: neither recommended model ships compressed or has an SSD lookup table.

---

#### `nanbeige4.3-33b` (Nanbeige4.3 33B)

**Sources**
- https://huggingface.co/api/models/Nanbeige/Nanbeige4.3-33B (created 2026-10-24, safetensors BF16 33,118,977,024 params, 14 shards, 66.2 GB)
- https://huggingface.co/Nanbeige/Nanbeige4.3-33B/raw/main/config.json and README.md (model card)
- https://huggingface.co/api/models/bartowski/Nanbeige_Nanbeige4.3-33B-GGUF (27 .gguf files; Q4_K_M 20.79 GB, Q6_K 29.02 GB, Q8_0 35.20 GB)
- https://ollama.com/nanbeige (only Nanbeige4.3-3B) and https://ollama.com/search?q=nanbeige (33B only as a community upload `home-rag/nanbeige4.3`, bf16)
- https://artificialanalysis.ai/models/nanbeige4-3-33b and /providers ("No publicly available API"); leaderboard data (index 20.3566, release date 2026-10-25, 524,288 context)
- https://huggingface.co/docs/hub/ollama (Ollama can run any GGUF repo with `ollama run hf.co/{user}/{repo}`; picks Q4_K_M by default)
- Official Nanbeige4.3-33B-FP8 / -INT8 / -INT4 repos (2026-10-31, safetensors for Transformers/vLLM/SGLang; the INT4 card says it was made with quantisation-aware training)

**Architecture.** `LlamaForCausalLM`, 52 layers, hidden 7,168, 56 query heads, 8 KV heads, head_dim 128, no sliding window, rope_theta 1.2e8. Context 524,288 in config and card ("up to 524,288 tokens (512K)").

**KV formula (GQA, every layer grows):** 52 × 2 × 8 × 128 × 2 = **212,992 bytes/token**. That is 6.98 GB at 32K, 27.9 GB at 128K and 111.7 GB at 512K (FP16). This is about 3.3x Qwen3.8 27B (65,536).

**Licence.** README front matter `license: apache-2.0`. The repo has **no LICENSE file** (404; not in the file list), so the entry's licence note says the terms come from the model page. No extra conditions found.

**Modes.** Text in, text out (the chat template tells the model to refuse images/audio). Thinking on by default; `enable_thinking=False` switches it off; `preserve_thinking` recommended for agent/tool work. Tool use via XML (recommended) or JSON tool-call format; the card's vLLM/SGLang commands use the `qwen3_coder` tool parser and `qwen3` reasoning parser.

**Languages.** Card tags `en`, `zh` only. No German or Swedish claim or test.

**Local runtime.** Standard Llama architecture, so mainline llama.cpp and LM Studio load it; bartowski's GGUFs appeared one day after release. No official Nanbeige GGUF; no unsloth, ggml-org or lmstudio-community GGUF exists (HF API returned errors for those repo names). No official Ollama library tag (`ollama_tag: null`), but Ollama can pull the bartowski files from Hugging Face. Not verified: whether llama.cpp parses its XML tool calls correctly.

**Quality index.** 20.4 (AA v5.0.2, one variant only, reasoning), source `artificial-analysis`. AA's page shows it at #4 of 20 in its comparison group and "well above average" among open models of 4B-40B (median 14). AA: "it generated 158k output tokens per task, which is very verbose in comparison to the median of 88.4k"; this backs the UI note that it often thinks at great length.

**Evidence for `good_for`** ("long jobs where it works through the command line and office tools by itself")
- AA v5.0.2 sub-scores: Terminal-Bench 4.1 **29.3%**, the highest of every open model up to 45B in AA's data (Qwen4 35B A3B 21.2% at xhigh, 11.1% at high; Inkling 2 Mini 5.6%); AutomationBench-AA 53.1%.
- Lab card, same harness, vs Qwen3.8-27B: Terminal-Bench 2.1 80.9 vs 73.0; Terminal-Bench 4.0 23.8 vs 6.3; DeepSWE 65.5 vs 42.5; Automation Bench 54.2 vs 38.3; JobBench 44.8 vs 34.5; Toolathlon-Verified 70.4 vs 68.5.

**Evidence for `weak_at`** ("knows fewer facts than rivals of its size; mainly English and Chinese")
- AA-Omniscience accuracy **11.7%** vs Qwen4 35B A3B 19.3% (high), Inkling 2 Mini 20.5%, Gemma 4 31B 19.9%, Muse Glimmer 28.0%.
- Card language tags: English and Chinese only.
- Lab table also shows Qwen3.8-27B ahead on SWE-Bench Pro (61.7 vs 60.3) and GDPval (86.4 vs 84.8).

**Tier `strong`** (AA 20.4, under the 27 frontier line). **Strengths** agents, coding, reasoning (GPQA Diamond 89.5, AIME 2026 95.2 on the card).

**How it compares with Qwen4 35B-A3B (added in the same update).** Qwen4 scores higher on AA (22.9 high / 24.7 xhigh), reads about a tenth of the weights per token (3B active), takes images and video and covers many languages. Nanbeige wins on AA's terminal-agent test and is the bigger sibling (teacher) of Nanbeige4.3-3B. I still recommend it as the terminal/agent specialist, but if you want to stay lean, it is the first candidate to drop.

**Uncertainties.** Lab name: the card's contact address is at kanzhun.com; I used "Nanbeige", matching AA's creator name. German/Swedish quality untested. No independent speed figures.

---

#### `mistral-multimodal-embed-1b` (Mistral Multimodal Embed 1B, codename Clipstral)

**Sources**
- https://huggingface.co/api/models/mistralai/Mistral-Multimodal-Embed-1B (created 2026-11-18; safetensors 1,241,620,225 params, BF16)
- config.json, README.md, LICENSE (full Apache 2.0 text), sentence_bert_config.json (`truncation: false`), tokenizer_config.json (no real max length)
- https://mistral.ai/news/mistral-multimodal-embed (dated 30 Nov 2026; "no fixed limit" on text length; 1,024-dim; no Matryoshka mentioned; names no runtimes other than Hugging Face weights)
- https://huggingface.co/notnotsamuel/mistral-multimodal-embed-1B-GGUF card: "Upstream llama.cpp and Ollama require architecture support to run these files directly" (custom `mistral_contrastive` arch, own Python loader); AtomicChat GGUFs likewise
- llama.cpp GitHub search: no issue or PR for Clipstral/Mistral Multimodal Embed. Ollama search "clipstral" and "mistral embed": nothing official.
- XM3600 language list: HF dataset `dinhanhx/crossmodal-3600` tags include `de` and `sv` (36 languages)

**Released** 2026-11 (repo 18 Nov, announcement 30 Nov).

**Architecture.** Dual encoder: text tower 783M (14 layers, hidden 1,792, 14 heads, head_dim 128, causal, RoPE; embedding read at the end-of-sequence token), vision tower 409M (24-layer ViT, hidden 1,024, patch 14, 2x2 merge, native resolution), temporal encoder 50M (4 layers, 16 frames per clip). Shared 1,024-dim output, L2-normalised. `arch_detail` layers/heads describe the text tower.

**`params_active_b` = 1.24.** Both towers are normally loaded (images indexed with the vision tower, queries with the text tower). If the picker wants text-query-only memory, use 0.78.

**`context_max` = null.** The card says the text tower has "no fixed context limit" and truncation is off; config has no position limit. I could not find the caption length used in training, so no number was invented.

**Licence.** Apache-2.0 (LICENSE file read).

**Runtime.** Transformers or Sentence Transformers with `trust_remote_code=True`; tested on CPU (float32) and NVIDIA GPU (bfloat16), transformers 4.57-5.23. No llama.cpp, Ollama, LM Studio, TEI or vLLM support stated or found. `gguf_repo` and `ollama_tag` null.

**Evidence for `good_for`** (Mistral's own 37-benchmark table, models up to 4B)
- Image retrieval R@1 80.2 (best; EmbeddingGemma 2 75.8, Qwen3-VL-Embedding-2B 77.5); video retrieval 64.0 (best; EmbeddingGemma 2 61.0).
- Image classification 79.2 and video classification 57.0, both second (PE-Core-G 81.6; Qwen3-VL-Embedding-2B 57.8).
- XM3600 multilingual retrieval 59.7 R@1 over 36 languages (59.7 on the 35 non-English, 57.8 English). No per-language figure for German or Swedish.

**Evidence for `weak_at`.** Card "Scope": "Documents, OCR-heavy content and code are out of scope for this release"; each input is embedded alone (no joint image + text).

**vs EmbeddingGemma 2 (already listed).** EmbeddingGemma 2 runs in Ollama/llama.cpp and also covers text documents and audio; Clipstral is better for photo and video search per Mistral's table but needs Python. The two read differently in `good_for`/`weak_at`.

**Uncertainties.** All benchmarks are Mistral's own. Long-text behaviour and CPU speed not measured.

---

#### API prices (checked 2026-12-11)

No EUR or CHF prices were needed this round. Had there been any, the conversion would be 1 USD = 0.9099 EUR (ECB, as in pricing.json `fx`).

**`api-qwen4-35b-a3b.json`** (2 offers, no EU offer)
- Lab: https://www.qwencloud.com/models/qwen4-35b-a3b ($0.06 in, $0.36 out, $0.003 implicit/explicit cache read; Singapore endpoint) and https://www.alibabacloud.com/help/en/model-studio/model-pricing (Singapore International $0.06/$0.36; China (Beijing) and the "Global" scope in Hong Kong, Frankfurt, Virginia and Tokyo $0.057/$0.339). Frankfurt uses the "Global" scope, which does not keep inference in the EU, so it is not an EU offer.
- Cheapest established third party: DeepInfra $0.06/$0.36, cache $0.003, bf16, via https://openrouter.ai/api/v1/models/qwen/qwen4-35b-a3b-20261203/endpoints; DeepInfra's own page https://deepinfra.com/Qwen/Qwen4-35B-A3B shows the same. 12 standard OpenRouter listings, median $0.06/$0.36. Cheaper small/new providers (Darkbloom int4 $0.024/$0.144, Chutes fp4 $0.039/$0.29, Venice fp8 $0.04/$0.30) are left out, as in earlier rounds; they are named in the note.
- EU/CH: none. Checked OVHcloud catalogue page, Scaleway public catalogue API, IONOS AI Model Hub page, Berget models API, Regolo models API, Infomaniak price page, and OpenRouter provider locations (all 14 endpoints US or SG; `/api/v1/providers`).

**`api-nanbeige4.3-3b.json` and `api-nanbeige4.3-33b.json`**: offers `[]`. Neither is on OpenRouter or any Hugging Face inference provider; AA's provider pages say "No API providers are currently available" for both; none of the EU hosts above lists them. A search snippet claimed an AA "Nanbeige API" at $0.00, but the AA pages read today say there is no public API; llmbase.ai shows $0.40/$1.42 while also saying the model is unavailable, so it was not used.

No API file for the embedding model (as instructed).

---

#### Candidates not recommended, with details

**MiniCPM5-15B-A2.5B (OpenBMB, repo 2026-11-18, AA release date 2026-12-03).**
- HF 15,002,556,640 params (BF16); 28 layers, all full attention with gated output, 32 Q / 2 KV heads, head_dim 128; 160 routed experts, 16 + 1 shared active; context 524,288. KV would be 28 × 2 × 2 × 128 × 2 = 28,672 B/token.
- Apache-2.0 per card (no LICENSE file). Languages en, zh.
- Official GGUF `openbmb/MiniCPM5-15B-A2.5B-GGUF` (llama.cpp b12847 or later per card); Ollama only as a community upload (`fabricaai/minicpm5-15b-a2.5b`); the official openbmb Ollama namespace has only MiniCPM5 1B/2B.
- AA v5.0.2 10.85; AA calls it the top open model under 4B active. Card highlights: CMO 2026 gold (123/126), IMO-ProofBench 64.1, AIME 2026 95.8; vs Qwen3.6-35B-A3B average 64.4 vs 59.9 over 36 benchmarks (lab).
- Why not: Nanbeige4.3-3B scores 14.9 on AA with about a third of the memory, and Qwen4 35B-A3B (22.9) covers the "fast MoE" slot. Possible reason to revisit: with 2.5B active it should generate faster than the looped Nanbeige4.3-3B (config `num_loops: 2` over 22 layers), which matters on CPU-only 16 GB laptops; not measured. It also knows more facts (AA-Omniscience accuracy 22.9% vs 19.1%).

**Molmo3-8B / Molmo3-4B (Ai2, 2 Dec / 24 Nov).**
- HF 8.70B / 4.88B params, stored as F32 (35 GB / 20 GB). Built on Qwen3-8B / Qwen3-4B-Instruct-2507 plus SigLIP 2; text context 16,384; English only.
- Card: Apache 2.0, but "intended for research and educational use" and "trained on third-party datasets that are subject to academic and non-commercial research use only". No LICENSE file.
- Ollama library has `molmo3:4b` (4.5 GB) and `molmo3:8b` (7.4 GB), but the page says "runs on Mac only for now" and offers plain image Q&A, without its pointing, masks or 3D output. llama.cpp: issue #34191 (open, 9 Dec) offers a community port; nothing merged. Full features need Transformers 5.26+ or Ai2's vLLM plugin.
- Strength (lab): Depth-Eval 83.0 vs 36.7 for the best open model (Qwen3.8-27B); spatial average 64.9 vs 55.1; general image QA 82.8 (Molmo2-8B 81.7). Card says it does not target coding, tools or agents.
- Revisit if llama.cpp merges support and the licence guidance is clarified.

**Flint 1.1 (Recursive, 2 Dec).**
- Lab: Recursive, founded 2025, CEO Richard Socher (ex-Salesforce chief scientist), raised $650M (TechCrunch, 21 Oct 2026). Flint 1.0 (21 Oct) was its first model, so the track record is seven weeks.
- HF 39,785,287,456 params; 49 layers (14 full attention without position encoding + 35 sliding-window of 513 tokens), 4 KV heads × 128, 256 experts (6 + 1 shared active, about 2.5B active); 262,144 context; text only. KV: 14 × 2 × 4 × 128 × 2 = 28,672 B/token. Apache-2.0 (LICENSE file present).
- Local support is excellent: ggml-org/Flint-v1.1-GGUF (Q4_K_M 23.39 GB, NVFP4 22.62 GB, Q8_0, BF16), unsloth/flint-v1.1-GGUF, lmstudio-community, Ollama library `flint-1.1` (24 GB). Flint 1.0 has 144.4K Ollama pulls.
- Claims (Recursive only): Terminal-Bench 2.1 64.5, "SWE-bench Pro v2" 91.5 (Recursive's own variant, not comparable with the SWE-Bench Pro numbers elsewhere), SWE-bench Verified 76.6, MCP-Atlas (filtered) 66.8.
- Not on Artificial Analysis (no model page; absent from the leaderboard data). Searches found no independent evaluation (benchlm.ai: none yet; techjacksolutions: none). OpenRouter lists only free endpoints.
- Revisit as soon as AA scores it; it is the strongest "watch" item.

**Microsoft Aion-1.0-Instruct-2.3B (18 Nov).**
- Unchanged in substance: Microsoft still publishes only BF16 and an ONNX-WebGPU build ("quantized versions to follow"); custom code; 32,768 context; 28 layers (7 full + 21 sliding 2,048), 8 KV heads × 128; MIT.
- llama.cpp PR #34205 "models: add Aion Instruct support" opened 9 Dec, not merged. Community GGUFs exist but do not run in mainline. No Ollama.
- Card benchmarks are weak (MMLU-Pro 33.35, GPQA 28.18, IFEval 83.9). Languages: en, de, es, pt, it, fr, zh, ja (no Swedish). Windows release planned "by end of January 2027".

**NVIDIA Nemotron-3.5-Rerank-1B-BF16 (repo 13 Nov; card release 30 Nov).**
- 1.55B; Ministral 3 3B-based bidirectional cross-encoder with a Pixtral vision encoder; ranks text and page images; 32,768 tokens; tested on 34 text languages including German and Swedish.
- OpenMDW-1.1 (LICENSE read): permissive, keep notices, rights end if you sue over patents/copyright in the model.
- Card scores (top 50 from Nemotron-3.5-Embed-1B): ViDoRe V3 text 64.66 vs Qwen3-VL-Reranker-2B 60.11; MIRACL-VISION 72.17 vs 65.25. No comparison with Qwen3-Reranker-0.6B.
- Runtime: Transformers 5.20, Sentence Transformers 6.1, vLLM 0.32; card lists Linux and NVIDIA Ampere/Hopper/Blackwell. No GGUF (only a community ONNX), no llama.cpp, no Ollama.
- Verdict: keep `qwen3-reranker-0.6b` as the local default; add Nemotron later only if the picker wants a "reranker for scanned pages on an NVIDIA GPU".

**Tencent WeMM-Embedding-Omni (7 Dec).** Sizes 0.9B, 3B, 5B, 9B, 35B-A3B; Apache-2.0 with third-party components; text, images, visual documents, audio and video; Matryoshka 64-1024. MMEB-v3 overall 58.1 for 0.9B (text 45.6). Official GGUFs need Tencent's WeMM runtime, a pinned llama.cpp commit and PyTorch for media. Languages not stated. Too new and too complex to set up for now.

**Other releases found in the scan (Ollama newest, HF trending, llmcheck.net December roundup, AA release list)**
- **Aleph Alpha Bienenelfe 1.1** (23 Nov 2026): 75.1B total, 3.44B active MoE; German and English; Apache-2.0; 262,144 native context (up to 1M); 4:1 sliding-window to sparse attention; official GGUF `Aleph-Alpha/Bienenelfe-1.1-GGUF` (its card says llama.cpp cannot load it until PR #32891 merges; still open on 2026-12-11); no Ollama; signatory of the EU GPAI Code of Practice. Community repos call the earlier version "Kolibri-1" (architecture name `Kolibri1_1ForCausalLM`). Added in this update as `bienenelfe-1.1`.
- **KRAFTON Raon-1 mini** (24 Nov): 28.8B / 4.3B active, Apache-2.0, Korean first (ko, en, ja, zh, es, fr, th; no German or Swedish); the official GGUF repo is access-gated and its card refers to KRAFTON's own llama.cpp and vLLM forks (llmcheck.net says it runs only in oMLX for now); not on AA or Ollama.
- **Zyphra ZAYA1.5-8B-Diffusion** (9 Dec): 8.8B / 1.3B active, Apache-2.0, diffusion drafting; too new, no llama.cpp support stated.
- **PrismML Ternary Bonsai 2.5 27B** (24 Nov): a ternary (about 1.6-bit) compression of Qwen3.8-27B, so a derivative; could be mentioned as a compressed option in the Qwen3.8 27B notes.
- **Black Forest Labs flung-8b** (4 Dec): CC-BY-NC-4.0, excluded.
- **IBM granite-docling-v2-2b** (23 Nov): document-conversion specialist, not a chat model.
- **MedGemma 2** (E4B, 26B-A4B, 1 Dec): medical derivative of Gemma 4; in Ollama as `medgemma2`.
- Fine-tunes and merges ignored: Lumine2 (Qwen3.5-9B), Majorana-1 (Inkling 2 Mini), the many Qwen4 "uncensored/abliterated" repos.

---

#### Surprises and asides
- AA now marks **Qwen3.8 27B as deprecated** in its release list, and its scored rows no longer appear in the leaderboard data; the 20.1 in models-llm.json stays valid as a 19 Nov reading.
- Qwen4 35B A3B on AA v5.0.2: Xhigh 24.71, High 22.94, Low 22.83, Non-reasoning 13.69. The entry uses High, its default effort.
- Nanbeige4.3-3B: AA 14.89; HF 4,169,800,704 params; config `num_loops: 2` over 22 layers with 8 KV heads × 128. llama.cpp gives each loop pass its own cache, so the entry uses 22 × 2 × 2 × 8 × 128 × 2 = 180,224 B/token (90,112 if a runtime shared it).
- Ollama's library now includes Molmo3 and Flint 1.1 but not Nanbeige4.3-33B or MiniCPM5-15B.

### Licence table additions (2026-12-11)

| Licence | Models | What a large company must check |
|---|---|---|
| Apache-2.0 | Qwen4 35B-A3B, Nanbeige4.3 3B and 33B (stated on the model page; no LICENSE file), Bienenelfe 1.1, Mistral Multimodal Embed 1B | Nothing beyond notices |
| MIT (Hugging Face metadata only; no LICENSE file in either repo) | Ling 3.2 flash and air | Nothing beyond notices |
| Amazon Ergo Open-Weights License | Amazon Ergo | Model-as-a-service businesses above US$20M revenue in 12 months need a separate agreement; acceptable-use policy; no reconstruction of training data |
| Tencent Hy License 1.0 | Hy4, Hy4 flash | Model-as-a-service businesses above US$50M revenue in 12 months, or with a product above 100M monthly users, need a licence; internal use exempt |

### Left out this round, and why

- **Baidu ERNIE 5.5 Flash Preview** (280B card / 299.6B HF, 14B active, Apache-2.0, AA 31.3): Baidu calls it an intermediate checkpoint with an official release to follow, and llama.cpp support is still two open PRs. Add when the final version ships or support merges.
- **OpenBMB MiniCPM5-15B-A2.5B** (AA 10.9): below Nanbeige4.3 3B (14.9) at about three times the memory; possibly faster on CPU-only laptops (not measured).
- **Recursive Flint 1.1** (40B-A2.5B, Apache-2.0, 2 Dec; excellent local support incl. Ollama `flint-1.1`): no independent scores yet (not on AA); the lab's track record is seven weeks. Strongest "watch" item.
- **Ai2 Molmo3 4B/8B**: research-and-education guidance on the card, English only, Ollama build Mac-only, no merged llama.cpp support.
- **Microsoft Aion 1.0 Instruct 2.3B**: llama.cpp PR still open, no Ollama, weak card benchmarks.
- **NVIDIA Nemotron 3.5 Rerank 1B**: no GGUF/llama.cpp/Ollama; `qwen3-reranker-0.6b` stays the local default.
- **Tencent WeMM-Embedding-Omni** (7 Dec): needs Tencent's own runtime.
- **K2 Horizon (IFM)**: released September 2026, outside this update's window; AA 17.8 (375B-A23B) to 2.7 (0.9B).
- **KRAFTON Raon-1 mini** (Korean first), **Zyphra ZAYA1.5-8B-Diffusion** (too new), **Black Forest Labs flung-8b** (CC-BY-NC), **IBM granite-docling-v2** (document conversion, not chat), **MedGemma 2** (medical derivative of Gemma 4), **NVIDIA Nemotron 3.5 Bolt E2B** (Gemma derivative), **PrismML Ternary Bonsai 2.5 27B** (compression of Qwen3.8 27B).
- Hugging Face trending in early December is dominated by Qwen4 35B-A3B derivatives ("Uncensored", "abliterated", "OBLITERATED", "Heretic", merges); all excluded.
- Previously left out and now added: Tencent Hy4-flash (llama.cpp support landed) and Hy4 (open weights published 20 Nov; the August Hy4-preview stays out).

### The landscape in December 2026, in short

- **New top of the open list.** Amazon entered open weights with Ergo (AA 38.0), second only to Kimi K3.1 Pro (46.6). Tencent's Hy4 (34.6), inclusionAI's Ling 3.2 Flash (32.7) and Baidu's ERNIE 5.5 Flash Preview (31.3) follow; DeepSeek, Z.ai, Moonshot, MiniMax and Meta published nothing new since 19 Nov.
- **Small models jumped.** Qwen4 35B-A3B (22.9) now beats the dense Qwen3.8 27B (20.1) with 3B active parameters, and Nanbeige4.3 3B (14.9) scores more than twice any other model under 5B. Qwen4 moves the n-gram lookup table of Qwen3.8 Flash-Next into a 35B model.
- **Looped layers** (Inkling 2 Mini, Nanbeige4.3 3B) and **SSD-resident lookup tables** (Qwen4, Hy4 flash, DeepSeek V4.1) are spreading, so stored size, resident size and per-token work now differ a lot.
- **European options:** Aleph Alpha's Bienenelfe 1.1 (German/English) and Mistral's first multimodal embedder; no new Swedish-specific model.
- **Runtime caveat:** Hy4 (final) and Bienenelfe 1.1 still need unmerged llama.cpp PRs; Ling 3.x GGUFs with vision made by the standard converter can loop after 5-15K tokens until a llama.cpp fix merges (see the Ling-3.2 notes below).
