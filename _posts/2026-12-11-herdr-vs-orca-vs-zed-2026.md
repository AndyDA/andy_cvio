---
layout: post
title: "Herdr vs Orca vs Zed: Best Tool for AI Coding Agents (2026)"
date: 2026-12-11
category:
  - AI Tools
image: assets/img/blog/herdr-vs-orca-vs-zed.png
author: Andy
tags: AI Agents Terminal Editors Comparison
excerpt_separator: <!--more-->
---
Coding agents such as Claude Code, Codex, OpenCode and Cursor CLI can now work for long stretches on their own. The obvious next step is to run several at once: one agent builds a feature, another fixes the tests, a third chases a broken build. The catch is that a dozen terminal windows quickly turn into chaos — you lose track of which agent is waiting for you, which one has finished, and which one just overwrote a neighbour's files.

<!--more-->

A new class of tools has appeared to solve this. This article compares three of the most prominent: **Herdr**, **Orca** and **Zed**. One caveat up front: these are not three versions of the same product. Herdr lives in your terminal, Orca is a standalone desktop app, and Zed is a full code editor in which parallel agents are just one feature. So the right question is not "which is best" but "which fits the way you work".

> **How current this is.** This comparison was compiled in November 2026 from the projects' official documentation and repositories. All three tools move fast: versions, limits and prices can change from week to week, so check the vendors' sites before you decide.

## The short version

| | Herdr | Orca | Zed |
| --- | --- | --- | --- |
| What it is | an agent multiplexer for the terminal | a desktop app for agents | a code editor with built-in agents |
| Where it runs | inside your terminal, including over SSH | its own window, plus a mobile app | its own editor window |
| Core idea | see the state of every agent in one terminal | each agent in its own git worktree, with diff review | write code and delegate tasks to agents in one place |
| License | Apache-2.0 | MIT | GPL-3.0-or-later (some components Apache-2.0 and AGPL) |
| Technology | a single Rust binary | an Electron app | a native Rust editor with GPU rendering |
| Price | free | free | the editor is free, Zed's own AI is a subscription |
| Maturity | 0.9.x releases, under active development | launched in April 2026 | 1.0 since April 2026 |

In a nutshell:

- **Herdr** is for people who live in the terminal, work over SSH and want as little overhead as possible.
- **Orca** is for people who want a full graphical app with diff review, GitHub integration and control of agents from a phone.
- **Zed** is for people who mainly want a fast code editor, with agents working next to the code rather than in a separate program.

## Herdr: an agent multiplexer for the terminal

### What Herdr is

Herdr is a terminal multiplexer built specifically for AI agents. If you have used tmux or Zellij, the principle is familiar: one terminal window is split into panes, sessions keep running after you disconnect, and you can come back to them. The difference is that tmux knows nothing about agents, and Herdr does.

The Herdr sidebar shows the state of each agent:

- **working** — the agent is busy;
- **blocked** — the agent has stopped and is waiting for your answer or approval;
- **idle** — the agent is doing nothing;
- **done** is flagged separately and stays visible until you look at the result.

That is Herdr's main value: you no longer have to cycle through tabs to find out which agent needs you.

### How Herdr detects agent state

Herdr does not wrap or replace your agents — it owns their terminals. It works out their state in three ways:

1. it finds the agent's process in the pane;
2. it reads the bottom of the pane and matches it against rules for that particular agent;
3. if an integration is installed for the agent, it takes the state straight from the integration.

The `blocked` state is set strictly — only when a known approval prompt, question or permission request is recognised on screen. The developers state plainly that `idle` does not mean the agent can be trusted unchecked. If a state looks wrong, `herdr agent explain` shows how it was determined.

### Which agents Herdr supports

State detection works for Claude Code, Codex, GitHub Copilot CLI, Cursor Agent CLI, OpenCode, Pi, Droid, Devin CLI, Kimi Code, Kilo Code, Qwen Code, Grok CLI and several more. Amp, Gemini CLI, Kiro CLI and Cline get state detection only, without an integration. Any other agent or program runs in a pane as a plain terminal.

An integration is installed with one command. Among other things, it lets Herdr restore the same agent session after a restart:

```bash
herdr integration install claude
```

### Herdr features

- **Workspaces, tabs and panes** with saved layouts.
- **Detach and reattach**: a background server keeps the terminals alive even if you close the window or your SSH connection drops. Detach with `ctrl+b q`, reattach with `herdr`.
- **Recovery after a reboot**: Herdr restores the layout and can resume sessions of supported agents. The processes themselves do not survive a reboot, of course.
- **Several machines in one window**: your local machine and saved SSH hosts, with a combined agent list and independent reconnects.
- **An API for agents**: through the CLI and a local socket, agents can open panes, message each other and wait for another agent to stop. That is the basis for coordinator-and-worker setups.
- **Plugins** with actions and event hooks.
- **First-class mouse support**: click to switch panes and drag to resize, with the familiar `ctrl+b` prefix for tmux users.

### Installing Herdr

Linux and macOS:

```bash
curl -fsSL https://herdr.dev/install.sh | sh
```

With Homebrew:

```bash
brew install herdr
```

Windows (support is in beta):

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"
```

### Herdr pros

- **Lightweight.** A single Rust binary, no Electron. It runs happily even on a small server.
- **Works wherever a terminal works**, including on a remote server over SSH. No graphical interface required.
- **Agents survive a dropped connection.** Start a job on a server, close your laptop and come back later.
- **Understands agent state** — the key difference from tmux and Zellij.
- **Not tied to a repository.** Handy when agents work across several projects at once.
- **Open source** under Apache-2.0 and free.

### Herdr cons

- **Pre-1.0.** The project is young, and behaviour and settings still change.
- **No built-in change review.** Diffs, line comments and pull requests happen in your editor or in git.
- **You set up git worktree isolation yourself.** Herdr's documentation does not cover worktree management: if two agents work in the same directory, they can get in each other's way.
- **A learning curve if you don't live in the terminal.** Without tmux-style habits it takes longer to get comfortable than with a graphical app.
- **Windows is still in beta.**

## Orca: a desktop app for parallel agents

### What Orca is

Orca is a free, open-source app from Stably AI that its developers call an Agent Development Environment. It is a standalone window in which agents run in parallel while you steer them, review their changes and ship the result to git.

The central idea is **isolation through git worktrees**: each agent gets its own working copy of the repository. Agents never overwrite each other's files, and you can, for example, give the same task to several agents and keep the best result.

### Orca features

- **Parallel agents in separate worktrees**, including a coordinator agent that splits a task and launches worker agents.
- **Two ways to talk to an agent**: a chat UI or the raw CLI, switching between them without losing context.
- **Change review**: diffs, plus comments on specific lines that go back to the agent as feedback.
- **Git and GitHub integration**: draft commits and pull requests from the diff, send failing checks and review comments back to the agent, pick tasks from GitHub and Linear.
- **Remote work**: your own remote Orca server, SSH hosts or a cloud VM for an individual worktree. Agents keep running while your laptop sleeps.
- **Mobile apps for iOS and Android**: notifications when an agent needs input, replies in chat, and monitoring.
- **A CLI** that agents themselves can use: create worktrees, start workers, drive a browser, schedule jobs.
- **Extras**: a built-in browser with a design mode, dictation, usage tracking across accounts, plugins and mobile device emulators.

Orca works with any agent that runs in a terminal: Claude Code, Codex, Gemini, Cursor, GitHub Copilot, OpenCode, Grok, Amp and more. The agent subscriptions stay yours — Orca does not resell them.

### Installing Orca

The app for macOS (Apple Silicon and Intel), Windows and Linux is downloaded from orca.dev. On macOS, Homebrew is the easiest route:

```bash
brew install --cask stablyai/orca/orca
```

> **Use the full package name.** Use `stablyai/orca/orca` exactly. The Homebrew package with the bare name `orca` is a different, unrelated program.

On Arch Linux it is in the AUR:

```bash
yay -S stably-orca-bin
```

### Orca pros

- **The richest feature set** of the three, from agent isolation to diff review and pull requests.
- **Agent isolation out of the box** through git worktrees — agents do not step on each other.
- **Convenient review**: comments on diff lines reach the agent without any copy-pasting.
- **A mobile app** — neither Herdr nor Zed has one. A real advantage if you want to answer agents from your phone.
- **Remote servers and cloud VMs** for long-running jobs.
- **A huge community**: one of the most popular projects in its category on GitHub, with frequent releases.
- **Free** and open source under the MIT license.

### Orca cons

- **The heaviest of the three.** It is an Electron app with an embedded browser and needs noticeably more memory than Herdr or Zed.
- **Feature-heavy.** Some users find the interface demands more attention than a plain terminal.
- **Tied to a repository.** Workspaces revolve around a repository and its worktrees; work that spans several projects fits this model less well.
- **Needs a desktop.** The app itself won't run on a server without a graphical environment — that is what the remote Orca server is for, with the app on your computer connecting to it.
- **A young product.** Its public launch was in April 2026.

## Zed: a code editor with built-in agents

### What Zed is

Zed is a code editor from the creators of Atom, written from scratch in Rust. Its interface is drawn on the GPU through its own GPUI framework, so Zed stays fast even on large projects. Version 1.0 shipped on 29 April 2026, and the editor runs on macOS, Windows and Linux.

Unlike Herdr and Orca, Zed is first and foremost an **editor**: syntax highlighting and completion for many languages, git, a debugger, remote development over SSH, Vim mode and extensions. Agents are a built-in feature, but not the only one.

### How agents work in Zed

- **Zed's built-in agent** with its own profiles, tools, skills and MCP support.
- **External agents via the Agent Client Protocol (ACP)** — Zed's open protocol for plugging in third-party agents. Claude Agent, Codex, OpenCode and Cursor work this way. The agent runs inside the editor, and its changes show up right in your code.
- **Terminal threads** — any CLI or TUI agent in a terminal inside the editor.
- **Parallel agents**: in the threads sidebar several agents run at once, each with its own context and history. A thread can be started in its own git worktree — optional, but recommended when agents might touch the same files.
- **Edit predictions**: Zed's own model suggests your next change as you type, accepted with Tab.

### Zed pricing

| Plan | Price | What you get |
| --- | --- | --- |
| Personal | free | the whole editor, unlimited use with your own API keys and external agents |
| Pro | $10 a month | unlimited edit predictions and $5 of Zed-hosted models; usage beyond that at API list price plus 10% |
| Business | $30 per seat a month | org-wide model policies, data and spend controls, roles |

If you use Claude Code or Codex on your own subscription, you don't have to pay Zed at all: the editor and external agents are free.

### Installing Zed

Linux:

```bash
curl -f https://zed.dev/install.sh | sh
```

macOS:

```bash
brew install --cask zed
```

On Windows, download the installer from zed.dev. On Linux the editor needs a Vulkan-capable GPU and glibc 2.31 or newer (Ubuntu 20.04 or later on x86_64).

### Zed pros

- **A complete editor** — no switching between an agent app and an editor to read or fix code.
- **Speed.** The native Rust interface with GPU rendering is noticeably more responsive than Electron-based editors.
- **The open ACP protocol** lets agents from different vendors plug into the editor.
- **Remote development over SSH**: the interface on your machine, the code and agents on the server.
- **A stable 1.0 release** and weekly updates.
- **Free** if you bring your own keys and external agents.

### Zed cons

- **Managing agents is not its main job.** There is no mobile app, no coordinator-and-workers setup, and no review loop as developed as Orca's.
- **Needs a desktop and a GPU.** On a server without a graphical environment, Zed is only a client for remote development.
- **Zed's built-in AI is paid.** Unlimited edit predictions and Zed-hosted models come with a subscription.
- **Fewer extensions** than VS Code: the ecosystem is growing, but some familiar plugins may be missing.
- **On Linux**, some users report higher idle resource use than the marketing suggests.

## Detailed comparison

| Criterion | Herdr | Orca | Zed |
| --- | --- | --- | --- |
| Interface | terminal (TUI) | desktop app | desktop editor |
| Platforms | Linux, macOS, Windows (beta) | macOS, Windows, Linux + iOS, Android | macOS, Windows, Linux |
| Headless server | yes, fully | through the remote Orca server | as an SSH remote development host |
| Agent isolation | manual | git worktree by default | git worktree on request |
| Agent state | detected automatically | notifications, chat | thread status in the sidebar |
| Diff review | none, use your editor or git | built in, with line comments | built in, in the editor itself |
| GitHub workflow | none | commits, PRs, CI, review comments | the editor's git integration |
| Control from a phone | no | iOS and Android | no |
| API for agents | CLI and socket | CLI | ACP, MCP |
| Resource use | minimal | high (Electron) | moderate, needs a GPU |
| Supported agents | 20+ with state detection, any CLI | 25+, any CLI | built-in, ACP agents, any CLI in a terminal |
| Code editing | none | limited | full |

## Which one to choose

**You work over SSH and run agents on a server** — pick **Herdr**. It is the only one of the three that works entirely in a terminal, needs no graphics and keeps agents alive when the connection drops. You can hand agents a task on a [VPS](https://unixhost.pro/vps_linux), close your laptop and check the result in the evening.

**You want to run five to ten agents and review their work carefully** — pick **Orca**. Worktree isolation, diff comments and pull requests in one window save the most time when many tasks run in parallel. If answering agents from your phone matters, Orca currently has no alternative.

**You mostly write code yourself and agents help** — pick **Zed**. The agent works right in the editor, changes appear in context, and there is no switching between programs.

**Your computer is low on resources** — Herdr, locally or on a server. Orca needs noticeably more memory.

**You are used to tmux** — you will pick up Herdr in an evening: the `ctrl+b` prefix and the pane logic are the same.

## Can you use them together?

Yes, and it is a common setup:

- **Zed + Herdr.** Agents run in Herdr on a server, and you read and edit the code in Zed over SSH remote development.
- **Orca + Zed.** Orca manages the agents and worktrees, and you open a worktree in Zed when you want to finish something by hand.
- **Herdr + git worktree.** If Herdr's lack of isolation bothers you, create a separate working copy per agent with `git worktree add` and start each agent in its own directory.

## Running agents on your own server

Long agent jobs are better run on a server than on a laptop: agents don't stop when your computer goes to sleep, and your local resources stay free.

1. Connect to the server — see the [guide to connecting over SSH](https://unixhost.pro/blog/2026/11/how-to-connect-to-a-server-via-ssh/).
2. Install your agents plus Herdr or the remote Orca server.
3. Start the agents and disconnect — Herdr keeps their sessions. For one-off long commands without a multiplexer, [screen](https://unixhost.pro/blog/2026/11/screen-keep-commands-running-over-ssh/) does the job.
4. Lock the server down: [change the SSH port](https://unixhost.pro/blog/2026/11/how-to-change-the-ssh-port/), set up [Fail2Ban](https://unixhost.pro/blog/2026/11/fail2ban-installation-and-configuration/) and [two-factor authentication](https://unixhost.pro/blog/2023/06/two-factor-ssh-authentication/) — your agents have access to your code and API keys.

For several parallel agents that build the project and run tests, choose a server with memory to spare: each agent, with its own working copy and build processes, consumes resources independently.

## FAQ

### Is Herdr a replacement for tmux?

For working with AI agents, yes: it does what tmux does and also understands the state of each agent. For everything else, tmux remains the proven and more mature tool.

### Do Herdr, Orca or Zed cost money?

Herdr and Orca are free and open source. The Zed editor is free too; paid plans only cover Zed's own AI features. In all three cases, agent subscriptions — Claude, ChatGPT and others — are paid separately.

### Which of them work with Claude Code?

All three. In Herdr and Orca, Claude Code runs as a terminal agent; in Zed, as an external agent through ACP or in a terminal thread.

### Why do agents need separate git worktrees?

So that two agents don't edit the same files at the same time. A worktree is a separate working copy of the same repository on its own branch. Orca creates one per agent automatically, in Zed it is optional, and in Herdr it is up to you.

### Can Orca or Zed run on a server without a desktop?

Not directly — both are graphical apps. Orca connects to its own remote server, and Zed connects to an SSH remote development host. Herdr runs on such a server with no workarounds at all.

## Conclusion

Herdr, Orca and Zed solve the same problem — how to work with several AI agents without drowning in windows — from different angles. **Herdr** is light and terminal-based, ideal for servers and SSH. **Orca** is the most capable, with isolation, diff review and a mobile app, but also the heaviest. **Zed** is a fast editor in which agents work right next to the code.

If you are unsure, start with whatever is closest to how you work today: terminal people should try Herdr, editor people Zed, and those ready to move to an agent-first workflow Orca. All three are free at the basic level, so trying them costs nothing.
