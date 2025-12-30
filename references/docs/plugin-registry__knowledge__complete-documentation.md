Title: Complete Developer Guide - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation

Markdown Content:
Complete Developer Guide - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Knowledge

Complete Developer Guide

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
*   [Key Features](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#key-features)
*   [Architecture Overview](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#architecture-overview)
*   [Core Components](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#core-components)
*   [Knowledge Service](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#knowledge-service)
*   [Document Processing](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-processing)
*   [Actions](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#actions)
*   [PROCESS_KNOWLEDGE](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#process-knowledge)
*   [SEARCH_KNOWLEDGE](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#search-knowledge)
*   [Knowledge Provider](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#knowledge-provider)
*   [Document Processing Pipeline](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-processing-pipeline)
*   [1. Document Ingestion](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#1-document-ingestion)
*   [2. Text Extraction](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#2-text-extraction)
*   [3. Content-Based Deduplication](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#3-content-based-deduplication)
*   [4. Intelligent Chunking](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#4-intelligent-chunking)
*   [5. Contextual Enrichment](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#5-contextual-enrichment)
*   [6. Embedding Generation](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#6-embedding-generation)
*   [7. Storage](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#7-storage)
*   [Retrieval & RAG](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#retrieval-%26-rag)
*   [Semantic Search](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#semantic-search)
*   [API Reference](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#api-reference)
*   [REST Endpoints](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rest-endpoints)
*   [Upload Documents](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#upload-documents)
*   [List Documents](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#list-documents)
*   [Delete Document](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#delete-document)
*   [Search Knowledge](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#search-knowledge-2)
*   [TypeScript Interfaces](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#typescript-interfaces)
*   [Advanced Features](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#advanced-features)
*   [Contextual Embeddings](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#contextual-embeddings)
*   [Document Caching](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-caching)
*   [Custom Document Processors](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#custom-document-processors)
*   [Performance Optimization](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#performance-optimization)
*   [Rate Limiting](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rate-limiting)
*   [Batch Processing](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#batch-processing)
*   [Memory Management](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#memory-management)
*   [Integration Patterns](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#integration-patterns)
*   [Basic Integration](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#basic-integration)
*   [Configuration Options](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#configuration-options)
*   [Using the Service](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#using-the-service)
*   [Best Practices](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#best-practices)
*   [Troubleshooting](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#troubleshooting)
*   [Common Issues](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#common-issues)
*   [Documents Not Loading](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#documents-not-loading)
*   [Poor Retrieval Quality](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#poor-retrieval-quality)
*   [Rate Limiting Errors](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rate-limiting-errors)
*   [Debug Logging](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#debug-logging)
*   [Summary](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#summary)

Knowledge

Complete Developer Guide
========================

Copy page

Comprehensive technical reference for the Knowledge plugin

Copy page

The `@elizaos/plugin-knowledge` package provides Retrieval Augmented Generation (RAG) capabilities for elizaOS agents. It enables agents to store, search, and automatically use knowledge from uploaded documents and text.
[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#key-features)

Key Features
--------------------------------------------------------------------------------------------------------

*   **Multi-format Support**: Process PDFs, Word docs, text files, and more
*   **Smart Deduplication**: Content-based IDs prevent duplicate entries
*   **Automatic RAG**: Knowledge is automatically injected into relevant conversations
*   **Character Knowledge**: Load knowledge from character definitions
*   **REST API**: Manage documents via HTTP endpoints
*   **Conversation Tracking**: Track which knowledge was used in responses

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#architecture-overview)

Architecture Overview
--------------------------------------------------------------------------------------------------------------------------

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#core-components)

Core Components
--------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#knowledge-service)

Knowledge Service

The main service class that handles all knowledge operations:

Copy

Ask AI

```
class KnowledgeService extends Service {
  static readonly serviceType = 'knowledge';
  private knowledgeConfig: KnowledgeConfig;
  private knowledgeProcessingSemaphore: Semaphore;

  constructor(runtime: IAgentRuntime, config?: Partial<KnowledgeConfig>) {
    super(runtime);
    this.knowledgeProcessingSemaphore = new Semaphore(10);

    // Configuration with environment variable support
    this.knowledgeConfig = {
      CTX_KNOWLEDGE_ENABLED: parseBooleanEnv(config?.CTX_KNOWLEDGE_ENABLED),
      LOAD_DOCS_ON_STARTUP: loadDocsOnStartup,
      MAX_INPUT_TOKENS: config?.MAX_INPUT_TOKENS,
      MAX_OUTPUT_TOKENS: config?.MAX_OUTPUT_TOKENS,
      EMBEDDING_PROVIDER: config?.EMBEDDING_PROVIDER,
      TEXT_PROVIDER: config?.TEXT_PROVIDER,
      TEXT_EMBEDDING_MODEL: config?.TEXT_EMBEDDING_MODEL,
    };

    // Auto-load documents on startup if enabled
    if (this.knowledgeConfig.LOAD_DOCS_ON_STARTUP) {
      this.loadInitialDocuments();
    }
  }

  // Main public method for adding knowledge
  async addKnowledge(options: AddKnowledgeOptions): Promise<{
    clientDocumentId: string;
    storedDocumentMemoryId: UUID;
    fragmentCount: number;
  }> {
    // Generate content-based ID for deduplication
    const contentBasedId = generateContentBasedId(options.content, agentId, {
      includeFilename: options.originalFilename,
      contentType: options.contentType,
      maxChars: 2000,
    });

    // Check for duplicates
    const existingDocument = await this.runtime.getMemoryById(contentBasedId);
    if (existingDocument) {
      // Return existing document info
      return { clientDocumentId: contentBasedId, ... };
    }

    // Process new document
    return this.processDocument({ ...options, clientDocumentId: contentBasedId });
  }

  // Semantic search for knowledge
  async getKnowledge(
    message: Memory,
    scope?: { roomId?: UUID; worldId?: UUID; entityId?: UUID }
  ): Promise<KnowledgeItem[]> {
    const embedding = await this.runtime.useModel(ModelType.TEXT_EMBEDDING, {
      text: message.content.text,
    });

    const fragments = await this.runtime.searchMemories({
      tableName: 'knowledge',
      embedding,
      query: message.content.text,
      ...scope,
      count: 20,
      match_threshold: 0.1,
    });

    return fragments.map(fragment => ({
      id: fragment.id,
      content: fragment.content,
      similarity: fragment.similarity,
      metadata: fragment.metadata,
    }));
  }

  // RAG metadata enrichment for conversation tracking
  async enrichConversationMemoryWithRAG(
    memoryId: UUID,
    ragMetadata: {
      retrievedFragments: Array<{
        fragmentId: UUID;
        documentTitle: string;
        similarityScore?: number;
        contentPreview: string;
      }>;
      queryText: string;
      totalFragments: number;
      retrievalTimestamp: number;
    }
  ): Promise<void> {
    // Enriches conversation memories with RAG usage data
  }
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-processing)

Document Processing

The service handles different file types with sophisticated processing logic:

Copy

Ask AI

```
private async processDocument(options: AddKnowledgeOptions): Promise<{
  clientDocumentId: string;
  storedDocumentMemoryId: UUID;
  fragmentCount: number;
}> {
  let fileBuffer: Buffer | null = null;
  let extractedText: string;
  let documentContentToStore: string;
  const isPdfFile = contentType === 'application/pdf';

  if (isPdfFile) {
    // PDFs: Store original base64, extract text for fragments
    fileBuffer = Buffer.from(content, 'base64');
    extractedText = await extractTextFromDocument(fileBuffer, contentType, originalFilename);
    documentContentToStore = content; // Keep base64 for PDFs
  } else if (isBinaryContentType(contentType, originalFilename)) {
    // Other binary files: Extract and store as plain text
    fileBuffer = Buffer.from(content, 'base64');
    extractedText = await extractTextFromDocument(fileBuffer, contentType, originalFilename);
    documentContentToStore = extractedText; // Store extracted text
  } else {
    // Text files: Handle both base64 and plain text input
    if (looksLikeBase64(content)) {
      // Decode base64 text files
      const decodedBuffer = Buffer.from(content, 'base64');
      extractedText = decodedBuffer.toString('utf8');
      documentContentToStore = extractedText;
    } else {
      // Already plain text
      extractedText = content;
      documentContentToStore = content;
    }
  }

  // Create document memory with content-based ID
  const documentMemory = createDocumentMemory({
    text: documentContentToStore,
    agentId,
    clientDocumentId,
    originalFilename,
    contentType,
    worldId,
    fileSize: fileBuffer ? fileBuffer.length : extractedText.length,
    documentId: clientDocumentId,
    customMetadata: metadata,
  });

  // Store document and process fragments
  await this.runtime.createMemory(documentMemory, 'documents');
  
  const fragmentCount = await processFragmentsSynchronously({
    runtime: this.runtime,
    documentId: clientDocumentId,
    fullDocumentText: extractedText,
    agentId,
    contentType,
    roomId: roomId || agentId,
    entityId: entityId || agentId,
    worldId: worldId || agentId,
    documentTitle: originalFilename,
  });

  return { clientDocumentId, storedDocumentMemoryId, fragmentCount };
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#actions)

Actions

The plugin provides two main actions:
#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#process-knowledge)

PROCESS_KNOWLEDGE

Adds knowledge from files or text content:
*   Supports file paths: `/path/to/document.pdf`
*   Direct text: ?Add this to your knowledge: ??
*   File types: PDF, DOCX, TXT, MD, CSV, etc.
*   Automatically splits content into searchable fragments

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#search-knowledge)

SEARCH_KNOWLEDGE

Explicitly searches the knowledge base:
*   Triggered by: ?Search your knowledge for??
*   Returns top 3 most relevant results
*   Displays formatted text snippets

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#knowledge-provider)

Knowledge Provider

Automatically injects relevant knowledge into agent responses:
*   **Dynamic**: Runs on every message to find relevant context
*   **Top 5 Results**: Retrieves up to 5 most relevant knowledge fragments
*   **RAG Tracking**: Enriches conversation memories with knowledge usage metadata
*   **Token Limit**: Caps knowledge at ~4000 tokens to prevent context overflow

The provider automatically:
1.   Searches for relevant knowledge based on the user?s message
2.   Formats it with a ?# Knowledge? header
3.   Tracks which knowledge was used in the response
4.   Enriches the conversation memory with RAG metadata

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-processing-pipeline)

Document Processing Pipeline
----------------------------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#1-document-ingestion)

1. Document Ingestion

Knowledge can be added through multiple channels:

Copy

Ask AI

```
// File upload (API endpoint sends base64-encoded content)
const result = await knowledgeService.addKnowledge({
  content: base64EncodedContent, // Base64 for binary files, can be plain text
  originalFilename: 'document.pdf',
  contentType: 'application/pdf',
  agentId: agentId, // Optional, defaults to runtime.agentId
  metadata: {
    tags: ['documentation', 'manual']
  }
});

// Direct text addition (internal use)
await knowledgeService._internalAddKnowledge({
  id: generateContentBasedId(content, agentId),
  content: { text: "Important information..." },
  metadata: {
    type: MemoryType.DOCUMENT,
    source: 'direct'
  }
});

// Character knowledge (loaded automatically from character definition)
await knowledgeService.processCharacterKnowledge([
  "Path: knowledge/facts.md\nKey facts about the product...",
  "Another piece of character knowledge..."
]);
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#2-text-extraction)

2. Text Extraction

Supports multiple file formats:

Copy

Ask AI

```
const supportedFormats = {
  'application/pdf': extractPDF,
  'application/vnd.openxmlformats-officedocument.wordprocessingml.document': extractDOCX,
  'text/plain': (buffer) => buffer.toString('utf-8'),
  'text/markdown': (buffer) => buffer.toString('utf-8'),
  'application/json': (buffer) => JSON.stringify(JSON.parse(buffer.toString('utf-8')), null, 2)
};
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#3-content-based-deduplication)

3. Content-Based Deduplication

Uses deterministic IDs to prevent duplicates:

Copy

Ask AI

```
// Generate content-based ID combining:
// - Content (first 2KB)
// - Agent ID
// - Filename (if available)
// - Content type
const contentBasedId = generateContentBasedId(content, agentId, {
  includeFilename: options.originalFilename,
  contentType: options.contentType,
  maxChars: 2000
});

// Check if document already exists
const existingDocument = await this.runtime.getMemoryById(contentBasedId);
if (existingDocument) {
  // Return existing document info instead of creating duplicate
  return { clientDocumentId: contentBasedId, ... };
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#4-intelligent-chunking)

4. Intelligent Chunking

Content-aware text splitting:

Copy

Ask AI

```
const defaultChunkOptions = {
  chunkSize: 500,      // tokens
  overlapSize: 100,    // tokens
  separators: ['\n\n', '\n', '. ', ' '],
  keepSeparator: true
};

function chunkText(text: string, options: ChunkOptions): string[] {
  const chunks: string[] = [];
  let currentChunk = '';
  
  // Smart chunking logic that respects:
  // - Token limits
  // - Sentence boundaries
  // - Paragraph structure
  // - Code blocks
  
  return chunks;
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#5-contextual-enrichment)

5. Contextual Enrichment

Optional feature for better retrieval:

Copy

Ask AI

```
// When CTX_KNOWLEDGE_ENABLED=true
async function enrichChunk(chunk: string, document: string): Promise<string> {
  const context = await generateContext(chunk, document);
  return `${context}\n\n${chunk}`;
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#6-embedding-generation)

6. Embedding Generation

Create vector embeddings:

Copy

Ask AI

```
async function generateEmbeddings(chunks: string[]): Promise<number[][]> {
  const embeddings = await embedder.embedMany(chunks);
  return embeddings;
}

// Batch processing with rate limiting
const batchSize = 10;
for (let i = 0; i < chunks.length; i += batchSize) {
  const batch = chunks.slice(i, i + batchSize);
  const embeddings = await generateEmbeddings(batch);
  await storeEmbeddings(embeddings);
  
  // Rate limiting
  await sleep(1000);
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#7-storage)

7. Storage

Documents and embeddings are stored separately:

Copy

Ask AI

```
// Document storage
{
  id: "doc_123",
  content: "Full document text",
  metadata: {
    source: "upload",
    filename: "report.pdf",
    createdAt: "2024-01-20T10:00:00Z",
    hash: "sha256_hash"
  }
}

// Vector storage
{
  id: "vec_456",
  documentId: "doc_123",
  chunkIndex: 0,
  embedding: [0.123, -0.456, ...],
  content: "Chunk text",
  metadata: {
    position: { start: 0, end: 500 }
  }
}
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#retrieval-&-rag)

Retrieval & RAG
--------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#semantic-search)

Semantic Search

Find relevant knowledge using vector similarity:

Copy

Ask AI

```
async function searchKnowledge(query: string, limit: number = 10): Promise<KnowledgeItem[]> {
  // Generate query embedding
  const queryEmbedding = await embedder.embed(query);
  
  // Search vector store
  const results = await vectorStore.searchMemories({
    tableName: "knowledge_embeddings",
    agentId: runtime.agentId,
    embedding: queryEmbedding,
    match_threshold: 0.7,
    match_count: limit,
    unique: true
  });
  
  // Enrich with document metadata
  return results.map(result => ({
    id: result.id,
    content: result.content.text,
    score: result.similarity,
    metadata: result.metadata
  }));
}
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#api-reference)

API Reference
----------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rest-endpoints)

REST Endpoints

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#upload-documents)

Upload Documents

Copy

Ask AI

```
POST /knowledge/upload
Content-Type: multipart/form-data

{
  "file": <binary>,
  "metadata": {
    "tags": ["product", "documentation"]
  }
}

Response: {
  "id": "doc_123",
  "status": "processing",
  "message": "Document uploaded successfully"
}
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#list-documents)

List Documents

Copy

Ask AI

```
GET /knowledge/documents?page=1&limit=20

Response: {
  "documents": [
    {
      "id": "doc_123",
      "filename": "product-guide.pdf",
      "size": 1024000,
      "createdAt": "2024-01-20T10:00:00Z",
      "chunkCount": 15
    }
  ],
  "total": 45,
  "page": 1,
  "pages": 3
}
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#delete-document)

Delete Document

Copy

Ask AI

```
DELETE /knowledge/documents/doc_123

Response: {
  "success": true,
  "message": "Document and associated embeddings deleted"
}
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#search-knowledge-2)

Search Knowledge

Copy

Ask AI

```
GET /knowledge/search?q=pricing&limit=5

Response: {
  "results": [
    {
      "id": "chunk_456",
      "content": "Our pricing starts at $99/month...",
      "score": 0.92,
      "metadata": {
        "source": "pricing.pdf",
        "page": 3
      }
    }
  ]
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#typescript-interfaces)

TypeScript Interfaces

Copy

Ask AI

```
interface AddKnowledgeOptions {
  agentId?: UUID; // Optional, defaults to runtime.agentId
  worldId: UUID;
  roomId: UUID;
  entityId: UUID;
  clientDocumentId: UUID;
  contentType: string; // MIME type
  originalFilename: string;
  content: string; // Base64 for binary, plain text for text files
  metadata?: Record<string, unknown>;
}

interface KnowledgeConfig {
  CTX_KNOWLEDGE_ENABLED: boolean;
  LOAD_DOCS_ON_STARTUP: boolean;
  MAX_INPUT_TOKENS?: string | number;
  MAX_OUTPUT_TOKENS?: string | number;
  EMBEDDING_PROVIDER?: string;
  TEXT_PROVIDER?: string;
  TEXT_EMBEDDING_MODEL?: string;
}

interface TextGenerationOptions {
  provider?: 'anthropic' | 'openai' | 'openrouter' | 'google';
  modelName?: string;
  maxTokens?: number;
  cacheDocument?: string; // For OpenRouter caching
  cacheOptions?: { type: 'ephemeral' };
  autoCacheContextualRetrieval?: boolean;
}
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#advanced-features)

Advanced Features
------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#contextual-embeddings)

Contextual Embeddings

Enable for 50% better retrieval accuracy:

Copy

Ask AI

```
CTX_KNOWLEDGE_ENABLED=true
```

This feature:
*   Adds document context to each chunk
*   Improves semantic understanding
*   Reduces false positives
*   Enables better cross-reference retrieval

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#document-caching)

Document Caching

With OpenRouter, enable caching for 90% cost reduction:

Copy

Ask AI

```
const config = {
  provider: 'openrouter',
  enableCache: true,
  cacheExpiry: 86400 // 24 hours
};
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#custom-document-processors)

Custom Document Processors

Extend for special formats:

Copy

Ask AI

```
class CustomProcessor extends DocumentProcessor {
  async extractCustomFormat(buffer: Buffer): Promise<string> {
    // Custom extraction logic
    return extractedText;
  }
  
  registerProcessor() {
    this.processors.set('application/custom', this.extractCustomFormat);
  }
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#performance-optimization)

Performance Optimization

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rate-limiting)

Rate Limiting

Copy

Ask AI

```
const rateLimiter = {
  maxConcurrent: 5,
  requestsPerMinute: 60,
  tokensPerMinute: 40000
};
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#batch-processing)

Batch Processing

Copy

Ask AI

```
async function batchProcess(documents: Document[]) {
  const chunks = [];
  
  for (const batch of chunk(documents, 10)) {
    const results = await Promise.all(
      batch.map(doc => processDocument(doc))
    );
    chunks.push(...results);
    
    await sleep(1000); // Rate limiting
  }
  
  return chunks;
}
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#memory-management)

Memory Management

Copy

Ask AI

```
// Clear cache periodically
setInterval(() => {
  knowledgeService.clearCache();
}, 3600000); // Every hour

// Stream large files
async function processLargeFile(path: string) {
  const stream = createReadStream(path);
  const chunks = [];
  
  for await (const chunk of stream) {
    chunks.push(await processChunk(chunk));
  }
  
  return chunks;
}
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#integration-patterns)

Integration Patterns
------------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#basic-integration)

Basic Integration

Copy

Ask AI

```
{
  "name": "SupportAgent",
  "plugins": ["@elizaos/plugin-knowledge"],
  "knowledge": [
    "Default knowledge statement 1",
    "Default knowledge statement 2"
  ]
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#configuration-options)

Configuration Options

Copy

Ask AI

```
# Enable automatic document loading from agent's docs folder
LOAD_DOCS_ON_STARTUP=true

# Enable contextual embeddings for better retrieval
CTX_KNOWLEDGE_ENABLED=true

# Configure embedding provider (defaults to OpenAI)
EMBEDDING_PROVIDER=openai
TEXT_EMBEDDING_MODEL=text-embedding-3-small
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#using-the-service)

Using the Service

Copy

Ask AI

```
// Get the knowledge service
const knowledgeService = runtime.getService<KnowledgeService>('knowledge');

// Add knowledge programmatically
const result = await knowledgeService.addKnowledge({
  content: documentContent, // Base64 or plain text
  originalFilename: 'guide.pdf',
  contentType: 'application/pdf',
  worldId: runtime.agentId,
  roomId: message.roomId,
  entityId: message.entityId
});

// Search for knowledge
const results = await knowledgeService.getKnowledge(message, {
  roomId: message.roomId,
  worldId: runtime.agentId
});
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#best-practices)

Best Practices
------------------------------------------------------------------------------------------------------------

*   Document Organization 
*   Performance 
*   Security 
*   Testing 

1

Use clear, descriptive filenames

Choose names that clearly indicate the content (e.g., `product-guide-v2.pdf` instead of `doc1.pdf`)

2

Group related documents in folders

Create logical folder structures like `products/`, `support/`, `policies/`

3

Tag documents with metadata

Add categories, dates, and versions to improve searchability

4

Keep individual documents focused

One topic per document for better retrieval accuracy

1

Enable caching for frequently accessed knowledge

Set `enableCache: true` for 90% cost reduction on repeated queries

2

Use appropriate chunk sizes

Start with 500 tokens, adjust based on your content type

3

Implement rate limiting

Respect API limits with batch processing and delays

4

Monitor memory usage

Clear cache periodically for large knowledge bases

1

Validate file uploads

Check file types, sizes, and scan for malicious content

2

Sanitize extracted text

Remove potentially harmful scripts or executable content

3

Implement access controls

Use role-based permissions for sensitive documents

4

Avoid storing sensitive data

Never embed passwords, API keys, or PII in the knowledge base

1

Test retrieval accuracy

Regularly verify that searches return relevant results

2

Validate chunk boundaries

Ensure important context isn?t split across chunks

3

Ensure deduplication works

Test that duplicate uploads are properly detected

4

Monitor embedding quality

Check similarity scores and adjust thresholds as needed

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#troubleshooting)

Troubleshooting
--------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#common-issues)

Common Issues

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#documents-not-loading)

Documents Not Loading

Check file permissions and paths:

Copy

Ask AI

```
ls -la agent/docs/
# Should show read permissions
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#poor-retrieval-quality)

Poor Retrieval Quality

Try adjusting chunk size and overlap:

Copy

Ask AI

```
EMBEDDING_CHUNK_SIZE=800
EMBEDDING_OVERLAP_SIZE=200
```

#### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#rate-limiting-errors)

Rate Limiting Errors

Implement exponential backoff:

Copy

Ask AI

```
async function withRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await sleep(Math.pow(2, i) * 1000);
    }
  }
}
```

### [?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#debug-logging)

Debug Logging

Enable verbose logging:

Copy

Ask AI

```
# .env
LOG_LEVEL=debug
```

[?](https://docs.elizaos.ai/plugin-registry/knowledge/complete-documentation#summary)

Summary
----------------------------------------------------------------------------------------------

The Knowledge Plugin provides a complete RAG system that:
*   **Processes Documents**: Handles PDFs, Word docs, text files, and more with automatic text extraction
*   **Manages Deduplication**: Uses content-based IDs to prevent duplicate knowledge entries
*   **Chunks Intelligently**: Splits documents into searchable fragments with configurable overlap
*   **Retrieves Semantically**: Finds relevant knowledge using vector similarity search
*   **Enhances Conversations**: Automatically injects relevant knowledge into agent responses
*   **Tracks Usage**: Records which knowledge was used in each conversation

Key features:
*   Automatic document loading on startup
*   Character knowledge integration
*   RAG metadata tracking for conversation history
*   REST API for document management
*   Support for contextual embeddings
*   Provider-agnostic embedding support

The plugin seamlessly integrates with elizaOS agents to provide them with a searchable knowledge base that enhances their ability to provide accurate, contextual responses.

Was this page helpful?

Yes No

[Quick Start Guide](https://docs.elizaos.ai/plugin-registry/knowledge/quick-start)[Architecture & Flow Diagrams](https://docs.elizaos.ai/plugin-registry/knowledge/architecture-flow)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
