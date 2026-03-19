# justtotalk [![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md) [![ru](https://img.shields.io/badge/lang-ru-green.svg)](README.ru.md)

> A read-only Codex skill that pauses coding and explains code, systems, and feature ideas in plain language.

`justtotalk` is a standalone repository for one Codex skill with one clear job: stop implementation mode, inspect the real project, and translate technical complexity into calm, human explanations for non-programmers, vibe-coders, founders, and product-minded users.

## What It Does

- explains files, flows, APIs, and feature behavior in simple language
- translates jargon into normal human words
- stays strictly read-only and never edits code
- helps brainstorm product ideas, tradeoffs, and simplifications
- points out risks, hidden complexity, and side effects before you build

## Who It Is For

- vibe-coders and non-programmers who feel lost in code
- founders and operators who need technical clarity without implementation noise
- product-minded builders who want to discuss ideas before writing code
- Codex users who want a deliberate "don't code yet" mode

## Install In Codex

Ask Codex:

```text
Use $skill-installer to install https://github.com/evsyukovsmm-pixel/justtotalk/tree/main/skills/justtotalk
```

You can hand that line to another Codex agent and it can install the skill by itself.

Manual install:

```bash
cp -R skills/justtotalk ~/.codex/skills/
```

Restart Codex after installation.

## How To Use

- `Use $justtotalk to talk me through this codebase.`
- `Use $justtotalk to explain this feature like I'm not a programmer.`
- `Use $justtotalk to help me think through this before we code.`
- `Use $justtotalk to compare these options without editing anything.`

## Repository Layout

- [skills/justtotalk](./skills/justtotalk/) - the installable skill
- [README.md](./README.md) - English overview
- [README.ru.md](./README.ru.md) - Russian overview

## What Makes It Different

- it explains before it suggests implementation
- it keeps the tone human instead of programmer-to-programmer
- it stays critical and points at weak ideas, not just agreeable ones
- it never quietly slips into edit mode

## License

MIT
