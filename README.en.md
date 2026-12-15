# WD14 Tagger

[简体中文](README.md) · English

## About

Extract image tags with WD14 for prompts or training captions. Confidence thresholds control which tags appear in the result.

**Features**

- Separate confidence thresholds for general and character tags
- Tag exclusion list with `exclude_tags`
- Optional underscore replacement and trailing commas

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Build a prompt from image tags</summary>

Nodes · [WD14 Tagger 🐍](#node-1)

![Build a prompt from image tags (Chinese diagram)](docs-cn/art/workflow.svg)

![WD14 Tagger 🐍 wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [WD14 Tagger 🐍](#node-1).

1. Load an image to tag.
2. Choose a tagging model.
3. Adjust the confidence threshold.
4. Turn selected tags into a prompt.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wd14-tagger-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `WD14 Tagger 🐍`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>WD14 Tagger 🐍</summary>

Workflow ID `WD14Tagger|pysssss` · Menu `image`

![WD14 Tagger 🐍 · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Required | `threshold` | `FLOAT` | 0.0 to 1 |
| Required | `character_threshold` | `FLOAT` | 0.0 to 1 |
| Required | `replace_underscore` | `BOOLEAN` | Boolean |
| Required | `trailing_comma` | `BOOLEAN` | Boolean |
| Required | `exclude_tags` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | List |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
