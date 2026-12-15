# YCNodes MiniMax H3

简体中文 · [English](README.en.md)

## 简介

为 MiniMax H3 视频生成提供分段提示词、动态 CFG、条件噪声和采样调度工具。

**主要功能**

- 全局提示词和分段提示词可同时生效
- 通过 `segment_lengths` 为每段描述分配时长
- 支持动态 CFG 引导和分块采样

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用分段提示词切换镜头</summary>

把跨镜头共享的人物和场景写入全局提示词，再为每段安排动作和持续帧数。接入提示词接力节点后，预览镜头切换时的构图与动作变化。

相关节点　[H3 Prompt Relay](docs-cn/ports-01.md#node-4)

![用分段提示词切换镜头](docs-cn/art/workflow.svg)

![H3 Prompt Relay 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>细化低噪声区间</summary>

在 `1, 0.5, 0` 序列的后半段用线性插值增加一个采样步。

示例节点　[H3 Sigma Refiner](docs-cn/ports-01.md#node-7)

![细化低噪声区间](docs-cn/art/node-007.svg)

</details>

## ComfyUI 工作流

[细化低噪声区间 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/116-sigma-refinement.json)

预览文本应包含 `0.250`。

[用分块二次采样细化参考图视频 · JSON](example/MiniMax_H3_refer%20tiled%20second%20sampling.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ycnodes-minimax-h3-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `H3 Prompt Relay`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
