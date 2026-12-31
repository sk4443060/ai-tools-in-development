# OpenAI Codex CLI Setup Guide

**Project:** XYZTrip  
**Date:** 31 December 2026  
**Operating System:** Windows  
**Code Editor:** Visual Studio Code  
**Terminal:** Git Bash (UCRT64)  
**Setup Status:** Installation completed; authentication and sandbox setup pending confirmation.

---

# Table of Contents

1. Introduction
2. Development Environment
3. Node.js and npm Verification
4. OpenAI Codex CLI Installation
5. Codex Installation Verification
6. Launching Codex
7. ChatGPT Account Sign-in
8. Windows Sandbox Setup
9. Understanding Sandbox Security
10. Security and Privacy Guidelines
11. Current Setup Status
12. Next Steps
13. Useful Terminal Commands
14. Official Documentation

---

# 1. Introduction

This document explains the complete process followed to install and configure **OpenAI Codex CLI** through the VS Code terminal.

Codex is an AI-powered coding agent that can help developers:

- Understand existing project code.
- Create new files and folders.
- Write and modify code.
- Debug programming errors.
- Explain project architecture.
- Run development and testing commands.
- Review existing code.

For the XYZTrip project, Codex will work as an AI development assistant alongside VS Code.

# 2. Development Environment

The following environment was used during installation.

| Component | Details |
|---|---|
| Operating System | Windows |
| Code Editor | Visual Studio Code |
| Terminal | Git Bash (UCRT64) |
| Node.js | v24.22.1 |
| npm | 11.19.1 |
| Codex CLI | 0.180.0 |
| Current Directory | `~/Downloads/topglobaltrip` |

Terminal prompt:

```bash
Swati@DESKTOP-UKPGVN4 UCRT64 ~/Downloads/topglobaltrip
$
```

**Note:** The current terminal directory is `topglobaltrip`. We still need to confirm whether this is the final XYZTrip project directory.

# 3. Node.js and npm Verification

Before installing Codex, we checked whether Node.js and npm were installed correctly.

## 3.1 Check Node.js

Command:

```bash
node -v
```

Output:

```text
v24.22.1
```

Status: Successfully installed.

## 3.2 Check npm

Command:

```bash
npm -v
```

Output:

```text
11.19.1
```

Status: Successfully installed.

# 4. OpenAI Codex CLI Installation

We installed Codex CLI globally using npm.

Command:

```bash
npm install -g @openai/codex
```

Installation output:

```text
added 2 packages in 41s
```

Status: Installation completed successfully.

# 5. Codex Installation Verification

After installation, we verified the Codex version.

Command:

```bash
codex --version
```

Output:

```text
codex-cli 0.180.0
```

Status: Codex CLI installed and working.

# 6. Launching Codex

To start Codex, we executed:

```bash
codex
```

This opened the initial Codex setup interface inside the terminal.

# 7. ChatGPT Account Sign-in

Codex displayed three authentication options:

1. Sign in with ChatGPT
2. Sign in with Device Code
3. Sign in another way

We selected:

**Option 1 – Sign in with ChatGPT**

The intended authentication process:

1. Keep Option 1 selected.
2. Press Enter.
3. Complete browser authentication if prompted.
4. Authorize Codex.
5. Return to the VS Code terminal.

### Plan and Usage Information

The sign-in screen displayed:

> Usage included with Plus, Pro, Business, and Enterprise plans.

Actual access and usage limits depend on the account and current plan.

Do not assume that Codex usage is included with every ChatGPT plan.

Never share passwords, OTPs, authorization codes, or access tokens.

# 8. Windows Sandbox Setup

After selecting the sign-in option, Codex displayed the following Windows security setup screen:

```text
Set up the Codex agent sandbox to protect your files and control network access.

1. Set up default sandbox (requires Administrator permissions)
2. Use non-admin sandbox (higher risk if prompt injected)
3. Quit
```

## 8.1 Available Options

| Option | Description |
|---|---|
| Option 1 | Set up default sandbox. Requires Administrator permissions. |
| Option 2 | Use non-admin sandbox. The screen warns of higher risk from prompt injection. |
| Option 3 | Quit Codex setup. |

## 8.2 Recommended Option

**Option 1 – Set up default sandbox**

This is the recommended starting configuration when the user is authorized to approve the required administrator operation.

The sandbox helps control the resources Codex can access while performing coding tasks.

**Current status:** The sandbox setup screen has appeared, but successful completion has not yet been confirmed.

# 9. Understanding Sandbox Security

A sandbox is a security boundary that restricts what an AI coding agent can access or do.

For example, while developing XYZTrip, Codex may need to:

- Read React project files.
- Create JavaScript components.
- Modify CSS files.
- Run npm commands.
- Execute development servers.
- Run tests.
- Read project configuration files.

The sandbox helps restrict file-system and network access according to its configuration.

## 9.1 What Sandbox Helps Protect

- Unrelated files and folders.
- Unauthorised file modifications.
- Unrestricted network access.
- Certain potentially unsafe system operations.

## 9.2 What Sandbox Does Not Guarantee

Sandbox does not provide complete protection against every possible security risk.

It does not:

- Change OpenAI's data-use or privacy policies.
- Make information submitted in prompts private from the service processing it.
- Replace antivirus or Windows security.
- Replace Git backups.
- Guarantee protection against every malicious prompt or software vulnerability.

# 10. Security and Privacy Guidelines

Follow these precautions during XYZTrip development.

- Keep Codex focused on the intended project directory.
- Do not store personal documents in the project folder.
- Never share passwords or OTPs in prompts.
- Keep API keys and database passwords inside `.env` files.
- Add `.env` files to `.gitignore`.
- Review code changes before accepting them.
- Review terminal commands before execution.
- Create regular Git commits.
- Maintain separate backups of important work.
- Use trusted npm packages.
- Avoid sharing screenshots containing confidential information.

# 11. Current Setup Status

| Task | Status |
|---|---|
| Open VS Code terminal | Completed |
| Check Node.js version | Completed |
| Check npm version | Completed |
| Install Codex CLI | Completed |
| Verify Codex CLI version | Completed |
| Launch Codex | Completed |
| Reach ChatGPT sign-in screen | Completed |
| Select ChatGPT sign-in | Selected; final authentication pending confirmation |
| Reach Windows sandbox setup screen | Completed |
| Complete default sandbox setup | Pending |
| Confirm successful authentication | Pending |
| Start XYZTrip development with Codex | Pending |

# 12. Next Steps

Continue from the current sandbox setup screen.

### Step 1: Complete Sandbox Setup

If authorized to approve Windows administrator operations:

1. Select Option 1.
2. Press Enter.
3. Complete the Windows permission process.
4. Wait for the setup to finish.

If administrator permission is unavailable, do not casually select the higher-risk alternative. Review the official Windows instructions first.

### Step 2: Complete Authentication

If ChatGPT authentication has not completed:

1. Complete the browser login.
2. Authorize Codex.
3. Return to the VS Code terminal.

### Step 3: Confirm Codex Is Ready

Wait until Codex displays its command interface and is ready to receive instructions.

### Step 4: Inspect the XYZTrip Project

Before asking Codex to make changes, confirm that the terminal is open in the correct project directory.

Use this first instruction:

```text
I am developing XYZTrip.

First, inspect the current project directory
and explain its existing folder and file structure.

Do not create, delete, rename, or modify any files.

Do not run installation or destructive commands.

Explain your findings in simple English.

Wait for my approval before making any changes.
```

# 13. Useful Terminal Commands

| Command | Purpose |
|---|---|
| `node -v` | Check Node.js version |
| `npm -v` | Check npm version |
| `npm install -g @openai/codex` | Install Codex CLI globally |
| `codex --version` | Verify Codex installation |
| `codex` | Launch Codex CLI |

# 14. Official Documentation

**OpenAI Codex for Windows:**

https://developers.openai.com/codex/windows

**OpenAI Codex Documentation:**

https://developers.openai.com/codex

---

# Change Log

| Date | Description |
|---|---|
| 31 December 2026 | Verified Node.js and npm |
| 31 December 2026 | Installed OpenAI Codex CLI |
| 31 December 2026 | Verified Codex CLI version 0.180.0 |
| 31 December 2026 | Launched Codex |
| 31 December 2026 | Reached ChatGPT sign-in and Windows sandbox setup screens |

**End of Document**
