---
name: github-readme
description: 为 GitHub 项目生成专业的 README.md，当用户说"写 README"、"生成文档"、"上传 GitHub"时触发
version: 1.0.0
---

# GitHub README 生成器

## 使用方式

当用户说"写 README"、"生成文档"、"上传 GitHub"、"整理项目"时触发。

## 参考风格

README 风格参考 [remote-dev-skill](https://github.com/mantuoluozk/remote-dev-skill) 和 [win-fix-skill](https://github.com/mantuoluozk/win-fix-skill)。

## README 结构模板

```markdown
# 项目名

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-支持平台-blue.svg)](https://github.com/用户名/仓库名)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-支持的工具-brightgreen.svg)](https://github.com/用户名/仓库名)

> 一句话介绍这个项目解决什么问题

## 问题背景

列出用户遇到的痛点（3-5 个），用 ❌ 或 - 开头。

**这个 skill 让用户一句话搞定所有事情。**

## ✨ 特性

- 🤖 **特性名** - 简短说明
- 📝 **特性名** - 简短说明
- ...

## 🛠️ 支持的 AI 工具

| 工具 | 支持状态 |
|------|---------|
| [MiMo Code](https://github.com/XiaomiMiMo/MiMo-Code) | ✅ 完全支持 |
| [Claude Code](https://github.com/anthropics/claude-code) | ✅ 完全支持 |
| [Cursor](https://cursor.sh) | ✅ 完全支持 |
| [OpenCode](https://github.com/anomalyco/opencode) | ✅ 完全支持 |
| 其他 AI 编码工具 | ✅ 通用兼容 |

## 📦 前置条件

- ✅ 条件 1
- ✅ 条件 2

## 🚀 快速开始

### 1. 步骤一

说明...

### 2. 步骤二

说明...

### 3. 开始使用

告诉你的 Agent：

> 触发语句

## 📝 工作流程（可选）

用流程图或步骤说明核心流程。

## 📁 目录结构

```
项目名/
├── README.md
├── SKILL.md
├── LICENSE
└── 其他文件/
    └── 说明
```

## 🔧 核心功能详解（可选）

### 功能 1

说明和代码示例。

### 功能 2

说明和代码示例。

## 💡 使用示例

### 示例 1：场景名

**用户说**："用户输入"

**Agent 自动执行：**

代码或说明

### 示例 2：场景名

...

## 🤝 贡献

欢迎贡献！请遵循以下步骤：

1. Fork 本仓库
2. 创建你的分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建一个 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

---

**遇到问题？** 提交 [Issue](https://github.com/用户名/仓库名/issues)
```

## 工作流程

### Step 1: 了解项目

读取项目中的以下文件：
- `SKILL.md`（如果有）
- `package.json` 或其他配置文件
- 现有的 README（如果有）
- 目录结构

### Step 2: 收集信息

向用户确认：
1. 项目名称和一句话介绍
2. 解决什么问题（痛点）
3. 核心特性（3-5 个）
4. 支持的平台/工具
5. 前置条件
6. 使用方法

如果用户已经提供，直接使用。

### Step 3: 生成 README

按照模板结构生成 README.md，包含：
- 徽章（License、Platform、AI Agents）
- 问题背景
- 特性列表
- 支持的工具
- 前置条件
- 快速开始
- 目录结构
- 使用示例
- 贡献指南
- 许可证

### Step 4: 保存并推送到 GitHub

1. 保存 README.md 到项目根目录
2. 初始化 git（如果还没有）
3. 提交并推送到 GitHub
4. **必须推送到 main 分支（不是 master）**

```bash
# 正确的推送方式
git init
git add .
git commit -m "feat: 项目描述"
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```

如果误推到 master，立即修正：

```bash
git branch -m master main
git push -u origin main --force
git push origin --delete master
```

## 注意事项

- 使用中文编写 README
- 徽章使用 shields.io
- 保持格式统一
- 不要添加不必要的内容
- 确保链接正确
- **项目结构必须是扁平的**（SKILL.md、README.md、LICENSE 在根目录，不要套 skills 文件夹）
- **必须推送到 main 分支，不要推送到 master**