# xtx

A fast LLM server for one AMD Radeon RX 7900 XTX. The host is Rust, the GPU kernels are HIP C++.

- OpenAI-compatible API, with the command-line flags of `llama-server`
- Speculative decoding, tool calls, JSON schemas, prompt cache, parallel requests
- Long context: 256k tokens by default with Muse-Glimmer, 1M with an 8-bit KV cache <!-- @model muse -->
- Live data at `/stats`

## This fork

Unofficial fork of [marbink/xtx](https://github.com/marbink/xtx). Based on upstream `95f5c97`. It adds, for Qwen4 only:

- **K/V pages in host RAM**: four requests with a 256k limit each on one 24 GB card. Old pages stay in pinned host memory and the GPU reads them there.
- **Image input**: PNG, JPEG, WebP and GIF as base64. A new image takes 0.3 to 0.4 s; a repeated one comes from the prompt cache. Remote URLs are refused.
- **Faster start**: the weights are read from the disk while the card copies them (20.5 GB over USB4: 9.8 s instead of 16.4 s to a ready server).
- **Anthropic Messages API**: `/v1/messages` and `/v1/messages/count_tokens`, with tools and images.

| Flag | Meaning |
| --- | --- |
| `--kv-cold-tokens N` | tokens of K/V in host RAM, beside `--kv-pool-tokens` in VRAM (needs `-ctk q8_0 -ctv q8_0`) |
| `--kv-cold-slots N`, `--kv-cold-group N` | tuning of the host tier (default 8192 and 128) |
| `--snapshots-host N` | prompt snapshots in host RAM |
| `--mmproj FILE` | the vision file of the model; turns image input on (needs `-np 2` or more) |
| `--image-max-tokens N` | largest size of one image in tokens (default 1024) |

Limits: a server run accepts 262,144 different images. An error in the image encoder ends the server.

The performance tables below are from upstream, not from this fork.

## Performance

Tokens per second on the same GPU with the same tokens. Context = the tokens already in the cache.

<!-- readme-table begin -->
<!-- @model qwen4 begin -->
### Qwen4-35B-A3B (UD-IQ3_XXS)

| Context | Prompt<br>xtx | Prompt<br>llama.cpp | Decode<br>xtx | Decode<br>llama.cpp | MTP<br>xtx | MTP<br>llama.cpp |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4k | **4407** | 2364 | **173** | 70 | **296** | 106 |
| 32k | **7668** | 2831 | **180** | 62 | **382** | 126 |
| 96k | **4839** | 2123 | **170** | 46 | **275** | 92 |
| 240k | **6243** | 2017 | **169** | 31 | **353** | 97 |

Speedup: Prompt 1.9x to 3.1x, Decode 2.5x to 5.5x, MTP 2.8x to 3.6x.  
VRAM: 18.8 GiB (llama.cpp 19.8) with a 128k context, 20.8 GiB (llama.cpp 23.2) with a 256k context.
<!-- @model qwen4 end -->

<!-- @model muse begin -->
### Muse-Glimmer-1.5-30B (UD-IQ3_XXS)

| Context | Prompt<br>xtx | Prompt<br>llama.cpp | Decode<br>xtx | Decode<br>llama.cpp | DFlash2<br>xtx | DFlash2<br>llama.cpp |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4k | **1593** | 983 | **51** | 42 | **100** | 56 |
| 32k | **1409** | 857 | **50** | 41 | **122** | 66 |
| 128k | **997** | 593 | **46** | 37 | **89** | 47 |
| 256k | **720** | 420 | **42** | 34 | **109** | 65 |
| 480k | **486** | 279 | **36** | 28 | **133** | 69 |
| 720k | **359** | 176 | **35** | 13 | **95** | 32 |
| 960k | **282** | 139 | **33** | 18 | **75** | 21 |

Speedup: Prompt 1.6x to 2.0x, Decode 1.2x to 2.7x, DFlash2 1.7x to 3.7x.  
VRAM: 14.5 GiB (llama.cpp 13.5) with a 48k context, 20.4 GiB (llama.cpp 20.3) with a 512k context, 20.2 GiB (llama.cpp 21.3) with a 1024k context.
<!-- @model muse end -->
<!-- readme-table end -->

Muse-Glimmer at 720k uses `-ctv q8_0`, and at 960k `-ctk q8_0 -ctv q8_0`, in the two engines. The other rows use f16. <!-- @model muse -->

MTP (draft layers of the model) and DFlash2 (a separate draft model) are speculative decoding: their speed depends on the text.
The test method and the flags are in [docs/PERFORMANCE.md](docs/PERFORMANCE.md).

## Quick Start

You need Linux with the `amdgpu` driver, Docker, and a ROCm image with `hipcc` (set `XTX_IMAGE` in [tools/env.sh](tools/env.sh)).

```sh
./build.sh
./run.sh ./target/release/xtx serve -m /models/MODEL.gguf --port 8080
```

Then send requests to `http://localhost:8080/v1/chat/completions`. The model pages below give the files and the options of each model.

## Documentation

- [Qwen4-35B-A3B](docs/models/qwen4.md) <!-- @model qwen4 -->
- [Muse-Glimmer-1.5-30B](docs/models/muse-glimmer.md) <!-- @model muse -->
- [Performance](docs/PERFORMANCE.md): test method and hardware limits
- [Architecture](docs/ARCHITECTURE.md): design, limitations, repository layout
- [Testing](docs/TESTING.md)

## Acknowledgements

`vendor/ggml-common.h` and the tokenizer, chat, grammar, and quantisation rules follow [ggml / llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT License, see [vendor/LICENSE.ggml](vendor/LICENSE.ggml)).
AI models wrote all code in this repository: Opus 5.5 and 5.6, Sonnet 5.5 and 5.6, and Gemini Neon.
