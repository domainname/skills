# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个 Claude Code Skills 仓库，包含多个独立的 Claude AI 技能。每个子目录是一个独立的 skill。

## 仓库结构

```
skills/
├── <skill-name>/
│   ├── SKILL.md              ← Skill 定义文件（frontmatter + 提示词）
│   └── (可选的支持文件)       ← 模板、示例、脚本等
└── ...
```

每个 skill 是**基于提示词的 Claude Agent 技能**，没有传统的构建系统、测试框架或依赖项。

## Skill 定义文件格式

`SKILL.md` 使用 YAML frontmatter 定义元信息：

```yaml
---
name: skill-name
description: Skill 描述
model: sonnet                       # 可选值：haiku / sonnet / opus
disable-model-invocation: false     # 是否禁止 Claude 自动调用
allowed-tools: Read, Grep, Glob    # 可选：限制可用工具
context: fork                       # 可选：在子 agent 中运行
---
```

文件正文是 Skill 的提示词，定义其角色、工作流程和行为规则。

详细格式参考：https://code.claude.com/docs/en/skills

## Skill 存放位置

| 级别 | 路径 | 适用范围 |
|------|------|---------|
| 企业级 | 由管理员配置 | 组织内所有用户 |
| 个人级 | `~/.claude/skills/<skill-name>/SKILL.md` | 你的所有项目 |
| 项目级 | `.claude/skills/<skill-name>/SKILL.md` | 仅当前项目 |
| 插件级 | `<plugin>/skills/<skill-name>/SKILL.md` | 启用插件的项目 |

## 当前 Skills

### fix-cves

扫描项目依赖中的已知 CVE，通过升级到已修补版本来生成修复方案。

- 定义文件：`fix-cves/SKILL.md`
- 模型：Sonnet
- 支持：Maven (pom.xml)、Gradle (build.gradle)、npm (package.json)、Python (requirements.txt)、Go (go.mod)
- 关键原则：最小版本升级、仅修复有漏洞的依赖、Azure SDK 版本一致性、Spring Boot/Cloud 升级后清理 hard-code 覆盖

## 如何添加新 Skill

1. 在根目录创建新子目录（如 `my-skill/`）
2. 创建 `my-skill/SKILL.md`，编写 Skill 定义（包含 YAML frontmatter 和正文提示词）
3. 可选：添加支持文件（模板、示例、脚本等），并在 `SKILL.md` 中引用
4. 更新本文件的「当前 Skills」部分
