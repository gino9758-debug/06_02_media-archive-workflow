# media-archive-workflow

影音资产整理工作流 - 06_02_media-archive-workflow（命名清洗、去重、转码、人脸、盘点的完整知识库）

## 这个技能做什么

个人数字影音资产整理项目的完整工作流知识库。覆盖 F 盘主库（<主库根>，约 8.3 万文件 / 552GB）的命名清洗、精确与相似去重、相机编号清洗、livp/PEF 归位、视频转码、人物资产线（insightface 人脸识别 → 锚点反查 → 人物打标签 → 改名补字段 → digiKam 写 XMP → 索引表）、月度/季度/年度盘点与精选集。当用户要求继续整理影音/照片资产、去重、命名、打标签、人脸识别、锚点、XMP、盘点、精选集、洗照片，或引用「影视整理.md」「数字影音资产整理方案_V4」「人物表_raw3」「核心人物名单」「打标签方法与流程」等既有材料时使用；也用于核对整理进度与追溯历史操作。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── media-archive-workflow/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
media-archive-workflow/
  ├── references/
  │   ├── data-map.md
  │   ├── rules.md
  │   └── workflow.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
