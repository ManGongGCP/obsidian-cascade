# 03 · Skills 详解

---

## IDEA-CAP — 即时捕获

### 能力

- 接收文本/URL/截图/PDF → 写入 ideas/
- 支持**新建灵感**和**补笔已有笔记**两种模式
- 只写 1 个文件（ideas/），不碰 INDEX/日记/关联

### 触发

任何内容输入。识别到以下关键词进入补笔模式：
`补充` `更新` `改了` `修正` `结论变了` `追加` `之前说过` `上次聊的`

### 新建流程

```
步骤 1：读模板
  read_file("_templates/idea.md")

步骤 2：判断类型
  文本 → 直接作为 ## 笔记
  URL  → fetch 提取正文
  截图 → tesseract OCR (chi_sim+eng)
  PDF  → pdftotext 提取

步骤 3：填空
  Title  ← 中文核心词-英文标签
  Tags   ← 1-2个标签（快速判断，不研究）
  Type   ← 碎片想法|文章|视频|图片
  Source ← 想法|小红书|公众号|截图|PDF|其他
  Status ← 待消化（固定）
  Created ← 当天
  Updated ← 当天
  ## 笔记 ← 用户原话

步骤 4：写入
  write_file("ideas/文件名.md")

步骤 5：确认
  ✓ TEST/ideas/文件名.md
```

### 补笔流程

```
步骤 B1：搜索匹配
  search_files(关键词, TEST/ideas/)
  补充按 Tags 搜索

步骤 B2：匹配处理
  1 条 → 展示 + 确认后补笔
  多条 → 列出让用户选
  0 条 → 切换到新建模式

步骤 B3：执行补笔
  读目标文件 → 追加 ## 笔记:
    ---
    YYYY-MM-DD 补充：[用户新内容]
  改 Updated → 当天
  改 Status  → 待消化  ← 触发 CON 重处理

步骤 B4：确认
  ↻ 已更新 TEST/ideas/文件名.md — Status→待消化
```

### 不做什么

| 不做 | 原因 |
|------|------|
| 不写 INDEX.md | 批量留给 CON |
| 不写日记 | 按 Created 回填留给 CON |
| 不交叉关联 | 批量匹配留给 CON |
| 不查重 | CON A4 做同类标记 |
| 不研究标签 | 快速 1-2 个，不准的 CON 修正 |

---

## IDEA-RETR — 灵感检索

### 能力

- 按关键词/Tags/Type/Source/Status/日期 多维度搜索
- 搜索范围：ideas/ + wiki/ + _concepts/
- **纯只读**，不写任何文件

### 触发

查找/搜索/浏览/筛选请求。

### 搜索维度

| 维度 | 示例 | 实现 |
|------|------|------|
| 关键词 | "[产品A]" | `search_files(pattern, TEST/ideas/)` |
| Tags | `Tags: 音乐` | `search_files(Tags:.*音乐, TEST/ideas/)` |
| Type | `Type: 文章` | `search_files(Type:.*文章, ...)` |
| Source | `Source: 小红书` | `search_files(Source:.*小红书, ...)` |
| Status | `Status: 待消化` | `search_files(Status:.*待消化, ...)` |
| 日期 | `Created: 2026-06` | `search_files(Created: 2026-06, ...)` |
| 概念 | "[公司]" | 同时搜 wiki/ + _concepts/ |

### 输出格式

```
找到 N 条：

### ideas/
- [标题](TEST/ideas/文件名.md) — #标签1 #标签2 — Status

### wiki/
- [概念名](TEST/wiki/概念.md) — Summary首句

### _concepts/
- [概念名](TEST/_concepts/概念.md) — Summary首句
```

---

## IDEA-CON — 知识沉淀

### 能力

- 扫描 ideas/ → 补 Tags + Summary + 关联
- 提取概念 → 创建/更新 wiki/ 页面
- 跨域合成 → 更新 _concepts/
- 回填 INDEX + 日记 + 总目录
- 生成沉淀报告

### 触发

`consolidate` `合成` `沉淀`。建议 cron：每周五 10:00。

### 三阶段互锁架构

```
Phase A: IDEAS 补全
  ├── 读 purpose.md（方向上下文）
  ├── 过滤：Status=待消化 OR Updated > 上次CON日期
  ├── 逐条写 Summary + 关联 + 补 Tags
  ├── Status → 待创作
  └── A4: 同类标记（不自动合并）

  🚫 Phase A 未完成 → 不进 Phase B

Phase B: WIKI 提取
  ├── 提取概念/实体/人物
  ├── 创建/更新 wiki/ 页面
  ├── B3: 反向关联（idea → wiki）← 不可跳过
  ├── B4: Wiki 间交叉链接
  └── claims 新旧标注（补笔场景）

  🚫 Phase B 未完成 → 不进 Phase C

Phase C: 入口更新
  ├── INDEX.md 追加/更新条目
  ├── 日记回填（按 Created 日期）
  ├── 总目录更新（实体·人物·概念分组）
  ├── log.md 追加
  └── 生成报告
```

### Phase A 详细

```
A1. 读 purpose.md → 确定本次关注方向

A2. 扫描增量
  遍历 TEST/ideas/*.md
  过滤: Status=待消化 OR Updated > 上次CON日期
  上次CON日期 ← 读 log.md 最后一条 | CONSOLIDATE | 的时间

A3. 逐条处理
  1. 读 _templates/idea.md 确认格式
  2. 写 ## Summary: 2-4句白描，结合 purpose.md 方向
     规则: 禁形容词、禁主观判断、只写谁/什么/发生/结果
  3. Tags=待归类 → 补 ≤3 个标签
  4. 写 ## 关联:
     - 扫 TEST/wiki/ 找匹配（标签重叠≥1 或概念名出现）
     - 扫 TEST/_concepts/ 找匹配
     - 无匹配 → 待关联（占位）
  5. 更新: Status=待创作, Updated=当天

A4. 同类标记
  Tags 重叠≥2 且 Title 关键词相似 → 报告标记
  不做自动合并（## 笔记 原文不可逆）

A5. 自检
  ☐ Summary 非空
  ☐ 关联 非空（至少 待关联）
  ☐ Tags ≠ 待归类
```

### Phase B 详细

```
B1. 概念提取
  从 Phase A 处理的 ideas 提取概念/实体/人物
  结合 purpose.md 方向权重

B2. 创建/更新 wiki 页面
  读 _templates/wiki-concept.md → 填空
  ∙ 已在 wiki/ 存在 → 追加 sources + claims
  ∙ 不存在 → 新建
  ∙ claims 新旧标注: ^[extracted, YYYY-MM-DD]

B3. 反向关联（不可跳过）
  对每个 wiki 页面的 ## 来源中每个 ideas/:
    打开 idea → 检查 ## 关联 → 缺则追加 [[TEST/wiki/该概念]]
  INDEX 条目 → 追尾 → [[TEST/wiki/概念名]]

B4. Wiki 间交叉链接
  Tags 重叠≥2 且未互链 → 互加 ## 关联

B5. 自检
  ☐ sources 指向真实文件
  ☐ 反向关联已补全
  ☐ wikilink 全路径
```

### Phase C 详细

```
C1. 更新 INDEX.md
  读 _templates/index-entry.md → 按日期分组追加

C2. 日记回填
  按 Created 日期 → TEST/日记/YYYY-MM-DD.md
  不存在 → 读 _templates/diary.md 创建
  格式: - [[TEST/ideas/文件名|标题]] — 简述 #标签

C3. 更新总目录
  🏢 实体 & 项目 · 👤 人物 · 💡 概念 & 系统
  每个概念: **概念名** <small>Summary首句</small>
           [[TEST/wiki/概念名|Hub]]

C4. 更新 log.md
  YYYY-MM-DD HH:MM | CONSOLIDATE | processed:X wiki_new:A wiki_up:B

C5. 生成报告
  ### Phase A — IDEAS 补全: 扫描N条 处理M条
  ### 疑似同类: K组
  ### Phase B — WIKI: 新建A页 更新B页
  ### Phase C — 入口: INDEX+E 日记+F 总目录✓
  ### 自检: ✅/⚠️
```

### 沉淀报告示例

```
## CON 报告（2026-06-30）

### Phase A — IDEAS 补全
- 扫描: 79 条, 处理: 27 条（新建: 12, 补笔重处理: 0, 首次: 15）
- ## Summary: 已写 27 条
- ## 关联: 已补 94 条
- Status: 全部 → 待创作

### 疑似同类: 0 组

### Phase B — WIKI 提取
- wiki/ 新建: 0 页, 更新: 14 页
- 反向关联: 94 条
- wiki 交叉链接: 12 条

### Phase C — 入口
- INDEX: 追加 28 条
- 日记: 回填 1 天
- 总目录: 已更新

### 自检: ✅ 全通过
```
