# 去 AI 感清单：AI 生图默认行为、负面约束句库、常见问题

## 一、AI 生图模型的默认审美（不主动约束就会出现）

| AI 默认行为 | 造成的问题 | 对应负面约束 / 正面修正 |
|---|---|---|
| 完美对称居中构图 | 太"设计"，假 | 写 `asymmetric composition` / `off-center` |
| 过度光滑磨皮皮肤 | 假人感、塑料感 | 写 `realistic skin texture`, `visible pores` |
| 饱和的商业配色（青橙、高对比） | 千篇一律的"AI 味" | 写具体色彩方案，或负面加 `oversaturated` |
| 多余手指 / 肢体畸形 | 翻车重灾区 | 负面必加 `extra fingers`, `bad hands`, `mutated limbs` |
| 画面自动加水印 / 文字 | 破坏使用 | 负面必加 `watermark`, `text`, `signature` |
| 完美无瑕的背景 | 缺乏故事感 | 环境段加具体破败/生活元素 |
| 所有人都直视镜头微笑 | 摆拍感 | 写具体视线方向（"视线向下""看向画外左侧"） |
| 过度锐化的边缘 | 数字感 | 负面加 `jpeg artifacts`, `oversharpened` |
| 模糊低分辨率 | 糊图 | 正面加 `8k`, `high detail`, `sharp focus` |
| 多手多脚 / 重复元素 | 结构崩坏 | 负面加 `extra limbs`, `duplicate` |

---

## 二、负面提示词（Negative Prompt）句库

**通用必加（SD / Flux）**：
```
lowres, low quality, worst quality, bad anatomy, bad hands, 
extra fingers, extra limbs, mutated hands, deformed, 
text, watermark, signature, blurry, jpeg artifacts, 
oversaturated, poorly drawn face, cropped, out of frame
```

**按风格增减**：
- 写实照片：加 `painting, illustration, 3d render, cartoon`（排除非照片感）
- 动漫 / 插画：加 `photo, realistic, 3d`（排除写实感）
- 像素风：加 `smooth gradients, anti-aliasing, realistic shading`
- 电影感：加 `flat lighting, even lighting`（排除平光）
- 暗调氛围：加 `bright, high key`（排除过亮）

**Midjourney 写法**：用 `--no` 参数，如 `--no text, watermark, extra limbs, blurry`

---

## 三、输出前逐条自检

- [ ] 主体段：全部是可视化特征？零抽象形容词（美丽的/好看的/有气质的）？
- [ ] 环境段：6 个以上具体元素？有氛围动态（雾/蒸汽/雨丝）？
- [ ] 风格段：选了具体媒介锚点，而非"有艺术感""好看的"？
- [ ] 构图段：有具体焦距/光圈/景深？视角写清（平/俯/仰/POV）？
- [ ] 光影段：有具体布光方案 + 色彩方案？情绪一致？
- [ ] 质量段：质量词适度（不堆 10 个）？负面提示词至少 5 项？
- [ ] 负面约束与正面描述自洽？（正面要电影感，负面就别禁止电影感）
- [ ] 全文扫一遍：有没有漏网的空词（高级的、唯美的、完美的）？
- [ ] 模型语法正确？（MJ 参数 / SD 正负块 / DALL·E 自然语言）

---

## 四、常见翻车模式

1. **段间信息串味**：把光影写进主体段、把构图写进风格段。严格分区。
2. **抽象词空转**：写"美丽的少女""高级的画面"——AI 不知道要什么。改成可视觉化的具体描述。
3. **负面与正面打架**：正面写"cinematic lighting"，负面写"no cinematic"——矛盾让模型困惑。
4. **质量词堆砌**：塞 15 个 "best quality, masterpiece, 8k, ultra-detailed..."——边际效用递减且易冲突。3 到 5 个足够。
5. **手指翻车**：没在负面加 `extra fingers` / `bad hands`——人像必加。
6. **构图默认居中**：不写视角和构图，AI 默认对称居中——主动写 `rule of thirds` 或 `off-center`。
7. **色彩失控**：不指定色彩方案，AI 默认高饱和青橙——主动写 `muted tones` 或具体色系。
8. **模型语法错配**：把 MJ 的 `--ar` 参数写进 SD 提示词，或把 SD 的 `(word:1.2)` 写进 DALL·E——按目标模型输出。
