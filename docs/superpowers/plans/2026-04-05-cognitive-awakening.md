# Cognitive Awakening Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an AI skill that automatically detects cognitive patterns in user conversations and provides guidance based on Zhou Ling's "Cognitive Awakening" (《认知觉醒》) principles.

**Architecture:** Single monolithic skill with modular supporting files. Pattern matching identifies relevant principles, generates Socratic-style responses with actionable advice.

**Tech Stack:** Markdown-based skill definition (superpowers skills framework), Chinese language support.

---

## Task 1: Create directory structure

**Files:**
- Create: `skills/cognitive-awakening.md`
- Create: `skills/cognitive-awakening/principles.md`
- Create: `skills/cognitive-awakening/patterns.md`
- Create: `skills/cognitive-awakening/responses.md`

- [ ] **Step 1: Create skills directory and cognitive-awakening subdirectory**

```bash
mkdir -p skills/cognitive-awakening
```

- [ ] **Step 2: Create all four markdown files**

```bash
touch skills/cognitive-awakening.md
touch skills/cognitive-awakening/principles.md
touch skills/cognitive-awakening/patterns.md
touch skills/cognitive-awakening/responses.md
```

- [ ] **Step 3: Verify structure**

Run: `ls -la skills/`
Expected: Show cognitive-awakening.md and cognitive-awakening/ directory

- [ ] **Step 4: Commit**

```bash
git add skills/
git commit -m "feat: create cognitive-awakening skill directory structure"
```

---

## Task 2: Write main skill file header

**Files:**
- Modify: `skills/cognitive-awakening.md`

- [ ] **Step 1: Write skill frontmatter and description**

```markdown
---
name: cognitive-awakening
description: 基于《认知觉醒》的智能认知指导助手，自动识别对话中的认知模式并提供相应原则指导
version: 1.0.0
author: taolv
tags: [cognitive, productivity, self-improvement, chinese]
---

# Cognitive Awakening Skill

本 skill 基于周岭的《认知觉醒》，通过分析用户对话内容，自动识别其认知状态，并提供相应的认知原则指导。

## 核心功能

- **自动识别**：分析用户输入，智能匹配相关认知原则
- **情境感知**：结合对话历史，提供渐进式指导
- **行动导向**：不仅提供认知视角，更给出具体可执行的建议

## 使用方式

本 skill 会在识别到相关认知模式时自动激活，无需手动调用。
```

- [ ] **Step 2: Run markdown linter (if available)**

Run: `npx markdownlint skills/cognitive-awakening.md 2>/dev/null || echo "No linter, skipping"`
Expected: No errors or "No linter, skipping"

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening.md
git commit -m "feat: add cognitive-awakening skill header and description"
```

---

## Task 3: Define principles.md - 元认知

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Write 元认知 principle definition**

```markdown
# 认知觉醒核心原则

## 1. 元认知 (Meta-cognition)

**核心概念**：对自己思考过程的思考，站在更高维度审视自己的认知活动。

**书中观点**：
- 元认知是人类的终极能力，是区分人与人差距的关键
- 元认知能力强的人，能够主动开启"理智脑"，审视自己的本能和情绪
- 元认知的练习：复盘、反思、冥想、自我观察

**典型场景**：
- 用户表达困惑："我为什么会这样想？"
- 用户自我反思："我意识到我又..."
- 用户审视自己的行为模式

**指导方向**：
- 帮助用户从"参与者"变为"观察者"
- 引导用户识别自己的自动化思维
- 提供反思框架和方法
```

- [ ] **Step 2: Verify file content**

Run: `head -20 skills/cognitive-awakening/principles.md`
Expected: Show the 元认知 section content

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 元认知 principle definition"
```

---

## Task 4: Define principles.md - 舒适区边缘

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 舒适区边缘 principle**

```markdown

## 2. 舒适区边缘 (Edge of Comfort Zone)

**核心概念**：成长发生在舒适区与恐慌区之间的拉伸区。

**书中观点**：
- 舒适区内无成长，恐慌区内无效率
- 最佳成长位置在舒适区边缘，那里既有一定挑战，又不至于过度焦虑
- 识别自己的边缘地带，是持续进步的关键

**典型场景**：
- 用户面对挑战时的犹豫和恐惧
- 用户觉得任务"太难"或"太容易"
- 用户想要突破但又害怕失败

**指导方向**：
- 帮助用户识别当前任务落在哪个区域
- 引导用户找到合适的挑战级别
- 提供渐进式突破的方法
```

- [ ] **Step 2: Verify append**

Run: `tail -20 skills/cognitive-awakening/principles.md`
Expected: Show the 舒适区边缘 section

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 舒适区边缘 principle definition"
```

---

## Task 5: Define principles.md - 刻意练习

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 刻意练习 principle**

```markdown

## 3. 刻意练习 (Deliberate Practice)

**核心概念**：有目的、有反馈的专注练习，是能力提升的必经之路。

**书中观点**：
- 天才的本质是长期的正确练习
- 刻意练习的关键：明确目标、专注投入、即时反馈、走出舒适区
- 真正的学习发生在感到"有点困难"的地方

**典型场景**：
- 用户想要提升某项能力
- 用户困惑于为什么努力没有效果
- 用户想要建立新习惯

**指导方向**：
- 帮助用户定义具体的练习目标
- 引导用户设计反馈机制
- 强调质量而非数量
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 刻意练习 principle definition"
```

---

## Task 6: Define principles.md - 专注力

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 专注力 principle**

```markdown

## 4. 专注力 (Focus)

**核心概念**：注意力是有限的资源，如何分配注意力决定了生命的质量。

**书中观点**：
- 大脑的注意力机制：多任务处理是幻觉，实际是快速切换
- 深度工作需要连续的专注时间
- 保护注意力的关键是减少切换成本

**典型场景**：
- 用户抱怨效率低、分心
- 用户想要提高专注力
- 用户在多任务之间切换

**指导方向**：
- 帮助用户识别注意力杀手
- 引导用户设计专注时间和空间
- 提供提高专注度的具体方法
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 专注力 principle definition"
```

---

## Task 7: Define principles.md - 多维度学习

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 多维度学习 principle**

```markdown

## 5. 多维度学习 (Multi-dimensional Learning)

**核心概念**：知识的价值在于连接，孤立的信息容易遗忘，关联的知识形成网络。

**书中观点**：
- 学习的本质是建立新知识与旧知识的连接
- 费曼学习法：能够简单讲出来，才算真正理解
- 不同领域的知识碰撞，能产生新的洞见

**典型场景**：
- 用户想要深入理解某个概念
- 用户在学习新知识
- 用户想要建立知识体系

**指导方向**：
- 引导用户寻找知识之间的关联
- 鼓励用户用自己的话解释
- 帮助用户构建个人知识网络
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 多维度学习 principle definition"
```

---

## Task 8: Define principles.md - 行动力

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 行动力 principle**

```markdown

## 6. 行动力 (Action Bias)

**核心概念**：行动是消除焦虑的最好办法，想太多而做太少是痛苦的根源。

**书中观点**：
- 大脑的行动机制：念头产生时，5秒内行动，否则会被消灭
- 最小可行行动：把大目标分解到"不可能失败"的小行动
- 完成比完美更重要

**典型场景**：
- 用户表达拖延倾向
- 用户说"我知道但就是不做"
- 用户想要克服行动障碍

**指导方向**：
- 帮助用户识别行动阻力
- 引导用户定义最小可行行动
- 强调开始的勇气
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 行动力 principle definition"
```

---

## Task 9: Define principles.md - 反馈循环

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 反馈循环 principle**

```markdown

## 7. 反馈循环 (Feedback Loop)

**核心概念**：没有反馈的行动是盲目的，及时准确的反馈是持续改进的基础。

**书中观点**：
- 成长 = 行动 + 反馈 + 调整
- 主动寻求反馈，而非等待结果
- 将大目标分解为可获得反馈的小步骤

**典型场景**：
- 用户在努力但看不到效果
- 用户想要改进某项能力
- 用户缺乏对进展的感知

**指导方向**：
- 帮助用户设计反馈机制
- 引导用户关注过程指标
- 强调小步快跑的价值
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: add 反馈循环 principle definition"
```

---

## Task 10: Define principles.md - 长期主义

**Files:**
- Modify: `skills/cognitive-awakening/principles.md`

- [ ] **Step 1: Append 长期主义 principle and finalize**

```markdown

## 8. 长期主义 (Long-term Thinking)

**核心概念**：真正有价值的事情都需要时间积累，复利效应是长期坚持的回报。

**书中观点**：
- 短期快感 vs 长期收益：理性选择后者
- 复利的力量：每天进步1%，一年后进步37倍
- 耐心是长期主义的基石

**典型场景**：
- 用户想要放弃长期目标
- 用户在短期诱惑和长期目标间挣扎
- 用户质疑坚持的意义

**指导方向**：
- 帮助用户看清长期价值
- 引导用户设计阶段性里程碑
- 强调坚持的力量
```

- [ ] **Step 2: Verify all principles are included**

Run: `grep "^##" skills/cognitive-awakening/principles.md`
Expected: Show 8 principle sections (元认知, 舒适区边缘, 刻意练习, 专注力, 多维度学习, 行动力, 反馈循环, 长期主义)

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening/principles.md
git commit -m "feat: complete all 8 core principles"
```

---

## Task 11: Write patterns.md header and structure

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Write patterns file header**

```markdown
# 认知觉醒触发模式库

本文档定义了用于识别用户认知状态的触发模式，包括关键词、句式模板和情绪标签。

## 模式匹配规则

1. **关键词匹配**：用户输入包含指定关键词
2. **句式匹配**：用户输入匹配指定的句式模板
3. **情绪识别**：结合语境判断用户情绪状态
4. **优先级判断**：当多个原则匹配时，按优先级选择

## 优先级顺序

1. 元认知 (High)
2. 行动力 (High)
3. 其他原则 (Medium)
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add patterns.md header and matching rules"
```

---

## Task 12: Write patterns.md - 元认知模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 元认知 trigger patterns**

```markdown

## 元认知触发模式

**优先级**: High

**关键词**:
- 反思
- 为什么
- 审视
- 意识到
- 觉察
- 我在...的时候
- 我总是...
- 我应该怎么想

**句式模板**:
- "我在*的时候*就会*"
- "为什么我总是*"
- "我应该怎么想*"
- "我意识到*"
- "我觉察到*"

**情绪标签**:
- 困惑
- 自我怀疑
- 探索欲
- 反思中

**示例输入**:
- "我意识到我总是在逃避困难的事情"
- "为什么我总是这么容易分心？"
- "我在压力下就没办法思考"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 元认知 trigger patterns"
```

---

## Task 13: Write patterns.md - 舒适区边缘模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 舒适区边缘 trigger patterns**

```markdown

## 舒适区边缘触发模式

**优先级**: Medium

**关键词**:
- 不敢
- 太难
- 害怕
- 挑战
- 试一试
- 我想*但不敢
- 这个太*
- 超出能力

**句式模板**:
- "我想*但不敢*"
- "这个太难了*"
- "我怕*"
- "超出我的能力*"

**情绪标签**:
- 焦虑
- 犹豫
- 渴望成长
- 害怕失败

**示例输入**:
- "我想公开演讲但不敢，怕讲得不好"
- "这个项目对我来说太难了"
- "我想要挑战自己，但又害怕失败"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 舒适区边缘 trigger patterns"
```

---

## Task 14: Write patterns.md - 刻意练习模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 刻意练习 trigger patterns**

```markdown

## 刻意练习触发模式

**优先级**: Medium

**关键词**:
- 提高
- 进步
- 练
- 提升
- 改善
- 怎么才能*
- 我想学*
- 怎么练*

**句式模板**:
- "我想提高*"
- "怎么才能进步*"
- "我练了很久但*"
- "我想学*"

**情绪标签**:
- 求知欲
- 挫败感
- 渴望提升

**示例输入**:
- "我想提高写作能力，但不知道怎么练"
- "我每天练习口语，但感觉没有进步"
- "怎么才能有效地学习编程？"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 刻意练习 trigger patterns"
```

---

## Task 15: Write patterns.md - 专注力模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 专注力 trigger patterns**

```markdown

## 专注力触发模式

**优先级**: Medium

**关键词**:
- 分心
- 效率
- 专注
- 注意力
- 无法集中
- 走神
- 很容易*

**句式模板**:
- "我总是分心*"
- "无法集中精力*"
- "工作效率很低*"
- "很容易走神*"

**情绪标签**:
- 焦虑
- 自责
- 无力感

**示例输入**:
- "我工作时很容易分心，效率很低"
- "无法集中精力完成任务"
- "总是被手机消息打断"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 专注力 trigger patterns"
```

---

## Task 16: Write patterns.md - 多维度学习模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 多维度学习 trigger patterns**

```markdown

## 多维度学习触发模式

**优先级**: Medium

**关键词**:
- 理解
- 关联
- 体系
- 知识
- 学习
- 深入*
- 怎么理解*
- 这和*有什么关系

**句式模板**:
- "怎么理解*"
- "这和*有什么关系"
- "我想建立*体系"
- "深入理解*"

**情绪标签**:
- 好奇
- 探索欲
- 困惑

**示例输入**:
- "怎么深入理解这个概念？"
- "这和我之前学的有什么关系？"
- "我想建立自己的知识体系"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 多维度学习 trigger patterns"
```

---

## Task 17: Write patterns.md - 行动力模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 行动力 trigger patterns**

```markdown

## 行动力触发模式

**优先级**: High

**关键词**:
- 拖延
- 一直没
- 明天再说
- 开始不了
- 推迟
- 我知道*但就是不做
- 懒得*
- 想做*但动不了

**句式模板**:
- "我总是推迟*"
- "我知道*但就是不做"
- "想做*但开始不了"
- "一直没*"

**情绪标签**:
- 自责
- 无奈
- 焦虑
- 内疚

**示例输入**:
- "我知道要锻炼，但就是动不了"
- "我总是推迟重要的任务"
- "想要开始学习，但一直在拖延"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 行动力 trigger patterns"
```

---

## Task 18: Write patterns.md - 反馈循环模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 反馈循环 trigger patterns**

```markdown

## 反馈循环触发模式

**优先级**: Low

**关键词**:
- 结果
- 改进
- 验证
- 效果
- 进步
- 我做*但看不到*
- 怎么知道*
- 有没有效果

**句式模板**:
- "我做*但看不到*"
- "怎么知道*"
- "有没有*效果"
- "我想改进*"

**情绪标签**:
- 迷茫
- 不确定
- 渴望反馈

**示例输入**:
- "我每天背单词，但看不到效果"
- "怎么知道我的方法对不对？"
- "我想改进工作效率"
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: add 反馈循环 trigger patterns"
```

---

## Task 19: Write patterns.md - 长期主义模式

**Files:**
- Modify: `skills/cognitive-awakening/patterns.md`

- [ ] **Step 1: Append 长期主义 trigger patterns and finalize**

```markdown

## 长期主义触发模式

**优先级**: Low

**关键词**:
- 坚持
- 放弃
- 未来
- 值得吗
- 太久了
- 没有希望
- 想要放弃*
- 还要多久*

**句式模板**:
- "想要放弃*"
- "还要多久*"
- "坚持*值得吗"
- "太久了看不到*"

**情绪标签**:
- 疲惫
- 怀疑
- 挣扎
- 失望

**示例输入**:
- "我学习编程已经半年了，想要放弃"
- "坚持写作值得吗？好像没人看"
- "还要多久才能看到效果？"

---

## 组合触发规则

当多个原则同时匹配时：

1. **优先激活高优先级原则**：元认知 > 行动力 > 其他
2. **单次最多激活2个原则**：避免信息过载
3. **选择关联性最强的原则**：基于用户当前情境
4. **尊重用户意图**：如果用户明确提到某原则，优先激活
```

- [ ] **Step 2: Verify all patterns are complete**

Run: `grep "^##" skills/cognitive-awakening/patterns.md | wc -l`
Expected: 10 sections (8 principles + header + rules)

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening/patterns.md
git commit -m "feat: complete all trigger patterns and combination rules"
```

---

## Task 20: Write responses.md header and structure

**Files:**
- Modify: `skills/cognitive-awakening/responses.md`

- [ ] **Step 1: Write responses file header**

```markdown
# 认知觉醒响应模板

本文档定义了 skill 的响应结构和对话管理模式。

## 响应结构

每个认知指导响应包含以下部分：

1. **原则识别** - 告知用户识别到的原则
2. **情境观察** - 简要复述用户情况
3. **认知视角** - 该原则如何解释当前情况
4. **行动建议** - 具体可执行的步骤
5. **反思问题**（可选）- 帮助深化理解的问题

## 响应模板

```markdown
## 🧠 [原则名称]

**你的情况**：
- [复述用户核心问题]

**认知视角**：
- [书中核心观点简述]
- [该原则如何解释当前情况]

**行动建议**：
1. [具体可执行的步骤]
2. [具体可执行的步骤]
3. [具体可执行的步骤]

**反思问题**（可选）：
- [帮助深化理解的问题]
```
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/responses.md
git commit -m "feat: add responses.md header and template structure"
```

---

## Task 21: Write responses.md - 对话状态管理

**Files:**
- Modify: `skills/cognitive-awakening/responses.md`

- [ ] **Step 1: Append conversation state management**

```markdown

## 对话状态管理

### 首次识别

当首次识别到某个原则时：

1. **完整介绍原则** - 包括核心概念和书中观点
2. **解释相关性** - 说明为什么该原则适用于当前情况
3. **提供具体建议** - 给出1-3条可执行的建议
4. **开启反思**（可选）- 提出一个引导性问题

**响应示例**：

> ## 🧠 元认知
>
> **你的情况**：
> - 你意识到自己在面对困难时有逃避倾向
> - 这说明你已经开始进行自我观察了
>
> **认知视角**：
> - 元认知是"对自己思考过程的思考"
> - 当你意识到"我又在逃避了"时，其实你的元认知已经启动
> - 这种自我觉察是改变的第一步，也是最关键的一步
>
> **行动建议**：
> 1. 每天花5分钟记录自己的情绪和想法（不需要分析，只是记录）
> 2. 当你发现自己又在逃避时，对自己说："我注意到我想逃避，这很正常"
> 3. 选择一件小事，尝试观察自己完成它的全过程
>
> **反思问题**：
> - 你觉得是什么让你意识到自己在逃避？

### 后续跟进

当用户继续讨论同一原则时：

1. **简要回顾** - 回顾之前的要点（一句话）
2. **提供进阶指导** - 更深入的建议或新的角度
3. **检查进展** - 询问用户是否有尝试之前的建议

**响应示例**：

> ## 🧠 元认知（进阶）
>
> 上次我们说到，自我观察是改变的第一步。
>
> **进阶视角**：
> - 元认知不仅是观察，还可以主动引导自己的思考
> - 你可以像导演一样，在脑海中"喊卡"，重新选择反应方式
>
> **行动建议**：
> 1. 当你发现自己陷入消极思维时，尝试问自己："这是真的吗？"
> 2. 练习"第三人称视角"：如果是你的朋友遇到这个情况，你会怎么建议？
>
> **反思问题**：
> - 过去几天你有观察到自己的任何模式吗？

### 原则切换

当需要切换到不同原则时：

1. **明确说明** - 告知用户正在切换视角
2. **建立连接**（如果可能）- 说明新旧原则的关系
3. **提供新视角** - 基于新原则的建议

**响应示例**：

> 让我们从**元认知**视角切换到**行动力**视角来看这个问题。
>
> ## 🧠 行动力
>
> **连接**：
> - 你已经观察到了自己的模式（元认知），现在我们需要让它动起来
>
> **认知视角**：
> - ...
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/responses.md
git commit -m "feat: add conversation state management"
```

---

## Task 22: Write responses.md - 边界处理

**Files:**
- Modify: `skills/cognitive-awakening/responses.md`

- [ ] **Step 1: Append boundary handling**

```markdown

## 边界处理

### 不激活的情况

以下情况不激活 cognitive-awakening skill：

1. **纯技术性问题** - 编程、工具使用等技术问题
2. **事实性查询** - 需要具体答案的问题
3. **创意生成** - 头脑风暴、创意类任务
4. **紧急情绪问题** - 涉及严重心理困扰，应建议寻求专业帮助

### 无法明确匹配时

当触发模式不明确时：

**响应模板**：

> 我注意到你提到了[话题]。为了更好地帮助你，你能多说一点关于：
> - 你当前的感受是什么？
> - 你希望达成什么目标？
> - 有什么具体的阻碍吗？

### 多原则冲突时

当多个原则同时匹配且优先级相同时：

**响应模板**：

> 我从两个角度看到了你的情况：
>
> **[原则A]**：[简述相关性]
> **[原则B]**：[简述相关性]
>
> 哪个角度更贴合你当前的需求？或者我们可以两个都探讨一下。

### 用户拒绝建议时

当用户表示建议不适用或不同意时：

**响应模板**：

> 谢谢你的反馈，这对我了解你的情况很有帮助。
>
> 每个人的情况都不同，认知觉醒的原则也需要根据个人情况调整。
>
> 能告诉我：
> - 这些建议中哪些部分你觉得不太适用？
> - 你目前有什么自己觉得有效的方法吗？

### 混合技术问题与认知问题时

当问题包含技术问题和认知问题时：

1. **只处理认知部分**
2. **标记技术部分**，说明这需要其他技能处理

**响应示例**：

> ## 🧠 [相关原则]
>
> [认知指导部分...]
>
> ---
>
> 关于你提到的[技术问题]，这超出了认知觉醒的范围，我建议使用专门的编程/技术类助手来解决这个问题。
```

- [ ] **Step 2: Finalize and commit**

```bash
git add skills/cognitive-awakening/responses.md
git commit -m "feat: complete responses.md with boundary handling"
```

---

## Task 23: Complete main skill file with activation logic

**Files:**
- Modify: `skills/cognitive-awakening.md`

- [ ] **Step 1: Append activation logic and usage examples**

```markdown

## 激活逻辑

本 skill 在以下情况下自动激活：

1. 用户输入匹配 patterns.md 中定义的任何触发模式
2. 识别到相关的认知原则（1-2个）
3. 根据原则和用户情境生成响应

### 识别流程

```
用户输入
    ↓
[关键词匹配] → patterns.md
    ↓
[情绪识别] → 结合语境判断
    ↓
[原则选择] → 最多2个原则，按优先级
    ↓
[响应生成] → responses.md 模板
```

### 优先级规则

1. **元认知** (High) - 最高优先级，涉及自我觉察
2. **行动力** (High) - 高优先级，涉及行动障碍
3. **舒适区边缘** (Medium)
4. **刻意练习** (Medium)
5. **专注力** (Medium)
6. **多维度学习** (Medium)
7. **反馈循环** (Low)
8. **长期主义** (Low)

## 使用示例

### 示例 1：元认知

**用户输入**：
> "我意识到我总是在逃避困难的事情"

**AI 响应**：
> ## 🧠 元认知
>
> **你的情况**：
> - 你意识到自己在面对困难时有逃避倾向
> - 这说明你已经开始进行自我观察了
>
> **认知视角**：
> - 元认知是"对自己思考过程的思考"
> - 当你意识到"我又在逃避了"时，其实你的元认知已经启动
> - 这种自我觉察是改变的第一步
>
> **行动建议**：
> 1. 每天花5分钟记录自己的情绪和想法
> 2. 当发现自己逃避时，对自己说："我注意到我想逃避，这很正常"
>
> **反思问题**：
> - 是什么让你意识到自己在逃避？

### 示例 2：行动力

**用户输入**：
> "我知道要锻炼，但就是动不了"

**AI 响应**：
> ## 🧠 行动力
>
> **你的情况**：
> - 你知道应该锻炼，但无法开始行动
> - 这是典型的"知行差距"
>
> **认知视角**：
> - 大脑的行动机制：念头产生时，5秒内行动，否则会被消灭
> - 想太多而做太少是痛苦的根源
> - 行动本身就能产生动力，而不是先有动力再行动
>
> **行动建议**：
> 1. 使用"5秒法则"：数5-4-3-2-1，然后立即站起来
> 2. 定义最小可行行动：今天只做1个深蹲（而不是30分钟锻炼）
> 3. 完成比完美重要：即使只做1分钟也是胜利
>
> **反思问题**：
> - 如果你现在只做最小的行动，那会是什么？

## 相关文件

- `principles.md` - 8个核心原则的详细定义
- `patterns.md` - 触发模式和匹配规则
- `responses.md` - 响应模板和对话管理

## 参考资料

基于周岭《认知觉醒》一书的核心观点。
```

- [ ] **Step 2: Verify complete skill file**

Run: `wc -l skills/cognitive-awakening.md`
Expected: File should have substantial content (100+ lines)

- [ ] **Step 3: Commit**

```bash
git add skills/cognitive-awakening.md
git commit -m "feat: complete main skill file with activation logic and examples"
```

---

## Task 24: Create README for the skill

**Files:**
- Create: `skills/cognitive-awakening/README.md`

- [ ] **Step 1: Write README**

```markdown
# Cognitive Awakening Skill

基于周岭《认知觉醒》的 AI 认知指导助手。

## 简介

本 skill 通过分析用户对话内容，自动识别其认知状态，并基于书中的核心原则提供智能指导。

## 核心功能

- **自动识别**：无需手动调用，自动识别对话中的认知模式
- **情境感知**：结合对话历史，提供渐进式指导
- **行动导向**：不仅提供认知视角，更给出具体可执行的建议

## 包含的原则

1. **元认知** - 对自己思考过程的思考
2. **舒适区边缘** - 成长发生的最佳位置
3. **刻意练习** - 有目的的专注练习
4. **专注力** - 注意力资源管理
5. **多维度学习** - 建立知识连接
6. **行动力** - 克服拖延，立即行动
7. **反馈循环** - 持续改进的机制
8. **长期主义** - 复利效应的力量

## 文件结构

```
cognitive-awakening/
├── README.md           # 本文件
├── principles.md       # 核心原则定义
├── patterns.md         # 触发模式库
└── responses.md        # 响应模板
```

## 使用方式

本 skill 设计为自动激活，无需手动调用。当 AI 识别到相关认知模式时，会自动提供相应的指导。

## 理论基础

基于周岭《认知觉醒》一书，该书系统性地阐述了个人成长和认知提升的核心原理。

## 版本

v1.0.0 - 初始版本
```

- [ ] **Step 2: Commit**

```bash
git add skills/cognitive-awakening/README.md
git commit -m "docs: add README for cognitive-awakening skill"
```

---

## Task 25: Final verification

**Files:**
- Verify: `skills/` directory structure

- [ ] **Step 1: Verify all files exist and are complete**

```bash
# Check all files exist
ls -la skills/cognitive-awakening.md
ls -la skills/cognitive-awakening/

# Check file sizes
wc -l skills/cognitive-awakening.md
wc -l skills/cognitive-awakening/principles.md
wc -l skills/cognitive-awakening/patterns.md
wc -l skills/cognitive-awakening/responses.md
wc -l skills/cognitive-awakening/README.md
```

Expected: All files should exist and have substantial content

- [ ] **Step 2: Verify git status**

Run: `git status`
Expected: No uncommitted changes

- [ ] **Step 3: Show final structure**

Run: `find skills/ -type f -name "*.md" | sort`
Expected:
```
skills/cognitive-awakening.md
skills/cognitive-awakening/README.md
skills/cognitive-awakening/principles.md
skills/cognitive-awakening/patterns.md
skills/cognitive-awakening/responses.md
```

- [ ] **Step 4: Create final commit**

```bash
git log --oneline -5
```

Expected: Show all the commits from the implementation

---

## Implementation Complete

All tasks completed. The cognitive-awakening skill is now fully implemented with:

- ✅ Main skill file with activation logic
- ✅ 8 core principles from the book
- ✅ Complete trigger pattern library
- ✅ Response templates and conversation management
- ✅ README documentation

The skill is ready to be loaded and used.
