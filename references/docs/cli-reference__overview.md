Title: elizaOS CLI Overview - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/cli-reference/overview

Markdown Content:
elizaOS CLI Overview - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/cli-reference/overview#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Getting Started

elizaOS CLI Overview

[Docs](https://docs.elizaos.ai/)[REST Reference](https://docs.elizaos.ai/rest-reference/agents/create-a-new-agent)[CLI Reference](https://docs.elizaos.ai/cli-reference/overview)[Plugin Registry](https://docs.elizaos.ai/plugin-registry/overview)[Launch Resources](https://docs.elizaos.ai/launch-resources)

*   [Docs for LLMs](https://docs.elizaos.ai/llms-full.txt)

##### Getting Started

*   [elizaOS CLI Overview](https://docs.elizaos.ai/cli-reference/overview)

##### Commands

*   [Create Command](https://docs.elizaos.ai/cli-reference/create)
*   [Start Command](https://docs.elizaos.ai/cli-reference/start)
*   [Development Mode](https://docs.elizaos.ai/cli-reference/dev)
*   [Environment Configuration](https://docs.elizaos.ai/cli-reference/env)
*   [Agent Command](https://docs.elizaos.ai/cli-reference/agent)
*   [Plugin Management](https://docs.elizaos.ai/cli-reference/plugins)
*   [Test Command](https://docs.elizaos.ai/cli-reference/test)
*   [Update Command](https://docs.elizaos.ai/cli-reference/update)
*   [Publish Command](https://docs.elizaos.ai/cli-reference/publish)
*   [Monorepo Command](https://docs.elizaos.ai/cli-reference/monorepo)
*   [TEE Command](https://docs.elizaos.ai/cli-reference/tee)

On this page
*   [Installation](https://docs.elizaos.ai/cli-reference/overview#installation)
*   [Available Commands](https://docs.elizaos.ai/cli-reference/overview#available-commands)
*   [Global Options](https://docs.elizaos.ai/cli-reference/overview#global-options)
*   [Examples](https://docs.elizaos.ai/cli-reference/overview#examples)
*   [Getting Version Information](https://docs.elizaos.ai/cli-reference/overview#getting-version-information)
*   [Project Structure](https://docs.elizaos.ai/cli-reference/overview#project-structure)
*   [Environment Configuration](https://docs.elizaos.ai/cli-reference/overview#environment-configuration)
*   [Development vs Production](https://docs.elizaos.ai/cli-reference/overview#development-vs-production)
*   [Quick Start](https://docs.elizaos.ai/cli-reference/overview#quick-start)
*   [Creating a new project](https://docs.elizaos.ai/cli-reference/overview#creating-a-new-project)
*   [Starting a project](https://docs.elizaos.ai/cli-reference/overview#starting-a-project)
*   [Development mode](https://docs.elizaos.ai/cli-reference/overview#development-mode)
*   [Working with Projects](https://docs.elizaos.ai/cli-reference/overview#working-with-projects)
*   [Working with Plugins](https://docs.elizaos.ai/cli-reference/overview#working-with-plugins)
*   [Related Documentation](https://docs.elizaos.ai/cli-reference/overview#related-documentation)

Getting Started

elizaOS CLI Overview
====================

Copy page

Comprehensive guide to the elizaOS Command Line Interface (CLI) tools and commands

Copy page

[?](https://docs.elizaos.ai/cli-reference/overview#installation)

Installation
------------------------------------------------------------------------------

Install the elizaOS CLI globally using Bun:

Copy

Ask AI

```
bun install -g @elizaos/cli
```

**Video Tutorial**: [**Full CLI Reference**](https://www.youtube.com/watch?v=agI0yOPWBwk&list=PLrjBjP4nU8ehOgKAa0-XddHzE0KK0nNvS&index=8)

[?](https://docs.elizaos.ai/cli-reference/overview#available-commands)

Available Commands
------------------------------------------------------------------------------------------

| Command | Description |
| --- | --- |
| [`create`](https://docs.elizaos.ai/cli-reference/create) | Initialize a new project, plugin, or agent |
| [`monorepo`](https://docs.elizaos.ai/cli-reference/monorepo) | Clone elizaOS monorepo from a specific branch (defaults to develop) |
| [`plugins`](https://docs.elizaos.ai/cli-reference/plugins) | Manage elizaOS plugins |
| [`agent`](https://docs.elizaos.ai/cli-reference/agent) | Manage elizaOS agents |
| [`tee`](https://docs.elizaos.ai/cli-reference/tee) | Manage TEE deployments |
| [`start`](https://docs.elizaos.ai/cli-reference/start) | Start the Eliza agent with configurable plugins and services |
| [`update`](https://docs.elizaos.ai/cli-reference/update) | Update elizaOS CLI and project dependencies |
| [`test`](https://docs.elizaos.ai/cli-reference/test) | Run tests for Eliza agent projects and plugins |
| [`env`](https://docs.elizaos.ai/cli-reference/env) | Manage environment variables and secrets |
| [`dev`](https://docs.elizaos.ai/cli-reference/dev) | Start the project or plugin in development mode with auto-rebuild, detailed logging, and file change detection |
| [`publish`](https://docs.elizaos.ai/cli-reference/publish) | Publish a plugin to the registry |

[?](https://docs.elizaos.ai/cli-reference/overview#global-options)

Global Options
----------------------------------------------------------------------------------

These options apply to all commands:

| Option | Description |
| --- | --- |
| `--help`, `-h` | Display help information |
| `--version`, `-v` | Display version information |
| `--no-emoji` | Disables emoji characters in the output |
| `--no-auto-install` | Disables the automatic prompt to install Bun if it is not detected |

[?](https://docs.elizaos.ai/cli-reference/overview#examples)

Examples
----------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/overview#getting-version-information)

Getting Version Information

Copy

Ask AI

```
# Check your CLI version
elizaos --version

# Get help for the 'agent' command
elizaos agent --help

# Get help for the 'agent start' subcommand
elizaos agent start --help
```

[?](https://docs.elizaos.ai/cli-reference/overview#project-structure)

Project Structure
----------------------------------------------------------------------------------------

For detailed information about project and plugin structure, see the [Quickstart Guide](https://docs.elizaos.ai/quickstart).
[?](https://docs.elizaos.ai/cli-reference/overview#environment-configuration)

Environment Configuration
--------------------------------------------------------------------------------------------------------

Configure your API keys and environment variables with the `env` command:

Copy

Ask AI

```
# Edit local environment variables interactively
elizaos env edit-local

# List all environment variables
elizaos env list

# Interactive environment manager
elizaos env interactive
```

[?](https://docs.elizaos.ai/cli-reference/overview#development-vs-production)

Development vs Production
--------------------------------------------------------------------------------------------------------

elizaOS supports two main modes of operation:

[Development Mode ---------------- Hot reloading, detailed error messages, and file watching for rapid development.](https://docs.elizaos.ai/cli-reference/dev)[Production Mode --------------- Optimized performance and production-ready configuration for deployment.](https://docs.elizaos.ai/cli-reference/start)

[?](https://docs.elizaos.ai/cli-reference/overview#quick-start)

Quick Start
----------------------------------------------------------------------------

For a complete guide to getting started with elizaOS, see the [Quickstart Guide](https://docs.elizaos.ai/quickstart).
### [?](https://docs.elizaos.ai/cli-reference/overview#creating-a-new-project)

Creating a new project

Copy

Ask AI

```
# Create a new project using the interactive wizard
elizaos create

# Or specify a name directly
elizaos create my-agent-project
```

### [?](https://docs.elizaos.ai/cli-reference/overview#starting-a-project)

Starting a project

Copy

Ask AI

```
# Navigate to your project directory
cd my-agent-project

# Start the project
elizaos start
```

### [?](https://docs.elizaos.ai/cli-reference/overview#development-mode)

Development mode

Copy

Ask AI

```
# Run in development mode with hot reloading
elizaos dev
```

[?](https://docs.elizaos.ai/cli-reference/overview#working-with-projects)

Working with Projects
------------------------------------------------------------------------------------------------

elizaOS organizes work into projects, which can contain one or more agents along with their configurations, knowledge files, and dependencies. The CLI provides commands to manage the entire lifecycle of a project:
1.   **Create** a new project with `create`
2.   **Configure** settings with `env`
3.   **Develop** using `dev` for hot reloading
4.   **Test** functionality with `test`
5.   **Start** in production with `start`
6.   **Share** by publishing with `publish`

[?](https://docs.elizaos.ai/cli-reference/overview#working-with-plugins)

Working with Plugins
----------------------------------------------------------------------------------------------

Plugins extend the functionality of your agents. Use the `plugins` command for managing plugins and `publish` for publishing your own:

Copy

Ask AI

```
# List available plugins
elizaos plugins list

# Add a plugin to your project
elizaos plugins add @elizaos/plugin-discord

# Publish your plugin (from plugin directory)
elizaos publish

# Test publishing without making changes
elizaos publish --test
```

[?](https://docs.elizaos.ai/cli-reference/overview#related-documentation)

Related Documentation
------------------------------------------------------------------------------------------------

[Quickstart Guide ---------------- Complete workflow guide to get started with elizaOS](https://docs.elizaos.ai/quickstart)[Environment Configuration ------------------------- Managing environment variables and configuration](https://docs.elizaos.ai/cli-reference/env)

Was this page helpful?

Yes No

[Create Command](https://docs.elizaos.ai/cli-reference/create)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
