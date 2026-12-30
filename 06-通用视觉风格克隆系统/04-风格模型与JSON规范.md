# 04｜风格模型与JSON规范

## 1. 基本原则

风格资产是系统的单一参数来源（Single Source of Truth）。四种提示词必须由同一个Style Profile生成，不得分别手写出互相冲突的版本。

JSON必须是可解析的标准JSON：双引号、合法布尔值、合法数组和对象；禁止注释、尾随逗号和Markdown围栏作为JSON文件内容。

## 2. 顶层结构

```json
{
  "schema_version": "1.0.0",
  "style_id": "STYLE_001",
  "style_name": {
    "zh": "风格中文名称",
    "en": "English Style Name"
  },
  "asset_status": "provisional",
  "source": {
    "reference_count": 1,
    "reference_descriptions": [],
    "analysis_date": null
  },
  "style_identity": {
    "genre": [],
    "mood": [],
    "identity_summary": ""
  },
  "style_dna": {
    "core_features": [],
    "supporting_features": [],
    "variable_features": [],
    "forbidden_deviations": []
  },
  "visual_parameters": {
    "color_system": {},
    "typography_system": {},
    "composition_system": {},
    "graphic_language": {},
    "texture_system": {},
    "visual_hierarchy": {},
    "illustration_language": {},
    "spatial_relationships": {},
    "information_visualization": {},
    "visual_atmosphere": {},
    "visual_rhythm": {},
    "design_language": {}
  },
  "adaptation_rules": {
    "preserve": [],
    "adapt": [],
    "replace": [],
    "avoid": []
  },
  "prompt_constraints": {
    "positive_constraints": [],
    "negative_constraints": []
  },
  "confidence_summary": {},
  "validation": {
    "status": "not_tested",
    "test_cases": [],
    "scores": null,
    "known_limitations": []
  },
  "version": "1.0.0"
}
```

## 3. 字段要求

- schema_version：JSON结构版本，不等于风格资产版本。
- style_id：唯一稳定ID，创建后不随名称变化。
- asset_status：provisional / analyzed / tested / validated。
- source：参考图数量和来源说明，不虚构来源。
- style_identity：风格身份摘要，不将主题对象写入风格身份。
- style_dna：四类DNA特征。
- visual_parameters：十二维视觉参数。
- adaptation_rules：主题变化时的处理规则。
- prompt_constraints：正向约束与负向约束。
- confidence_summary：关键结论的置信度。
- validation：测试状态和真实测试记录。
- version：资产修订版本。

## 4. 单条参数格式建议

```json
{
  "value": "modular_grid",
  "description": "模块化网格布局",
  "role": "core",
  "lock_level": "LOCKED",
  "evidence": "reference_01: visible alignment and repeated modules",
  "confidence": "high",
  "measurement": {
    "method": "visual_estimation",
    "value": null,
    "unit": null
  },
  "adaptation_policy": "布局可随画幅调整，但网格和间距逻辑保持"
}
```

## 5. 主题变量

提示词模板使用明确变量：
- {{TOPIC}}：主题
- {{SUBJECT}}：主体对象
- {{CONTENT}}：文字或数据内容
- {{FORMAT}}：画幅或输出格式
- {{INFORMATION_STRUCTURE}}：信息组织方式
- {{AUDIENCE}}：目标受众

未提供的变量应询问用户，或使用明确标注的合理默认值；不得编造事实性数据。

## 6. 校验

输出前检查：
1. JSON语法可解析；
2. 必需字段齐全；
3. 枚举值合法；
4. 置信度和状态值合法；
5. 四版本中的关键风格参数一致；
6. 未知数据没有被伪装成精确值；
7. 主题变量与风格固定参数分离。
