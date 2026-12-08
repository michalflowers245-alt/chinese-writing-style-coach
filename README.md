# 中文写作风格教练 Skill

A writing skill that applies an author-provided style to topics, drafts, and finished content:

- clear judgment
- strong structure
- human language
- grounded analysis
- emotional restraint without emotional coldness

This is not a generic "good writing" prompt.
It is a voice system for producing content that sounds like a specific person with a specific way of seeing reality.

## What This Skill Does

This repository helps turn raw topics, drafts, and ideas into content that follows the author's provided writing style.

It is built for tasks like:

- rewriting copy into the author's voice
- sharpening titles and openings
- diagnosing whether a topic fits the account
- turning flat questions into structural questions
- writing short video scripts, articles, and topic breakdowns
- preserving a consistent人格号表达方式

## Core Positioning

The shortest accurate定位 is:

**替普通年轻人解释现实，拆掉幻觉，留下方法。**

Expanded version:

**替年轻人拆现实、讲人性、给方法，但不贩卖焦虑。**

This voice is not trying to:

- perform intelligence
- vent emotion
- imitate social critics
- mass-produce content that only sounds "sharp"

This voice is trying to:

- explain what is really happening
- show the structure behind everyday困境
- keep empathy without surrendering judgment
- leave readers clearer, not just triggered

## Best-Fit Topics

This skill is strongest when applied to topics such as:

- young people's现实困境
- college, education, class, and effort
- family control, boundaries, and emotional roots
- work, money, risk, and decision traps
- human nature and growth
- grounded explanations of AI or new things for ordinary people

## Repository Structure

```text
personal-writing-voice-skill/
├─ SKILL.md
├─ README.md
├─ agents/
│  └─ openai.yaml
├─ living-system/
│  ├─ README.md
│  ├─ intake-template.md
│  └─ update-checklist.md
├─ corpus/
│  ├─ README.md
│  ├─ extracted-patterns.md
│  ├─ sample-index.md
│  └─ update-log.md
└─ references/
   ├─ anti-patterns.md
   ├─ audience.md
   ├─ editing-rubric.md
   ├─ examples.md
   ├─ identity.md
   ├─ integration-notes.md
   ├─ language-patterns.md
   ├─ case-library.md
   ├─ before-after-pack.md
   ├─ sentence-bank.md
   ├─ topic-selection-engine.md
   ├─ territory.md
   ├─ transformations.md
   ├─ platform-playbooks.md
   ├─ voice-corpus.md
   ├─ voice-contract.md
   └─ writing-engine.md
```

## How To Use

### In Codex or a compatible skill system

Place the folder where your skill runtime can load it, then trigger it with prompts such as:

- 用我的风格写
- 改成我的语气
- 按我的人格号来
- 帮我拆这个选题
- 把这个话题讲清楚但不要情绪输出

### As a writing reference

You can also use this repository manually:

1. Read `SKILL.md` for the core system.
2. Read `references/identity.md` to understand who the author is.
3. Read `references/writing-engine.md` before shaping a topic.
4. Read `references/language-patterns.md`, `references/sentence-bank.md`, `references/voice-corpus.md`, and `references/transformations.md` when writing.
5. Use `references/before-after-pack.md` when rewriting weak drafts.
6. Use `references/writing-engine.md` to sharpen structural cuts.
7. Use `references/material-standards.md` to select verifiable and authorized source material.
8. Use `references/topic-selection-engine.md` when topic choice itself is the problem.
9. Use `references/platform-playbooks.md` for format-specific output.
10. Use `references/editing-rubric.md` before finalizing.

## Writing Philosophy

This skill is based on a simple principle:

**不要把人骂醒。要把人讲明白。**

That means:

- do not answer the shallow version of a question
- rewrite the topic into a structure problem
- return to the ordinary person's real situation
- end with clarity, not empty comfort

## Quality Standard

If the output could have been written by any competent creator, it is not good enough.

The output should feel:

- recognizably personal
- structurally clear
- emotionally disciplined
- useful without sounding instructional

## Status

Current version:

- complete core skill package
- repository-ready structure
- voice references
- examples
- sentence bank
- transformation patterns
- platform playbooks
- case library
- voice corpus
- before/after rewrite pack

This repository can still be improved by adding:

- more authentic sample sentences from the author
- more before/after rewrite pairs
- platform-specific variants for short video, Xiaohongshu, and articles

## Living System

This repository is structured as a living voice system, not a static prompt dump. Update the reusable rules from samples the author owns or is authorized to use. Keep private drafts and client material local; do not commit raw material by default. See `living-system/` for the review checklist.

See:

- `living-system/README.md`
- `living-system/intake-template.md`
- `living-system/update-checklist.md`

## Status, Privacy, and License

This is a reusable writing framework, not a guarantee that every draft will match a particular person. The repository contains personal writing samples; they are not transferred by the MIT License. The current public branch does not bundle the removed third-party author-specific references. Review [LICENSE-SCOPE.md](LICENSE-SCOPE.md) and do not add private drafts or unauthorized third-party material.

The repository itself does not run a service or collect prompts. Text submitted to an AI assistant is handled under that assistant's own settings. Report reproducible issues through [GitHub Issues](https://github.com/michalflowers245-alt/personal-writing-voice-skill/issues). See [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [DESIGN_REFERENCES.md](DESIGN_REFERENCES.md) for maintenance details.

The MIT license covers the original Skill framework only; personal samples and third-party material are outside its scope. See [LICENSE](LICENSE) and [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

## Public material update — 2026-12-08

The current `main` branch removes two third-party author-specific reference files because their redistribution permission was not documented. The user-authored writing framework and sample system remain. Personal samples are not covered by MIT; do not add private drafts or client material. Git history is preserved, so earlier commits may still contain the removed references. See [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

## Maintainer rights confirmation

On 2026-12-09, the maintainer confirmed that the personal writing samples and reference materials currently included here are original or authorized for public redistribution. They are not licensed under MIT by this statement. The two removed author-specific reference files remain excluded from `main`; see [LICENSE-SCOPE.md](LICENSE-SCOPE.md).
