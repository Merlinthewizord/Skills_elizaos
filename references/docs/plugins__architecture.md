Title: Architecture - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugins/architecture

Markdown Content:
Architecture - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugins/architecture#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

PLUGINS

Architecture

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
*   [Overview](https://docs.elizaos.ai/plugins/architecture#overview)
*   [What Can Plugins Do?](https://docs.elizaos.ai/plugins/architecture#what-can-plugins-do)
*   [Plugin Interface](https://docs.elizaos.ai/plugins/architecture#plugin-interface)
*   [Plugin Initialization Lifecycle](https://docs.elizaos.ai/plugins/architecture#plugin-initialization-lifecycle)
*   [1. Plugin Registration (registerPlugin method)](https://docs.elizaos.ai/plugins/architecture#1-plugin-registration-registerplugin-method)
*   [2. Component Registration Order](https://docs.elizaos.ai/plugins/architecture#2-component-registration-order)
*   [Route Definitions for HTTP Endpoints](https://docs.elizaos.ai/plugins/architecture#route-definitions-for-http-endpoints)
*   [Event System Integration](https://docs.elizaos.ai/plugins/architecture#event-system-integration)
*   [Event Types](https://docs.elizaos.ai/plugins/architecture#event-types)
*   [Plugin Event Handlers](https://docs.elizaos.ai/plugins/architecture#plugin-event-handlers)
*   [Database Adapter Plugins](https://docs.elizaos.ai/plugins/architecture#database-adapter-plugins)
*   [Plugin Priority System](https://docs.elizaos.ai/plugins/architecture#plugin-priority-system)
*   [Plugin Dependencies](https://docs.elizaos.ai/plugins/architecture#plugin-dependencies)
*   [Plugin Configuration](https://docs.elizaos.ai/plugins/architecture#plugin-configuration)
*   [1. Environment Variables](https://docs.elizaos.ai/plugins/architecture#1-environment-variables)
*   [2. Config Object](https://docs.elizaos.ai/plugins/architecture#2-config-object)
*   [3. Runtime Settings](https://docs.elizaos.ai/plugins/architecture#3-runtime-settings)
*   [Conditional Plugin Loading](https://docs.elizaos.ai/plugins/architecture#conditional-plugin-loading)
*   [Core Plugins](https://docs.elizaos.ai/plugins/architecture#core-plugins)
*   [Bootstrap Plugin](https://docs.elizaos.ai/plugins/architecture#bootstrap-plugin)
*   [SQL Plugin](https://docs.elizaos.ai/plugins/architecture#sql-plugin)
*   [Best Practices](https://docs.elizaos.ai/plugins/architecture#best-practices)
*   [See Also](https://docs.elizaos.ai/plugins/architecture#see-also)

PLUGINS

Architecture
============

Copy page

Core plugin system architecture and lifecycle in elizaOS

Copy page

[?](https://docs.elizaos.ai/plugins/architecture#overview)

Overview
--------------------------------------------------------------------

The elizaOS plugin system is a comprehensive extension mechanism that allows developers to add functionality to agents through a well-defined interface. Plugins are modular extensions that enhance AI agents with new capabilities, integrations, and behaviors.
### [?](https://docs.elizaos.ai/plugins/architecture#what-can-plugins-do)

What Can Plugins Do?

*   **Platform Integrations**: Connect to Discord, Telegram, Slack, Twitter, etc.
*   **LLM Providers**: Integrate different AI models (OpenAI, Anthropic, Google, etc.)
*   **Blockchain/DeFi**: Execute transactions, manage wallets, interact with smart contracts
*   **Data Sources**: Connect to databases, APIs, or external services
*   **Custom Actions**: Define new agent behaviors and capabilities

**Guide**: [Create a Plugin](https://docs.elizaos.ai/guides/create-a-plugin)

[?](https://docs.elizaos.ai/plugins/architecture#plugin-interface)

Plugin Interface
------------------------------------------------------------------------------------

Every plugin must implement the core `Plugin` interface, which defines the structure and capabilities of a plugin. The interface includes:
*   **Identity**: `name` and `description` to identify the plugin
*   **Initialization**: Optional `init` function for setup logic
*   **Components**: Arrays of `actions`, `providers`, `evaluators`, and `services`
*   **Configuration**: Settings and environment variables via `config`
*   **Extensions**: Optional database adapters, model handlers, routes, and event handlers
*   **Dependencies**: Other plugins this plugin requires
*   **Priority**: Loading order when multiple plugins are present

For the complete TypeScript interface definition, see [Plugin Reference](https://docs.elizaos.ai/plugins/reference#plugin-interface).
[?](https://docs.elizaos.ai/plugins/architecture#plugin-initialization-lifecycle)

Plugin Initialization Lifecycle
------------------------------------------------------------------------------------------------------------------

Based on the runtime implementation, the initialization process follows a specific order:
### [?](https://docs.elizaos.ai/plugins/architecture#1-plugin-registration-registerplugin-method)

1. Plugin Registration (`registerPlugin` method)

When a plugin is registered with the runtime:
1.   Validates plugin has a name
2.   Checks for duplicate plugins
3.   Adds to active plugins list
4.   Calls plugin?s `init()` method if present
5.   Handles configuration errors gracefully

### [?](https://docs.elizaos.ai/plugins/architecture#2-component-registration-order)

2. Component Registration Order

Components are registered in this specific sequence. For component details, see [Plugin Components](https://docs.elizaos.ai/plugins/components).

Copy

Ask AI

```
// 1. Database adapter (if provided)
if (plugin.adapter) {
  this.registerDatabaseAdapter(plugin.adapter);
}

// 2. Actions
if (plugin.actions) {
  for (const action of plugin.actions) {
    this.registerAction(action);
  }
}

// 3. Evaluators
if (plugin.evaluators) {
  for (const evaluator of plugin.evaluators) {
    this.registerEvaluator(evaluator);
  }
}

// 4. Providers
if (plugin.providers) {
  for (const provider of plugin.providers) {
    this.registerProvider(provider);
  }
}

// 5. Models
if (plugin.models) {
  for (const [modelType, handler] of Object.entries(plugin.models)) {
    this.registerModel(modelType, handler, plugin.name, plugin.priority);
  }
}

// 6. Routes
if (plugin.routes) {
  for (const route of plugin.routes) {
    this.routes.push(route);
  }
}

// 7. Events
if (plugin.events) {
  for (const [eventName, eventHandlers] of Object.entries(plugin.events)) {
    for (const eventHandler of eventHandlers) {
      this.registerEvent(eventName, eventHandler);
    }
  }
}

// 8. Services (delayed if runtime not initialized)
if (plugin.services) {
  for (const service of plugin.services) {
    if (this.isInitialized) {
      await this.registerService(service);
    } else {
      this.servicesInitQueue.add(service);
    }
  }
}
```

[?](https://docs.elizaos.ai/plugins/architecture#route-definitions-for-http-endpoints)

Route Definitions for HTTP Endpoints
----------------------------------------------------------------------------------------------------------------------------

Plugins can expose HTTP endpoints through the route system:

Copy

Ask AI

```
export type Route = {
  type: 'GET' | 'POST' | 'PUT' | 'DELETE' | 'STATIC';
  path: string;
  filePath?: string;                    // For static files
  public?: boolean;                     // Public access
  name?: string;                        // Route name
  handler?: (req: any, res: any, runtime: IAgentRuntime) => Promise<void>;
  isMultipart?: boolean;                // File uploads
};
```

Example route implementation:

Copy

Ask AI

```
routes: [
  {
    name: 'hello-world-route',
    path: '/helloworld',
    type: 'GET',
    handler: async (_req: any, res: any) => {
      res.json({ message: 'Hello World!' });
    }
  }
]
```

[?](https://docs.elizaos.ai/plugins/architecture#event-system-integration)

Event System Integration
----------------------------------------------------------------------------------------------------

Plugins can handle system events through the event system:
### [?](https://docs.elizaos.ai/plugins/architecture#event-types)

Event Types

Standard events include:
*   World events: WORLD_JOINED, WORLD_CONNECTED, WORLD_LEFT
*   Entity events: ENTITY_JOINED, ENTITY_LEFT, ENTITY_UPDATED
*   Room events: ROOM_JOINED, ROOM_LEFT
*   Message events: MESSAGE_RECEIVED, MESSAGE_SENT, MESSAGE_DELETED
*   Voice events: VOICE_MESSAGE_RECEIVED, VOICE_MESSAGE_SENT
*   Run events: RUN_STARTED, RUN_ENDED, RUN_TIMEOUT
*   Action/Evaluator events: ACTION_STARTED/COMPLETED, EVALUATOR_STARTED/COMPLETED
*   Model events: MODEL_USED

### [?](https://docs.elizaos.ai/plugins/architecture#plugin-event-handlers)

Plugin Event Handlers

Copy

Ask AI

```
export type PluginEvents = {
  [K in keyof EventPayloadMap]?: EventHandler<K>[];
} & {
  [key: string]: ((params: any) => Promise<any>)[];
};
```

[?](https://docs.elizaos.ai/plugins/architecture#database-adapter-plugins)

Database Adapter Plugins
----------------------------------------------------------------------------------------------------

Plugins can provide database adapters for custom storage backends:The IDatabaseAdapter interface is extensive, including methods for:
*   Agents, Entities, Components
*   Memories (with embeddings)
*   Rooms, Participants
*   Relationships
*   Tasks
*   Caching
*   Logs

Example database adapter plugin:

Copy

Ask AI

```
export const plugin: Plugin = {
  name: '@elizaos/plugin-sql',
  description: 'A plugin for SQL database access with dynamic schema migrations',
  priority: 0,
  schema,
  init: async (_, runtime: IAgentRuntime) => {
    const dbAdapter = createDatabaseAdapter(config, runtime.agentId);
    runtime.registerDatabaseAdapter(dbAdapter);
  }
};
```

[?](https://docs.elizaos.ai/plugins/architecture#plugin-priority-system)

Plugin Priority System
------------------------------------------------------------------------------------------------

Plugins can specify a priority to control loading order:
*   Higher priority plugins are loaded first
*   Useful for plugins that provide fundamental services
*   Model handlers use priority to determine which provider handles a model type

Copy

Ask AI

```
export const myPlugin: Plugin = {
  name: 'high-priority-plugin',
  priority: 100, // Loads before lower priority plugins
  // ...
};
```

[?](https://docs.elizaos.ai/plugins/architecture#plugin-dependencies)

Plugin Dependencies
------------------------------------------------------------------------------------------

Plugins can declare dependencies on other plugins:

Copy

Ask AI

```
export const myPlugin: Plugin = {
  name: 'my-plugin',
  dependencies: ['@elizaos/plugin-sql', '@elizaos/plugin-bootstrap'],
  testDependencies: ['@elizaos/plugin-test-utils'],
  // ...
};
```

The runtime ensures dependencies are loaded before dependent plugins.
[?](https://docs.elizaos.ai/plugins/architecture#plugin-configuration)

Plugin Configuration
--------------------------------------------------------------------------------------------

Plugins can accept configuration through multiple mechanisms:
### [?](https://docs.elizaos.ai/plugins/architecture#1-environment-variables)

1. Environment Variables

Copy

Ask AI

```
init: async (config, runtime) => {
  const apiKey = runtime.getSetting('MY_API_KEY');
  if (!apiKey) {
    throw new Error('MY_API_KEY not configured');
  }
}
```

### [?](https://docs.elizaos.ai/plugins/architecture#2-config-object)

2. Config Object

Copy

Ask AI

```
export const myPlugin: Plugin = {
  name: 'my-plugin',
  config: {
    defaultTimeout: 5000,
    retryAttempts: 3,
  },
  // ...
};
```

### [?](https://docs.elizaos.ai/plugins/architecture#3-runtime-settings)

3. Runtime Settings

Settings can be accessed through `runtime.getSetting()` which provides a consistent interface to environment variables and character settings.
[?](https://docs.elizaos.ai/plugins/architecture#conditional-plugin-loading)

Conditional Plugin Loading
--------------------------------------------------------------------------------------------------------

Plugins are often conditionally loaded based on environment variables:

Copy

Ask AI

```
const plugins = [
  // Always loaded
  '@elizaos/plugin-bootstrap',
  
  // Conditionally loaded based on API keys
  ...(process.env.ANTHROPIC_API_KEY ? ['@elizaos/plugin-anthropic'] : []),
  ...(process.env.OPENAI_API_KEY ? ['@elizaos/plugin-openai'] : []),
  
  // Platform plugins
  ...(process.env.DISCORD_API_TOKEN ? ['@elizaos/plugin-discord'] : []),
  ...(process.env.TELEGRAM_BOT_TOKEN ? ['@elizaos/plugin-telegram'] : []),
];
```

[?](https://docs.elizaos.ai/plugins/architecture#core-plugins)

Core Plugins
----------------------------------------------------------------------------

elizaOS includes two essential core plugins that provide foundational functionality:
### [?](https://docs.elizaos.ai/plugins/architecture#bootstrap-plugin)

Bootstrap Plugin

The core message handler and event system for elizaOS agents. Provides essential functionality for message processing, knowledge management, and basic agent operations. It includes:
*   13 essential actions (REPLY, SEND_MESSAGE, etc.)
*   Core providers (time, character, recent messages)
*   Task service
*   Event handlers

### [?](https://docs.elizaos.ai/plugins/architecture#sql-plugin)

SQL Plugin

Database integration and management for elizaOS. Features:
*   Automatic schema migrations
*   Multi-database support (PostgreSQL, PGLite)
*   Sophisticated plugin architecture

[?](https://docs.elizaos.ai/plugins/architecture#best-practices)

Best Practices
--------------------------------------------------------------------------------

1.   **Plugin Dependencies**: Use the `dependencies` array to specify required plugins
2.   **Conditional Loading**: Check environment variables before loading platform-specific plugins
3.   **Service Initialization**: Handle missing API tokens gracefully in service constructors
4.   **Event Handlers**: Keep event handlers focused and delegate to specialized functions
5.   **Error Handling**: Use try-catch blocks and log errors appropriately
6.   **Type Safety**: Use TypeScript types from `@elizaos/core` for all plugin components
7.   **Priority Management**: Set appropriate priorities for plugins that need to load early
8.   **Configuration**: Use `runtime.getSetting()` for consistent configuration access

[?](https://docs.elizaos.ai/plugins/architecture#see-also)

See Also
--------------------------------------------------------------------

[Plugin Components ----------------- Learn about Actions, Providers, Evaluators, and Services](https://docs.elizaos.ai/plugins/components)[Development Guide ----------------- Build your first plugin step by step](https://docs.elizaos.ai/plugins/development)[Common Patterns --------------- Learn proven plugin development patterns](https://docs.elizaos.ai/plugins/patterns)[Plugin Reference ---------------- Complete API reference for all interfaces](https://docs.elizaos.ai/plugins/reference)

Was this page helpful?

Yes No

[Runtime and Lifecycle](https://docs.elizaos.ai/agents/runtime-and-lifecycle)[Components](https://docs.elizaos.ai/plugins/components)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
