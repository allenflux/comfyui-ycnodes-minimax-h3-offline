# YCNodes MiniMax H3 · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Tiled Sampler](#node-1) | `H3TiledSampler` | 5 / 10 | `LATENT` |
| [H3 Distance Attention Patcher](#node-2) | `H3DistanceAttentionPatcher` | 8 / 0 | `MODEL` |
| [H3 Cond Noise Aug (参考加噪)](#node-3) | `H3CondNoiseAug` | 3 / 0 | `CONDITIONING` |
| [H3 Prompt Relay](#node-4) | `H3PromptRelay` | 9 / 0 | `MODEL` · `CONDITIONING` |
| [MiniMax H3 Image to Video (Tail)](#node-5) | `MiniMaxH3ImageToVideoTail` | 7 / 3 | `CONDITIONING` · `LATENT` |
| [H3 Dynamic CFG Scheduler](#node-6) | `H3DynamicCFGScheduler` | 5 / 0 | `MODEL` |
| [H3 Sigma Refiner](#node-7) | `H3SigmaRefiner` | 5 / 0 | `SIGMAS` |

<a name="node-1"></a>

### H3 Tiled Sampler

工作流标识 `H3TiledSampler`　·　菜单 `YCNodes-MiniMax-H3/Sampling`

![H3 Tiled Sampler · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise` | `NOISE` | — |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 可选 | `bypass_tiling` | `BOOLEAN` | 布尔值 |
| 可选 | `tile_mode` | `COMBO` | 下拉选项 |
| 可选 | `h_tiles` | `INT` | 1 ～ 8 |
| 可选 | `v_tiles` | `INT` | 1 ～ 8 |
| 可选 | `tile_overlap` | `INT` | 0 ～ 32 |
| 可选 | `max_size_for_no_tile` | `INT` | 8 ～ 256 |
| 可选 | `vram_budget_frac` | `FLOAT` | 0.05 ～ 0.9 |
| 可选 | `target_frames` | `INT` | 1 ～ 512 |
| 可选 | `frame_padding_mode` | `COMBO` | 下拉选项 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |
| 输出 2 | `denoised_output` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### H3 Distance Attention Patcher

工作流标识 `H3DistanceAttentionPatcher`　·　菜单 `YCNodes-MiniMax-H3/attention`

![H3 Distance Attention Patcher · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `receptive_field_scale` | `FLOAT` | 1.0 ～ 100.0 |
| 必填 | `temporal_weight` | `FLOAT` | 0.1 ～ 10.0 |
| 必填 | `start_at_sigma` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `end_at_sigma` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `num_frames` | `INT` | 1 ～ 256 |
| 必填 | `original_width` | `INT` | 128 ～ 2048 |
| 必填 | `original_height` | `INT` | 128 ～ 2048 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### H3 Cond Noise Aug (参考加噪)

工作流标识 `H3CondNoiseAug`　·　菜单 `YCNodes-MiniMax-H3/conditioning`

![H3 Cond Noise Aug (参考加噪) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `visual_aug` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `audio_aug` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-4"></a>

### H3 Prompt Relay

工作流标识 `H3PromptRelay`　·　菜单 `YCNodes-MiniMax-H3/conditioning`

![H3 Prompt Relay · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `global_prompt` | `STRING` | 文本 |
| 必填 | `local_prompts` | `STRING` | 文本 |
| 必填 | `segment_lengths` | `STRING` | 文本 |
| 必填 | `epsilon` | `FLOAT` | 1e-06 ～ 0.99 |
| 必填 | `patch_ratio` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |

<a name="node-5"></a>

### MiniMax H3 Image to Video (Tail)

工作流标识 `MiniMaxH3ImageToVideoTail`　·　菜单 `YCNodes-MiniMax-H3/conditioning`

![MiniMax H3 Image to Video (Tail) · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `apply_keyframes` | `COMBO` | 下拉选项 |
| 可选 | `first_frame` | `IMAGE` | 图像批次 |
| 可选 | `last_frame` | `IMAGE` | 图像批次 |
| 可选 | `video_latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-6"></a>

### H3 Dynamic CFG Scheduler

工作流标识 `H3DynamicCFGScheduler`　·　菜单 `YCNodes-MiniMax-H3/scheduler`

![H3 Dynamic CFG Scheduler · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `cfg_low` | `FLOAT` | 0.5 ～ 2.0 |
| 必填 | `cfg_high` | `FLOAT` | 0.5 ～ 2.0 |
| 必填 | `start_at_sigma` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `end_at_sigma` | `FLOAT` | 0.0 ～ 5.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-7"></a>

### H3 Sigma Refiner

工作流标识 `H3SigmaRefiner`　·　菜单 `YCNodes-MiniMax-H3/scheduler`

![H3 Sigma Refiner · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `extra_steps` | `INT` | 0 ～ 15 |
| 必填 | `start_at_sigma` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `end_at_sigma` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `spacing` | `COMBO` | 下拉选项 |
| 输出 1 | `sigmas` | `SIGMAS` | 噪声强度序列 |

[返回节点索引](../README.md#catalog)
