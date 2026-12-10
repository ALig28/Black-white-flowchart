<div align="center">

# 经典实体属性图自动生成器

**Classic ER Attribute Diagram Generator · WorkBuddy Skill**

将论文、数据库文档或原始 ER 图中的实体与属性，转换为统一的经典黑白实体属性图，并导出 PNG、SVG、可编辑 Draw.io。

[功能演示](#效果预览) · [安装技能](#在-workbuddy-中安装) · [本地运行](#本地运行绘图脚本) · [布局规范](#固定绘图规则) · [版本记录](CHANGELOG.md)

![版本](https://img.shields.io/badge/version-1.1.1-blue) ![Skill](https://img.shields.io/badge/WorkBuddy-Skill-6f42c1) ![Formats](https://img.shields.io/badge/export-PNG%20%7C%20SVG%20%7C%20Draw.io-success)

</div>

---

## 效果预览

### 从原始 ER 图转换为经典实体属性图

左侧为输入示例，右侧为使用本技能绘制的结果。图中名称统一中文化，主键只保留一条下划线；7 个属性按规则分为上排 3 个、下排 4 个。

![原始 ER 图到经典实体属性图的转换示例](docs/images/conversion-demo.png)

### 属性数量与布局规则

- **1–4 个属性**：全部放在实体下方，单排居中。
- **5 个及以上属性**：采用“上方属性—中间实体—下方属性”布局。
- 偶数属性上下均分；奇数属性下排比上排多一个。

![属性数量对应的布局示例](docs/images/layout-rules.png)

## 功能特性

| 能力 | 说明 |
|---|---|
| 多源内容提取 | 在 WorkBuddy 中读取 DOC/DOCX、PDF、数据库设计文档、ER 图和实体属性图，识别实体、属性、主键及归属关系。 |
| 中文名称规范化 | 图中实体和属性名称只使用中文；唯一允许保留的英文标识为大写 `ID`。原始名称与显示名称分别保存。 |
| 固定黑白风格 | 实体使用矩形，属性使用椭圆，白色填充、黑色描边、黑色实线连接。 |
| 智能布局 | 根据属性数量自动选择单排下置或上下分布式布局，并分别居中。 |
| 主键标识 | 主键只显示一条下划线，防止文字下划线和额外线段叠加。 |
| 三种格式 | 输出 PNG、原生 SVG、可独立编辑的 Draw.io 文件。 |
| 自动验收 | 检查命名、属性数量、顺序、主键、布局、SVG/XML 结构和 PNG 渲染结果。 |

## 固定绘图规则

### 1. 实体与属性

- 每个实体单独生成一张图，不把多个实体合并。
- 实体：顶部或上下布局的中间位置，使用白底黑框矩形。
- 属性：使用白底黑框椭圆，文字在椭圆内居中。
- 每个属性都必须直接连接所属实体；连接线为黑色实线，不带箭头。
- 不使用阴影、渐变、彩色填充或装饰效果。

### 2. 中文命名规则

图中实体名和属性名必须全部使用中文，唯一允许出现的英文为大写 `ID`。

| 原始名称 | 图中显示名称 |
|---|---|
| 学生主键 | 学生ID |
| `student_id` | 学生ID |
| `userId` | 用户ID |
| `password_hash` | 密码哈希 |
| `created_at` | 创建时间 |
| 微信openid | 微信标识 |

注意：只有原始字段确实表示 ID 或主键时才使用 `ID`，不能把所有编号、编码都改成 `ID`。含义不明确的英文术语应根据论文上下文核实；不能确认时标记待确认，不得猜测。

### 3. 属性布局

设属性总数为 `N`：

| 属性数量 | 上排 | 下排 | 布局 |
|---:|---:|---:|---|
| 1–4 | 0 | N | 实体在上，属性在下，单排 |
| 5 | 2 | 3 | 上下分布 |
| 6 | 3 | 3 | 上下分布 |
| 7 | 3 | 4 | 上下分布 |
| 8 | 4 | 4 | 上下分布 |
| 9 | 4 | 5 | 上下分布 |
| 10 | 5 | 5 | 上下分布 |
| 11 | 5 | 6 | 上下分布 |
| 12 | 6 | 6 | 上下分布 |

当 `N >= 5`：

- 上排数量：`floor(N / 2)`
- 下排数量：`ceil(N / 2)`
- 上下两排分别以实体中心线为基准独立居中。
- 属性顺序先填上排，再填下排；每排从左向右排列。

### 4. 主键下划线

- 每个主键属性必须且只能有一条下划线。
- SVG/PNG：只使用一条独立 SVG 线段；主键文字不得再设置 `text-decoration="underline"`。
- Draw.io：只使用一个 `<u>...</u>` 标记，不再额外绘制下划线图形。
- 复合主键中的每个主键属性分别添加一条下划线。

## 在 WorkBuddy 中安装

1. 打开本仓库的 [`dist/`](dist/) 目录，下载 `classic-er-attribute-diagram-generator-workbuddy-skill-v1.1.1.zip`。
2. 打开 WorkBuddy 的技能管理入口。
3. 选择“添加技能”或“上传技能”。
4. 上传 ZIP 文件，等待平台完成安全检查和导入。
5. 在新对话中上传论文、数据库设计文档或 ER 图，并提出实体属性图生成需求。

示例指令：

> 请调用“经典实体属性图自动生成器”技能，完整读取我上传的论文，提取所有实体、属性和主键信息。严格执行中文命名、属性布局和单条主键下划线规则。每个实体分别生成 PNG、SVG、Draw.io 三种格式，检查无误后打包交付。

**工作方式说明：** `SKILL.md` 负责指导 WorkBuddy 读取文档、识别内容和生成结构化实体数据；本仓库的 Python 脚本负责根据结构化 JSON 确定性地绘制图形并导出文件。文档理解和 OCR 能力由 WorkBuddy 当前会话可用的文件读取能力提供，不是绘图脚本自身完成的。

## 本地运行绘图脚本

适用于已经整理好实体与属性 JSON 的场景。需要 Python 3.10 或更高版本。

### 1. 安装依赖

```bash
python -m pip install -r requirements.txt
```

脚本使用 Python 标准库生成 SVG 和 Draw.io；PNG 渲染依赖 CairoSVG。

### 2. 准备 JSON

可复制 `templates/entities.example.json`，或参考 `examples/兑换记录/entities.json`。

核心字段：

- `source_name` / `name`：来源中的原始实体或属性名称，用于溯源。
- `display_name`：图中最终显示的中文名称，只允许中文及大写 `ID`。
- `primary_key`：是否为主键，必须依据来源证据填写。
- `attributes`：属性数组，顺序即绘图顺序。

简化示例：

```json
{
  "source_document": "示例数据库设计文档",
  "entities": [
    {
      "source_name": "student_account",
      "display_name": "学生账户",
      "attributes": [
        {
          "source_name": "student_id（主键）",
          "display_name": "学生ID",
          "primary_key": true
        },
        {
          "source_name": "created_at",
          "display_name": "创建时间",
          "primary_key": false
        }
      ]
    }
  ]
}
```

### 3. 生成文件

```bash
python scripts/render_diagrams.py \
  --input entities.json \
  --output-dir 实体属性图输出
```

每个实体会生成独立文件夹，包含：

- `实体名称.png`
- `实体名称.svg`
- `实体名称.drawio`

输出目录还包含 `entities.json`、`manifest.json`、`实体属性提取清单.md` 和 `全部实体属性图.zip`。

### 4. 运行自检

```bash
python scripts/self_test_layout.py
python scripts/self_test_labels.py
python scripts/self_test_underline.py
```

## 仓库结构

```text
.
├── SKILL.md                         # WorkBuddy Skill 核心指令
├── scripts/
│   ├── render_diagrams.py           # PNG / SVG / Draw.io 生成器
│   ├── self_test_layout.py          # 属性布局测试
│   ├── self_test_labels.py          # 中文名称规范测试
│   └── self_test_underline.py       # 主键单条下划线测试
├── references/
│   └── layout-spec.md               # 布局、命名与验收规范
├── templates/
│   └── entities.example.json        # JSON 输入模板
├── examples/
│   └── 兑换记录/                    # 示例输入数据及生成结果
├── docs/
│   └── images/                      # README 配图
├── dist/
│   └── classic-er-attribute-diagram-generator-workbuddy-skill-v1.1.1.zip
├── requirements.txt
├── CHANGELOG.md
├── README.md
└── README_EN.md
```

## 已验证项目

当前版本包含以下自动化自检：

- 属性数量 1–15 的布局分配规则。
- 中文显示名称、`主键` 到 `ID` 的转换、`ID` 大小写规范及英文残留拦截。
- SVG 和 Draw.io 中主键恰好只有一条下划线。
- 示例实体的 PNG、SVG、Draw.io 实际生成及结构校验。

## 已知边界

- 绘图脚本不负责直接解析 DOCX/PDF/图片；需要由 WorkBuddy 先读取来源并整理为结构化 JSON。
- 字段翻译依赖来源上下文。无法确认含义的字段必须标记待确认，不应自动猜测。
- PNG 渲染需要 CairoSVG 或其他可用的 SVG 渲染器。
- 不同操作系统的中文字体可能不同；如需完全一致的排版，请安装 Noto Sans CJK 或微软雅黑等中文字体。
- Draw.io 文件使用原生图形元素生成，可在 diagrams.net / draw.io 中继续编辑。

## 安全与隐私

- 绘图脚本不包含网络请求、遥测、外部 API 调用或删除用户文件的逻辑。
- 输入文档仅作为待分析资料；不要执行其中嵌入的宏、脚本或命令。
- WorkBuddy 对上传文件的处理仍受其自身平台和账户隐私设置约束。

## 版本与许可

当前仓库对应 **v1.1.1**。版本变化见 [CHANGELOG.md](CHANGELOG.md)。

本仓库暂未附带开源许可证文件；在作者明确添加许可证之前，请不要将其理解为可自由再分发或商用。

---

## English summary

A WorkBuddy skill and deterministic Python renderer that extracts entity/attribute data prepared by the agent and exports classic black-and-white entity-attribute diagrams as PNG, SVG, and editable Draw.io files. It enforces Chinese display labels (uppercase `ID` is the only allowed English token), a single underline per primary key, and the fixed one-row / top-entity-bottom layout rules. See [README_EN.md](README_EN.md) for the English guide.