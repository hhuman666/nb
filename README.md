# 巨构建筑 · ComfyUI 工作流（Krea-2 Turbo）

在 8 GB 显存（RTX 5060 Laptop）上调出来的一套**巨构/建筑可视化**出图工作流。
核心是"**官方配方**"（Krea-2 Turbo 8 步 / cfg 1.0 / euler / simple / 2K 原生）+ 一层照片化后期。

## 文件

| 工作流 | 用途 | 耗时（本机） |
|---|---|---|
| `workflows/巨构建筑_v19_Retrolab照片化.json` | **主力**：2048×1152 原生一次出图 + Retrolab 照片化 | ~3–5 min |
| `workflows/巨构_分块放大_5376_羽化.json` | 把成品放大到 5376×3072（2×2 分块、重叠 384、羽化 192、denoise 0.18 补纹理） | ~11–13 min |
| `workflows/巨构_换时段_FLUX2重绘.json` | 同一构图换时段/材质（FLUX2-Klein + ReferenceLatent） | 40–90 s |

## 依赖

**模型**（放 `ComfyUI/models/`）

| 文件 | 目录 | 说明 |
|---|---|---|
| `krea2_turbo_fp8_scaled.safetensors` | `diffusion_models/` | [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `text_encoders/` | 同上，`CLIPLoader` type = `krea2` |
| `qwen_image_vae.safetensors` | `vae/` | 同上 |
| `4x_NMKD-Superscale-SP_178000_G.pth` | `upscale_models/` | 分块放大用（可换 `RealESRGAN_x4plus`） |
| `flux-2-klein-4b-fp8.safetensors` + `qwen_3_4b` + `flux2-vae` | — | 仅"换时段"工作流需要 |

**自定义节点**

| 节点包 | 用途 |
|---|---|
| [zuanfilm/Zuanfilm-Retrolab](https://github.com/zuanfilm/Zuanfilm-Retrolab) | 照片化：50 种胶片乳剂、颗粒、光晕、暗角、`anti_ai` |
| [gregory-richard/ComfyUI-Realism](https://github.com/gregory-richard/ComfyUI-Realism) | 备选（v19 里默认旁路）：暗角/色散/光晕/颗粒 |

## 关键参数

```
分辨率      2048 × 1152        ← Turbo 原生支持 1K–2K/边，别再往上堆放大链
步数        8                 ← 蒸馏模型，多跑不增细节
cfg         1.0               ← = CFG 关闭（官方 --cfg 0.0）
采样器      euler / simple
Retrolab    color_emulsion=portra_400, anti_ai=25, grain=0.18, halation=0.25
锐化        0.06（必须在 Retrolab 之前）
```

## 提示词格式

**一个主体短语 + 逗号串它的可见属性**，全程只写看得见的东西：

```
[媒介] + [主体及体量数字] + [形体如何堆叠] + [材质现状] + [光从哪来] + [焦段/机位/构图] + [远处小物定尺度]
```

- ❌ `megastructure, colossal, terraced` —— 抽象类别词，模型词汇里没有
- ✅ `a colossal terraced megastructure city carved into a sandstone escarpment at first light,
   stacked arcades and flying aqueducts climbing thousands of vertical metres ...`
- 长度 120–200 词；不要中英混写；不要 `masterpiece / 8k / ultra detailed`

## 两个坑（踩过的）

1. **别在 1 MP 上堆放大链**：模型给的真实细节约 2–4 MP，多出来的像素是超分编的 → 放大后必虚、必油。宁可在 2048 原生出干净图。
2. **Retrolab 的 `widgets_values` 是 45 位**（前端 JS 会插 10 个空占位）。手写 workflow 时按 35 位排会整体错位，服务端会报
   `vignette_feather, Additive` 这类错。本仓库里的 JSON 已按官方示例对齐。

## 许可

工作流本身随你使用。模型与节点各自遵循其原始许可（Krea-2 社区许可、Retrolab / Realism 各自仓库许可）。
