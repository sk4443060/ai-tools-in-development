# Google Antigravity Setup & Usage Guide in VS Code (Windows & Git Bash)

This document provides a well-structured and indexed reference covering the complete setup, authentication, and usage workflow for **Google Antigravity** inside **Visual Studio Code** using **Git Bash on Windows**.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [GUI Installation via VS Code](#3-gui-installation-via-vs-code)
4. [CLI Installation via Windows Git Bash Terminal](#4-cli-installation-via-windows-git-bash-terminal)
   - [4.1 Download and Install Antigravity CLI (`agy.exe`)](#41-download-and-install-antigravity-cli-agyexe)
   - [4.2 Configure Environment `PATH` for Git Bash](#42-configure-environment-path-for-git-bash)
   - [4.3 Install the Official VS Code Extension](#43-install-the-official-vs-code-extension)
5. [Authentication and Account Verification](#5-authentication-and-account-verification)
   - [5.1 Login & OAuth Code Exchange](#51-login--oauth-code-exchange)
   - [5.2 Personal Plan Account Verification](#52-personal-plan-account-verification)
6. [Using Antigravity for Software & Mobile App Development](#6-using-antigravity-for-software--mobile-app-development)
7. [Troubleshooting Common Errors](#7-troubleshooting-common-errors)
8. [Useful Keyboard Shortcuts](#8-useful-keyboard-shortcuts)

---

## 1. Overview

**Google Antigravity** is an AI-agent platform that integrates directly into VS Code and your terminal. It understands your project files, codebase, and shell environment to help build, debug, and manage software and mobile applications (such as React Native, Flutter, Android, Python, and Web projects).

---

## 2. Prerequisites

- **Operating System:** Windows 10 or Windows 11 with **Git Bash** installed
- **Code Editor:** Visual Studio Code (version 1.90 or newer)
- **Account:** A personal Google Account (`@gmail.com`)

---

## 3. GUI Installation via VS Code

If you prefer installing through the graphical interface:
1. Open VS Code and click the **Extensions** icon in the Activity Bar (`Ctrl + Shift + X`).
2. Search for **Google Antigravity** and click **Install**.
3. Click the **Antigravity** icon in the left sidebar and sign in with your Google Account.

---

## 4. CLI Installation via Windows Git Bash Terminal

Follow these steps inside the VS Code integrated **Git Bash** terminal (`Ctrl + ~`):

### 4.1 Download and Install Antigravity CLI (`agy.exe`)
Because Git Bash runs on Windows, execute the Windows `.cmd` installer via `cmd.exe`:

```bash
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && cmd.exe //c install.cmd && rm install.cmd
```
*This installs the CLI binary to `C:\Users\<Username>\AppData\Local\agy\bin\agy.exe`.*

### 4.2 Configure Environment `PATH` for Git Bash
Add the installation directory to your `~/.bashrc` file so the `agy` command is available in every Git Bash session:

```bash
echo 'export PATH="$HOME/AppData/Local/agy/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Verify the installation:
```bash
agy --version
```

### 4.3 Install the Official VS Code Extension
Install the VS Code extension directly from the terminal:

```bash
code --install-extension Google.google-antigravity
```

---

## 5. Authentication and Account Verification

### 5.1 Login & OAuth Code Exchange
1. Navigate to your project folder in the terminal and launch Antigravity:
   ```bash
   agy
   ```
2. Press **`Enter`** to select **`1. Continue with Google`**.
3. Sign in with your Google Account in the browser window that opens.
4. Copy the authorization code displayed on the callback page.
5. Return to the VS Code terminal, scroll down if needed (`Shift + Down Arrow`), clear any pre-filled/stale text using `Backspace`, paste the fresh code (**Right-click -> Paste** or `Shift + Insert`), and press **`Enter`**.

### 5.2 Personal Plan Account Verification
1. On first use of a personal plan (*Antigravity Starter Quota*), the terminal may display an account verification URL.
2. **`Ctrl + Click`** the link to open it in your browser and complete the verification steps.
3. Return to the terminal, select **`Retry`**, and press **`Enter`**.

---

## 6. Using Antigravity for Software & Mobile App Development

- **Workspace Permissions:** When you send your first prompt (e.g., asking the agent to inspect your project directory), Antigravity will request permission to run shell commands. Press **`Enter`** to select **`1. Yes, run command`**, or select **`2. Yes, and always allow in this conversation...`** to avoid repeated prompts.
- **Generating Features & Screens:** Enter clear, specific instructions in the chat prompt, for example:
  > `Create a React Native login screen with email and password validation`
- **Debugging Terminal Errors:** Mention `@terminal` in the chat so the agent can read recent terminal output and resolve errors automatically.
- **Reviewing Code Changes:** Inspect proposed edits via the **Inline Diff** view and press **`Alt + Enter`** to accept changes.

---

## 7. Troubleshooting Common Errors

| Error / Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| `curl: (23) Failure writing output` or HTML downloaded | Incorrect URL or running the Linux `.sh` installer on Windows | Use the Windows `.cmd` installer command via `cmd.exe //c` (see Section 4.1). |
| `agy: command not found` | Binary folder is missing from Git Bash `PATH` | Append `$HOME/AppData/Local/agy/bin` to `~/.bashrc` and run `source ~/.bashrc`. |
| `oauth2: "invalid_grant" "Bad Request"` | Authorization code expired or was pasted twice | Press any key to return, generate a fresh code, clear the input box completely, paste once, and press `Enter` immediately. |
| Authorization input box not visible | Terminal panel height is too small | Drag the top border of the terminal panel upward or press `Shift + Down Arrow`. |

---

## 8. Useful Keyboard Shortcuts

- **`Ctrl + ~` (or `Ctrl + J`):** Toggle the integrated terminal in VS Code.
- **`Ctrl + L`:** Open Antigravity chat or send selected code to chat.
- **`Ctrl + Shift + L`:** Start a new Antigravity conversation.
- **`Ctrl + Alt + L`:** Attach recent terminal output to chat.
- **`Alt + Enter`:** Accept code changes suggested by the agent.
- **`Shift + Insert`:** Paste clipboard contents into the Git Bash terminal.
