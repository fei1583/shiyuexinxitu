# STYLE_001｜瑞士国际主义排版风格克隆

- 资产状态：provisional（基于单件参考作品的初步提取，尚未生成实测）
- 参考作品：Kai Hilton, *International Typographic Style Info Sheets*，Behance，2021-01-29
- 来源：https://www.behance.net/gallery/112436885/International-Typographic-Style-Info-Sheets
- 参考图像：https://mir-s3-cdn-cf.behance.net/project_modules/1400/f14021112436885.601436be8adb9.jpg

## 风格分析

参考画面呈现高饱和红色底、超大无衬线标题、浅暖色文字、左侧短段落与右侧几何色块。整体以强烈色彩对比、非对称布局和清晰文字层级组织信息。

| 维度 | 提取结果 | 置信度 |
|---|---|---|
| 色彩 | 红色主背景，浅暖色文字，白色/深红几何辅助色 | high |
| 字体 | 粗重现代无衬线标题，较小号无衬线正文 | high |
| 构图 | 非对称分区，标题大面积占位，文字靠左，几何形体偏右 | high |
| 图形 | 大面积矩形与简化几何符号 | high |
| 纹理 | 画面较平整，未见明显纸纹或颗粒 | medium |
| 层级 | 超大标题 > 正文说明 > 几何辅助形 | high |
| 插画 | 非写实几何图形，无复杂插画 | high |
| 空间 | 大色块与文字区域形成明确留白 | medium |
| 信息表达 | 短段落与几何符号组合，适合概念型信息海报 | medium |
| 气质 | 理性、直接、现代、强对比 | medium |
| 节奏 | 大标题与小正文形成尺度反差 | high |
| 设计语言 | 网格意识、简洁几何、非对称排版 | high |

## 风格DNA

- 核心：高对比主辅色；粗体无衬线标题；非对称网格；大标题与小正文的尺度反差；几何色块。
- 辅助：局部大面积留白、矩形叠置、极简符号。
- 可变：主题、主体图形、标题文案、信息模块数量。
- 禁止偏移：无理由加入渐变、复杂写实插画、拟物阴影、花体字、杂乱装饰。

## 可复用JSON（中文）

```json
{
  "style_id": "STYLE_001",
  "style_name": "瑞士国际主义排版风格",
  "status": "provisional",
  "style_dna": {
    "core": ["高对比纯色背景与浅色文字", "粗重无衬线大标题", "非对称网格布局", "几何色块", "强烈字号尺度对比"],
    "supporting": ["矩形叠置", "克制留白", "极简符号"],
    "variable": ["主题", "主体图形", "文案", "信息模块数量"],
    "forbidden": ["复杂渐变", "写实3D", "装饰性花体字", "过度纹理", "无序堆叠"]
  },
  "visual_parameters": {
    "palette": {"background": "高饱和红色", "text": "浅暖白/米色", "secondary": "白色与深红", "exact_hex": null},
    "typography": {"headline": "粗重现代无衬线", "body": "简洁无衬线", "hierarchy": "超大标题与小正文强对比"},
    "composition": {"layout": "非对称网格", "title_position": "大面积主标题区", "text_position": "左侧信息区", "graphic_position": "右侧几何区"},
    "graphics": "纯色几何矩形与简化符号",
    "texture": "平整、低纹理",
    "mood": ["理性", "现代", "直接", "高对比"]
  },
  "adaptation": {
    "preserve": ["色彩对比逻辑", "字体层级", "非对称网格", "几何图形语言"],
    "replace": ["主题文字", "主题图形", "信息内容"],
    "allow": ["按主题调整模块数量与几何形状"],
    "avoid": ["改变为复古手绘或写实摄影风"]
  },
  "variables": ["{{TOPIC}}", "{{CONTENT}}", "{{FORMAT}}", "{{AUDIENCE}}"]
}
```

## Reusable JSON (English)

```json
{
  "style_id": "STYLE_001",
  "style_name": "Swiss International Typographic Style",
  "status": "provisional",
  "style_dna": {
    "core": ["high-contrast solid background and light typography", "bold oversized sans-serif headline", "asymmetric grid composition", "geometric color blocks", "strong scale contrast between headline and body text"],
    "supporting": ["overlapping rectangles", "restrained negative space", "minimal symbols"],
    "variable": ["topic", "subject graphics", "copy", "number of information modules"],
    "forbidden": ["unmotivated gradients", "complex photorealistic illustration", "decorative script fonts", "heavy texture", "chaotic stacking"]
  },
  "visual_parameters": {
    "palette": {"background": "high-saturation red", "text": "warm off-white or beige", "secondary": "white and deep red", "exact_hex": null},
    "typography": {"headline": "bold modern sans-serif", "body": "clean sans-serif", "hierarchy": "oversized headline against small body copy"},
    "composition": {"layout": "asymmetric grid", "title_position": "dominant headline area", "text_position": "left information zone", "graphic_position": "right geometric zone"},
    "graphics": "solid geometric rectangles and simplified symbols",
    "texture": "flat, low-texture finish",
    "mood": ["rational", "modern", "direct", "high-contrast"]
  },
  "adaptation": {
    "preserve": ["color contrast logic", "typographic hierarchy", "asymmetric grid", "geometric visual language"],
    "replace": ["topic copy", "subject graphics", "information content"],
    "allow": ["adjust module count and geometric shapes to fit the topic"],
    "avoid": ["switching to vintage hand-drawn or photorealistic aesthetics"]
  },
  "variables": ["{{TOPIC}}", "{{CONTENT}}", "{{FORMAT}}", "{{AUDIENCE}}"]
}
```

## 中文简易提示词

采用瑞士国际主义排版风格：高饱和纯色背景、浅色粗体无衬线大标题、非对称网格、强烈字号对比和简洁几何色块。将主题替换为{{TOPIC}}，内容使用{{CONTENT}}。保留色彩对比、排版层级和几何语言，按主题调整图形与模块，不使用复杂渐变、写实3D或杂乱装饰。

## 自然语言提示词（中文）

请以参考作品为视觉风格依据，创作主题为{{TOPIC}}的信息设计作品。保持瑞士国际主义风格的高对比纯色背景、粗重无衬线大标题、简洁无衬线正文、非对称网格和几何色块。标题形成强烈视觉焦点，正文分区清晰，几何元素服务于内容而非装饰。根据{{CONTENT}}重新组织信息和图形，允许调整模块数量与位置，但不要改变整体排版语法。避免渐变、拟物、复杂写实插画和花体字。

## Natural-language prompt (English)

Create an information design piece about {{TOPIC}}, using the reference as the style guide. Preserve the Swiss International Typographic visual language: a bold high-contrast solid palette, oversized heavy sans-serif headline, clean sans-serif body copy, asymmetric grid, and simple geometric color blocks. Establish a strong typographic focal point and clearly separated information zones. Rebuild the graphics and content around {{CONTENT}} while retaining the same layout logic. Avoid gradients, skeuomorphic effects, photorealistic illustration, decorative scripts, and visual clutter.

## 迁移测试建议

将同一风格迁移到“城市公共交通”“海洋生态”“人工智能基础知识”三个主题，检查主色关系、字体层级和非对称网格是否稳定。尚未执行测试。
