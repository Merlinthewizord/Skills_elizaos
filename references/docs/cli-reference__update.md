Title: Update Command - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/cli-reference/update

Markdown Content:
Update Command - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/cli-reference/update#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Commands

Update Command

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

Update Command
==============

Copy page

Update your project?s elizaOS dependencies and CLI to the latest published versions

Copy page

*   Overview 
*   Examples 
*   How It Works 
*   Troubleshooting 

[?](https://docs.elizaos.ai/cli-reference/update#usage)

Usage
--------------------------------------------------------------

Copy

Ask AI

```
elizaos update [options]
```

[?](https://docs.elizaos.ai/cli-reference/update#options)

Options
------------------------------------------------------------------

| Option | Description |
| --- | --- |
| `-c, --check` | Check for available updates without applying them |
| `--skip-build` | Skip building after updating |
| `--cli` | Update only the global CLI installation (without updating packages) |
| `--packages` | Update only packages (without updating the CLI) |

### [?](https://docs.elizaos.ai/cli-reference/update#basic-update)

Basic Update

Copy

Ask AI

```
# Update both CLI and project dependencies (default behavior)
elizaos update
```

### [?](https://docs.elizaos.ai/cli-reference/update#checking-for-updates)

Checking for Updates

Copy

Ask AI

```
# Check for available updates without applying them
elizaos update --check
```

_Example Output:_

Copy

Ask AI

```
$ elizaos update --check

Checking for updates...
Current CLI version: 1.3.5
Latest CLI version: 1.4.0

elizaOS packages that can be updated:
  - @elizaos/core (1.3.0) ? 1.4.0
  - @elizaos/plugin-openai (1.2.5) ? 1.4.0

To apply updates, run: elizaos update
```

### [?](https://docs.elizaos.ai/cli-reference/update#scoped-updates)

Scoped Updates

Copy

Ask AI

```
# Update only the global CLI
elizaos update --cli

# Update only project packages
elizaos update --packages
```

### [?](https://docs.elizaos.ai/cli-reference/update#combined-options)

Combined Options

Copy

Ask AI

```
# Check only for CLI updates
elizaos update --check --cli

# Update packages without rebuilding afterward
elizaos update --packages --skip-build
```

[?](https://docs.elizaos.ai/cli-reference/update#update-process-explained)

Update Process Explained
----------------------------------------------------------------------------------------------------

When you run `elizaos update`, it performs the following steps:
1.   **Detects Project Type**: Determines if you?re in an elizaOS project or plugin.
2.   **Checks CLI Version**: Compares your installed CLI version with the latest available on npm.
3.   **Scans Dependencies**: Finds all `@elizaos/*` packages in your project?s `package.json`.
4.   **Shows Update Plan**: Lists the packages and/or CLI that have available updates.
5.   **Prompts for Confirmation**: Asks for your approval before making any changes.
6.   **Updates Packages**: Installs the latest versions of the packages.
7.   **Rebuilds Project**: Compiles the updated dependencies (unless `--skip-build` is used).

### [?](https://docs.elizaos.ai/cli-reference/update#workspace-&-monorepo-support)

Workspace & Monorepo Support

The update command is smart enough to detect monorepo workspaces. It will automatically skip any packages that are linked via `workspace:*` in your `package.json`, as these should be managed within the monorepo, not from the npm registry.
[?](https://docs.elizaos.ai/cli-reference/update#best-practices)

Best Practices
--------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/update#safe-update-process)

Safe Update Process

For the smoothest update experience, follow this sequence:
1.   **Check what will be updated**: `elizaos update --check`
2.   **Commit your current work**: `git commit -am "chore: pre-update savepoint"`
3.   **Update the CLI first**: `elizaos update --cli`
4.   **Then, update project packages**: `elizaos update --packages`
5.   **Test your project thoroughly**: `elizaos test`

[?](https://docs.elizaos.ai/cli-reference/update#project-detection)

Project Detection
--------------------------------------------------------------------------------------

The update command automatically detects:
*   **elizaOS Projects**: Updates project dependencies and rebuilds
*   **elizaOS Plugins**: Updates plugin dependencies and rebuilds
*   **Non-elizaOS Projects**: Shows error message

[?](https://docs.elizaos.ai/cli-reference/update#workspace-support)

Workspace Support
--------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/update#monorepo-detection)

Monorepo Detection

*   Automatically detects workspace references
*   Skips packages with `workspace:*` versions
*   Shows which packages are workspace-managed

### [?](https://docs.elizaos.ai/cli-reference/update#example-with-workspaces)

Example with Workspaces

Copy

Ask AI

```
$ elizaos update --check

elizaOS packages found:
  - @elizaos/core (workspace:*) ? Skipped (workspace reference)
  - @elizaos/plugin-openai (1.2.5) ? 1.4.0
  - @elizaos/plugin-discord (workspace:*) ? Skipped (workspace reference)

Only non-workspace packages will be updated.
```

[?](https://docs.elizaos.ai/cli-reference/update#version-strategy)

Version Strategy
------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/update#staying-current)

Staying Current

*   Update regularly to get latest features and fixes
*   Use `--check` to monitor available updates
*   Subscribe to elizaOS release notes

### [?](https://docs.elizaos.ai/cli-reference/update#stability-considerations)

Stability Considerations

*   Test updates in development before production
*   Consider pinning versions for production deployments
*   Review changelogs for breaking changes

[?](https://docs.elizaos.ai/cli-reference/update#troubleshooting)

Troubleshooting
----------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/cli-reference/update#cli-update-issues)

CLI Update Issues

If you have trouble updating the global CLI:

Copy

Ask AI

```
# Check if the CLI is installed globally
bun pm ls -g @elizaos/cli

# If not, install it
bun install -g @elizaos/cli

# On macOS/Linux, you may need sudo
sudo bun install -g @elizaos/cli
# Or fix permissions on your bun directory
sudo chown -R $(whoami) ~/.bun
```

### [?](https://docs.elizaos.ai/cli-reference/update#package-update-failures)

Package Update Failures

If package updates fail, a clean reinstall usually fixes it:

Copy

Ask AI

```
# Clear caches and old dependencies
rm -rf node_modules
bun pm cache rm
rm bun.lockb

# Reinstall everything
bun install
```

### [?](https://docs.elizaos.ai/cli-reference/update#build-failures-after-update)

Build Failures After Update

If your project fails to build after an update:

Copy

Ask AI

```
# Try a clean build
bun run build

# Or try updating without the build step, then build manually
elizaos update --skip-build
bun install && bun run build
```

### [?](https://docs.elizaos.ai/cli-reference/update#version-mismatch-issues)

Version Mismatch Issues

Copy

Ask AI

```
# Check current versions
elizaos --version  # CLI version
cat package.json | grep "@elizaos"  # Package versions

# Force specific versions if needed
bun add @elizaos/[email?protected] @elizaos/[email?protected]
```

### [?](https://docs.elizaos.ai/cli-reference/update#network-issues)

Network Issues

Copy

Ask AI

```
# If updates fail due to network
# Check npm registry
bun config get registry

# Reset to default if needed
bun config set registry https://registry.npmjs.org/

# Retry update
elizaos update
```

### [?](https://docs.elizaos.ai/cli-reference/update#monorepo-update-issues)

Monorepo Update Issues

Copy

Ask AI

```
# In monorepo, update workspace packages manually
cd packages/core
bun update

# Or update all workspaces
bun update --filter '*'
```

[?](https://docs.elizaos.ai/cli-reference/update#related-commands)

Related Commands
------------------------------------------------------------------------------------

*   [`create`](https://docs.elizaos.ai/cli-reference/create): Create new projects with latest versions
*   [`start`](https://docs.elizaos.ai/cli-reference/start): Start your updated project
*   [`dev`](https://docs.elizaos.ai/cli-reference/dev): Run in development mode after updates
*   [`test`](https://docs.elizaos.ai/cli-reference/test): Test your project after updates

Was this page helpful?

Yes No

[Test Command](https://docs.elizaos.ai/cli-reference/test)[Publish Command](https://docs.elizaos.ai/cli-reference/publish)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
