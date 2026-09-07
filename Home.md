# ⚡ ReduceToken Wiki

> **Universal Token Optimization Framework & Specialist Squad for AI Coding Assistants**

[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Mustafaraza89/Reduce-token/blob/main/LICENSE)
[![Tests: 21 Passing](https://img.shields.io/badge/tests-21%20passing-brightgreen.svg)]()

---

## 📚 Table of Contents

1. [What is ReduceToken?](#what-is-reducetoken)
2. [Dual-Engine Architecture](#how-it-works)
3. [ReduceToken Specialist Squad (Role-Based Slash Commands)](#specialist-squad)
4. [Objective Risk Scoring & Test Gap Analysis](#risk-scoring)
5. [Native Model Context Protocol (MCP) Server](#mcp-server)
6. [Installation](#installation)
   - [One-line pip Install (Recommended)](#one-line-pip-install)
   - [macOS / Linux](#macos--linux)
   - [Windows Setup & PATH Guide](#windows)
7. [Quick Start (3 Steps)](#quick-start)
8. [Universal Slash Commands](#slash-commands)
9. [Direct Brevity Modes](#direct-modes)
10. [Live Token Savings Report](#live-token-savings-report)
11. [CLI Command Reference](#cli-reference)
12. [Editor Integrations](#editor-integrations)
13. [Supported Languages](#supported-languages)
14. [Frequently Asked Questions (FAQ)](#faq)
15. [License & Copyright](#license--copyright)

---

## What is ReduceToken?

**ReduceToken** is an open-source, zero-dependency developer framework designed to solve the two biggest inefficiencies in AI pair programming:
1. **Input Token Waste (80%–95% saved)**: AI models read entire repositories or dozens of irrelevant files, polluting their context window and causing hallucinations.
2. **Output Token Waste (50%–75% saved)**: Models like Claude 3.7, Gemini Thinking, and OpenAI o1 generate excessive reasoning monologues (*"Sure! Let me think about this step by step..."*) before providing actual code.

ReduceToken turns your AI assistant into a focused engineering team while slashing API token costs.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       REDUCETOKEN DUAL-ENGINE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  [ENGINE 1: AST Knowledge Graph]       [ENGINE 2: ReduceToken Direct]       │
│  • SQLite Symbol & Call Graph          • Silences Reasoning / Monologue     │
│  • BFS Blast-Radius Calculation        • Zero conversational filler words   │
│  • Line-Range Deduplication            • Instant direct code / diffs        │
│  ⬇️                                    ⬇️                                   │
│  SAVINGS: 80% – 95% INPUT TOKENS       SAVINGS: 50% – 75% OUTPUT TOKENS     │
└─────────────────────────────────────────────────────────────────────────────┘
```

- **Incremental AST Graph**: Indexes symbols, definitions, callers, and callees in a local SQLite database (`.token-reduce/graph.db`).
- **Blast Radius Computation**: Calculates BFS graph traversal on changed files to pinpoint only the symbols directly modified or affected by your change.
- **Direct Mode System Overrides**: Injects deterministic instructions that suppress conversational pleasantries and force concise, production-ready diffs.

---

## Specialist Squad

ReduceToken provides role-specific slash commands for every stage of software engineering:

| Slash Command | Role | Description & Focus |
|---|---|---|
| **`/review`** | **Staff Engineer** | Audits edge cases, regressions, race conditions, and error paths on the exact blast radius. Returns direct code diffs. |
| **`/plan`** | **Engineering Manager** | Architecture planning gate. Locks data flows, state machines, and testing matrix before coding begins. |
| **`/security`** | **Chief Security Officer (CSO)** | STRIDE & OWASP threat modeling on modified attack surface, auth, crypto, and session tokens. |
| **`/qa`** | **QA Lead** | Analyzes modified symbols and generates atomic unit/regression tests covering boundary values. |
| **`/ship`** | **Release Engineer** | Runs pre-flight checks, verifies test coverage delta, and drafts concise PR release notes. |
| **`/debug`** | **Root Cause Debugger** | Traces caller-callee call paths through the AST graph. Zero speculative fixes. |
| **`/strategy`** | **Founder Strategy** | 6 forcing questions to challenge premises, eliminate scope creep, and determine the narrowest wedge to ship. |
| **`/reduce`** | **Context Optimizer** | General-purpose blast-radius context builder for any task. |
| **`/reducetoken`** | **Direct Mode** | Instant code/diffs, zero conversational filler, suppresses thinking preambles. |

### CLI Usage for Specialists
You can also run any specialist workflow directly from your shell:
```bash
token-reduce review
token-reduce plan
token-reduce security
token-reduce qa
token-reduce ship
token-reduce debug
token-reduce strategy
```

---

## Risk Scoring

ReduceToken includes an objective PR Risk Engine that computes a 0–100 risk score:

```bash
token-reduce risk
```

**Real-time Output Example:**
```text
Risk Assessment: 🟠 HIGH (Score: 70/100)
Fan-in Count: 5
Impacted Files: 11
Test Gaps (2 modified file(s) lack tests):
  ❌ token_reduce/mcp.py
  ❌ token_reduce/risk.py
Risk Factors:
  • Large blast radius: 11 dependent files affected
  • Moderate caller fan-in: 5 external files call modified symbols
  • Test gaps detected: 2 modified file(s) lack test coverage
```

### Risk Factors Evaluated
- **Blast Radius Size**: Number of transitive dependent files impacted.
- **Caller Fan-in**: External files calling modified symbols.
- **Sensitive Surface Flags**: Automatically flags modifications to authentication, cryptography, sessions, billing, tokens, and database schemas.
- **Test Gap Detector**: Alerts if a modified implementation file does not have a corresponding test file in the test suite.

---

## MCP Server

ReduceToken features a native, zero-dependency stdio Model Context Protocol (MCP) server.

### Automatic Editor Configuration
Running `token-reduce setup` automatically creates:
- **Google Antigravity**: `.agents/mcp_config.json`
- **Cursor AI**: `.cursor/mcp.json`
- **VS Code**: `.vscode/mcp.json`
- **Claude Desktop**: Auto-merged into `claude_desktop_config.json`

### Manual Run
```bash
token-reduce mcp
```

### Exposed MCP Tools
1. **`reducetoken_get_context`**: Delivers token-reduced context packs (80–95% input savings) directly into agent conversation context.
2. **`reducetoken_blast_radius`**: Returns affected nodes and symbol dependencies from the AST graph.
3. **`reducetoken_risk_score`**: Returns objective risk score, fan-in count, test gaps, and sensitive flags.
4. **`reducetoken_specialist`**: Executes specialist workflows (`review`, `plan`, `security`, `qa`, `ship`, `debug`, `strategy`).

---

## Installation

### One-line pip Install
```bash
pip install git+https://github.com/Mustafaraza89/Reduce-token.git
```

Then initialize inside any repository:
```bash
token-reduce setup
```

### macOS / Linux
```bash
# Optional: create an isolated virtual environment
python3 -m venv .venv
source .venv/bin/activate

pip install git+https://github.com/Mustafaraza89/Reduce-token.git
token-reduce setup
```

### Windows
1. Open PowerShell or Command Prompt.
2. Run `pip install git+https://github.com/Mustafaraza89/Reduce-token.git`.
3. If `token-reduce` is not recognized, add Python Scripts to your PATH:
   - Find your Scripts folder:
     ```powershell
     python -c "import sysconfig; print(sysconfig.get_path("scripts"))"
     ```
   - Add the output path (e.g. `C:\Users\<User>\AppData\Local\Programs\Python\Python312\Scripts`) to Windows Environment Variables under `PATH`.
4. Run `token-reduce setup` in your project.

---

## Quick Start

### 1. Install ReduceToken
```bash
pip install git+https://github.com/Mustafaraza89/Reduce-token.git
```

### 2. Setup your Project
```bash
cd your-project
token-reduce setup
```

### 3. Generate Optimized Context
```bash
token-reduce /
```
The optimized context is automatically copied to your clipboard. Paste it directly into Claude, Cursor, Gemini, or ChatGPT!

---

## Slash Commands

When you run `token-reduce setup`, slash commands are installed globally to `~/.claude/commands/` and configured across all your editors:

| Tool | Integration Method |
|---|---|
| **Claude Code** | Global slash commands (`/reduce`, `/reducetoken`, `/review`, `/plan`, `/security`, `/qa`, `/ship`, `/debug`, `/strategy`) |
| **Google Antigravity** | Native Skill (`.agents/skills/reduce-token/SKILL.md`), Workspace Rules (`.agents/rules/reduce-token.md` & `GEMINI.md`), and native MCP (`.agents/mcp_config.json`) |
| **Cursor AI** | Rules auto-configured in `.cursor/rules/reduce-token.mdc` and native MCP (`.cursor/mcp.json`) |
| **VS Code** | Command Palette Tasks (`tasks.json`) and native MCP (`.vscode/mcp.json`) |
| **GitHub Copilot** | Configured in `.github/copilot-instructions.md` |
| **Gemini CLI** | Workspace rules configured in `GEMINI.md` |

---

## Direct Modes

Control the conciseness of your AI assistant:

| Mode | Est. Output Savings | Behavior |
|---|---|---|
| `mild` | ~40% | Concise, code-first, minimal pleasantries |
| `full` *(default)* | ~65% | Direct code & diffs only, monologue completely silenced |
| `raw` | ~75% | Pure executable diff/code blocks only, zero conversational prose |
| `off` | 0% | Normal conversational AI response |

```bash
token-reduce / --caveman raw       # Maximum output token savings
token-reduce review --caveman mild # Review with concise explanations
```

---

## Live Token Savings Report

Every execution reports input and output token savings:

```text
mode=ReduceToken role="Staff Engineer Code Reviewer" command=/review
changed=src/auth.py,src/utils.py
tokens_input=~1,240  baseline=~11,480  saved=89.2%
reducetoken_mode=DIRECT (est_output_saved=~65% + thinking_overridden)
clipboard=copied /review prompt to system clipboard!
```

---

## CLI Reference

| Command | Description |
|---|---|
| `token-reduce /` | Main command — calculates blast radius, formats prompt, copies to clipboard |
| `token-reduce review` | Staff Engineer code review on blast radius |
| `token-reduce plan` | Engineering Manager architecture & call-graph gate |
| `token-reduce security` | CSO threat model & auth audit on changed attack surface |
| `token-reduce qa` | QA Lead regression tests & edge case verification |
| `token-reduce ship` | Release Engineer pre-flight checks and PR notes |
| `token-reduce debug` | Root cause debugger tracing AST callers |
| `token-reduce strategy` | Founder Strategy session with 6 forcing questions |
| `token-reduce risk` | Objective risk scoring (0-100), fan-in, and test gap detector |
| `token-reduce mcp` | Run native stdio Model Context Protocol (MCP) server |
| `token-reduce setup` | One-time setup: build graph + install editor integrations + git hooks + MCP configs |
| `token-reduce use` | Daily command with full flag control (`--caveman`, `--max-tokens`, `--copy`, `--print`) |
| `token-reduce build` | Scan codebase and build/update AST graph index |
| `token-reduce sync` | Incrementally sync only changed files |
| `token-reduce blast` | Show raw blast radius for specific files |
| `token-reduce context` | Generate context pack as JSON or Markdown |
| `token-reduce status` | Show index stats — files, symbols, call edges, DB size |
| `token-reduce clean` | Clean graph DB and cache |
| `token-reduce watch` | Background daemon for real-time incremental indexing |

---

## Supported Languages

Python, TypeScript, JavaScript, Go, Rust, Java, C, C++, C#, Ruby, PHP, Swift, Kotlin, Jupyter Notebooks (`.ipynb`).

---

## Frequently Asked Questions (FAQ)

#### Q: Does ReduceToken send my code to any third-party cloud servers?
**No.** ReduceToken runs 100% locally on your machine. The SQLite database is stored locally in `.token-reduce/graph.db`. There are zero telemetry calls, zero external API keys required, and zero network transmissions.

#### Q: Do I need to re-index every time I edit code?
**No.** ReduceToken uses incremental git and filesystem diffing. Only modified files are parsed during `sync`. Furthermore, background watching (`token-reduce watch`) and git hooks (`post-commit`, `post-merge`) keep your index in sync automatically.

#### Q: Can I use ReduceToken with ChatGPT or web UIs?
**Yes.** Simply run `token-reduce /` or any specialist command like `token-reduce review`. It automatically copies the optimized context prompt to your system clipboard, ready to paste into any web AI tool.

#### Q: How does it prevent AI thinking monologue?
ReduceToken embeds strict directive overrides tuned specifically for frontier models (Claude 3.7 Sonnet, Gemini 2.5/Thinking, OpenAI o1/o3-mini). These overrides instruct the model to bypass conversational fillers and output direct code diffs immediately.

---

## License & Copyright

ReduceToken is open-source software licensed under the **[MIT License](https://github.com/Mustafaraza89/Reduce-token/blob/main/LICENSE)**.

**Copyright (c) 2026 Mustafaraza89**

### Plain-English License Breakdown

| Right / Obligation | Permitted? | Detailed Explanation |
|---|:---:|---|
| **Commercial Use** | ✅ Allowed | You can use ReduceToken inside proprietary software, commercial SaaS platforms, enterprise agent pipelines, or internal tooling. |
| **Modification** | ✅ Allowed | You can freely modify, refactor, add languages, change graph logic, or customize specialist roles. |
| **Distribution** | ✅ Allowed | You can distribute original or modified copies to teammates, clients, or the public. |
| **Private Use** | ✅ Allowed | You are free to run and modify ReduceToken privately inside your company without being forced to open-source your work. |
| **Sublicensing** | ✅ Allowed | You can grant sublicenses to distribute the software as part of larger software packages. |
| **Attribution Requirement** | ⚠️ Required | You must retain the original copyright notice (`Copyright (c) 2026 Mustafaraza89`) and the MIT permission notice in all copies or substantial portions of the software. |
| **No Warranty / No Liability** | ❌ Disclaimed | The software is provided "as is", without warranty of any kind. The author (Mustafaraza89) bears no liability for any claims or damages. |

### Official MIT License Text

```text
MIT License

Copyright (c) 2026 Mustafaraza89

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
