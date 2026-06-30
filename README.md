# Hermes × Obsidian 灵感知识管理系统 v2

> CAP → RETR → CON 三技能体系 · 模板锁死 · 增量沉淀

## 一句话

用 Hermes Agent 的三个技能（CAP·RETR·CON）驱动 Obsidian vault，实现灵感的**即时捕获 → 随时检索 → 周期沉淀**闭环。

## 核心理念

```
┌──────────┐    ┌──────────┐    ┌──────────────┐
│  CAP     │    │  RETR    │    │  CON          │
│  即时捕获 │    │  随时检索 │    │  周期沉淀      │
│  < 3 秒  │    │  只读    │    │  每周 1 次     │
└────┬─────┘    └────┬─────┘    └──────┬───────┘
     │               │                │
     ▼               ▼                ▼
  ideas/        搜索 ideas/      ideas/ → wiki/
  只写 1 个文件   wiki/           wiki/ → _concepts/
  不碰 INDEX     _concepts/      → INDEX/日记/总目录
```

核心原则：**捕获时只扔进去，沉淀时深度加工。** 不做实时分类，不做即时关联。

## 文件结构

```
Hermes×Obsidian-CAP-RETR-CON/
├── README.md              ← 本文件
├── 01-系统设计.md          ← 架构、数据流、状态机
├── 02-模板体系.md          ← 5 个锁死模板完整格式
├── 03-Skills详解.md        ← CAP/RETR/CON 能力与执行步骤
├── 04-迁移与部署.md         ← migrate.py、cron 配置
└── 05-设计决策.md           ← 为什么这么做、陷阱、对比
```

## 快速开始

### 1. 部署模板文件

将 `_templates/` 下的 5 个模板文件复制到 vault 的 `_templates/` 目录。

### 2. 安装 Skills

三个 skill 文件位于 `~/.hermes/skills/note-taking/`：
- `obsidian-idea-cap` — 即时捕获
- `obsidian-idea-retr` — 灵感检索
- `obsidian-idea-con` — 知识沉淀

### 3. 设置 Cron

| 时间 | Job | 说明 |
|------|-----|------|
| 周五 10:00 | obsidian-idea-con | 周度知识沉淀 |

### 4. 日常使用

```
# 捕获灵感
"关于[产品A][部件]有个新想法，[材料B]比 PC 更好"

# 补充旧灵感
"上次聊的[产品A][部件]，结论改了，[材料B]"

# 搜索
"找一下关于[公司][产品A]的所有笔记"

# 沉淀（每周一次）
"consolidate"
```

## 版本对比

| | v1 (旧) | v2 (新) |
|---|---------|---------|
| Skill 数量 | 8 个 | 3 个 |
| 模板管理 | 分散在 skill 文字中 | 5 个独立模板文件 |
| 捕获步骤 | 6 步（含 INDEX+日记+关联） | 3 步（只写 ideas/） |
| 格式一致性 | 常漂移 | 模板锁死，填空不翻译 |
| 旧笔记更新 | 无路径 | CAP 补笔 → CON 重处理 |
| 检索 | 需加载 capture/synthesis | RETR 纯只读，轻量 |
| 沉淀跳步 | 已知问题（step 3.5） | 三阶段互锁，不可跳过 |
