<p align="center">
  <img src="./assets/liwala-logo.png" alt="Liwala" width="180" />
</p>

<h1 align="center">Liwala</h1>

<p align="center">
  <strong>A collective of people making AI agents safer.</strong><br />
  Open-source infrastructure for AI-assisted coding — and beyond.
</p>

<p align="center">
  <a href="https://liwala.dev"><img src="https://img.shields.io/badge/site-liwala.dev-0D9488?style=flat-square" alt="liwala.dev" /></a>
  <a href="https://github.com/liwala"><img src="https://img.shields.io/github/followers/liwala?style=flat-square&label=followers&color=111111" alt="followers" /></a>
  <a href="https://github.com/orgs/liwala/repositories"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT" /></a>
</p>

<p align="center">
  <a href="#what-were-building">What we're building</a> &bull;
  <a href="#projects">Projects</a> &bull;
  <a href="#principles">Principles</a> &bull;
  <a href="#contribute">Contribute</a>
</p>

---

## What we're building

AI coding agents are powerful and unsupervised. They run shell commands, edit files, and ship code — often with safety primitives disabled by default and no memory between sessions.

Liwala builds the small, sharp tools that close that gap. Not frameworks. Not platforms. **Plumbing.**

- **Make the sandbox actually on.** Audit, apply, and drift-check the safety configs of every coding agent on your machine.
- **End the amnesia.** Pull learnings out of every session so your agent stops repeating the same mistakes.
- **Move freely between tools.** Carry your context from Claude Code to Codex CLI and back without losing the conversation.

Everything we ship is open source, local-first, and designed to compose with the agents you already use.

---

## Projects

### 🛡 [sandshell](https://github.com/liwala/sandshell)

<a href="https://github.com/liwala/sandshell">
  <img src="./assets/sandshell.png" alt="sandshell" width="120" align="left" />
</a>

**Your AI coding agents ship with sandboxes. sandshell makes sure they're actually on.**

One taxonomy across Claude Code, Codex CLI, and Gemini CLI. Detect installed agents, audit safety findings by severity, apply safe defaults, and surface config drift between sessions.

`detect` &middot; `audit` &middot; `apply` &middot; `drift` &middot; `verify`

<br clear="left" />

---

### 🧠 [sheal](https://github.com/liwala/sheal)

<a href="https://github.com/liwala/sheal">
  <img src="./assets/sheal.png" alt="sheal" width="120" align="left" />
</a>

**Your AI agent keeps making the same mistakes. sheal fixes that.**

A CLI toolkit that analyzes AI coding sessions to extract learnings, detect failure patterns, and continuously improve agent behavior. Pre-session health checks, retrospectives, token cost dashboards, cross-session search — it compounds.

`check` &middot; `retro` &middot; `cost` &middot; `ask` &middot; `browse`

<br clear="left" />

---

### 🚚 [session-porter](https://github.com/liwala/session-porter)

<a href="https://github.com/liwala/session-porter">
  <img src="./assets/session-porter.svg" alt="session-porter" width="120" align="left" />
</a>

**Move AI coding sessions between Claude Code and Codex CLI without losing context.**

Local-only JSONL conversion between agents. Start a conversation in one tool, continue it in another. No cloud service. No API keys. Available on npm as `@liwala/session-porter`.

`list` &middot; `transfer` &middot; `handoff` &middot; `fork` &middot; `continue`

<br clear="left" />

---

## Principles

1. **Small tools, sharp edges.** One job per binary. No frameworks.
2. **Local-first.** Your sessions, your configs, your machine. We don't run a service.
3. **Compose, don't capture.** Built to work alongside Claude Code, Codex CLI, Gemini CLI — never to replace them.
4. **Surface, don't decide.** We make the unsafe-by-default visible. You stay in control of what gets applied.
5. **Open source, default MIT.** Every tool we ship is yours to read, fork, and run.

---

## Contribute

We're a small collective. Easiest ways in:

- ⭐ **Star a project** that solves a problem you have. It's the highest-signal feedback we get.
- 🐛 **Open an issue** with a reproduction. Failure cases are gold.
- 🧪 **Write a learning.** If you use sheal, share a learning that helped your agent — `sheal learn add "..."`
- 🤝 **Send a PR.** Each repo has a `CONTRIBUTING.md`. We try to review fast.

---

<p align="center">
  <a href="https://liwala.dev"><strong>liwala.dev</strong></a> &middot;
  <a href="https://github.com/orgs/liwala/repositories">All repos</a> &middot;
  <a href="https://github.com/liwala/sheal">sheal</a> &middot;
  <a href="https://github.com/liwala/sandshell">sandshell</a> &middot;
  <a href="https://github.com/liwala/session-porter">session-porter</a>
</p>

<p align="center">
  <sub>Made with care by the Liwala collective. MIT licensed unless noted.</sub>
</p>
