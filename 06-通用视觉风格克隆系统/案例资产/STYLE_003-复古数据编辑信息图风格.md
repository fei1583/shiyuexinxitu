# STYLE_003｜复古数据编辑信息图风格克隆

- 资产状态：provisional（基于单件历史参考作品的初步提取，尚未生成实测）
- 参考作品：Lester Beall, *Air Cargo: Its Problems and Prospects*，Fortune，1947
- 来源档案目录：https://www.fulltable.com/VTS/f/fortune/menub.htm
- 参考图像：https://www.fulltable.com/VTS/f/fortune/ax/rr/SH509.jpg

## 风格分析

参考作品为历史杂志跨页信息图，以暖黄色纸面和黑色文字为基础，结合柱状图、折线图、网格、地图/表格信息和少量插画。整体信息密度较高，但通过分栏、边框、图表基线和标题组织阅读路径。

| 维度 | 提取结果 | 置信度 |
|---|---|---|
| 色彩 | 暖黄、米色纸面，黑色文字，红色与蓝色图表强调色 | high |
| 字体 | 窄体或较紧凑的标题字，正文为编辑出版式字体 | medium |
| 构图 | 横向跨页、多栏网格、图表模块并置 | high |
| 图形 | 柱状图、折线图、表格、网格、箭头和细线 | high |
| 纹理 | 历史印刷品的纸张与印刷质感 | medium |
| 层级 | 主标题 > 分区标题 > 图表 > 数据标注与说明 | high |
| 插画 | 少量主题物件插图辅助解释 | high |
| 空间 | 信息密度高，模块边界清晰 | high |
| 信息表达 | 多种统计图表并置，强调比较与趋势 | high |
| 气质 | 历史、理性、编辑出版、工业数据感 | medium |
| 节奏 | 图表、短文、标注交替形成阅读节奏 | high |
| 设计语言 | 复古杂志编辑系统与功能性数据图形结合 | medium |

## 风格DNA

- 核心：暖黄/米色纸面；黑色主体文字；红蓝少量强调；多栏网格；细线图表和数据标注；高信息密度但有秩序。
- 辅助：小型主题插画、边框、图表编号、网格底线。
- 可变：行业主题、统计数据、图表类型、说明文字和插画对象。
- 禁止偏移：现代玻璃拟态、荧光霓虹、3D仪表盘、过度渐变、无依据的数据装饰。

## 可复用JSON（中文）

```json
{
  "style_id": "STYLE_003",
  "style_name": "复古数据编辑信息图风格",
  "status": "provisional",
  "style_dna": {
    "core": ["暖黄或米色纸面", "黑色主体文字", "红蓝少量数据强调色", "横向多栏网格", "细线图表与清晰标注", "有秩序的高信息密度"],
    "supporting": ["主题物件小插画", "图表编号", "边框和网格底线"],
    "variable": ["行业主题", "统计数据", "图表类型", "说明文案", "插画对象"],
    "forbidden": ["玻璃拟态", "霓虹色", "3D仪表盘", "过度渐变", "虚构数据"]
  },
  "visual_parameters": {
    "palette": {"background": "暖黄与米色", "text": "黑色", "data_accents": ["红色", "蓝色"], "exact_hex": null},
    "typography": {"headline": "紧凑醒目的编辑式标题", "body": "清晰紧凑的出版物正文", "labels": "小字号数据标注"},
    "composition": {"layout": "横向多栏网格", "density": "高密度但分区明确", "modules": "图表、表格和说明并置"},
    "graphics": "柱状图、折线图、网格、表格、箭头和细线",
    "illustration": "少量主题物件插图，服务于数据解释",
    "texture": "轻微历史印刷与纸张质感",
    "mood": ["历史感", "理性", "编辑出版", "工业数据感"]
  },
  "adaptation": {
    "preserve": ["暖色纸面", "黑色文字", "红蓝强调逻辑", "多栏网格", "图表标注语言"],
    "replace": ["主题", "数据", "图表类型", "主题插图"],
    "allow": ["根据数据类型改变图表组合和模块数量"],
    "avoid": ["为了复古而损害图表准确性", "添加无意义装饰数据"]
  },
  "variables": ["{{TOPIC}}", "{{CONTENT}}", "{{DATA}}", "{{FORMAT}}"]
}
```

## Reusable JSON (English)

```json
{
  "style_id": "STYLE_003",
  "style_name": "Vintage Editorial Data Infographic",
  "status": "provisional",
  "style_dna": {
    "core": ["warm yellow or cream paper", "black primary typography", "restrained red and blue data accents", "horizontal multi-column grid", "fine chart rules and clear labels", "orderly high information density"],
    "supporting": ["small subject-related illustrations", "chart numbering", "frames and baseline grids"],
    "variable": ["industry topic", "statistical data", "chart types", "explanatory copy", "illustration subjects"],
    "forbidden": ["glassmorphism", "neon colors", "3D dashboards", "excessive gradients", "fabricated data"]
  },
  "visual_parameters": {
    "palette": {"background": "warm yellow and cream", "text": "black", "data_accents": ["red", "blue"], "exact_hex": null},
    "typography": {"headline": "compact, prominent editorial headline", "body": "clear compact publication-style text", "labels": "small data annotations"},
    "composition": {"layout": "horizontal multi-column grid", "density": "high density with clear sections", "modules": "charts, tables, and explanatory text arranged together"},
    "graphics": "bar charts, line charts, grids, tables, arrows, and fine rules",
    "illustration": "small topic-related illustrations that support data explanation",
    "texture": "subtle archival print and paper finish",
    "mood": ["historical", "analytical", "editorial", "industrial data"]
  },
  "adaptation": {
    "preserve": ["warm paper palette", "black typography", "red-blue accent logic", "multi-column grid", "chart annotation language"],
    "replace": ["topic", "data", "chart types", "topic illustrations"],
    "allow": ["change chart combinations and module count according to data types"],
    "avoid": ["sacrificing chart accuracy for a vintage look", "adding meaningless decorative data"]
  },
  "variables": ["{{TOPIC}}", "{{CONTENT}}", "{{DATA}}", "{{FORMAT}}"]
}
```

## 中文简易提示词

采用20世纪中期复古杂志数据编辑风格：暖黄米色纸面、黑色文字、少量红蓝强调色、横向多栏网格、细线柱状图与折线图、清晰数据标注和轻微印刷质感。主题为{{TOPIC}}，使用真实数据{{DATA}}和内容{{CONTENT}}。保持信息密度与分区秩序，图表类型按数据含义选择，禁止虚构数据、霓虹色和3D仪表盘。

## 自然语言提示词（中文）

请将参考作品作为视觉风格依据，创作主题为{{TOPIC}}的复古编辑式数据信息图。保留暖黄或米色纸面、黑色主体文字、红蓝少量强调色、横向多栏网格、细线图表、清晰标注和轻微历史印刷质感。根据{{DATA}}的数据类型选择合适的柱状图、折线图、表格或比较图，不要为了模仿参考图而使用不适合的数据图表。将{{CONTENT}}组织为标题、分区说明、图表和注释，保持较高信息密度但确保阅读顺序清晰。不得编造数据，不使用霓虹色、玻璃拟态或3D仪表盘。

## Natural-language prompt (English)

Create a vintage editorial data infographic about {{TOPIC}}, using the reference as the visual guide. Preserve the warm yellow or cream paper, black primary typography, restrained red and blue accents, horizontal multi-column grid, fine chart rules, clear data labels, and subtle archival print texture. Select bar charts, line charts, tables, or comparison graphics according to the actual meaning of {{DATA}}; do not force an unsuitable chart just to imitate the reference. Organize {{CONTENT}} into a clear headline, sections, charts, and annotations. Keep the information density substantial but readable. Never fabricate data. Avoid neon colors, glassmorphism, and 3D dashboard styling.

## 迁移测试建议

将风格迁移到“城市人口变化”“全球能源结构”“铁路运输发展”，测试数据替换后图表语法、纸面色彩和编辑网格是否保持。尚未执行测试。
