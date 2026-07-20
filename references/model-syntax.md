# 各模型提示词语法差异

不同 AI 生图模型的提示词语法差异巨大。写提示词前必须确认目标模型，并按对应格式输出。

---

## 一、Midjourney

**语法特点**：短语用逗号分隔，参数以 `--` 开头放在末尾。支持 `--style raw` 降低 MJ 默认美化。

**常用参数表**：

| 参数 | 格式 | 说明 |
|---|---|---|
| 宽高比 | `--ar 16:9` / `--ar 3:4` / `--ar 1:1` | 画面比例 |
| 版本 | `--v 6.1` / `--v 6` | 模型版本 |
| 风格化 | `--stylize 250` | 0–1000，越高越艺术化（默认 100） |
| 原始风格 | `--style raw` | 降低默认美化，更接近提示词本身 |
| 质量 | `--quality 2` | 渲染质量，耗时长 |
| 混乱度 | `--chaos 30` | 0–100，越高变体越多 |
| 种子 | `--seed 12345` | 固定随机种子便于复现 |
| 停止 | `--stop 90` | 在 90% 时停止，保留未完成感 |
| 风格参考 | `--sref <url>` | 参考图风格 |
| 角色参考 | `--cref <url>` | 参考图角色一致性 |

**模板示例**：
```
a weathered old fisherman mending a net on a wooden boat, 
early morning fog over a quiet lake, 
analog film photography, kodachrome, 
low angle shot, 35mm lens, shallow depth of field, 
soft golden hour side light, muted earth tones, 
high detail, grain --ar 3:4 --v 6.1 --style raw --stylize 200
```

**注意**：MJ 无独立 negative prompt，需用 `--no` 参数，如 `--no text, watermark, extra limbs`。

---

## 二、Stable Diffusion / Flux / SDXL

**语法特点**：正向提示词（prompt）与负面提示词（negative prompt）分开两块。支持括号权重 `(word:1.2)` 和逗号分隔。

**权重语法**：
- `(keyword:1.3)` 增强权重
- `[keyword]` 降低权重
- `keyword, keyword, keyword` 逗号分隔，越靠前权重越高（部分采样器）

**模板示例**：
```
Positive prompt:
masterpiece, best quality, ultra-detailed, 
a young woman in red raincoat standing under a neon sign, 
cyberpunk alley, rain, puddles reflecting light, 
cinematic composition, 85mm lens, f/1.8, bokeh, 
rim lighting, teal and orange color grading, volumetric fog

Negative prompt:
lowres, bad anatomy, bad hands, extra fingers, 
text, watermark, signature, blurry, 
oversaturated, jpeg artifacts, deformed, 
extra limbs, mutated hands, poorly drawn face
```

**Flux 特别说明**：Flux 对自然语言友好，权重括号支持较弱，建议用清晰描述性短语，负面提示词可精简。

---

## 三、DALL·E（含 DALL·E 3）

**语法特点**：自然语言句子，几乎无参数。重描述性语言，靠句子结构表达细节。不支持传统 negative prompt，需正面写"without..."。

**模板示例**：
```
A photorealistic close-up portrait of an elderly baker holding a 
freshly baked sourdough loaf, flour dusting his apron, warm window 
light from the left casting soft shadows, shallow depth of field with 
the background bakery shelves blurred, cozy and intimate mood, shot on 
85mm lens, no text, no watermark, no extra hands.
```

**注意**：DALL·E 3 对长句理解好，但细节控制弱于 SD。避免过多形容词堆砌。

---

## 四、通用逗号分隔版（模型未知时默认输出）

```
[主体], [环境], [风格媒介], [构图镜头], [光影色彩], [质量词]
-- Negative: [负面词1], [负面词2], ...
```

并标注可适配的模型，方便用户复制后微调。

---

## 五、快速决策

| 用户说 | 用哪种格式 |
|---|---|
| "MJ 画一张..." / "Midjourney" | MJ 参数版 |
| "SD 出图" / "Flux" / "Stable Diffusion" / "ComfyUI" | 正负 prompt 分开版 |
| "DALL·E" / "GPT 画图" / 没说模型 | 自然语言 or 通用逗号版 |
| 只说"画一张..." | 通用逗号版 + 标注适配模型 |
