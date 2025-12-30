Title: Knowledge & RAG System - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/knowledge

Markdown Content:
Knowledge & RAG System - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/knowledge#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Knowledge

Knowledge & RAG System

[Docs](https://docs.elizaos.ai/)[REST Reference](https://docs.elizaos.ai/rest-reference/agents/create-a-new-agent)[CLI Reference](https://docs.elizaos.ai/cli-reference/overview)[Plugin Registry](https://docs.elizaos.ai/plugin-registry/overview)[Launch Resources](https://docs.elizaos.ai/launch-resources)

*   [Docs for LLMs](https://docs.elizaos.ai/llms-full.txt)

##### Getting Started

*   [Plugin System Overview](https://docs.elizaos.ai/plugin-registry/overview)
*   [Plugin Registry](https://docs.elizaos.ai/plugin-registry/registry)

##### Core Plugins

*   Bootstrap 
*   SQL 
*   Knowledge 
    *   [Knowledge & RAG System](https://docs.elizaos.ai/plugin-registry/knowledge)
    *   [Quick Start Guide](https://docs.elizaos.ai/plugin-registry/knowledge/quick-start)
    *   [Complete Developer Guide](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation)
    *   [Architecture & Flow Diagrams](https://docs.elizaos.ai/plugin-registry/knowledge/architecture-flow)
    *   [Contextual Embeddings](https://docs.elizaos.ai/plugin-registry/knowledge/contextual-embeddings)
    *   [Examples & Recipes](https://docs.elizaos.ai/plugin-registry/knowledge/examples)

##### LLM Providers

*   [Language Model Configuration](https://docs.elizaos.ai/plugin-registry/llm)
*   [OpenAI Plugin](https://docs.elizaos.ai/plugin-registry/llm/openai)
*   [Anthropic Plugin](https://docs.elizaos.ai/plugin-registry/llm/anthropic)
*   [Google GenAI Plugin](https://docs.elizaos.ai/plugin-registry/llm/google-genai)
*   [Ollama Plugin](https://docs.elizaos.ai/plugin-registry/llm/ollama)
*   [OpenRouter Plugin](https://docs.elizaos.ai/plugin-registry/llm/openrouter)

##### Platform Integrations

*   Discord 
*   Telegram 
*   Twitter 
*   Farcaster 

##### DeFi Plugins

*   EVM 
*   Solana 

On this page
*   [Key Features](https://docs.elizaos.ai/plugin-registry/knowledge#key-features)
*   [Quick Links](https://docs.elizaos.ai/plugin-registry/knowledge#quick-links)
*   [What is the Knowledge Plugin?](https://docs.elizaos.ai/plugin-registry/knowledge#what-is-the-knowledge-plugin)
*   [Core Capabilities](https://docs.elizaos.ai/plugin-registry/knowledge#core-capabilities)
*   [Document Processing](https://docs.elizaos.ai/plugin-registry/knowledge#document-processing)
*   [Retrieval & RAG](https://docs.elizaos.ai/plugin-registry/knowledge#retrieval-%26-rag)
*   [Management Interface](https://docs.elizaos.ai/plugin-registry/knowledge#management-interface)
*   [Installation](https://docs.elizaos.ai/plugin-registry/knowledge#installation)
*   [Supported File Types](https://docs.elizaos.ai/plugin-registry/knowledge#supported-file-types)
*   [Advanced Features](https://docs.elizaos.ai/plugin-registry/knowledge#advanced-features)
*   [Next Steps](https://docs.elizaos.ai/plugin-registry/knowledge#next-steps)

Knowledge

Knowledge & RAG System
======================

Copy page

The core RAG (Retrieval-Augmented Generation) system for elizaOS agents

Copy page

The Knowledge Plugin is elizaOS?s core RAG system, providing intelligent document management and retrieval capabilities. It enables agents to maintain long-term memory, answer questions from uploaded documents, and learn from conversations.
[?](https://docs.elizaos.ai/plugin-registry/knowledge#key-features)

Key Features
---------------------------------------------------------------------------------

Zero Configuration
------------------

Works out of the box with sensible defaults

Multiple Formats
----------------

Supports PDF, TXT, MD, DOCX, CSV, and more

Intelligent Processing
----------------------

Smart chunking and contextual embeddings

Cost Optimization
-----------------

90% cost reduction with caching

[?](https://docs.elizaos.ai/plugin-registry/knowledge#quick-links)

Quick Links
-------------------------------------------------------------------------------

[Quick Start ----------- Get up and running in 5 minutes](https://docs.elizaos.ai/plugins/knowledge/quick-start)[Configuration ------------- Essential settings and options](https://docs.elizaos.ai/plugins/knowledge/complete-documentation#installation)[Complete Reference ------------------ Comprehensive technical documentation](https://docs.elizaos.ai/plugins/knowledge/complete-documentation)[Examples -------- Recipes and code samples](https://docs.elizaos.ai/plugins/knowledge/examples)

[?](https://docs.elizaos.ai/plugin-registry/knowledge#what-is-the-knowledge-plugin)

What is the Knowledge Plugin?
------------------------------------------------------------------------------------------------------------------

The Knowledge Plugin transforms your elizaOS agent into an intelligent knowledge base that can:
*   **Store and retrieve documents** in multiple formats
*   **Answer questions** using semantic search
*   **Learn from conversations** automatically
*   **Process web content** via URL ingestion
*   **Manage documents** through a built-in web interface

[?](https://docs.elizaos.ai/plugin-registry/knowledge#core-capabilities)

Core Capabilities
-------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge#document-processing)

Document Processing

*   Automatic text extraction from PDFs, Word docs, and more
*   Smart chunking with configurable overlap
*   Content-based deduplication
*   Metadata preservation and enrichment

### [?](https://docs.elizaos.ai/plugin-registry/knowledge#retrieval-&-rag)

Retrieval & RAG

*   Semantic search with vector embeddings
*   Automatic context injection into conversations
*   Relevance scoring and ranking
*   Multi-modal retrieval support

### [?](https://docs.elizaos.ai/plugin-registry/knowledge#management-interface)

Management Interface

*   Web-based document browser
*   Upload, view, and delete documents
*   Search and filter capabilities
*   Real-time processing status

[?](https://docs.elizaos.ai/plugin-registry/knowledge#installation)

Installation
---------------------------------------------------------------------------------

*    elizaos 
*    bun 

Copy

Ask AI

```
elizaos plugins add @elizaos/plugin-knowledge
```

Copy

Ask AI

```
bun add @elizaos/plugin-knowledge
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge#supported-file-types)

Supported File Types
-------------------------------------------------------------------------------------------------

Documents
---------

PDF, DOCX, TXT, MD

Data
----

CSV, JSON, XML

Web
---

URLs, HTML

[?](https://docs.elizaos.ai/plugin-registry/knowledge#advanced-features)

Advanced Features
-------------------------------------------------------------------------------------------

[Architecture & Flow ------------------- Understand the internal workings](https://docs.elizaos.ai/plugins/knowledge/architecture-flow)[Contextual Embeddings --------------------- 50% better retrieval accuracy](https://docs.elizaos.ai/plugins/knowledge/contextual-embeddings)[Testing Guide ------------- Test your knowledge base](https://docs.elizaos.ai/plugins/knowledge/complete-documentation#troubleshooting)[API Reference ------------- REST endpoints and TypeScript interfaces](https://docs.elizaos.ai/plugins/knowledge/complete-documentation#api-reference)

[?](https://docs.elizaos.ai/plugin-registry/knowledge#next-steps)

Next Steps
-----------------------------------------------------------------------------

1

Follow the Quick Start

Set up your first knowledge-enabled agent in minutes

2

Configure Your Settings

Optimize for your specific use case

3

Explore Examples

Learn from practical implementations

Was this page helpful?

Yes No

[Examples](https://docs.elizaos.ai/plugin-registry/sql/examples)[Quick Start Guide](https://docs.elizaos.ai/plugin-registry/knowledge/quick-start)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
