Title: Installation - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/installation

Markdown Content:
Installation - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/installation#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

GETTING STARTED

Installation

[Docs](https://docs.elizaos.ai/)[REST Reference](https://docs.elizaos.ai/rest-reference/agents/create-a-new-agent)[CLI Reference](https://docs.elizaos.ai/cli-reference/overview)[Plugin Registry](https://docs.elizaos.ai/plugin-registry/overview)[Launch Resources](https://docs.elizaos.ai/launch-resources)

*   [Docs for LLMs](https://docs.elizaos.ai/llms-full.txt)

##### GETTING STARTED

*   [Overview](https://docs.elizaos.ai/)
*   [Installation](https://docs.elizaos.ai/installation)
*   [Quickstart](https://docs.elizaos.ai/quickstart)
*   [What You Can Build](https://docs.elizaos.ai/what-you-can-build)

##### GUIDES

*   [Customize an Agent](https://docs.elizaos.ai/guides/customize-an-agent)
*   [Add Multiple Agents](https://docs.elizaos.ai/guides/add-multiple-agents)
*   [Test a Project](https://docs.elizaos.ai/guides/test-a-project)
*   [Deploy a Project](https://docs.elizaos.ai/guides/deploy-a-project)
*   [Create a Plugin](https://docs.elizaos.ai/guides/create-a-plugin)
*   [Publish a Plugin](https://docs.elizaos.ai/guides/publish-a-plugin)
*   [Contribute to Core](https://docs.elizaos.ai/guides/contribute-to-core)

##### PROJECTS

*   [Overview](https://docs.elizaos.ai/projects/overview)
*   [Environment Variables](https://docs.elizaos.ai/projects/environment-variables)

##### AGENTS

*   [Character Interface](https://docs.elizaos.ai/agents/character-interface)
*   [Personality and Behavior](https://docs.elizaos.ai/agents/personality-and-behavior)
*   [Memory and State](https://docs.elizaos.ai/agents/memory-and-state)
*   [Runtime and Lifecycle](https://docs.elizaos.ai/agents/runtime-and-lifecycle)

##### PLUGINS

*   [Architecture](https://docs.elizaos.ai/plugins/architecture)
*   [Components](https://docs.elizaos.ai/plugins/components)
*   [Development](https://docs.elizaos.ai/plugins/development)
*   [Patterns](https://docs.elizaos.ai/plugins/patterns)
*   [Webhooks and Routes](https://docs.elizaos.ai/plugins/webhooks-and-routes)
*   [Database Schema](https://docs.elizaos.ai/plugins/schemas)
*   [Migration](https://docs.elizaos.ai/plugins/migration)
*   [Reference](https://docs.elizaos.ai/plugins/reference)

##### RUNTIME

*   [Core](https://docs.elizaos.ai/runtime/core)
*   [Memory & State](https://docs.elizaos.ai/runtime/memory)
*   [Events](https://docs.elizaos.ai/runtime/events)
*   [Providers](https://docs.elizaos.ai/runtime/providers)
*   [Model Management](https://docs.elizaos.ai/runtime/models)
*   [Services](https://docs.elizaos.ai/runtime/services)
*   [Messaging](https://docs.elizaos.ai/runtime/messaging)
*   [Sessions API](https://docs.elizaos.ai/runtime/sessions-api)

##### TOKEN

*   [Tokenomics](https://docs.elizaos.ai/tokenomics)

On this page
*   [Prerequisites](https://docs.elizaos.ai/installation#prerequisites)
*   [Installing elizaOS](https://docs.elizaos.ai/installation#installing-elizaos)
*   [Verify Installation](https://docs.elizaos.ai/installation#verify-installation)
*   [Troubleshooting](https://docs.elizaos.ai/installation#troubleshooting)

GETTING STARTED

Installation
============

Copy page

Install elizaOS on macOS, Linux, or Windows

Copy page

[?](https://docs.elizaos.ai/installation#prerequisites)

Prerequisites
----------------------------------------------------------------------

Before installing elizaOS, ensure you have the following:
*   **Node.js 23.3+**: Install Node.js version 23.3 or higher from [nodejs.org](https://nodejs.org/)
*   **Bun**: Install the latest Bun runtime from [bun.sh](https://bun.sh/)

**Windows Users:** You have two options for installing elizaOS:**Option 1:** Use WSL2 ([Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install)) for a Linux environment on Windows**Option 2:** Install natively on Windows, but first install [Git Bash](https://git-scm.com/downloads) and use it as your terminal for installing and running Node.js, Bun, and the elizaOS CLI

[?](https://docs.elizaos.ai/installation#installing-elizaos)

Installing elizaOS
--------------------------------------------------------------------------------

Once you have Node.js and Bun installed, you can install the elizaOS CLI globally:

Terminal

Copy

Ask AI

```
bun i -g @elizaos/cli
```

This installs the `elizaos` command globally on your system, allowing you to create and manage elizaOS projects from anywhere.

**Important:** You don?t need to clone the elizaOS repository to build agents. The CLI handles everything for you. Only clone the monorepo if you?re [contributing to core](https://docs.elizaos.ai/guides/contribute-to-core).

[?](https://docs.elizaos.ai/installation#verify-installation)

Verify Installation
----------------------------------------------------------------------------------

After installation, verify that elizaOS CLI is properly installed:

Terminal

Copy

Ask AI

```
elizaos --version
```

You should see the version number of the installed CLI.
[?](https://docs.elizaos.ai/installation#troubleshooting)

Troubleshooting
--------------------------------------------------------------------------

Node.js issues

**Check if Node.js is installed and what version:**

Terminal

Copy

Ask AI

```
node --version
```

**If you get ?command not found?:**
*   Node.js is not installed. Download and install from [nodejs.org](https://nodejs.org/)

**If you get a version lower than v23.3.0:**
*   You need to upgrade. Use a Node.js version manager for easy switching:

Terminal

Copy

Ask AI

```
# Install nvm (macOS/Linux)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Install and use Node.js 23.3
nvm install 23.3
nvm use 23.3
```

**If you have version conflicts:**
*   Clear npm cache: `npm cache clean --force`
*   Consider a fresh Node.js installation if switching from older versions

Alternative version managers: [fnm](https://github.com/Schniz/fnm) (faster) or [volta](https://volta.sh/)

Bun issues

**Check if Bun is installed and what version:**

Terminal

Copy

Ask AI

```
bun --version
```

**If you get ?command not found?:**
*   Bun is not installed. Install from [bun.sh](https://bun.sh/)

Terminal

Copy

Ask AI

```
# Install Bun (macOS/Linux)
curl -fsSL https://bun.sh/install | bash

# Windows
powershell -c "irm bun.sh/install.ps1 | iex"
```

**If you have version conflicts:**
*   Clear Bun cache: `bun pm cache rm`
*   Restart your terminal after installation
*   Verify installation: `bun --version`

Windows Installation Issues

If you?re installing elizaOS natively on Windows (not using WSL2), follow these steps ( or watch the tutorial video [here](https://youtu.be/QiRg0C1zDjU?si=akR0bIbbiWYVxEQd)):**Step 1: Install Git Bash**
*   Download and install [Git for Windows](https://git-scm.com/downloads) which includes Git Bash
*   **Important:** Use Git Bash as your terminal, not PowerShell or Command Prompt

**Step 2: Install Node.js**
*   Download and install [Node.js for Windows](https://nodejs.org/en/download/)
*   Install version 23.3 or higher

**Step 3: Add Node to your PATH for Git Bash**
*   Open PowerShell **as Administrator**
*   Run this command to add Node to your bash profile:

Copy

Ask AI

```
echo 'export PATH=$PATH:"/c/Program Files/nodejs"' >> ~/.bashrc
```

*   Close and restart Git Bash for changes to take effect

**Step 4: Verify Node installation**
*   In Git Bash, run:

Git Bash

Copy

Ask AI

```
node --version
```

*   You should see your Node.js version

**Step 5: Install Bun**
*   In Git Bash, run:

Git Bash

Copy

Ask AI

```
powershell -c "irm bun.sh/install.ps1 | iex"
```

**Step 6: Install elizaOS CLI**
*   In Git Bash, run:

Git Bash

Copy

Ask AI

```
bun install -g @elizaos/cli
```

**Common Windows-specific issues:**
*   If `node` command not found: Node wasn?t added to PATH correctly, restart Git Bash
*   If scripts fail: Make sure you?re using Git Bash, not PowerShell or CMD
*   If permission errors: Run Git Bash as Administrator when installing global packages

CLI Installation Issues

**If elizaOS CLI fails to install:**
*   Clear Bun cache: `bun pm cache rm`
*   Try reinstalling: `bun i -g @elizaos/cli`

**If ?command not found? after installation:**
*   The CLI may not be in your PATH. Add Bun?s global bin directory to PATH:

Terminal

Copy

Ask AI

```
# Add to ~/.bashrc or ~/.zshrc
export PATH="$HOME/.bun/bin:$PATH"
```

*   Then restart your terminal or run `source ~/.bashrc` (or `~/.zshrc`)

**Permission errors during global install:**
*   macOS/Linux: Use `sudo bun i -g @elizaos/cli`
*   Windows: Run Git Bash as Administrator

CLI Version Conflicts/Mismatches

**If `elizaos --version` shows an older version despite installing a newer one:**This usually happens when elizaOS CLI was installed with different package managers (npm, pnpm, bun), creating version conflicts.**Solution - Clean install with bun only:**

Terminal

Copy

Ask AI

```
# Remove from all package managers
bun remove -g @elizaos/cli
npm uninstall -g @elizaos/cli
pnpm remove -g @elizaos/cli

# Verify removal
which elizaos
# Should return nothing or "not found"

# Fresh install with bun only
bun i -g @elizaos/cli

# Verify correct version
elizaos --version
```

**If you get a PATH warning:**

Terminal

Copy

Ask AI

```
# Add bun's global bin to your PATH
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.bashrc
# or for zsh
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.zshrc

# Reload your shell configuration
source ~/.bashrc  # or source ~/.zshrc
```

**Important:** Always use bun for elizaOS CLI installation to avoid conflicts. Don?t mix package managers.

Was this page helpful?

Yes No

[Overview](https://docs.elizaos.ai/)[Quickstart](https://docs.elizaos.ai/quickstart)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
