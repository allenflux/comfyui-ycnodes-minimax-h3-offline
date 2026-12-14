<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="YCNodes MiniMax H3 · 用分段提示词控制视频镜头变化"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/116-sigma-refinement.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 MiniMax H3 视频生成提供分段提示词、动态 CFG、条件噪声和采样调度工具。可用提示词接力安排镜头变化，再结合分块采样处理较大画面。

## 使用示例

![编写全局与分段提示词 → 分配各段长度 → 应用提示词接力 → 采样检查镜头变化](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**7** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-ycnodes-minimax-h3-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **H3 Tiled Sampler**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Tiled Sampler](docs-cn/ports-01.md#node-1) | `H3TiledSampler` | 5 / 10 | `LATENT` |
| [H3 Distance Attention Patcher](docs-cn/ports-01.md#node-2) | `H3DistanceAttentionPatcher` | 8 / 0 | `MODEL` |
| [H3 Cond Noise Aug (参考加噪)](docs-cn/ports-01.md#node-3) | `H3CondNoiseAug` | 3 / 0 | `CONDITIONING` |
| [H3 Prompt Relay](docs-cn/ports-01.md#node-4) | `H3PromptRelay` | 9 / 0 | `MODEL` · `CONDITIONING` |
| [MiniMax H3 Image to Video (Tail)](docs-cn/ports-01.md#node-5) | `MiniMaxH3ImageToVideoTail` | 7 / 3 | `CONDITIONING` · `LATENT` |
| [H3 Dynamic CFG Scheduler](docs-cn/ports-01.md#node-6) | `H3DynamicCFGScheduler` | 5 / 0 | `MODEL` |
| [H3 Sigma Refiner](docs-cn/ports-01.md#node-7) | `H3SigmaRefiner` | 5 / 0 | `SIGMAS` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ycnodes-minimax-h3-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-YCNodes-MiniMax-H3](https://github.com/yichengup/ComfyUI-YCNodes-MiniMax-H3.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`5` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
