# YCNodes MiniMax H3 · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `H3TiledSampler` · Menu `YCNodes-MiniMax-H3/Sampling`

![H3 Tiled Sampler · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise` | `NOISE` | — |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `latent_image` | `LATENT` | Latent samples |
| Optional | `bypass_tiling` | `BOOLEAN` | Boolean |
| Optional | `tile_mode` | `COMBO` | Dropdown |
| Optional | `h_tiles` | `INT` | 1 to 8 |
| Optional | `v_tiles` | `INT` | 1 to 8 |
| Optional | `tile_overlap` | `INT` | 0 to 32 |
| Optional | `max_size_for_no_tile` | `INT` | 8 to 256 |
| Optional | `vram_budget_frac` | `FLOAT` | 0.05 to 0.9 |
| Optional | `target_frames` | `INT` | 1 to 512 |
| Optional | `frame_padding_mode` | `COMBO` | Dropdown |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `output` | `LATENT` | Latent samples |
| Output 2 | `denoised_output` | `LATENT` | Latent samples |

<a name="node-2"></a>

### H3 Distance Attention Patcher

Workflow ID `H3DistanceAttentionPatcher` · Menu `YCNodes-MiniMax-H3/attention`

![H3 Distance Attention Patcher · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `receptive_field_scale` | `FLOAT` | 1.0 to 100.0 |
| Required | `temporal_weight` | `FLOAT` | 0.1 to 10.0 |
| Required | `start_at_sigma` | `FLOAT` | 0.0 to 20.0 |
| Required | `end_at_sigma` | `FLOAT` | 0.0 to 5.0 |
| Required | `num_frames` | `INT` | 1 to 256 |
| Required | `original_width` | `INT` | 128 to 2048 |
| Required | `original_height` | `INT` | 128 to 2048 |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### H3 Cond Noise Aug (参考加噪)

Workflow ID `H3CondNoiseAug` · Menu `YCNodes-MiniMax-H3/conditioning`

![H3 Cond Noise Aug (参考加噪) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `visual_aug` | `FLOAT` | 0.0 to 1.0 |
| Required | `audio_aug` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `conditioning` | `CONDITIONING` | Conditioning |

<a name="node-4"></a>

### H3 Prompt Relay

Workflow ID `H3PromptRelay` · Menu `YCNodes-MiniMax-H3/conditioning`

![H3 Prompt Relay · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `global_prompt` | `STRING` | Text |
| Required | `local_prompts` | `STRING` | Text |
| Required | `segment_lengths` | `STRING` | Text |
| Required | `epsilon` | `FLOAT` | 1e-06 to 0.99 |
| Required | `patch_ratio` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |

<a name="node-5"></a>

### MiniMax H3 Image to Video (Tail)

Workflow ID `MiniMaxH3ImageToVideoTail` · Menu `YCNodes-MiniMax-H3/conditioning`

![MiniMax H3 Image to Video (Tail) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `apply_keyframes` | `COMBO` | Dropdown |
| Optional | `first_frame` | `IMAGE` | Image batch |
| Optional | `last_frame` | `IMAGE` | Image batch |
| Optional | `video_latent` | `LATENT` | Latent samples |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |

<a name="node-6"></a>

### H3 Dynamic CFG Scheduler

Workflow ID `H3DynamicCFGScheduler` · Menu `YCNodes-MiniMax-H3/scheduler`

![H3 Dynamic CFG Scheduler · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `cfg_low` | `FLOAT` | 0.5 to 2.0 |
| Required | `cfg_high` | `FLOAT` | 0.5 to 2.0 |
| Required | `start_at_sigma` | `FLOAT` | 0.0 to 20.0 |
| Required | `end_at_sigma` | `FLOAT` | 0.0 to 5.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-7"></a>

### H3 Sigma Refiner

Workflow ID `H3SigmaRefiner` · Menu `YCNodes-MiniMax-H3/scheduler`

![H3 Sigma Refiner · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `extra_steps` | `INT` | 0 to 15 |
| Required | `start_at_sigma` | `FLOAT` | 0.0 to 20.0 |
| Required | `end_at_sigma` | `FLOAT` | 0.0 to 5.0 |
| Required | `spacing` | `COMBO` | Dropdown |
| Output 1 | `sigmas` | `SIGMAS` | Sigma schedule |

[Node index](nodes.md)
