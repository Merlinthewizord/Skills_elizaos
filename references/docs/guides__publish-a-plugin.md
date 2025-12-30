Title: Publish a Plugin - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/guides/publish-a-plugin

Markdown Content:
Publish a Plugin - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/guides/publish-a-plugin#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

GUIDES

Publish a Plugin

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
*   [Step 1: Prepare for Publishing](https://docs.elizaos.ai/guides/publish-a-plugin#step-1%3A-prepare-for-publishing)
*   [Navigate to your plugin](https://docs.elizaos.ai/guides/publish-a-plugin#navigate-to-your-plugin)
*   [Verify plugin requirements](https://docs.elizaos.ai/guides/publish-a-plugin#verify-plugin-requirements)
*   [Step 2: Check authentication](https://docs.elizaos.ai/guides/publish-a-plugin#step-2%3A-check-authentication)
*   [Check npm login](https://docs.elizaos.ai/guides/publish-a-plugin#check-npm-login)
*   [Check GitHub authentication](https://docs.elizaos.ai/guides/publish-a-plugin#check-github-authentication)
*   [Step 3: Test Publishing (Dry Run)](https://docs.elizaos.ai/guides/publish-a-plugin#step-3%3A-test-publishing-dry-run)
*   [Run publish test](https://docs.elizaos.ai/guides/publish-a-plugin#run-publish-test)
*   [Run dry run (optional)](https://docs.elizaos.ai/guides/publish-a-plugin#run-dry-run-optional)
*   [Step 4: Publish Your Plugin](https://docs.elizaos.ai/guides/publish-a-plugin#step-4%3A-publish-your-plugin)
*   [Execute full publish](https://docs.elizaos.ai/guides/publish-a-plugin#execute-full-publish)
*   [Step 5: Registry Review Process](https://docs.elizaos.ai/guides/publish-a-plugin#step-5%3A-registry-review-process)
*   [What happens next](https://docs.elizaos.ai/guides/publish-a-plugin#what-happens-next)
*   [Registry approval](https://docs.elizaos.ai/guides/publish-a-plugin#registry-approval)
*   [Step 6: Post-Publishing](https://docs.elizaos.ai/guides/publish-a-plugin#step-6%3A-post-publishing)
*   [Plugin is now live!](https://docs.elizaos.ai/guides/publish-a-plugin#plugin-is-now-live)
*   [Future updates](https://docs.elizaos.ai/guides/publish-a-plugin#future-updates)
*   [See Also](https://docs.elizaos.ai/guides/publish-a-plugin#see-also)

GUIDES

Publish a Plugin
================

Copy page

Publish your elizaOS plugin to the elizaOS registry

Copy page

**Video Tutorial**: [**Create + Publish Your Own Plugin**](https://www.youtube.com/watch?v=3wVxXMwSzX4&list=PLrjBjP4nU8ehOgKAa0-XddHzE0KK0nNvS&index=6)

This guide assumes you have a working plugin. If you need to create one first, see [Create a Plugin](https://docs.elizaos.ai/guides/create-a-plugin)

Once you?ve built and tested your plugin locally, you?ll want to publish it so others can discover and use it. You?ll need an npm account and GitHub account for authentication.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-1:-prepare-for-publishing)

Step 1: Prepare for Publishing
-------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#navigate-to-your-plugin)

Navigate to your plugin

Start from your working plugin directory. If you followed the [Create a Plugin](https://docs.elizaos.ai/guides/create-a-plugin) guide:

Terminal

Copy

Ask AI

```
cd plugin-fal-ai
```

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#verify-plugin-requirements)

Verify plugin requirements

Your plugin needs these key elements for registry acceptance:**Required files:**

Copy

Ask AI

```
plugin-fal-ai/
??? src/
?   ??? index.ts         # Your plugin code
??? images/              # Registry assets 
?   ??? logo.jpg        # 400x400px, max 500KB
?   ??? banner.jpg      # 1280x640px, max 1MB  
??? package.json         # Plugin metadata
??? README.md           # Documentation
??? dist/               # Built files (from `bun run build`)
```

**What the publish command validates:**
*   `name` starts with `plugin-` (auto-added by CLI if missing)
*   Custom `description` (not the default generated placeholder)
*   Required images in `images/` directory

1

Add required images

Create an `images/` directory if it doesn?t exist:

Terminal

Copy

Ask AI

```
mkdir -p images
```

Add these two custom images for your plugin?s branding on the registry:
*   **`logo.jpg`** - 400x400px square logo (max 500KB)
*   **`banner.jpg`** - 1280x640px banner (max 1MB)

Use high-quality images that represent your plugin?s functionality clearly. The logo will appear in plugin listings at various sizes.

2

Update package.json description

Replace the default generated description with something descriptive:

package.json

Copy

Ask AI

```
{
  "name": "plugin-fal-ai",
  "version": "1.0.0",
  "description": "ElizaOS plugin for fal-ai", 
  "description": "Generate videos from text using fal.ai MiniMax Hailuo-02 model", 
  "keywords": ["plugin", "elizaos"]
}
```

3

Build your plugin

Ensure your plugin is built and ready:

Terminal

Copy

Ask AI

```
bun run build
```

This creates the `dist/` folder that npm will publish.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-2:-check-authentication)

Step 2: Check authentication
---------------------------------------------------------------------------------------------------------------

Make sure you?re logged into both npm and GitHub:
### [?](https://docs.elizaos.ai/guides/publish-a-plugin#check-npm-login)

Check npm login

1

Check current npm login

Terminal

Copy

Ask AI

```
npm whoami
```

If you see your username, you?re already logged in. If you see an error, continue to the next step.

2

Login to npm (if needed)

Terminal

Copy

Ask AI

```
npm login
```

Follow the prompts to enter your:
*   Username
*   Password
*   Email address
*   One-time password (if 2FA is enabled)

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#check-github-authentication)

Check GitHub authentication

Terminal

Copy

Ask AI

```
gh auth status
```

If you see your GitHub username, you?re logged in. If you see an error or ?not logged in?:

Terminal

Copy

Ask AI

```
gh auth login
```

If `gh` command is not found, you?ll need to install GitHub CLI from [cli.github.com](https://cli.github.com/) or the publish command will prompt you to create a token manually.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-3:-test-publishing-dry-run)

Step 3: Test Publishing (Dry Run)
-----------------------------------------------------------------------------------------------------------------------

Before actually publishing, test the entire process to catch any issues.
### [?](https://docs.elizaos.ai/guides/publish-a-plugin#run-publish-test)

Run publish test

Terminal

Copy

Ask AI

```
elizaos publish --test
```

This command will:
*   Check your npm and GitHub authentication
*   Validate your plugin structure
*   Check for required images and descriptions
*   Show you exactly what would happen without making any changes

**Example output:**

Copy

Ask AI

```
? Found existing NPM login: your-username
? GitHub token validated
? Plugin validation warnings:
  - Missing required logo.jpg in images/ directory (400x400px, max 500KB)
  - Missing required banner.jpg in images/ directory (1280x640px, max 1MB)
  - Description appears to be default generated description
Your plugin may get rejected if you submit without addressing these issues.
Do you wish to continue anyway? No
```

Address any validation errors before proceeding. Your plugin may be rejected by maintainers if it?s missing required assets or has placeholder content.

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#run-dry-run-optional)

Run dry run (optional)

For an even more detailed preview:

Terminal

Copy

Ask AI

```
elizaos publish --dry-run
```

This generates all the registry files locally in `packages/registry/` so you can see exactly what will be submitted.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-4:-publish-your-plugin)

Step 4: Publish Your Plugin
-------------------------------------------------------------------------------------------------------------

Once your test passes and you?re satisfied with the setup, run the actual publish command.
### [?](https://docs.elizaos.ai/guides/publish-a-plugin#execute-full-publish)

Execute full publish

Terminal

Copy

Ask AI

```
elizaos publish
```

You will be asked for a scoped Github token and given these instructions:

1

Create GitHub Personal Access Token (when prompted)

1.   Go to [GitHub Settings ? Developer settings ? Personal access tokens](https://github.com/settings/tokens)
2.   Click **?Generate new token (classic)?**
3.   Name it **?elizaOS Publishing?**
4.   Select these scopes: 
    *   `repo` (Full control of private repositories)
    *   `read:org` (Read organization membership)
    *   `workflow` (Update GitHub Action workflows)

5.   Click **?Generate token?**
6.   **Copy the token and paste it when prompted by the CLI**

![Image 3: GitHub token scope selection showing repo, read:org, and workflow checked](https://mintcdn.com/elizalabs/1-MWRiY1vBlWAlu3/images/github-token-scopes.png?fit=max&auto=format&n=1-MWRiY1vBlWAlu3&q=85&s=66af17ab17375835298ef67a29a021b2)

Make sure to test that your plugin is configured correctly before publishing, as it will cause unnecessary delay if something is wrong.

**Example successful output:**

Copy

Ask AI

```
? Successfully published plugin-fal-ai@1.0.0 to npm
? Created GitHub repository: yourusername/plugin-fal-ai
? Registry pull request created: https://github.com/elizaos-plugins/registry/pull/123

Your plugin is now available at:
NPM: https://www.npmjs.com/package/plugin-fal-ai
GitHub: https://github.com/yourusername/plugin-fal-ai
```

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-5:-registry-review-process)

Step 5: Registry Review Process
---------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#what-happens-next)

What happens next

1.   **npm Package** - Available immediately at `https://npmjs.com/package/your-plugin-name`
2.   **GitHub Repo** - Created immediately at `https://github.com/yourusername/plugin-name`
3.   **Registry Pull Request** - Opened at [elizaos-plugins/registry](https://github.com/elizaos-plugins/registry/pulls)

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#registry-approval)

Registry approval

An elizaOS core team member will review your registry pull request to ensure all requirements are met, the plugin is free of malicious code, and it functions as intended with proper images and a quality description.**Typical review time:** 1-3 business days**If approved:** Your plugin appears in the official registry and can be discovered via `elizaos plugins list`**If changes requested:** Address the feedback and update your plugin, then re-submit.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#step-6:-post-publishing)

Step 6: Post-Publishing
-----------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#plugin-is-now-live)

Plugin is now live!

Once approved, users can install your plugin to their projects:

Terminal

Copy

Ask AI

```
elizaos plugins add plugin-fal-ai
```

### [?](https://docs.elizaos.ai/guides/publish-a-plugin#future-updates)

Future updates

**For plugin updates after initial publishing:**

Terminal

Copy

Ask AI

```
# 1. Make your changes and test locally
# 2. Update version in package.json
npm version patch  # or minor/major

# 3. Build and test  
bun run build
elizaos test

# 4. Publish to npm
npm publish

# 5. Push to GitHub
git add .
git commit -m "Update to version x.y.z"
git push origin main
```

The elizaOS registry automatically syncs with npm updates, so you don?t need to manually update the registry.

* * *

[?](https://docs.elizaos.ai/guides/publish-a-plugin#see-also)

See Also
-----------------------------------------------------------------------

[Contribute to Core ------------------ Help improve elizaOS by contributing to the core framework](https://docs.elizaos.ai/guides/contribute-to-core)[Plugin Registry --------------- Explore existing plugins and find inspiration](https://docs.elizaos.ai/plugin-registry/overview)[CLI Reference ------------- Master all elizaOS CLI commands for development](https://docs.elizaos.ai/cli-reference/overview)[Join Discord Community ---------------------- Share your plugin and get help from the community](https://discord.gg/ai16z)

Was this page helpful?

Yes No

[Create a Plugin](https://docs.elizaos.ai/guides/create-a-plugin)[Contribute to Core](https://docs.elizaos.ai/guides/contribute-to-core)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.

![Image 4: GitHub token scope selection showing repo, read:org, and workflow checked](https://mintcdn.com/elizalabs/1-MWRiY1vBlWAlu3/images/github-token-scopes.png?w=1100&fit=max&auto=format&n=1-MWRiY1vBlWAlu3&q=85&s=427937de5dff0ecfe621058216e12219)
