Title: Plugin Management - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/cli-reference/plugins

Markdown Content:
Plugin Management - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/cli-reference/plugins#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Commands

Plugin Management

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

Commands

Plugin Management
=================

Copy page

Manage elizaOS plugins within a project - list, add, remove

Copy page

*   Overview 
*   Examples 
*   Features 
*   Troubleshooting 

[?](https://docs.elizaos.ai/cli-reference/plugins#usage)

Usage
---------------------------------------------------------------

Copy

Ask AI

```
elizaos plugins [options] [command]
```

[?](https://docs.elizaos.ai/cli-reference/plugins#subcommands)

Subcommands
---------------------------------------------------------------------------

| Subcommand | Aliases | Description | Arguments | Options |
| --- | --- | --- | --- | --- |
| `list` | `l`, `ls` | List available plugins to install into the project (shows v1.x plugins by default) |  | `--all` (detailed version info), `--v0` (v0.x compatible only) |
| `add` | `install` | Add a plugin to the project | `<plugin>` (plugin name e.g., ?abc?, ?plugin-abc?, ?elizaos/plugin-abc?) | `-s, --skip-env-prompt`, `--skip-verification`, `-b, --branch`, `-T, --tag` |
| `installed-plugins` |  | List plugins found in the project dependencies |  |  |
| `remove` | `delete`, `del`, `rm` | Remove a plugin from the project | `<plugin>` (plugin name e.g., ?abc?, ?plugin-abc?, ?elizaos/plugin-abc?) |  |
| `upgrade` |  | Upgrade a plugin from version 0.x to 1.x using AI-powered migration | `<path>` (GitHub repository URL or local folder path) | `--api-key`, `--skip-tests`, `--skip-validation`, `--quiet`, `--verbose`, `--debug`, `--skip-confirmation` |
| `generate` |  | Generate a new plugin using AI-powered code generation |  | `--api-key`, `--skip-tests`, `--skip-validation`, `--skip-prompts`, `--spec-file` |

### [?](https://docs.elizaos.ai/cli-reference/plugins#listing-available-plugins)

Listing Available Plugins

Copy

Ask AI

```
# List available v1.x plugins (default behavior)
elizaos plugins list

# Using alias
elizaos plugins l

# List all plugins with detailed version information
elizaos plugins list --all

# List only v0.x compatible plugins
elizaos plugins list --v0
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#adding-plugins)

Adding Plugins

Copy

Ask AI

```
# Add a plugin by short name (looks up '@elizaos/plugin-openai')
elizaos plugins add openai

# Add a plugin by full package name
elizaos plugins add @elizaos/plugin-anthropic

# Add plugin and skip environment variable prompts
elizaos plugins add google-ai --skip-env-prompt

# Skip plugin verification after installation
elizaos plugins add discord --skip-verification

# Add plugin from specific branch (for monorepo development)
elizaos plugins add custom-plugin --branch feature/new-api

# Add a specific version/tag of a plugin from npm
elizaos plugins add elevenlabs --tag latest

# Install plugin directly from GitHub (HTTPS URL)
elizaos plugins add https://github.com/owner/my-plugin

# Install from GitHub with branch reference
elizaos plugins add https://github.com/owner/my-plugin/tree/feature-branch

# Install using GitHub shorthand syntax
elizaos plugins add github:owner/my-plugin

# Install specific branch using GitHub shorthand
elizaos plugins add github:owner/my-plugin#feature-branch

# Using alias
elizaos plugins install openai
```

After installing plugins via CLI, you **must** add them to your character file (`.json` or `.ts`) to activate them. Installing only adds the package to your project dependencies.

#### [?](https://docs.elizaos.ai/cli-reference/plugins#activating-plugins)

Activating Plugins

character.json

Copy

Ask AI

```
{
  "name": "MyAgent",
  "plugins": [
    "@elizaos/plugin-sql",
    "@elizaos/plugin-openai",
    "@elizaos/plugin-discord"
  ],
  "bio": ["Your agent's description"],
  "style": {
    "all": ["conversational", "friendly"]
  }
}
```

character.ts

Copy

Ask AI

```
import { Character } from '@elizaos/core';

export const character: Character = {
  name: "MyAgent",
  plugins: [
    // Core plugins
    "@elizaos/plugin-sql",
    
    // Conditional plugins based on environment variables
    ...(process.env.OPENAI_API_KEY ? ["@elizaos/plugin-openai"] : []),
    ...(process.env.DISCORD_API_TOKEN ? ["@elizaos/plugin-discord"] : []),
    ...(process.env.ANTHROPIC_API_KEY ? ["@elizaos/plugin-anthropic"] : [])
  ],
  bio: ["Your agent's description"],
  style: {
    all: ["conversational", "friendly"]
  }
};
```

The SQL plugin (`@elizaos/plugin-sql`) is typically included by default as it provides core database functionality. Other plugins can be loaded conditionally based on environment variables to avoid loading unnecessary dependencies.

### [?](https://docs.elizaos.ai/cli-reference/plugins#listing-installed-plugins)

Listing Installed Plugins

Copy

Ask AI

```
# Show plugins currently in your project's package.json
elizaos plugins installed-plugins
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#removing-plugins)

Removing Plugins

Copy

Ask AI

```
# Remove plugin by short name
elizaos plugins remove openai

# Remove plugin by full package name
elizaos plugins remove @elizaos/plugin-anthropic

# Using aliases
elizaos plugins delete openai
elizaos plugins del twitter
elizaos plugins rm discord
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#upgrading-plugins-ai-powered)

Upgrading Plugins (AI-Powered)

Copy

Ask AI

```
# Upgrade a plugin from v0.x to v1.x using AI migration
elizaos plugins upgrade https://github.com/user/plugin-v0

# Upgrade from local folder
elizaos plugins upgrade ./path/to/old-plugin

# Provide API key directly
elizaos plugins upgrade ./my-plugin --api-key your-api-key

# Skip test validation
elizaos plugins upgrade ./my-plugin --skip-tests

# Skip production readiness validation
elizaos plugins upgrade ./my-plugin --skip-validation

# Run upgrade with all skips (faster but less safe)
elizaos plugins upgrade ./my-plugin --skip-tests --skip-validation

# Run upgrade in quiet mode (minimal output)
elizaos plugins upgrade ./my-plugin --quiet

# Run upgrade with verbose output for debugging
elizaos plugins upgrade ./my-plugin --verbose

# Run upgrade with debug information
elizaos plugins upgrade ./my-plugin --debug

# Skip confirmation prompts (useful for automation)
elizaos plugins upgrade ./my-plugin --skip-confirmation
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#generating-new-plugins-ai-powered)

Generating New Plugins (AI-Powered)

Copy

Ask AI

```
# Generate a new plugin interactively
elizaos plugins generate

# Generate with API key directly
elizaos plugins generate --api-key your-api-key

# Generate from specification file (non-interactive)
elizaos plugins generate --spec-file ./plugin-spec.json --skip-prompts

# Skip test validation during generation
elizaos plugins generate --skip-tests

# Skip production readiness validation
elizaos plugins generate --skip-validation
```

[?](https://docs.elizaos.ai/cli-reference/plugins#plugin-installation-formats)

Plugin Installation Formats
-----------------------------------------------------------------------------------------------------------

The `add` command supports multiple plugin formats:
### [?](https://docs.elizaos.ai/cli-reference/plugins#package-names)

Package Names

Copy

Ask AI

```
# Short name (auto-resolves to @elizaos/plugin-*)
elizaos plugins add openai

# Full package name
elizaos plugins add @elizaos/plugin-openai

# Scoped packages
elizaos plugins add @company/plugin-custom
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#github-integration)

GitHub Integration

Copy

Ask AI

```
# HTTPS URL
elizaos plugins add https://github.com/user/my-plugin

# GitHub shorthand
elizaos plugins add github:user/my-plugin

# With branch/tag
elizaos plugins add github:user/my-plugin#feature-branch
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#version-control)

Version Control

Copy

Ask AI

```
# Specific npm tag
elizaos plugins add plugin-name --tag beta

# Development branch (for monorepo)
elizaos plugins add plugin-name --branch main
```

[?](https://docs.elizaos.ai/cli-reference/plugins#plugin-development-workflow)

Plugin Development Workflow
-----------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/plugins#1-create-a-plugin)

1. Create a Plugin

Copy

Ask AI

```
elizaos create -t plugin my-awesome-plugin
cd plugin-my-awesome-plugin
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#2-install-in-your-project)

2. Install in Your Project

Copy

Ask AI

```
# During development, install from local directory
elizaos plugins add ./path/to/plugin-my-awesome-plugin

# Or install from your development branch
elizaos plugins add my-awesome-plugin --branch feature/new-feature
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#3-test-your-plugin)

3. Test Your Plugin

Copy

Ask AI

```
# Start development mode
elizaos dev

# Run tests
elizaos test
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#4-publish-your-plugin)

4. Publish Your Plugin

For detailed instructions on authentication, plugin requirements, and the full publishing process, see the [**`publish` command documentation**](https://docs.elizaos.ai/cli-reference/publish).

Copy

Ask AI

```
# Test the publishing process before committing
elizaos publish --test

# Publish to the registry
elizaos publish
```

[?](https://docs.elizaos.ai/cli-reference/plugins#ai-powered-plugin-development)

AI-Powered Plugin Development
---------------------------------------------------------------------------------------------------------------

elizaOS includes AI-powered features to help with plugin development:
### [?](https://docs.elizaos.ai/cli-reference/plugins#plugin-generation)

Plugin Generation

The `generate` command uses AI to create a new plugin based on your specifications:
1.   **Interactive Mode**: Guides you through plugin requirements
2.   **Code Generation**: Creates complete plugin structure with actions, providers, and tests
3.   **Validation**: Ensures generated code follows elizaOS best practices

### [?](https://docs.elizaos.ai/cli-reference/plugins#plugin-migration)

Plugin Migration

The `upgrade` command helps migrate v0.x plugins to v1.x format:
1.   **Automated Analysis**: Analyzes existing plugin structure
2.   **Code Transformation**: Updates APIs, imports, and patterns
3.   **Test Migration**: Converts tests to new format
4.   **Validation**: Ensures migrated plugin works correctly

### [?](https://docs.elizaos.ai/cli-reference/plugins#requirements)

Requirements

Both AI features require an Anthropic API key:
*   Set via environment: `export ANTHROPIC_API_KEY=your-api-key`
*   Or pass directly: `--api-key your-api-key`

[?](https://docs.elizaos.ai/cli-reference/plugins#troubleshooting)

Troubleshooting
-----------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/plugins#plugin-installation-failures)

Plugin Installation Failures

Copy

Ask AI

```
# Clear cache and retry
rm -rf ~/.eliza/cache
elizaos plugins add plugin-name
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#bun-installation-issues)

Bun Installation Issues

Copy

Ask AI

```
# If you see "bun: command not found" errors
# Install Bun using the appropriate command for your system:

# Linux/macOS:
curl -fsSL https://bun.sh/install | bash

# Windows:
powershell -c "irm bun.sh/install.ps1 | iex"

# macOS with Homebrew:
brew install bun

# After installation, restart your terminal or:
source ~/.bashrc  # Linux
source ~/.zshrc   # macOS with zsh

# Verify installation:
bun --version
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#network-issues)

Network Issues

Copy

Ask AI

```
# For GitHub authentication problems
git config --global credential.helper store

# For registry issues
bun config set registry https://registry.npmjs.org/
elizaos plugins add plugin-name
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#plugin-not-found)

Plugin Not Found

Copy

Ask AI

```
# Check exact plugin name in registry
elizaos plugins list

# Try different naming formats
elizaos plugins add openai                    # Short name
elizaos plugins add @elizaos/plugin-openai   # Full package name
elizaos plugins add plugin-openai            # With plugin prefix
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#dependency-conflicts)

Dependency Conflicts

Copy

Ask AI

```
# If dependency installation fails
cd your-project
bun install

# Check for conflicting dependencies
bun pm ls

# Force reinstall
rm -rf node_modules
bun install
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#environment-variable-issues)

Environment Variable Issues

Copy

Ask AI

```
# If plugin prompts for missing environment variables
elizaos env set OPENAI_API_KEY your-key

# Skip environment prompts during installation
elizaos plugins add plugin-name --skip-env-prompt
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#branch/tag-issues)

Branch/Tag Issues

Copy

Ask AI

```
# If branch doesn't exist
git ls-remote --heads https://github.com/user/repo

# If tag doesn't exist
git ls-remote --tags https://github.com/user/repo

# Use correct branch/tag name
elizaos plugins add plugin-name --branch main
elizaos plugins add plugin-name --tag v1.0.0
```

### [?](https://docs.elizaos.ai/cli-reference/plugins#ai-feature-issues)

AI Feature Issues

Copy

Ask AI

```
# Missing API key error
export ANTHROPIC_API_KEY=your-anthropic-key-here

# Or pass directly to command
elizaos plugins generate --api-key your-anthropic-key-here

# Invalid specification file
# Ensure spec file is valid JSON
cat plugin-spec.json | jq .

# Generation/Upgrade timeout
# Skip validation for faster iteration
elizaos plugins generate --skip-tests --skip-validation

# Out of memory during AI operations
# Increase Node.js memory limit
NODE_OPTIONS="--max-old-space-size=8192" elizaos plugins upgrade ./my-plugin
```

[?](https://docs.elizaos.ai/cli-reference/plugins#related-commands)

Related Commands
-------------------------------------------------------------------------------------

*   [`create`](https://docs.elizaos.ai/cli-reference/create): Create a new project or plugin
*   [`env`](https://docs.elizaos.ai/cli-reference/env): Manage environment variables needed by plugins
*   [`publish`](https://docs.elizaos.ai/cli-reference/publish): Publish your plugin to the registry

Was this page helpful?

Yes No

[Agent Command](https://docs.elizaos.ai/cli-reference/agent)[Test Command](https://docs.elizaos.ai/cli-reference/test)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
