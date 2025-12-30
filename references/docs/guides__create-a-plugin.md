Title: Create a Plugin - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/guides/create-a-plugin

Markdown Content:
Create a Plugin - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/guides/create-a-plugin#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza 17,241](https://github.com/elizaos/eliza)
*   [elizaos/eliza 17,241](https://github.com/elizaos/eliza)

Search...

Navigation

GUIDES

Create a Plugin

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
*   [What We?ll Build](https://docs.elizaos.ai/guides/create-a-plugin#what-we%E2%80%99ll-build)
*   [Step 1: Quick Start](https://docs.elizaos.ai/guides/create-a-plugin#step-1%3A-quick-start)
*   [Create Project and Plugin](https://docs.elizaos.ai/guides/create-a-plugin#create-project-and-plugin)
*   [Connect and Test](https://docs.elizaos.ai/guides/create-a-plugin#connect-and-test)
*   [Step 2: Development](https://docs.elizaos.ai/guides/create-a-plugin#step-2%3A-development)
*   [Research the API](https://docs.elizaos.ai/guides/create-a-plugin#research-the-api)
*   [Edit Default Plugin Template](https://docs.elizaos.ai/guides/create-a-plugin#edit-default-plugin-template)
*   [Add Configuration](https://docs.elizaos.ai/guides/create-a-plugin#add-configuration)
*   [Step 3: Testing](https://docs.elizaos.ai/guides/create-a-plugin#step-3%3A-testing)
*   [Test Plugin Functionality](https://docs.elizaos.ai/guides/create-a-plugin#test-plugin-functionality)
*   [Plugin Component Tests](https://docs.elizaos.ai/guides/create-a-plugin#plugin-component-tests)
*   [Plugin E2E Tests](https://docs.elizaos.ai/guides/create-a-plugin#plugin-e2e-tests)
*   [Step 4: Possible Next Steps](https://docs.elizaos.ai/guides/create-a-plugin#step-4%3A-possible-next-steps)
*   [Enhance Your Action](https://docs.elizaos.ai/guides/create-a-plugin#enhance-your-action)
*   [Add Plugin Components](https://docs.elizaos.ai/guides/create-a-plugin#add-plugin-components)
*   [See Also](https://docs.elizaos.ai/guides/create-a-plugin#see-also)

GUIDES

Create a Plugin
===============

Copy page

Build a generative AI plugin from scratch using progressive plugin development

Copy page

**Video Tutorial**: [**Plugin Power: Add Superpowers to Your Agents**](https://www.youtube.com/watch?v=nC6veN2Q-ps&list=PLrjBjP4nU8ehOgKAa0-XddHzE0KK0nNvS&index=4)

[?](https://docs.elizaos.ai/guides/create-a-plugin#what-we%E2%80%99ll-build)

What We?ll Build
----------------------------------------------------------------------------------------------

This guide shows how to build a [fal.ai](https://fal.ai/) plugin that lets your agent generate 6-second, 768p videos from text prompts using the MiniMax Hailuo-02 model. For architectural concepts, see [Plugin Architecture](https://docs.elizaos.ai/plugins/architecture).**You?ll learn:**
*   **Actions** (what the agent can DO)
*   **Progressive development** (start simple, organize as you grow)
*   **Local plugin testing** (character.plugins array method)
*   **Plugin testing** (component and E2E tests)

For component details and patterns, see [Plugin Components](https://docs.elizaos.ai/plugins/components) and [Plugin Patterns](https://docs.elizaos.ai/plugins/patterns).

* * *

[?](https://docs.elizaos.ai/guides/create-a-plugin#step-1:-quick-start)

Step 1: Quick Start
--------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/create-a-plugin#create-project-and-plugin)

Create Project and Plugin

Create a project with a plugin inside using CLI commands:

1

Create project

Terminal

Copy

Ask AI

```
elizaos create --type project my-eliza-project
```

Configure when prompted:
*   **Database**: PgLite (perfect for local development)
*   **Model**: OpenAI

Terminal

Copy

Ask AI

```
cd my-eliza-project
```

2

Create plugin inside project

Terminal

Copy

Ask AI

```
elizaos create --type plugin plugin-fal-ai
```

When prompted, choose **Quick Plugin** (we don?t need frontend UI)Your structure now looks like:

Copy

Ask AI

```
my-eliza-project/
??? src/character.ts       # Default Eliza character
??? plugin-fal-ai/         # ? Plugin lives alongside project
    ??? src/
    ?   ??? index.ts       # Plugin exports
    ?   ??? plugin.ts      # Main plugin (start here)
    ?   ??? __tests__/     # Plugin tests
    ??? package.json
```

3

Add plugin to character

In `my-eliza-project/src/character.ts`, add the local path to Eliza?s plugins array:

src/character.ts

Copy

Ask AI

```
export const character: Character = {
  name: 'Eliza',
  plugins: [
    '@elizaos/plugin-sql',
    '@elizaos/plugin-openai',
    '@elizaos/plugin-bootstrap',
    './plugin-fal-ai'
  ],
};
```

### [?](https://docs.elizaos.ai/guides/create-a-plugin#connect-and-test)

Connect and Test

1

Build plugin and test connection

The plugin needs to be built first to create the `dist/` folder that ElizaOS loads from:

Terminal

Copy

Ask AI

```
# Build the plugin first
cd plugin-fal-ai
bun run build

# Go back to project and start
cd ..
elizaos start
```

**Verify it?s loaded:**
*   Check the console logs for `Successfully loaded plugin 'plugin-fal-ai'`
*   Visit `http://localhost:3000` ? click your agent ? **Plugins tab**

* * *

[?](https://docs.elizaos.ai/guides/create-a-plugin#step-2:-development)

Step 2: Development
--------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/create-a-plugin#research-the-api)

Research the API

Let?s research what we want to build by exploring [fal.ai](https://fal.ai/) for a good text-to-video model. [MiniMax Hailuo-02 Text to Video](https://fal.ai/models/fal-ai/minimax/hailuo-02/standard/text-to-video) looks pretty good.
1.   **Navigate to the [JavaScript/Typescript section of the docs](https://docs.fal.ai/model-apis/clients/javascript)** to see how to call the API: 
    *   Install: `bun add @fal-ai/client`
    *   Import: `import { fal } from "@fal-ai/client"`
    *   Use: `fal.subscribe("model-endpoint", { input: {...} })`
    *   Returns: `{ data, requestId }`

Now we know exactly what to build and how to call it, so let?s start developing our plugin.
### [?](https://docs.elizaos.ai/guides/create-a-plugin#edit-default-plugin-template)

Edit Default Plugin Template

1

Add fal.ai dependency

Terminal

Copy

Ask AI

```
cd plugin-fal-ai
bun add @fal-ai/client
```

This adds the [fal.ai](https://fal.ai/) client package to your plugin dependencies.

2

Study the template structure

Open `plugin-fal-ai/src/plugin.ts` to see the sample code patterns for plugins:
*   `quickAction` - example Action (what agent can DO)
*   `quickProvider` - example Provider (gives agent CONTEXT)
*   `StarterService` - example Service (manages state/connections)
*   Plugin events, routes, models - other comprehensive patterns

3

Create your text-to-video action using plugin patterns

Copy the plugin file and rename it to create your action:

Terminal

Copy

Ask AI

```
mkdir src/actions
cp src/plugin.ts src/actions/generateVideo.ts
```

Now let?s edit the example plugin into our generateVideo action:**Add the fal.ai import (from the fal.ai docs):**

src/actions/generateVideo.ts

Copy

Ask AI

```
import {
  Action, ActionResult, IAgentRuntime, Memory, HandlerCallback, State, logger
} from '@elizaos/core';
import { fal } from '@fal-ai/client';
```

**Update the action identity for video generation:**

Copy

Ask AI

```
const quickAction: Action = { 
export const generateVideoAction: Action = { 
  name: 'QUICK_ACTION', 
  name: 'TEXT_TO_VIDEO', 
  similes: ['GREET', 'SAY_HELLO', 'HELLO_WORLD'], 
  similes: ['CREATE_VIDEO', 'MAKE_VIDEO', 'GENERATE_VIDEO', 'VIDEO_FROM_TEXT'], 
  description: 'Responds with a simple hello world message', 
  description: 'Generate a video from text using MiniMax Hailuo-02',
```

**Replace validation with API key check:**

Copy

Ask AI

```
validate: async (_runtime, _message, _state) => { 
    return true; // Always valid
  }, 
  validate: async (runtime: IAgentRuntime, message: Memory) => { 
    const falKey = runtime.getSetting('FAL_KEY'); 
    if (!falKey) { 
      logger.error('FAL_KEY not found in environment variables'); 
      return false; 
    } 
    return true; 
  },
```

**Replace hello world logic with video generation:**

Copy

Ask AI

```
handler: async (_runtime, message, _state, _options, callback) => { 
    const response = 'Hello world!'; 
    
    if (callback) { 
      await callback({ 
        text: response, 
        actions: ['QUICK_ACTION'], 
        source: message.content.source, 
      }); 
    } 
    
    return { 
      text: response, 
      success: true, 
      data: { actions: ['QUICK_ACTION'], source: message.content.source } 
    }; 
  }, 
  handler: async ( 
    runtime: IAgentRuntime, 
    message: Memory, 
    state: State | undefined, 
    options: any, 
    callback?: HandlerCallback
  ): Promise<ActionResult> => { 
    try { 
      fal.config({ credentials: runtime.getSetting('FAL_KEY') }); 
      let prompt = message.content.text.replace(/^(create video:|make video:)/i, '').trim(); 
      if (!prompt) return { success: false, text: 'I need a description' }; 
      
      const result = await fal.subscribe("fal-ai/minimax/hailuo-02/standard/text-to-video", { 
        input: { prompt, duration: "6" }, logs: true
      }); 
      
      const videoUrl = result.data.video.url; 
      if (callback) await callback({ text: `? Video ready! ${videoUrl}` }); 
      return { success: true, text: 'Video generated', data: { videoUrl, prompt } }; 
    } catch (error) { 
      return { success: false, text: `Failed: ${error.message}` }; 
    } 
  },
```

**Update examples for video conversations:**

Copy

Ask AI

```
examples: [ 
    [{ 
      name: '{{name1}}', 
      content: { text: 'Can you say hello?' } 
    }, { 
      name: '{{name2}}', 
      content: { text: 'hello world!', actions: ['QUICK_ACTION'] } 
    }] 
  ], 
  examples: [ 
    [{ name: '{{user}}', content: { text: 'Create video: dolphins jumping' } }, 
     { name: '{{agent}}', content: { text: 'Creating video!', actions: ['TEXT_TO_VIDEO'] }}] 
  ], 
};
```

4

Update index.ts to use your action

Finally, update `src/index.ts` to use our new plugin:

src/index.ts

Copy

Ask AI

```
import { Plugin } from '@elizaos/core';
import { generateVideoAction } from './actions/generateVideo'; 

export const falaiPlugin: Plugin = { 
  name: 'fal-ai', 
  description: 'Generate videos using fal.ai MiniMax Hailuo-02', 
  actions: [generateVideoAction], 
  providers: [], 
  services: [] 
}; 

export default falaiPlugin; 
export { generateVideoAction };
```

You can reference `plugin.ts` as well as other plugins from the [Plugin Registry](https://docs.elizaos.ai/plugin-registry/overview) to see other plugin component examples (providers, services, etc.) as you expand your plugin.

### [?](https://docs.elizaos.ai/guides/create-a-plugin#add-configuration)

Add Configuration

1

Get your fal.ai API key

Get an API key from [fal.ai](https://fal.ai/) and copy/paste it into your .env:

.env

Copy

Ask AI

```
PGLITE_DATA_DIR=./.eliza/.elizadb
OPENAI_API_KEY=your_openai_key_here

FAL_KEY=your_fal_key_here
```

* * *

[?](https://docs.elizaos.ai/guides/create-a-plugin#step-3:-testing)

Step 3: Testing
------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/guides/create-a-plugin#test-plugin-functionality)

Test Plugin Functionality

Verify your plugin works as expected:

1

Test the updated plugin

First rebuild your plugin to effect our changes, then start from project root:

Terminal

Copy

Ask AI

```
# Build the plugin first
cd plugin-fal-ai
bun run build

# Start from project root  
cd ..
elizaos start
```

2

Test video generation

Try your new action by chatting with Eliza in the GUI (`http://localhost:3000`):
*   `"Create video: dolphins jumping in ocean"`
*   `"Make video: cat playing piano"`
*   `"Generate video: sunset over mountains"`

You should see the video generation process and get a URL to view the result!

### [?](https://docs.elizaos.ai/guides/create-a-plugin#plugin-component-tests)

Plugin Component Tests

Plugins come default with component and E2E tests. Let?s add custom component tests:

1

Add a component test

Update `plugin-fal-ai/src/__tests__/plugin.test.ts`:

src/__tests__/plugin.test.ts

Copy

Ask AI

```
import { describe, it, expect } from 'bun:test';
import { falaiPlugin, generateVideoAction } from '../index'; 

describe('FAL AI Plugin', () => {
  it('action validates with FAL_KEY', async () => { 
    const mockRuntime = { 
      getSetting: (key: string) => key === 'FAL_KEY' ? 'test-key' : null
    }; 
    
    const isValid = await generateVideoAction.validate(mockRuntime as any, {} as any); 
    expect(isValid).toBe(true); 
  }); 
});
```

2

Run component tests

Terminal

Copy

Ask AI

```
cd plugin-fal-ai
elizaos test --type component
```

### [?](https://docs.elizaos.ai/guides/create-a-plugin#plugin-e2e-tests)

Plugin E2E Tests

Let?s also add a custom E2E test:

1

Add an E2E test

Update `src/__tests__/e2e/plugin-fal-ai.e2e.ts`:

src/__tests__/e2e/plugin-fal-ai.e2e.ts

Copy

Ask AI

```
export const FalAiTestSuite = { 
  name: 'fal-ai-video-generation', 
  tests: [{ 
    name: 'should find video action in runtime', 
    fn: async (runtime) => { 
      const action = runtime.actions.find(a => a.name === 'TEXT_TO_VIDEO'); 
      if (!action) throw new Error('TEXT_TO_VIDEO action not found'); 
    } 
  }] 
};
```

2

Run E2E tests

Terminal

Copy

Ask AI

```
cd plugin-fal-ai  
elizaos test --type e2e
```

* * *

[?](https://docs.elizaos.ai/guides/create-a-plugin#step-4:-possible-next-steps)

Step 4: Possible Next Steps
------------------------------------------------------------------------------------------------------------

Congratulations! You now have a working video generation plugin. Here are some ways you can improve it:
### [?](https://docs.elizaos.ai/guides/create-a-plugin#enhance-your-action)

Enhance Your Action

*   **Add more similes** - Handle requests like ?animate this?, ?video of?, ?show me a clip of?
*   **Better examples** - Add more conversation examples so Eliza learns different chat patterns
*   **Error handling** - Handle rate limits, invalid prompts, or API timeouts

### [?](https://docs.elizaos.ai/guides/create-a-plugin#add-plugin-components)

Add Plugin Components

*   **Providers** - Give your agent context about recent videos or video history
*   **Evaluators** - Track analytics, log successful generations, or rate video quality
*   **Services** - Add queueing for multiple video requests or caching for common prompts

The possibilities are endless!

* * *

[?](https://docs.elizaos.ai/guides/create-a-plugin#see-also)

See Also
----------------------------------------------------------------------

[Publish a Plugin ---------------- Share your plugin with the elizaOS community](https://docs.elizaos.ai/guides/publish-a-plugin)[Contribute to Core ------------------ Help improve elizaOS by contributing to the core framework](https://docs.elizaos.ai/guides/contribute-to-core)[Plugin Registry --------------- Explore existing plugins and find inspiration](https://docs.elizaos.ai/plugin-registry/overview)[CLI Reference ------------- Master all elizaOS CLI commands for plugin development](https://docs.elizaos.ai/cli-reference/overview)

Was this page helpful?

Yes No

[Deploy a Project](https://docs.elizaos.ai/guides/deploy-a-project)[Publish a Plugin](https://docs.elizaos.ai/guides/publish-a-plugin)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
