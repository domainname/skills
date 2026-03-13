# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个 Claude Code Skills 仓库，包含多个独立的 Claude AI 技能插件。每个子目录是一个独立的 skill。

## 仓库结构

```
skills/
├── <skill-name>/
│   ├── .claude-plugin/
│   │   └── plugin.json        ← 插件元数据（名称、版本、描述、作者）
│   └── agents/
│       └── <skill-name>.md    ← Agent 提示词定义文件（行为逻辑、工作流程、模型选择）
└── ...
```

每个 skill 是**基于提示词的 Claude Agent 技能**，没有传统的构建系统、测试框架或依赖项。

## Skill 定义文件格式

`agents/<skill-name>.md` 使用 frontmatter 定义元信息：

```yaml
---
name: skill-name
description: Skill 描述
model: sonnet          # 可选值：haiku / sonnet / opus
---
```

文件正文是 Agent 的提示词，定义其角色、工作流程和行为规则。

## 当前 Skills

### fix-cves

扫描项目依赖中的已知 CVE，通过升级到已修补版本来生成修复方案。

- 定义文件：`fix-cves/agents/fix-cves.md`
- 模型：Sonnet
- 支持：Maven (pom.xml)、Gradle (build.gradle)、npm (package.json)、Python (requirements.txt)、Go (go.mod)
- 关键原则：最小版本升级、仅修复有漏洞的依赖、Azure SDK 版本一致性、Spring Boot/Cloud 升级后清理 hard-code 覆盖

## 如何添加新 Skill

1. 在根目录创建新子目录（如 `my-skill/`）
2. 创建 `.claude-plugin/plugin.json`，填写插件元数据
3. 创建 `agents/my-skill.md`，编写 Agent 提示词（包含 frontmatter 和正文）
4. 更新本文件的「当前 Skills」部分
