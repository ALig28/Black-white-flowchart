# 项目结构与工作流程

## 工作流程

1. WorkBuddy 读取用户上传的论文、数据库文档、ER 图或实体属性图。
2. WorkBuddy 识别实体、属性、主键、属性归属及原始来源。
3. WorkBuddy 将名称转换为中文显示名称；图中只允许出现中文及大写 `ID`。
4. WorkBuddy 按 `templates/entities.example.json` 的结构整理实体数据。
5. `scripts/render_diagrams.py` 根据属性数量计算布局并生成 SVG、Draw.io、PNG。
6. 生成器校验主键下划线数量、图形节点、连接线及 PNG 文件有效性。
7. 每个实体独立输出，并生成清单及 ZIP 压缩包。

## 组件职责

- `SKILL.md`：WorkBuddy 的任务触发、资料读取、语义识别和绘图规则。
- `scripts/render_diagrams.py`：确定性布局、SVG/Draw.io 生成、PNG 渲染及结构校验。
- `scripts/self_test_*.py`：布局、中文命名和主键下划线回归测试。
- `references/layout-spec.md`：固定视觉和布局约束。
- `templates/entities.example.json`：结构化输入示例。

## 设计边界

绘图脚本不负责 DOCX/PDF/OCR 语义提取。该部分由 WorkBuddy 根据当前会话可用的文件读取能力完成。绘图脚本只处理已经核对的结构化实体数据。
