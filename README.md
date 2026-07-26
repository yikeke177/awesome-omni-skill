# Awesome Omni Skill

一个轻量、可版本控制的知识库，用于收集、维护和共享可复用的 Agent skills。

## 仓库结构

- `skills/` — 已经整理好的技能，按能力领域分组
- `templates/skill-template/` — 新建技能的起始模板
- `inbox/` — 尚未整理成正式 skill 的想法与草稿
- `docs/skill-convention.md` — 仓库约定与规范
- `README.md` — 项目说明文件

## 创建一个 skill

1. 复制 `templates/skill-template/` 到 `skills/<类别>/<技能名>/`。
2. 重命名并补完 `SKILL.md`、`README.md` 和 `metadata.yaml`。
3. 在 `examples/` 目录下加入代表性示例。
4. 如有需要，将技能加入技能索引（例如 `registry/skills.yaml`）。
5. 在提交前，使用真实任务对该 skill 做一次验证。

## 技能分类

当前仓库中已经存在的分类包括 `development`、`office`、`research` 和 `writing`。只有当现有分类无法覆盖时，才新增分类。

## 状态

这个仓库目前以一个较小且有组织的结构开始。等积累足够多的真实技能后，再考虑加入测试、运行器和发布自动化。

