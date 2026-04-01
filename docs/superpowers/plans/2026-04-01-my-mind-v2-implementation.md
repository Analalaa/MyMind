# MyMind v2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 更新 CLAUDE.md 实现 v2 设计：AI 镜子角色、自提炼节点、本地档案系统。

**Architecture:** 所有变更在 CLAUDE.md 内完成，archive/ 目录存储档案，无运行时代码。

**Tech Stack:** 仅 CLAUDE.md + 本地文件系统。

---

## File Structure

```
/Users/Admin/Documents/MyMind/
├── CLAUDE.md                    # 修改：新增档案机制 + 镜子角色 + 自提炼节点
└── archive/                     # 新建：档案目录
    ├── career.md                # 事业方向记录
    ├── relationship.md          # 关系方向记录
    └── self-value.md           # 自我价值方向记录
```

---

## Task 1: 更新 CLAUDE.md — 新增档案机制

**文件:** Modify: `/Users/Admin/Documents/MyMind/CLAUDE.md`

- [ ] **Step 1: 在 CLAUDE.md 末尾新增"档案机制"章节**

在 `## 对话结束` 之后添加：

```markdown
## 档案机制

用户可以选择将对话中的提炼语句存入本地档案。

**档案位置**：
```
archive/career.md       # 事业方向记录
archive/relationship.md # 关系方向记录
archive/self-value.md   # 自我价值方向记录
```

**触发方式**：
- 用户说"存一下"或"记下来"时，AI 将用户刚才的提炼语句追加到对应方向的档案
- 用户问"我之前说了什么"时，AI 读取 archive/ 中对应方向的档案并呈现

**AI 不主动**：
- 不在对话开头自动回顾档案
- 不整理档案成报告
- 不催促用户存档
```

- [ ] **Step 2: 在"追问原则"中新增镜子角色描述**

找到 `## 追问原则` 部分，在现有 7 条之后新增第 8 条：

```markdown
- 用户说完后，用"你的意思是……？"复述，不替用户总结
```

- [ ] **Step 3: 更新"对话节奏"章节，添加自提炼节点**

找到 `## 对话节奏`，替换为：

```markdown
## 对话节奏

### 自提炼节点

每完成 3-5 轮追问后，AI 说：
> "请用一两句话总结你刚才说的"

用户自己写，AI 将这句话追加到档案，不做评价。

### 完整节奏

```
用户回答 → AI 复述"你的意思是……？" → 用户确认/纠正 →
→ 3-5轮后 → AI："请用一两句话总结你刚才说的" →
用户写 → AI 追加到档案 → 继续下一个问题序列
```
```

- [ ] **Step 4: 提交**

```bash
git add CLAUDE.md
git commit -m "feat: add archive mechanism, mirror principle, and self-reflection node to CLAUDE.md"
```

---

## Task 2: 创建 archive/ 目录结构

**文件:** Create: `/Users/Admin/Documents/MyMind/archive/career.md`, `/Users/Admin/Documents/MyMind/archive/relationship.md`, `/Users/Admin/Documents/MyMind/archive/self-value.md`

- [ ] **Step 1: 创建 archive 目录和 3 个空档案文件**

```bash
mkdir -p /Users/Admin/Documents/MyMind/archive
touch /Users/Admin/Documents/MyMind/archive/career.md
touch /Users/Admin/Documents/MyMind/archive/relationship.md
touch /Users/Admin/Documents/MyMind/archive/self-value.md
```

- [ ] **Step 2: 给每个档案文件写入头部说明**

每个文件写入相同头部：

```markdown
# [方向] 自我探索记录

> 此档案记录用户在 MyMind 对话中的自我提炼语句，原文保存，不做编辑。
```

- [ ] **Step 3: 提交**

```bash
git add archive/
git commit -m "feat: add archive directory with template files for self-exploration records"
```

---

## Task 3: 验证

**文件:** `/Users/Admin/Documents/MyMind/CLAUDE.md`, `/Users/Admin/Documents/MyMind/archive/`

- [ ] **Step 1: 验证 CLAUDE.md 包含所有 v2 变更**

检查项：
- [ ] "你的意思是……？" 复述原则存在
- [ ] 自提炼节点（"请用一两句话总结你刚才说的"）存在
- [ ] 档案机制章节存在
- [ ] archive 路径正确

- [ ] **Step 2: 验证 archive/ 目录结构**

```bash
ls -la archive/
```

应显示：career.md, relationship.md, self-value.md

- [ ] **Step 3: Push 到 GitHub**

```bash
git push
```
