# skills · Agent 技能插件

> 放 Agent Skills 格式的技能：每个技能一个目录，入口为 `SKILL.md`，可带 `references/` 与 `scripts/`。

---

## 结构

```text
skills/
├── README.md                 ← 本索引
└── <skill-name>/
    ├── SKILL.md              ← 必需：frontmatter + 主流程
    ├── references/           ← 可选：细节、模板、检查清单
    └── scripts/              ← 可选：只读辅助脚本
```

## 命名与 front-matter

- 目录名 = `SKILL.md` 的 `name`，小写短横线。
- 必填：`name` / `description` / `version`（`X.Y.Z`）。
- `description` 写清「什么时候用」，包含真实触发词。
- 一个技能只做一件事；详细内容放 `references/`，主文件保持可读。

## 新增技能

1. 先确认是否已有同触发器、同步骤的技能；有则合并 / 扩展。
2. 新建 `<skill-name>/SKILL.md`，补齐 front-matter 与主流程。
3. 在本索引登记。
4. 用真实任务试跑一次，记录验证日期。

## 脱敏红线

技能文件里不写本机绝对路径、他人真实姓名 / 联系方式、密钥 / Token、聊天记录截图、未公开数据；对外分享前按 [agents/README.md](../README.md) 的「脱敏红线」检查。
