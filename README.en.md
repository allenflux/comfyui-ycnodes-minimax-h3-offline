# YCNodes MiniMax H3

[简体中文](README.md) · English

## About

Schedule prompts and guidance strength across a MiniMax H3 video. Additional nodes adjust conditioning noise, sigma schedules, and tiled sampling.

**Features**

- Global and per-segment prompts in the same sequence
- Individual prompt durations with `segment_lengths`
- Dynamic CFG guidance and tiled sampling

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Plan shot changes with prompt relay</summary>

1. Write global and segment prompts.
2. Assign each segment a length.
3. Apply the prompt relay.
4. Sample and review shot changes.

Nodes · [H3 Prompt Relay](docs-en/ports-01.md#node-4)

![Plan shot changes with prompt relay (Chinese diagram)](docs-cn/art/workflow.svg)

![H3 Prompt Relay wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Refine the low-noise interval</summary>

Linear interpolation adds one step between `0.5` and `0` in the sigma schedule.

Example node · [H3 Sigma Refiner](docs-en/ports-01.md#node-7)

![Refine the low-noise interval](docs-cn/art/node-007.svg)

</details>

## ComfyUI workflow

[Refine the low-noise interval · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/116-sigma-refinement.json)

The preview should contain `0.250`.

[Refine a reference-guided video with a second tiled pass · JSON](example/MiniMax_H3_refer%20tiled%20second%20sampling.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ycnodes-minimax-h3-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `H3 Prompt Relay`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
