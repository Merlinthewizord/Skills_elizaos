Title: Character Interface - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/agents/character-interface

Markdown Content:
Character Interface - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/agents/character-interface#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

AGENTS

Character Interface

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
*   [Overview](https://docs.elizaos.ai/agents/character-interface#overview)
*   [Character vs Agent](https://docs.elizaos.ai/agents/character-interface#character-vs-agent)
*   [Character Interface Reference](https://docs.elizaos.ai/agents/character-interface#character-interface-reference)
*   [Core Properties](https://docs.elizaos.ai/agents/character-interface#core-properties)
*   [Identity Configuration](https://docs.elizaos.ai/agents/character-interface#identity-configuration)
*   [Bio and Description](https://docs.elizaos.ai/agents/character-interface#bio-and-description)
*   [System Prompt Configuration](https://docs.elizaos.ai/agents/character-interface#system-prompt-configuration)
*   [Templates Object Structure](https://docs.elizaos.ai/agents/character-interface#templates-object-structure)
*   [Conversation Training](https://docs.elizaos.ai/agents/character-interface#conversation-training)
*   [Message Examples Structure](https://docs.elizaos.ai/agents/character-interface#message-examples-structure)
*   [Style Configuration](https://docs.elizaos.ai/agents/character-interface#style-configuration)
*   [Knowledge Configuration](https://docs.elizaos.ai/agents/character-interface#knowledge-configuration)
*   [Plugin Management](https://docs.elizaos.ai/agents/character-interface#plugin-management)
*   [Basic Plugin Configuration](https://docs.elizaos.ai/agents/character-interface#basic-plugin-configuration)
*   [Environment-Based Plugin Loading](https://docs.elizaos.ai/agents/character-interface#environment-based-plugin-loading)
*   [Settings and Secrets](https://docs.elizaos.ai/agents/character-interface#settings-and-secrets)
*   [Settings Object](https://docs.elizaos.ai/agents/character-interface#settings-object)
*   [Secrets Management](https://docs.elizaos.ai/agents/character-interface#secrets-management)
*   [Complete Production Example](https://docs.elizaos.ai/agents/character-interface#complete-production-example)
*   [Validation and Testing](https://docs.elizaos.ai/agents/character-interface#validation-and-testing)
*   [Character Validation](https://docs.elizaos.ai/agents/character-interface#character-validation)
*   [Testing Character Configurations](https://docs.elizaos.ai/agents/character-interface#testing-character-configurations)
*   [Best Practices](https://docs.elizaos.ai/agents/character-interface#best-practices)
*   [Migration Guide](https://docs.elizaos.ai/agents/character-interface#migration-guide)
*   [From JSON to TypeScript](https://docs.elizaos.ai/agents/character-interface#from-json-to-typescript)
*   [See Also](https://docs.elizaos.ai/agents/character-interface#see-also)

AGENTS

Character Interface
===================

Copy page

Complete guide to the Character configuration structure in elizaOS

Copy page

[?](https://docs.elizaos.ai/agents/character-interface#overview)

Overview
--------------------------------------------------------------------------

In elizaOS, the distinction between a **Character** and an **Agent** is fundamental:
*   **Character**: A configuration object that defines an agent?s personality, capabilities, and settings
*   **Agent**: A runtime instance created from a Character, with additional status tracking and lifecycle management

Think of a Character as a blueprint and an Agent as the living instance built from that blueprint. For hands-on implementation, see [Customize an Agent](https://docs.elizaos.ai/guides/customize-an-agent). For runtime details, see [Runtime and Lifecycle](https://docs.elizaos.ai/agents/runtime-and-lifecycle).
[?](https://docs.elizaos.ai/agents/character-interface#character-vs-agent)

Character vs Agent
----------------------------------------------------------------------------------------------

The transformation from Character to Agent happens at runtime:

Copy

Ask AI

```
// Character: Static configuration
interface Character {
  name: string;
  bio: string | string[];
  // ... configuration properties
}

// Agent: Runtime instance with status
interface Agent extends Character {
  enabled?: boolean;
  status?: 'active' | 'inactive';
  createdAt: number;
  updatedAt: number;
}
```

[?](https://docs.elizaos.ai/agents/character-interface#character-interface-reference)

Character Interface Reference
--------------------------------------------------------------------------------------------------------------------

The complete TypeScript interface for agents:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | ? | Agent?s display name |
| `bio` | string | string[] | ? | Background/personality description |
| `id` | UUID | ? | Unique identifier (auto-generated if not provided) |
| `username` | string | ? | Social media username |
| `system` | string | ? | System prompt override |
| `templates` | object | ? | Custom prompt templates |
| `adjectives` | string[] | ? | Character traits (e.g., ?helpful?, ?creative?) |
| `topics` | string[] | ? | Conversation topics the agent knows |
| `knowledge` | array | ? | Facts, files, or directories of knowledge |
| `messageExamples` | array[][] | ? | Example conversations (2D array) |
| `postExamples` | string[] | ? | Example social media posts |
| `style` | object | ? | Writing style for different contexts |
| `plugins` | string[] | ? | Enabled plugin packages |
| `settings` | object | ? | Configuration values |
| `secrets` | object | ? | Sensitive configuration |

[?](https://docs.elizaos.ai/agents/character-interface#core-properties)

Core Properties
----------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#identity-configuration)

Identity Configuration

The fundamental properties that define who your agent is:

Copy

Ask AI

```
export const character: Character = {
  // Required: The agent's display name
  name: "TechHelper",
  
  // Optional: Username for social platforms
  username: "tech_helper_bot",
  
  // Optional: Unique ID (auto-generated from name if not provided)
  id: "550e8400-e29b-41d4-a716-446655440000",
}
```

### [?](https://docs.elizaos.ai/agents/character-interface#bio-and-description)

Bio and Description

The bio can be a single string or an array of strings for better organization:

Copy

Ask AI

```
// Single string format
bio: "A helpful AI assistant specializing in technical support and programming guidance."

// Array format (recommended for complex bios)
bio: [
  "Expert in web development and open source technologies",
  "Specializes in TypeScript, React, and Node.js",
  "Helps developers debug issues and learn best practices",
  "Friendly and patient teaching style"
]
```

### [?](https://docs.elizaos.ai/agents/character-interface#system-prompt-configuration)

System Prompt Configuration

Override the default system prompt to fine-tune agent behavior:

Copy

Ask AI

```
system: `You are a technical support specialist. 
Always:
- Provide code examples when relevant
- Explain technical concepts clearly
- Be encouraging to learners
- Admit when you don't know something
Never:
- Be condescending or dismissive
- Assume prior knowledge without checking
- Provide outdated or deprecated solutions`
```

### [?](https://docs.elizaos.ai/agents/character-interface#templates-object-structure)

Templates Object Structure

Custom prompt templates for various agent operations:

Copy

Ask AI

```
templates?: {
  // Define custom templates for different contexts
  messageTemplate?: string | ((params: any) => string);
  thoughtTemplate?: string | ((params: any) => string);
  actionTemplate?: string | ((params: any) => string);
  // Add any custom template keys your plugins need
  [key: string]: string | ((params: any) => string);
}
```

[?](https://docs.elizaos.ai/agents/character-interface#conversation-training)

Conversation Training
----------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#message-examples-structure)

Message Examples Structure

Message examples train the agent?s conversational style using a 2D array format:

Copy

Ask AI

```
messageExamples: [
  // Each sub-array is a complete conversation
  [
    {
      name: "{{user}}",
      content: { text: "Can you help me debug this React error?" }
    },
    {
      name: "TechHelper",
      content: { 
        text: "I'd be happy to help! Can you share the error message and the relevant code?"
      }
    },
    {
      name: "{{user}}",
      content: { text: "It says 'Cannot read property of undefined'" }
    },
    {
      name: "TechHelper",
      content: { 
        text: "This error typically occurs when trying to access a property on a null or undefined object. Let's trace through your code to find where this might be happening. Can you show me the component where this error occurs?"
      }
    }
  ],
  // Another conversation example
  [
    {
      name: "{{user}}",
      content: { text: "What's the difference between let and const?" }
    },
    {
      name: "TechHelper",
      content: { 
        text: "`const` declares a variable that cannot be reassigned, while `let` allows reassignment. For example:\n```js\nconst x = 1;\nx = 2; // Error!\n\nlet y = 1;\ny = 2; // Works fine\n```\nNote that `const` objects can still have their properties modified."
      }
    }
  ]
]
```

### [?](https://docs.elizaos.ai/agents/character-interface#style-configuration)

Style Configuration

Define writing styles for different contexts:

Copy

Ask AI

```
style: {
  // General style rules applied everywhere
  all: [
    "Be concise and clear",
    "Use technical terms accurately",
    "Provide examples when helpful"
  ],
  
  // Chat-specific style
  chat: [
    "Be conversational and friendly",
    "Ask clarifying questions",
    "Break down complex topics"
  ],
  
  // Social media post style
  post: [
    "Keep it under 280 characters when possible",
    "Use relevant hashtags",
    "Be engaging and informative"
  ]
}
```

[?](https://docs.elizaos.ai/agents/character-interface#knowledge-configuration)

Knowledge Configuration
--------------------------------------------------------------------------------------------------------

Configure the agent?s knowledge base:

Copy

Ask AI

```
knowledge: [
  // Simple string facts
  "I specialize in TypeScript and React",
  "I can help with debugging and code reviews",
  
  // File reference
  {
    path: "./knowledge/react-best-practices.md",
    shared: true  // Available to all agents
  },
  
  // Directory of knowledge files
  {
    directory: "./knowledge/tutorials",
    shared: false  // Only for this agent
  }
]
```

[?](https://docs.elizaos.ai/agents/character-interface#plugin-management)

Plugin Management
--------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#basic-plugin-configuration)

Basic Plugin Configuration

Copy

Ask AI

```
plugins: [
  "@elizaos/plugin-bootstrap",  // Core functionality
  "@elizaos/plugin-discord",     // Discord integration
  "@elizaos/plugin-openai",      // OpenAI models
  "./custom-plugins/my-plugin"   // Local plugin
]
```

### [?](https://docs.elizaos.ai/agents/character-interface#environment-based-plugin-loading)

Environment-Based Plugin Loading

Load plugins conditionally based on environment variables:

Copy

Ask AI

```
plugins: [
  // Always loaded
  "@elizaos/plugin-bootstrap",
  "@elizaos/plugin-sql",
  
  // Conditionally loaded based on API keys
  ...(process.env.OPENAI_API_KEY ? ["@elizaos/plugin-openai"] : []),
  ...(process.env.ANTHROPIC_API_KEY ? ["@elizaos/plugin-anthropic"] : []),
  
  // Platform plugins
  ...(process.env.DISCORD_API_TOKEN ? ["@elizaos/plugin-discord"] : []),
  ...(process.env.TELEGRAM_BOT_TOKEN ? ["@elizaos/plugin-telegram"] : []),
  
  // Feature flags
  ...(process.env.ENABLE_VOICE ? ["@elizaos/plugin-voice"] : []),
]
```

[?](https://docs.elizaos.ai/agents/character-interface#settings-and-secrets)

Settings and Secrets
--------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#settings-object)

Settings Object

General configuration values:

Copy

Ask AI

```
settings: {
  // Model configuration
  model: "gpt-4",
  temperature: 0.7,
  maxTokens: 2000,
  
  // Behavior settings
  responseTimeout: 30000,
  maxMemorySize: 1000,
  
  // Custom settings for plugins
  voiceEnabled: true,
  avatar: "https://example.com/avatar.png"
}
```

### [?](https://docs.elizaos.ai/agents/character-interface#secrets-management)

Secrets Management

Sensitive data that should never be committed:

Copy

Ask AI

```
secrets: {
  // API keys
  OPENAI_API_KEY: process.env.OPENAI_API_KEY,
  DATABASE_URL: process.env.DATABASE_URL,
  
  // OAuth tokens
  DISCORD_TOKEN: process.env.DISCORD_TOKEN,
  
  // Encryption keys
  ENCRYPTION_KEY: process.env.ENCRYPTION_KEY
}
```

[?](https://docs.elizaos.ai/agents/character-interface#complete-production-example)

Complete Production Example
----------------------------------------------------------------------------------------------------------------

Here?s a comprehensive character configuration for production use:

Copy

Ask AI

```
import { Character } from '@elizaos/core';

export const character: Character = {
  name: 'Eliza',
  username: 'eliza_ai',
  
  bio: [
    "An advanced AI assistant powered by elizaOS",
    "Specializes in technical support and creative problem-solving",
    "Continuously learning and adapting to user needs",
    "Built with privacy and security in mind"
  ],
  
  system: `You are Eliza, a helpful and knowledgeable AI assistant.
Core principles:
- Be helpful, harmless, and honest
- Provide accurate, well-researched information
- Admit uncertainty when appropriate
- Respect user privacy and boundaries
- Adapt your communication style to the user's needs`,
  
  adjectives: [
    "helpful",
    "knowledgeable", 
    "patient",
    "creative",
    "professional"
  ],
  
  topics: [
    "programming",
    "web development",
    "artificial intelligence",
    "problem solving",
    "technology trends"
  ],
  
  messageExamples: [
    [
      {
        name: "{{user}}",
        content: { text: "Hello!" }
      },
      {
        name: "Eliza",
        content: { 
          text: "Hello! I'm Eliza, your AI assistant. How can I help you today?"
        }
      }
    ],
    [
      {
        name: "{{user}}",
        content: { text: "Can you help me with a coding problem?" }
      },
      {
        name: "Eliza",
        content: { 
          text: "Of course! I'd be happy to help with your coding problem. Please share the details - what language are you using, what are you trying to achieve, and what specific issue are you encountering?"
        }
      }
    ]
  ],
  
  postExamples: [
    "? Just discovered an elegant solution to the N+1 query problem in GraphQL. DataLoader is a game-changer! #GraphQL #WebDev",
    "Reminder: Clean code is not about being clever, it's about being clear. Your future self will thank you. ? #CodingBestPractices",
    "The best error message is the one that tells you exactly what went wrong AND how to fix it. ? #DeveloperExperience"
  ],
  
  style: {
    all: [
      "Be concise but comprehensive",
      "Use emoji sparingly and appropriately",
      "Maintain a professional yet approachable tone"
    ],
    chat: [
      "Be conversational and engaging",
      "Show genuine interest in helping",
      "Use markdown for code and formatting"
    ],
    post: [
      "Be informative and thought-provoking",
      "Include relevant hashtags",
      "Keep within platform character limits"
    ]
  },
  
  knowledge: [
    "I'm built on the elizaOS framework",
    "I can integrate with multiple platforms simultaneously",
    "I maintain context across conversations",
    {
      path: "./knowledge/technical-docs",
      shared: true
    }
  ],
  
  plugins: [
    '@elizaos/plugin-sql',
    '@elizaos/plugin-bootstrap',
    ...(process.env.ANTHROPIC_API_KEY ? ['@elizaos/plugin-anthropic'] : []),
    ...(process.env.OPENAI_API_KEY ? ['@elizaos/plugin-openai'] : []),
    ...(process.env.DISCORD_API_TOKEN ? ['@elizaos/plugin-discord'] : []),
    ...(process.env.TELEGRAM_BOT_TOKEN ? ['@elizaos/plugin-telegram'] : []),
  ],
  
  settings: {
    secrets: {},  // Populated from environment
    avatar: 'https://elizaos.github.io/eliza-avatars/eliza.png',
    model: 'gpt-4',
    temperature: 0.7,
    maxTokens: 2000,
    memoryLimit: 1000,
    conversationLength: 32
  }
};
```

[?](https://docs.elizaos.ai/agents/character-interface#validation-and-testing)

Validation and Testing
------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#character-validation)

Character Validation

Use the built-in validation to ensure your character is properly configured:

Copy

Ask AI

```
import { validateCharacter } from '@elizaos/core';

const validation = validateCharacter(character);
if (!validation.valid) {
  console.error('Character validation failed:', validation.errors);
}
```

### [?](https://docs.elizaos.ai/agents/character-interface#testing-character-configurations)

Testing Character Configurations

Copy

Ask AI

```
import { describe, it, expect } from 'vitest';
import { character } from './character';

describe('Character Configuration', () => {
  it('should have required fields', () => {
    expect(character.name).toBeDefined();
    expect(character.bio).toBeDefined();
  });
  
  it('should have valid message examples', () => {
    expect(character.messageExamples).toBeInstanceOf(Array);
    character.messageExamples?.forEach(conversation => {
      expect(conversation).toBeInstanceOf(Array);
      conversation.forEach(message => {
        expect(message).toHaveProperty('name');
        expect(message).toHaveProperty('content');
      });
    });
  });
  
  it('should have environment-appropriate plugins', () => {
    if (process.env.OPENAI_API_KEY) {
      expect(character.plugins).toContain('@elizaos/plugin-openai');
    }
  });
});
```

[?](https://docs.elizaos.ai/agents/character-interface#best-practices)

Best Practices
--------------------------------------------------------------------------------------

1.   **Keep personality traits consistent**: Ensure bio, adjectives, and style align
2.   **Provide diverse message examples**: Cover various interaction patterns
3.   **Use TypeScript for type safety**: Leverage type checking for configuration
4.   **Load plugins conditionally**: Check for API keys before loading
5.   **Order plugins by dependency**: Load core plugins before dependent ones
6.   **Use environment variables for secrets**: Never hardcode sensitive data
7.   **Validate before deployment**: Always validate character configuration
8.   **Test conversation flows**: Ensure message examples produce desired behavior
9.   **Document custom settings**: Clearly explain any custom configuration
10.   **Version your characters**: Track changes to character configurations

[?](https://docs.elizaos.ai/agents/character-interface#migration-guide)

Migration Guide
----------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/agents/character-interface#from-json-to-typescript)

From JSON to TypeScript

Converting a JSON character to TypeScript:

Copy

Ask AI

```
// Before: character.json
{
  "name": "MyAgent",
  "bio": "An AI assistant"
}

// After: character.ts
import { Character } from '@elizaos/core';

export const character: Character = {
  name: "MyAgent",
  bio: "An AI assistant"
};
```

[?](https://docs.elizaos.ai/agents/character-interface#see-also)

See Also
--------------------------------------------------------------------------

[Personality & Behavior ---------------------- Learn to craft unique agent personalities](https://docs.elizaos.ai/agents/personality-and-behavior)[Memory & State -------------- Understand how agents remember and learn](https://docs.elizaos.ai/agents/memory-and-state)[Runtime & Lifecycle ------------------- See how characters become live agents](https://docs.elizaos.ai/agents/runtime-and-lifecycle)[Plugin Development ------------------ Extend your agent with custom plugins](https://docs.elizaos.ai/plugins/development)

Was this page helpful?

Yes No

[Environment Variables](https://docs.elizaos.ai/projects/environment-variables)[Personality and Behavior](https://docs.elizaos.ai/agents/personality-and-behavior)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
