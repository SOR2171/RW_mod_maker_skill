# RW Mod Maker Skill

**铁锈战争（Rusted Warfare）1.15+ Mod 开发 Agent Skill**

![Rusted Warfare](https://img.shields.io/badge/Rusted_Warfare-1.15%2B-3B82F6?style=flat)
![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-10B981?style=flat)

zh | [en](./README_en.md)

---

这是一个面向 AI Coding Agent（Claude Code、Cursor、Codex、Antigravity 等）的 **铁锈战争（Rusted Warfare）1.15+ INI Mod 开发技能包**。

涵盖模组加载与 `.rwmod` 打包规则、`mod-info.txt` 元数据规范、推荐目录架构、宏/内存/资源/跨单位读写四套变量体系、类汇编 Action 链条与帧时序范式，并附带完整改写自 1.15 代码表与常值表的结构化 Markdown 参考手册（带行号目录索引，支持按节按需检索）。

## 安装方式

### 使用 Skills CLI 安装（推荐）

通过 [`skills`](https://skills.sh/) CLI 一键安装到本机已配置的 Agent：

```bash
npx skills add SOR2171/RW_mod_maker_skill
```

常用选项：

- 全局免交互安装：`npx skills add SOR2171/RW_mod_maker_skill -g -y`
- 预览仓库内可用技能：`npx skills add SOR2171/RW_mod_maker_skill --list`

### 手动安装

将本仓库克隆或软链到你的 Agent 技能目录，或在技能配置中注册其父目录即可。

## 技能内容

- **[SKILL.md](./SKILL.md)**：主技能文档，包含基础加载与打包规则、`mod-info.txt` 完整键值规范、推荐项目目录结构、变量系统与跨单位通信、类汇编 Action 链条与帧时序、核心 1.15 避坑与工程模式、开发工作流及交付前 6 项自检清单。
- **[references/rw-1.15-ini-reference.md](./references/rw-1.15-ini-reference.md)**：铁锈战争 1.15 完整 INI 节代码表、`spawnUnits`/`spawnProjectiles` 参数与 `LogicBoolean` 函数字典（23 个章节、96 张标准 Markdown 表格，顶部附行号目录索引）。
- **[references/rw-1.15-constants.md](./references/rw-1.15-constants.md)**：铁锈战争 1.15 常值枚举与内置资源表（`movementType`、`displayType`、`autoTriggerOnEvent`、路径点、`setUnitStats` 字段、`layer`、`aiUse`、内置音效/图像/帧索引与原版单位 ID 清单）。

## 仓库结构

```text
RW_mod_maker_skill/
├── README.md                          # 中文说明（默认）
├── README_en.md                       # 英文说明
├── SKILL.md                           # 主技能文档
├── references/
│   ├── rw-1.15-ini-reference.md       # 1.15 INI 完整代码与 LogicBoolean 参考表
│   └── rw-1.15-constants.md           # 1.15 常值枚举与内置资源参考表
└── scripts/                           # 辅助脚本目录
```
