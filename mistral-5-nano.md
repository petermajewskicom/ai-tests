# Mistral 5 Nano on a Mac with M5 Max: test summary

Tested on 22 December 2026.

| Setup | |
|---|---|
| Machine | Apple M5 Max (18 CPU / 40 GPU cores), 128 GB RAM, macOS 27.2.1, default GPU memory limit |
| Model | NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp (4-bit, 58.5 GB on disk) |
| Server | oMLX 0.8.8 |

## Key results

- **One user:** about 99 tokens/s, with the first word after about 1 second once the context is cached.
- **Several users:** 8 people asking at the same moment each got a full 1,500-token answer in under 60 seconds.
- **Very long context:** the model read 1 million tokens in 8 min 18 s, then answered 7 of 7 graded questions correctly.
- **Memory:** 61–71 GB in the multi-user tests, and up to 79 GB with a 1M-token context.

## Reading speed

| Context (tokens) | First token, not cached | Reading speed | First token, cached |
|---|---|---|---|
| 8,118 | 2.6 s | 3,073 tok/s | 0.8 s |
| 116,034 | 35.2 s | 3,299 tok/s | 1.7 s |
| 302,208 | 101.4 s | 2,980 tok/s | 3.4 s |

A long document is slow only the first time. Follow-up questions about it start within a few seconds.

## Parallel chats

All chats shared one context of about 116,000 tokens.

| Chats at once | Longest wait for first token | Speed per person | Total speed |
|---|---|---|---|
| 1 | 0.8 s | 99.1 tok/s | 99.4 tok/s |
| 4 | 1.6 s | 34.9 tok/s | 133.1 tok/s |
| 8 | 3.8 s | 24.1 tok/s | 174.8 tok/s |
| 15 | 8.2 s | 14.7 tok/s | 189.7 tok/s |

When someone loaded a 20,000-token document during another person's chat, its first token came after 7.7 s. The longest pause in the running chat was 0.6 s.

## How many people can ask at the same moment

Each person had their own material on top of a shared context. "Full answer" is the slowest person's wait plus the time to write the whole answer, calculated from the measured speed.

### Demo scenario: 14k shared + 45k own tokens, 1,500-token answers

**Limit: 8 people** (target: full answer within 60 s)

| People | First token | Slowest person | Full answer | Peak memory |
|---|---|---|---|---|
| 1 | 0.9 s | 99.0 tok/s | 16 s | 61 GB |
| 2 | 1.2 s | 57.1 tok/s | 27 s | 61 GB |
| 4 | 2.1 s | 39.3 tok/s | 39 s | 62 GB |
| 6 | 2.5 s | 31.8 tok/s | 48 s | 62 GB |
| 8 | 3.2 s | 26.6 tok/s | 57 s | 64 GB |
| 12 | 5.3 s | 19.3 tok/s | 79 s | 69 GB |
| 16 | 7.4 s | 15.9 tok/s | 96 s | 71 GB |

### Larger own material: 60k shared + 60k own tokens, 3,000-token answers

**Limit: 6 people** (target: 120 s)

| People | First token | Slowest person | Full answer | Peak memory |
|---|---|---|---|---|
| 1 | 1.4 s | 97.3 tok/s | 32 s | 61 GB |
| 2 | 1.7 s | 46.1 tok/s | 67 s | 61 GB |
| 4 | 3.4 s | 38.8 tok/s | 79 s | 62 GB |
| 6 | 3.8 s | 27.2 tok/s | 112 s | 68 GB |
| 8 | 5.0 s | 22.2 tok/s | 137 s | 68 GB |

### Large shared context: 114k shared + 30k own tokens, 5,000-token answers

**Limit: 4 people** (target: 180 s)

| People | First token | Slowest person | Full answer | Peak memory |
|---|---|---|---|---|
| 1 | 1.0 s | 95.1 tok/s | 54 s | 62 GB |
| 2 | 1.3 s | 43.6 tok/s | 116 s | 62 GB |
| 4 | 2.6 s | 36.4 tok/s | 139 s | 65 GB |
| 6 | 3.5 s | 26.7 tok/s | 189 s | 67 GB |

## Long context

Contract numbers were hidden at five points in a long filler text. The model had to find them, compare two others, recognise a client who was not in the text, and write a longer answer.

| | 100k tokens | 1M tokens |
|---|---|---|
| Exact context | 100,202 tokens | 1,002,306 tokens |
| Loading time | 30 s | 498 s |
| Reading speed | 3,326 tok/s | 2,013 tok/s |
| Correct answers | 7 of 7 | 7 of 7 |
| First token, second question | 2.1 s | 23.2 s |
| First token, later questions | 0.3–0.5 s | 2.0–2.2 s |
| Longer answer, total time | 13.1 s (1,525 tokens) | 62.2 s (4,268 tokens) |
| Writing speed, longer answer | 121.6 tok/s | 71.1 tok/s |
| Peak memory | 62 GB | 79 GB |

Token counts for the longer answer include the model's reasoning.

## How to read these results

- The tests measure speed, memory and fact-finding. They do not measure the quality of analysis.
- The long-context text was synthetic, so the hidden facts stood out more than they would in real documents.
- Peak memory covers the model server only, not macOS or other apps.
- This summary covers the six runs that completed as intended. It leaves out two others: one was stopped by hand, and one had an answer limit that was too low for the last three questions.
