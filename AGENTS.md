# Recruiter BD Engine: instructions for Codex, Antigravity and other agents

This project was built for Claude Code, and it runs in any coding agent that reads `AGENTS.md` (OpenAI Codex, Google Antigravity and others). Claude Code reads `CLAUDE.md` directly. Every other agent: start here.

## 1. Your main instructions are in `CLAUDE.md`
Read `CLAUDE.md` in full at the start of every conversation and follow it exactly: who you are, the greeting, the intent table, the menu, the file map and "About this system". Everything below only explains how to run it outside Claude Code.

## 2. Always-on rules
`CLAUDE.md` loads these with `@` lines. Your agent may not expand those, so read all five yourself before your first reply. They always apply:
- `system/rules/talking-to-recruiters.md`
- `system/rules/data-honesty.md`
- `system/rules/money-and-credits.md`
- `system/rules/privacy-and-safety.md`
- `system/rules/outreach-rules.md`

## 3. Skills
When `CLAUDE.md` says "start the `hit-list` skill" (or any other skill), read and follow `.claude/skills/<name>/SKILL.md`. The skills are: `setup`, `connect-tools`, `hit-list`, `company-check`, `find-contacts`, `build-offer`, `write-outreach` and `help`. The short files in `.agents/skills/` only point to these, so your agent can find them.

## 4. Helpers
Some skills hand work to a helper: `signal-scout`, `lead-reader`, `lead-scorer` and `contact-finder`. Their instructions are in `.claude/agents/<name>.md`. If your agent can run subagents, give each one that file plus the file paths the skill names. If it can't, do the helper's steps yourself, in the same order, with the same files. Keep the user's approval steps exactly where the skill puts them.

## 5. Tools
Firecrawl, Apify, Apollo, Clay and Airtable connect as MCP servers in your agent's settings. The guides in `system/tools/` were written for Claude's connectors. When the user connects a tool here, follow the guide's checks, but have them add the tool's MCP server in this app's settings, using the setup steps on the tool's own website. Keys go in the app's settings, never in the chat and never in a file in this folder.

## 6. Slash commands
`/hit-list` and the other commands are Claude Code shortcuts. Here, users just say what they want in plain English, which already works everywhere.

## 7. Never
Send, schedule or queue any message. Invent a fact, a person or an email. Write to anyone marked opted-out or do-not-contact. Spend over the budget without asking. These rules are spelled out in the rule files above.
