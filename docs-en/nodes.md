# YCNodes MiniMax H3 · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [YCNodes-MiniMax-H3/Sampling](#group-1) (1)
- [YCNodes-MiniMax-H3/attention](#group-2) (1)
- [YCNodes-MiniMax-H3/conditioning](#group-3) (3)
- [YCNodes-MiniMax-H3/scheduler](#group-4) (2)

</details>

<a name="group-1"></a>

### YCNodes-MiniMax-H3/Sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [H3 Tiled Sampler](ports-01.md#node-1) | `H3TiledSampler` | 5 / 10 | `LATENT` |

<a name="group-2"></a>

### YCNodes-MiniMax-H3/attention

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [H3 Distance Attention Patcher](ports-01.md#node-2) | `H3DistanceAttentionPatcher` | 8 / 0 | `MODEL` |

<a name="group-3"></a>

### YCNodes-MiniMax-H3/conditioning

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [H3 Cond Noise Aug (参考加噪)](ports-01.md#node-3) | `H3CondNoiseAug` | 3 / 0 | `CONDITIONING` |
| [H3 Prompt Relay](ports-01.md#node-4) | `H3PromptRelay` | 9 / 0 | `MODEL` · `CONDITIONING` |
| [MiniMax H3 Image to Video (Tail)](ports-01.md#node-5) | `MiniMaxH3ImageToVideoTail` | 7 / 3 | `CONDITIONING` · `LATENT` |

<a name="group-4"></a>

### YCNodes-MiniMax-H3/scheduler

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [H3 Dynamic CFG Scheduler](ports-01.md#node-6) | `H3DynamicCFGScheduler` | 5 / 0 | `MODEL` |
| [H3 Sigma Refiner](ports-01.md#node-7) | `H3SigmaRefiner` | 5 / 0 | `SIGMAS` |
