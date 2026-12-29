# Eirenaeus 2.0: Bonsai 2.5 27B up to 171 t/s on a 12 GB RTX 5070

Eirenaeus is my local reasoning system. Version 2.0 runs on PrismML's ternary Bonsai 2.5 27B with MTP drafting, on one consumer GPU.
Same quality as the model alone, **2.1x faster** on HumanEval+.

These are measured numbers from my setup. How the system works: [eirenaeus-whitepaper](https://github.com/Jc-asastu/eirenaeus-whitepaper).

## The short version

| What | Result |
|---|---|
| **Peak decode speed** | **171.1 t/s** |
| Longest request, sustained | **168.5 t/s over 37,024 tokens** |
| Typical decode (median request) | 144.9 t/s |
| HumanEval+ (164), Eirenaeus 2.0 | **152/164, 13.0 s per problem, 36 min total** |
| HumanEval+ (164), Bonsai 2.5 alone, same engine | 153/164, 27.6 s per problem, 75 min total |

Speeds come from the engine's own log over the whole benchmark: 176 requests, 595,647 tokens generated. The typical and peak figures count only requests of 500 tokens or more (107 of them).

## Hardware

- GPU: NVIDIA RTX 5070, 12 GB
- CPU: AMD Ryzen 7 9800X3D
- RAM: 32 GB DDR5-6000
- OS: Windows 11

## Model and engine

- Model: [`Ternary-Bonsai-2.5-27B`](https://huggingface.co/prism-ml), `PTQ1_0` GGUF with the MTP head (`-mtp`). Fits fully on the 12 GB card.
- Engine: PrismML's llama.cpp build `b12368` (needed for the ternary formats).

## The engine command

```
llama-server --model Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf --ctx-size 65536 --parallel 1 -ngl 99 ^
  --flash-attn on --cache-type-k q4_0 --cache-type-v q4_0 --batch-size 256 --ubatch-size 128 --threads 8 ^
  --jinja --reasoning-effort xhigh --reasoning-budget 36864 --n-predict 49152 ^
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --repeat-penalty 1.0 ^
  --spec-type draft-mtp --spec-draft-n-max 2
```

## Why 2 draft steps

| MTP draft steps | Decode t/s |
|---|---|
| none | 81 |
| 1 | 124 |
| **2** | **147–156** |
| 3 | 140 |

MTP drafting is the model's own multi-token head. With 2 steps it almost doubles the speed. With 3, more guesses get rejected and it slows down again.

## Quality: Eirenaeus 2.0 vs the model alone

HumanEval+, all 164 problems, temperature 0, same problems and same engine for both.

| Setup | Solved | Time per problem | Total |
|---|---|---|---|
| Bonsai 2.5 alone + MTP | 153/164 | 27.6 s | 75 min |
| **Eirenaeus 2.0 (Bonsai 2.5 + MTP)** | **152/164** | **13.0 s** | **36 min** |

The one-problem difference is noise. Each side solved some problems the other missed (7 against 6), and the paired McNemar test gives p = 1.0: no real difference in quality.

The speed-up comes mostly from the context Eirenaeus puts in front of the model (its SOUL, a short text about who it is and how it works), which makes it reach the answer sooner. On this benchmark every problem got the full thinking budget. Without the SOUL the gain drops from 2.1x to 1.4x.

## Earlier version, for reference

| Setup | Solved | Time per problem | Total |
|---|---|---|---|
| Bonsai 2 alone | 154/164 | 59.5 s | 163 min |
| Eirenaeus v1 on Bonsai 2 ([whitepaper](https://github.com/Jc-asastu/eirenaeus-whitepaper)) | 156/164 | 30.6 s | 84 min |
| Bonsai 2.5 alone + MTP | 153/164 | 27.6 s | 75 min |
| **Eirenaeus 2.0 on Bonsai 2.5** | **152/164** | **13.0 s** | **36 min** |

Eirenaeus 2.0 is 4.5x faster than Bonsai 2 alone (163 → 36 min). Same machine, same harness, same 164 problems.
