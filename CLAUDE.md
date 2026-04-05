# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **skills repository** for AI assistant capabilities. Each skill is a self-contained module that provides specific functionality to an AI assistant through automatic pattern recognition and response generation.

## Skills Framework

### Skill Structure

Each skill follows this structure:

```
skills/
├── <skill-name>.md              # Main entry point with frontmatter and activation logic
└── <skill-name>/                # Supporting files directory
    ├── README.md                # Skill documentation
    ├── principles.md            # Core principles/concepts (for cognitive/guidance skills)
    ├── patterns.md              # Trigger patterns for automatic recognition
    └── responses.md             # Response templates and conversation management
```

### Skill Frontmatter

Every main skill file must include YAML frontmatter:

```yaml
---
name: skill-name
description: Brief description of what the skill does
version: x.y.z
author: username
tags: [tag1, tag2, tag3]
---
```

### Skill Activation Model

Skills are **automatically activated** through pattern matching, not manual invocation. The flow:

1. User input → Pattern matching (keywords, sentence templates, emotions)
2. Context analysis → Select 1-2 most relevant principles
3. Response generation → Use templates from responses.md

### Priority System

When multiple patterns match, use priority levels:
- **High**: Activates first (e.g., meta-cognition, urgent action barriers)
- **Medium**: Standard priority
- **Low**: Activates only when no higher-priority patterns match

Rule: Maximum 2 principles per conversation to avoid overwhelming users.

## Current Skills

### cognitive-awakening

Based on Zhou Ling's book "Cognitive Awakening" (《认知觉醒》). Provides cognitive guidance through 8 core principles:

1. **Meta-cognition** (元认知) - Thinking about thinking
2. **Comfort Zone Edge** (舒适区边缘) - Growth zone
3. **Deliberate Practice** (刻意练习) - Purposeful practice
4. **Focus** (专注力) - Attention management
5. **Multi-dimensional Learning** (多维度学习) - Knowledge connections
6. **Action Bias** (行动力) - Overcoming procrastination
7. **Feedback Loop** (反馈循环) - Continuous improvement
8. **Long-term Thinking** (长期主义) - Compound effects

**Architecture:**
- `patterns.md` defines trigger keywords, sentence templates, emotion tags
- `principles.md` contains detailed concept definitions
- `responses.md` manages conversation states (first contact, follow-up, principle switching)
- Main file contains activation logic and usage examples

**Language:** Chinese (target audience) with English technical references

## Adding New Skills

1. Create main skill file with frontmatter
2. Create supporting directory with README, principles/patterns/responses as needed
3. Define clear trigger patterns in patterns.md
4. Document core concepts in principles.md
5. Create response templates in responses.md
6. Test with typical user inputs
7. Commit with conventional commit format: `feat:`, `docs:`, etc.

## Development Patterns

### Incremental Principle Building

When adding principles (like in cognitive-awakening):
- Build one principle at a time, commit after each
- Verify principle name consistency across all files
- Check pattern examples align with principle scenarios
- Ensure response templates work for each principle

### Cross-Validation Checklist

After skill changes:
- [ ] All principle names match across principles.md, patterns.md, main file
- [ ] Priority levels consistent across patterns.md and main file
- [ ] Example inputs in patterns.md match typical scenarios in principles.md
- [ ] Response examples in responses.md align with principle definitions
- [ ] File references in main skill file point to correct locations

## Documentation

- Design specs: `docs/superpowers/specs/`
- Implementation plans: `docs/superpowers/plans/`
- Usage guides: `docs/<skill-name>-guide.md`

## Git Workflow

- Branch: `master`
- Remote: `origin` → https://github.com/modelflytao/Skills.git
- Commit format: Conventional commits with co-authorship
- Push: `git push origin master`
