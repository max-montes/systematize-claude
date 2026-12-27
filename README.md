# Systematize for Claude

A skill for the Claude app (chat and Cowork) that turns work you keep repeating into something that happens without being explained again. It is written for people who don't program.

It does two things:

- **Capture**: when you say "I keep having to tell you this", it proposes the smallest thing that fixes it (a standing instruction, a skill, a scheduled task or a project) and sets it up once you agree.
- **Mine**: when you ask "what do I keep repeating?", it reads your last 30 days of chats and proposes at most three things to set up.

## Install

1. Download [systematize.zip](https://github.com/max-montes/systematize-claude/releases/latest/download/systematize.zip).
2. In Claude, open **Settings > Capabilities** and check that **Code execution and file creation** is on. It may be called **Create and edit files**.
3. In **Settings > Your Claude**, check that **Search and reference chats** and memory are on.
4. Go to **Customize > Skills > Add > Upload skill** and pick the zip. Some versions of the app show **Plugins** in place of Customize.
5. Switch the skill on and start a new conversation, outside any project.

Then ask: "What do I keep repeating? Look through my recent chats."

## Good to know

- **Plan**: mining relies on Claude searching your past chats, which needs a paid Claude plan.
- **Privacy**: the skill has no scripts and sends nothing anywhere. It tells Claude what to do with tools it already has, and keeps a short log in Claude's memory, which you can read and edit in Settings.
- **Usage**: a mining run reads up to 40 conversations, which counts toward your plan's usage. Once a week is plenty.
- **Status**: new. It passes the Agent Skills format check and was dry-run against made-up chats, but it has not been run in the Claude app yet.

Other versions: [max-montes/systematize-claude-code](https://github.com/max-montes/systematize-claude-code) for Claude Code, and [max-montes/systematize](https://github.com/max-montes/systematize) for GitHub Copilot.
