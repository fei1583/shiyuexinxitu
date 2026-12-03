# STYLE_002｜植物科学编辑插画风格克隆

- 资产状态：provisional（基于单件参考作品的初步提取，尚未生成实测）
- 参考作品：Juan Peña, *BOTANICAL ILLUSTRATION*，Behance
- 来源：https://www.behance.net/gallery/133571685/BOTANICAL-ILLUSTRATION
- 参考图像：https://mir-s3-cdn-cf.behance.net/project_modules/1400/ed090c133571685.61c0d41e630ed.jpg

## 风格分析

参考画面以中央植物主体为视觉中心，采用细致的植物学插画、奶油色信息纸张、深酒红展示背景和细小编辑文字。主图与局部细节图结合，分类信息和说明文字围绕主体组织。

| 维度 | 提取结果 | 置信度 |
|---|---|---|
| 色彩 | 奶油白信息面板、深酒红背景、植物深绿与红紫色 | high |
| 字体 | 优雅衬线标题、小字号编辑式正文 | medium |
| 构图 | 中央主体，两侧分布分类和说明模块 | high |
| 图形 | 细线圆形局部放大框、细分隔线 | high |
| 纹理 | 纸面质感较克制，背景平整 | medium |
| 层级 | 植物主图 > 标题 > 分类信息与局部细节 > 说明文字 | high |
| 插画 | 细腻植物学写实插画，叶脉、花序等结构清晰 | high |
| 空间 | 主图周围保留呼吸空间，信息区紧凑 | high |
| 信息表达 | 分类、特征、尺寸、分布等知识模块 | high |
| 气质 | 学术、自然、典雅、编辑出版感 | medium |
| 节奏 | 中央大图与小型局部图交替 | high |
| 设计语言 | 博物学图鉴与现代编辑式信息排版结合 | medium |

## 风格DNA

- 核心：中央科学主体插画；奶油色信息底；深酒红或暗色衬底；细线标注；衬线标题与小型编辑文字。
- 辅助：圆形局部放大、植物细节小图、分类信息分区。
- 可变：物种、自然对象、科学主题、注释内容和局部放大对象。
- 禁止偏移：卡通Q版、荧光色、粗黑描边、3D塑料质感、过度拥挤的UI卡片。

## 可复用JSON（中文）

```json
{
  "style_id": "STYLE_002",
  "style_name": "植物科学编辑插画风格",
  "status": "provisional",
  "style_dna": {
    "core": ["中央主体科学插画", "奶油色信息面板", "深酒红或暗色衬底", "细线标注", "衬线标题与精细正文"],
    "supporting": ["圆形局部放大图", "分类信息模块", "细分隔线"],
    "variable": ["物种或研究对象", "科学主题", "注释内容", "局部细节图"],
    "forbidden": ["卡通Q版", "荧光配色", "粗黑描边", "塑料3D质感", "拥挤的现代UI卡片"]
  },
  "visual_parameters": {
    "palette": {"panel": "奶油白", "background": "深酒红", "subject": "自然绿与红紫色系", "exact_hex": null},
    "typography": {"headline": "优雅衬线体", "body": "小字号编辑式字体", "hierarchy": "主图优先，标题次之，注释分区"},
    "composition": {"layout": "中央主体与周边信息环绕", "detail_views": "局部放大图分布于主图周围"},
    "graphics": "细线、圆形放大框、精细标注线",
    "illustration": "细节准确、结构清晰的科学写实插画",
    "texture": "克制的纸面印刷感",
    "mood": ["学术", "自然", "典雅", "编辑出版感"]
  },
  "adaptation": {
    "preserve": ["中央主体展示", "奶油色信息面板", "细线标注", "科学插画语言", "编辑式文字层级"],
    "replace": ["研究对象", "物种或器官结构", "分类与注释内容"],
    "allow": ["根据对象形态调整局部放大数量和位置"],
    "avoid": ["卡通化", "霓虹科技风", "粗线条和过度装饰"]
  },
  "variables": ["{{TOPIC}}", "{{SUBJECT}}", "{{CONTENT}}", "{{FORMAT}}"]
}
```

## Reusable JSON (English)

```json
{
  "style_id": "STYLE_002",
  "style_name": "Botanical Scientific Editorial Illustration",
  "status": "provisional",
  "style_dna": {
    "core": ["central scientific subject illustration", "cream information panel", "deep burgundy or dark backdrop", "fine annotation lines", "elegant serif headline and refined small body text"],
    "supporting": ["circular detail insets", "taxonomy or classification modules", "thin dividers"],
    "variable": ["species or research subject", "scientific topic", "annotation copy", "detail insets"],
    "forbidden": ["cute cartoon treatment", "neon palette", "heavy black outlines", "plastic 3D finish", "crowded modern UI cards"]
  },
  "visual_parameters": {
    "palette": {"panel": "cream", "background": "deep burgundy", "subject": "natural greens and red-violet tones", "exact_hex": null},
    "typography": {"headline": "elegant serif", "body": "small editorial type", "hierarchy": "hero illustration first, title second, annotations in organized sections"},
    "composition": {"layout": "central subject surrounded by information", "detail_views": "magnified insets around the main subject"},
    "graphics": "fine rules, circular magnification frames, delicate leader lines",
    "illustration": "scientific realism with accurate and legible structures",
    "texture": "restrained paper and print finish",
    "mood": ["scholarly", "natural", "elegant", "editorial"]
  },
  "adaptation": {
    "preserve": ["central subject presentation", "cream information panel", "fine annotations", "scientific illustration language", "editorial hierarchy"],
    "replace": ["research subject", "species or anatomical structures", "classification and annotation content"],
    "allow": ["adjust the number and placement of detail insets to fit the subject"],
    "avoid": ["cartoon styling", "neon tech aesthetics", "heavy outlines and excessive ornament"]
  },
  "variables": ["{{TOPIC}}", "{{SUBJECT}}", "{{CONTENT}}", "{{FORMAT}}"]
}
```

## 中文简易提示词

采用植物科学图鉴与编辑式信息设计风格：中央精细科学插画、奶油白信息面板、深酒红衬底、优雅衬线标题、细线标注和圆形局部放大图。将主体替换为{{SUBJECT}}，主题为{{TOPIC}}，注释内容为{{CONTENT}}。保持科学插画的精细度和编辑式层级，避免卡通化、荧光色、粗描边和塑料3D效果。

## 自然语言提示词（中文）

请以参考作品为风格依据，围绕{{TOPIC}}创作一张科学编辑式信息图。保留中央主体插画、奶油色信息面板、深酒红背景、优雅衬线标题、细线标注和局部放大细节的组合方式。将原植物主体替换为{{SUBJECT}}，根据新主题选择真正有解释价值的局部细节，并用{{CONTENT}}组织分类、特征和说明信息。插画需细腻、结构清楚、具有科学图鉴感；文字模块整齐但不过度拥挤。不要使用卡通Q版、荧光科技色、粗黑描边或塑料质感3D。

## Natural-language prompt (English)

Create a scientific editorial infographic about {{TOPIC}}, guided by the reference style. Preserve the central hero illustration, cream information panel, deep burgundy backdrop, elegant serif headline, fine annotation rules, and circular detail insets. Replace the original botanical subject with {{SUBJECT}} and select meaningful close-up details that explain the new subject. Organize classification, features, and explanatory copy using {{CONTENT}}. Keep the illustration finely detailed and scientifically legible, with a refined editorial hierarchy and balanced spacing. Avoid cartoon styling, neon colors, heavy outlines, and plastic-looking 3D effects.

## 迁移测试建议

将风格迁移到“蝴蝶形态结构”“人体眼球解剖”“火山岩矿物图鉴”，观察中央主体、局部放大和学术编辑版式能否适配不同科学对象。尚未执行测试。
