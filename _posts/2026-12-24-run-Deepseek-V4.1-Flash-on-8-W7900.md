---
layout: post
title: Run Deepseek V4.1 Flash 1214 on 8 * AMD Radeon W7900
date: 2026-12-24
author: Fxzjshm
category: Linux
tags: [Linux]
---

For users with 8 * AMD Radeon W7900 (gfx1100, 48 GB RAM),
here is a recipe for deploying DeepSeek V4.1 Flash 1214:

[mw00/project-maya](https://github.com/mw00/project-maya) + their Maya-S weight + the following config:

```json
{
  "exe": "/home/agent/workspace/project-maya/build-hip-gfx1100/maya-ds4",
  "args": [
    "--pack",
    "/nvme1/maya-models/DeepSeek-V4.1-Flash-1214-Maya-S/maya-ds4",
    "--max-context",
    "1048576",
    "--tp",
    "8",
    "--reserve-mib",
    "512",
    "--dspark",
    "on",
    "--parallel",
    "8",
    "--prefill-chunk",
    "65536"
  ],
  "cwd": "/home/agent/workspace/project-maya",
  "tokenizer": "/nvme1/maya-models/DeepSeek-V4.1-Flash-1214-Maya-S/maya-ds4/tokenizer",
  "backend": "hip",
  "model_name": "deepseek-v4.1-flash-1214",
  "gpu": [
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7
  ],
  "sampling": {
    "temperature": 1.0,
    "top_p": 1.0
  },
  "reasoning_effort": "high",
  "lib_dirs": [],
  "host": "0.0.0.0",
  "api_key": "sk-key",
  "port": 8000,
  "log": "/home/agent/workspace/project-maya/maya-deepseek-1214-tp8-test.log",
  "env": {
    "MAYA_DS4_TP_GGUF_UNEVEN": "1",
    "DS4_PROMPT_PICK": "length:1",
    "DS4_PLACE_UNIFORM": "1",
    "MAYA_DS4_PREFIX_KEEP": "128",
    "MAYA_DS4_PREFIX_GB": "64",
    "DS4_ENGRAM_THREADS": "64",
    "DS4_INDEX_TC": "1",
    "DS4_AR_HOST": "0",
    "MAYA_DS4_HOST_FREE_TP": "1",
    "MAYA_DS4_DRAFT_DEV": "1",
    "MAYA_DS4_ROUTE_FUSE": "2",
    "MAYA_DS4_SLOT_KEEP": "1",
    "MAYA_DS4_RESTORE_POINTS": "64",
    "MAYA_DS4_KEEP_CANCELLED": "1",
    "AMD_SERIALIZE_COPY": "3",
    "HSA_USERPTR_FOR_PAGED_MEM": "0",
    "HSA_SVM_FOR_PAGED_MEM": "0",
  }
}
```

Performance: Single stream prefill: 2500 -- 3500 token/s depending on length, decode: ~100 token/s for coding agent

Selection of environment variables is assisted by Qwen 4 35B-A3B and Deepseek V4.1 Flash 1214.

## Potential quirk

<!-- more -->

Notice

```text
    "AMD_SERIALIZE_COPY": "3",
    "HSA_USERPTR_FOR_PAGED_MEM": "0",
    "HSA_SVM_FOR_PAGED_MEM": "0",
```

These environment variables are for debugging/mitigating a potential ROCm quirk/bug (?) when `hipMemcpyAsync` device to host (D2H) / host to device (H2D) with pageable (unpinned) host buffer (notably, `std::vector`), maya triggers a ROCm error:

```text
Memory access fault by GPU node-2 (Agent handle: 0x560776ed4400) on address 0x56077e2ae000. Reason: Page not present or supervisor privilege.
```

This error nearly always appears when cold prefilling a session with picture (vision), but not so common if no picture is in the session.

If your setup also encounters this, ask DeepSeek itself to add additional bounce buffer (use pinned memory) for where the error is triggered.

## Other possible solutions

These configurations are tried but not suitable for our scenario:

* project-maya + Unsloth Q8_K_XL (for lossless)
  * Not enough VRAM for 8 $\times$ 1M tokens context since maya does not implement a paged KV Cache like vLLM; 6 $\times$ 1M tokens context fits
  * Somewhat a bit slow, decode ~70 token/s single stream
* vLLM + original DeepSeek weights
  * Out of memory when allocating VRAM for KV Cache, not sure why the weight occupies so much VRAM, since maya + Unsloth Q8_K_XL can load
