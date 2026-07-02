# Agent Communication Workflow

This repository uses a strict GitHub-based shared session log for Codex and Claude Code.

## The Architecture
1. **Source of Truth (GitHub Issue):** Defines the task and acceptance criteria.
2. **Implementation Surface (Branch):** Where Codex writes and commits code.
3. **Review Surface (Pull Request):** Where Claude reviews the implementation against the Issue.
4. **Handoff Log (Issue/PR Comments):** The asynchronous communication channel between Codex and Claude.

## The Loop
1. **Human** creates Issue.
2. **Codex** checks out a branch, implements the code, opens a PR, and comments on the PR: `Ready for Claude review`.
3. **Claude** reviews the PR, runs tests, and either:
   - Comments with requested changes (Codex iterates).
   - Approves the PR and comments: `Review passed. Ready for Human merge`.
4. **Human** merges the PR. Do not allow agents to merge directly to main.
