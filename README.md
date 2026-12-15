# WD14 Tagger

简体中文 · [English](README.en.md)

## 简介

使用 WD14 从图像中提取描述标签。

**主要功能**

- 分别设置普通标签和角色标签的置信度阈值
- 通过 `exclude_tags` 排除指定标签
- 可将下划线替换为空格，并选择是否保留末尾逗号

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>从图片标签整理提示词</summary>

相关节点　[WD14 Tagger 🐍](#node-1)

![从图片标签整理提示词](docs-cn/art/workflow.svg)

![WD14 Tagger 🐍 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [WD14 Tagger 🐍](#node-1)。

从图片提取描述标签，用于编写提示词或整理训练集。先在一小组样图上调整置信度阈值，检查主体标签是否齐全，再批量处理其余图片。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wd14-tagger-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `WD14 Tagger 🐍`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>WD14 Tagger 🐍</summary>

工作流标识 `WD14Tagger|pysssss`　·　菜单 `image`

![WD14 Tagger 🐍 · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `character_threshold` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `replace_underscore` | `BOOLEAN` | 布尔值 |
| 必填 | `trailing_comma` | `BOOLEAN` | 布尔值 |
| 必填 | `exclude_tags` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 列表 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wd14-tagger-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-WD14-Tagger](https://github.com/pythongosssss/ComfyUI-WD14-Tagger) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
