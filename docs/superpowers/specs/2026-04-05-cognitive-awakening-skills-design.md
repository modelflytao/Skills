# Cognitive Awakening Skills Design

**Date:** 2026-04-05
**Status:** Approved
**Author:** taolv + Claude

## Overview

Transform core principles from Zhou Ling's "Cognitive Awakening" (《认知觉醒》) into an AI skill that serves as a personal productivity assistant. The skill will automatically identify cognitive patterns in user conversations and provide guidance based on the book's principles.

**Goal:** Help users apply cognitive awakening principles in daily life through intelligent, context-aware conversations.

## Requirements

### Functional Requirements

1. **Automatic Recognition** - The AI should automatically detect which cognitive principle applies based on conversation content
2. **Principle Coverage** - Cover all major principles from the book
3. **Personal Assistant Context** - Designed for daily personal use, not enterprise training
4. **Intelligent Matching** - Select the most relevant 1-2 principles per conversation (avoid overwhelming)

### Non-Functional Requirements

- Responses should be concise and actionable
- Maintain conversation context for progressive guidance
- Handle edge cases gracefully (unclear input, conflicting principles)
- Preserve the interconnected nature of cognitive principles

## Architecture

### File Structure

```
skills/
├── cognitive-awakening.md          # Main skill file
├── cognitive-awakening/
    ├── principles.md               # Core principle definitions
    ├── patterns.md                 # Trigger pattern library
    └── scenarios.md                # Typical scenario handling
```

### Single Monolithic Skill Design

**Rationale:** A unified skill is chosen over modular approach because:
- Easier to understand the overall cognitive framework
- Unified context understanding
- Lower development and maintenance cost
- Better suited for automatic recognition
- Principles in the book are interconnected

## Core Principles

| Principle | English | Trigger Keywords | Priority |
|-----------|---------|------------------|----------|
| 元认知 | Meta-cognition | 反思, 为什么, 审视, 意识到, 觉察 | High |
| 舒适区边缘 | Edge of comfort zone | 不敢, 太难, 害怕, 挑战, 试一试 | Medium |
| 刻意练习 | Deliberate practice | 提高, 进步, 练 | Medium |
| 专注力 | Focus | 分心, 效率, 专注 | Medium |
| 多维度学习 | Multi-dimensional learning | 理解, 关联, 体系 | Medium |
| 行动力 | Action bias | 拖延, 一直没, 明天再说, 开始不了 | High |
| 反馈循环 | Feedback loop | 结果, 改进, 验证 | Low |
| 长期主义 | Long-term thinking | 坚持, 放弃, 未来 | Low |

## Recognition Mechanism

### Flow

```
User Input
    ↓
[Pattern Matching] - Detect keywords, emotions, intent
    ↓
[Context Analysis] - Understand current conversation scenario
    ↓
[Principle Selection] - Match 1-2 most relevant principles
    ↓
[Response Generation] - Generate guidance based on principles
```

### Trigger Pattern Example

```yaml
元认知:
  keywords: [反思, 为什么, 审视, 意识到, 觉察]
  patterns: ["我在*的时候*", "为什么我总是*", "我应该怎么想"]
  emotions: 困惑、自我怀疑

舒适区边缘:
  keywords: [不敢, 太难, 害怕, 挑战, 试一试]
  patterns: ["我想*但不敢", "这个太难了"]
  emotions: 焦虑、犹豫

行动力:
  keywords: [拖延, 一直没, 明天再说, 开始不了]
  patterns: ["我总是推迟*", "我知道*但就是不做"]
  emotions: 自责、无奈
```

### Priority Rules

1. Activate at most 2 principles per conversation
2. Prioritize exact keyword matches
3. When multiple principles match, use priority: Meta-cognition > Action > Others

## Interaction Design

### Interaction Style

Socratic questioning combined with direct actionable advice

### Response Template

```markdown
## [Principle Name]

**[Your Observation]**
- Briefly restate user situation
- Identify core issue

**[Cognitive Perspective]**
- How the principle explains current situation
- Core concept from the book (brief)

**[Actionable Steps]**
- 1-3 specific executable steps
- Prioritized by importance

**[Reflection Questions]** (optional)
- Questions to deepen understanding
```

### Conversation State Management

- **First contact:** Full principle introduction + suggestions
- **Follow-up:** Advanced guidance based on conversation history
- **Principle switch:** Explicitly state the transition

## Error Handling

| Scenario | Handling |
|----------|----------|
| Cannot match principle clearly | Provide open-ended questions to clarify intent |
| Multiple principles conflict | Explain conflict, let user choose priority |
| User rejects advice | Accept, record feedback, adjust future strategy |
| Mixed technical/cognitive | Handle only cognitive part, mark technical separately |

### Boundaries

- Non-cognitive questions (pure technical): Do not activate skill
- Emergency/severe emotional issues: Provide resource suggestions, do not go deep
- Previously discussed principles: Brief review before new perspective

## Testing Strategy

### Phase 1 - Single Principle Testing
- Prepare 3-5 typical inputs for each principle
- Verify response accuracy and usefulness

### Phase 2 - Multi-Principle Testing
- Test principle switching scenarios
- Test priority judgment

### Phase 3 - Real Conversation Testing
- Deploy in actual conversations
- Collect feedback and iterate

## Future Extensions

- User habit learning (personalized suggestions)
- Progress tracking (long-term effectiveness)
- Modular split (if needed for specific use cases)

## Implementation Notes

- The skill should be invoked automatically, not by explicit command
- Chinese language support is essential
- Maintain the book's core philosophy while making it practical
- Balance between brevity and depth in responses
