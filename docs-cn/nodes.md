# YCNodes MiniMax H3 · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [YCNodes-MiniMax-H3/Sampling](#group-1) (1)
- [YCNodes-MiniMax-H3/attention](#group-2) (1)
- [YCNodes-MiniMax-H3/conditioning](#group-3) (3)
- [YCNodes-MiniMax-H3/scheduler](#group-4) (2)

</details>

<a name="group-1"></a>

### YCNodes-MiniMax-H3/Sampling

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Tiled Sampler](ports-01.md#node-1) | `H3TiledSampler` | 5 / 10 | `LATENT` |

<a name="group-2"></a>

### YCNodes-MiniMax-H3/attention

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Distance Attention Patcher](ports-01.md#node-2) | `H3DistanceAttentionPatcher` | 8 / 0 | `MODEL` |

<a name="group-3"></a>

### YCNodes-MiniMax-H3/conditioning

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Cond Noise Aug (参考加噪)](ports-01.md#node-3) | `H3CondNoiseAug` | 3 / 0 | `CONDITIONING` |
| [H3 Prompt Relay](ports-01.md#node-4) | `H3PromptRelay` | 9 / 0 | `MODEL` · `CONDITIONING` |
| [MiniMax H3 Image to Video (Tail)](ports-01.md#node-5) | `MiniMaxH3ImageToVideoTail` | 7 / 3 | `CONDITIONING` · `LATENT` |

<a name="group-4"></a>

### YCNodes-MiniMax-H3/scheduler

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Dynamic CFG Scheduler](ports-01.md#node-6) | `H3DynamicCFGScheduler` | 5 / 0 | `MODEL` |
| [H3 Sigma Refiner](ports-01.md#node-7) | `H3SigmaRefiner` | 5 / 0 | `SIGMAS` |
