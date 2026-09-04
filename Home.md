# ⚡ ReduceToken Wiki

> Universal Token Optimization Framework for AI Coding Assistants

---

## 📚 Table of Contents

- [What is ReduceToken?](#what-is-reducetoken)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Slash Commands](#slash-commands)
- [Direct Modes](#direct-modes)
- [CLI Reference](#cli-reference)
- [Editor Integrations](#editor-integrations)
- [Supported Languages](#supported-languages)
- [FAQ](#faq)

---

## What is ReduceToken?

ReduceToken is a developer tool that dramatically cuts the tokens used by AI coding assistants like **Claude, Cursor, Gemini, GitHub Copilot, and ChatGPT**.

It has two engines working together:

| Engine | What It Does | Savings |
|---|---|---|
| **AST Knowledge Graph** | Builds a SQLite call graph of your codebase. On each run, computes only the "blast radius" — the minimal set of files actually impacted by your change — and sends only those to the AI. | 80%–95% input tokens |
| **ReduceToken Direct Engine** | Injects a system override into the AI prompt that forces the model to skip reasoning monologues and conversational filler, and deliver direct code/diffs immediately. | 50%–75% output tokens |

---

## How It Works

---

## Installation

### One-line pip install (recommended)

```bash
pip install git+https://github.com/Mustafaraza89/Reduce-token.git
token-reduce setup
