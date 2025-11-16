# Technical Specification: Embedding Mastra AI Agents in Electron

**Project:** AI SQL Editor with Embedded Mastra Agents
**Date:** 2025-11-16
**Author:** Technical Architecture Team
**Status:** Draft for Review

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Current Architecture Analysis](#current-architecture-analysis)
3. [Proposed Architecture](#proposed-architecture)
4. [Technical Implementation Plan](#technical-implementation-plan)
5. [Benefits Analysis](#benefits-analysis)
6. [Risks and Mitigation Strategies](#risks-and-mitigation-strategies)
7. [Downsides and Trade-offs](#downsides-and-trade-offs)
8. [Recommendations](#recommendations)
9. [Appendices](#appendices)

---

## Executive Summary

### Objective
Transform the current cloud-based Mastra architecture into a fully embedded solution where Mastra AI agents run entirely within the Electron main process, eliminating the need for external server communication for an AI SQL Editor application.

### Current State
- Uses `@mastra/client-js` (v0.1.19) to communicate with remote Mastra Cloud API
- Client-server architecture with HTTP/HTTPS communication
- Configuration-driven remote agent access
- No local AI agent execution

### Proposed State
- Use `@mastra/core` for local agent instantiation
- Agents run in Electron main process (Node.js environment)
- IPC-based communication between renderer and agents
- Local LLM API calls (OpenAI, Anthropic, etc.) directly from desktop app
- Local storage for agent memory and conversation history

### Key Decision
**Migration from `@mastra/client-js` → `@mastra/core`** with agents running in the Electron main process.

---

## Current Architecture Analysis

### Technology Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    Current Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Electron Desktop App (v36.0.0)                             │
│  ├─ Main Process (Node.js)                                  │
│  │  ├─ electron-store (config persistence)                  │
│  │  ├─ IPC Handlers (get-config, save-config)               │
│  │  └─ BrowserWindow Management                             │
│  │                                                           │
│  └─ Renderer Process (Chromium)                             │
│     ├─ React 19.1.0 (UI Framework)                          │
│     ├─ @assistant-ui/react (Chat Components)                │
│     ├─ mastraService.ts (@mastra/client-js wrapper)         │
│     └─ configStore.ts (IPC abstraction)                     │
│                                                             │
│               ⬇ HTTP/HTTPS                                  │
│                                                             │
│  External Mastra Cloud API                                  │
│  ├─ https://api.mastra.ai (default)                         │
│  ├─ Remote Agent Execution                                  │
│  └─ Cloud-based Tool Execution                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

#### 1. Mastra Service (`src/services/mastraService.ts`)
```typescript
Current Implementation:
- MastraClient from @mastra/client-js
- Remote agent access via getAgent(agentId)
- Streaming and non-streaming support
- HTTP-based communication

Key Methods:
- initializeClient(baseUrl, agentId)
- generateResponse(prompt) → Promise<string>
- streamMessage(prompt, onChunk) → AsyncGenerator
- testConnection() → boolean
```

#### 2. IPC Layer (`electron/main.ts` + `electron/preload.ts`)
```typescript
Current IPC Handlers:
- get-config → Returns {mastraCloudUrl, agentId}
- get-config-sync → Synchronous config retrieval
- save-config → Persists config to electron-store

Security:
- contextIsolation: true
- nodeIntegration: false
- Preload script as IPC bridge
```

#### 3. Configuration Storage
```typescript
electron-store Schema:
{
  mastraCloudUrl: string (default: 'https://api.mastra.ai')
  agentId: string (default: 'personal-assistant')
}

Storage Location:
- Windows: %APPDATA%/electron-desktop/config.json
- macOS: ~/Library/Application Support/electron-desktop/config.json
- Linux: ~/.config/electron-desktop/config.json
```

### Limitations of Current Architecture

1. **Network Dependency**
   - Requires active internet connection
   - Latency from round-trip HTTP requests
   - Potential for network failures

2. **Data Privacy**
   - SQL queries sent to external server
   - User data leaves local machine
   - Compliance challenges (GDPR, HIPAA, etc.)

3. **Cost Structure**
   - Potential Mastra Cloud API costs
   - Data transfer costs
   - Scaling costs per user

4. **Availability**
   - Dependent on Mastra Cloud uptime
   - No offline functionality
   - Single point of failure

---

## Proposed Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│              Embedded Mastra Architecture                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Electron Desktop App                                       │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           MAIN PROCESS (Node.js)                      │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  Mastra Core (@mastra/core)                     │  │  │
│  │  │                                                  │  │  │
│  │  │  ├─ SQL Assistant Agent                         │  │  │
│  │  │  │  ├─ Instructions: SQL expert system          │  │  │
│  │  │  │  ├─ Model: openai/gpt-4o                     │  │  │
│  │  │  │  └─ Tools: [queryAnalyzer, schemaExplorer]   │  │  │
│  │  │  │                                               │  │  │
│  │  │  ├─ Query Optimizer Agent                       │  │  │
│  │  │  │  ├─ Instructions: Query optimization         │  │  │
│  │  │  │  └─ Tools: [indexAnalyzer, performanceTips]  │  │  │
│  │  │  │                                               │  │  │
│  │  │  └─ Schema Designer Agent                       │  │  │
│  │  │     ├─ Instructions: Database design expert     │  │  │
│  │  │     └─ Tools: [schemaValidator, ERDGenerator]   │  │  │
│  │  │                                                  │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  Agent Manager Service (NEW)                    │  │  │
│  │  │  ├─ Agent Lifecycle Management                  │  │  │
│  │  │  ├─ Agent Registry                              │  │  │
│  │  │  └─ Agent State Management                      │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  IPC Handler Service (ENHANCED)                 │  │  │
│  │  │  ├─ agent:generate (NEW)                        │  │  │
│  │  │  ├─ agent:stream (NEW)                          │  │  │
│  │  │  ├─ agent:list (NEW)                            │  │  │
│  │  │  ├─ memory:save (NEW)                           │  │  │
│  │  │  ├─ memory:load (NEW)                           │  │  │
│  │  │  ├─ get-config (EXISTING)                       │  │  │
│  │  │  └─ save-config (EXISTING)                      │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  Storage Layer                                  │  │  │
│  │  │  ├─ electron-store (config)                     │  │  │
│  │  │  ├─ SQLite/better-sqlite3 (message history)     │  │  │
│  │  │  └─ File-based (agent memory, embeddings)       │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                             │
│                    ⬇ IPC (contextBridge)                    │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         RENDERER PROCESS (Chromium)                   │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  React UI Layer                                 │  │  │
│  │  │  ├─ SQL Editor Component                        │  │  │
│  │  │  ├─ Chat Interface (AI Assistant)               │  │  │
│  │  │  ├─ Query Results Display                       │  │  │
│  │  │  └─ Schema Visualizer                           │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  Agent Service Adapter (REFACTORED)             │  │  │
│  │  │  ├─ Uses IPC instead of HTTP                    │  │  │
│  │  │  ├─ Same interface for UI components            │  │  │
│  │  │  └─ Local agent communication                   │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                             │
│                    ⬇ HTTPS (LLM API Calls)                  │
│                                                             │
│  External LLM APIs (OpenAI, Anthropic, etc.)                │
│  ├─ API calls from main process only                        │
│  ├─ User's API keys stored locally                          │
│  └─ Direct communication (no middleware)                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Component Architecture

#### 1. Main Process Components (NEW)

##### Agent Manager Service
```typescript
// electron/services/agentManager.ts

import { Mastra } from '@mastra/core/mastra';
import { Agent } from '@mastra/core/agent';
import { createSQLAssistantAgent } from './agents/sqlAssistant';
import { createQueryOptimizerAgent } from './agents/queryOptimizer';
import { createSchemaDesignerAgent } from './agents/schemaDesigner';

class AgentManager {
  private mastra: Mastra;
  private agents: Map<string, Agent>;

  constructor() {
    this.agents = new Map();
    this.initializeMastra();
  }

  private initializeMastra() {
    // Initialize Mastra instance with local agents
    const sqlAssistant = createSQLAssistantAgent();
    const queryOptimizer = createQueryOptimizerAgent();
    const schemaDesigner = createSchemaDesignerAgent();

    this.mastra = new Mastra({
      agents: {
        sqlAssistant,
        queryOptimizer,
        schemaDesigner,
      },
      // Optional: Local vector store for RAG
      // vectorStore: localVectorStore,
      // Optional: Local logger
      // logger: electronLogger,
    });

    this.agents.set('sqlAssistant', sqlAssistant);
    this.agents.set('queryOptimizer', queryOptimizer);
    this.agents.set('schemaDesigner', schemaDesigner);
  }

  async generateResponse(
    agentName: string,
    messages: Array<{role: string; content: string}>
  ) {
    const agent = this.mastra.getAgent(agentName);
    return await agent.generate(messages);
  }

  async streamResponse(
    agentName: string,
    messages: Array<{role: string; content: string}>,
    onChunk: (chunk: string) => void
  ) {
    const agent = this.mastra.getAgent(agentName);
    const stream = await agent.stream(messages, {
      onFinish: ({ text, steps, finishReason, usage }) => {
        console.log('Stream completed:', { finishReason, usage });
      },
    });

    for await (const chunk of stream.textStream) {
      onChunk(chunk);
    }
  }

  listAgents() {
    return Array.from(this.agents.keys());
  }

  getAgent(name: string) {
    return this.mastra.getAgent(name);
  }
}

export const agentManager = new AgentManager();
```

##### SQL Assistant Agent Definition
```typescript
// electron/services/agents/sqlAssistant.ts

import { Agent } from '@mastra/core/agent';
import { openai } from '@ai-sdk/openai';
import { queryAnalyzerTool } from '../tools/queryAnalyzer';
import { schemaExplorerTool } from '../tools/schemaExplorer';
import { sqlFormatterTool } from '../tools/sqlFormatter';

export function createSQLAssistantAgent() {
  return new Agent({
    name: 'sqlAssistant',

    instructions: [
      'You are an expert SQL assistant specialized in helping users write, optimize, and understand SQL queries.',
      'You have deep knowledge of SQL dialects (PostgreSQL, MySQL, SQLite, SQL Server, Oracle).',
      'When users ask for help, analyze their requirements and provide clear, well-formatted SQL.',
      'Always explain your queries and suggest best practices.',
      'Use the queryAnalyzer tool to validate queries before suggesting them.',
      'Use the schemaExplorer tool to understand database structure.',
      'Format all SQL using the sqlFormatter tool for consistency.',
    ],

    model: openai('gpt-4o'),

    tools: {
      queryAnalyzerTool,
      schemaExplorerTool,
      sqlFormatterTool,
    },

    // Provider-specific options
    // Can enable prompt caching for efficiency
    providerOptions: {
      openai: {
        // Enable streaming
        stream: true,
      },
    },
  });
}
```

##### Enhanced IPC Handlers
```typescript
// electron/main.ts (ENHANCED)

import { ipcMain } from 'electron';
import { agentManager } from './services/agentManager';
import { messageStore } from './services/messageStore';

// EXISTING: Config handlers
ipcMain.handle('get-config', async () => {
  return {
    mastraCloudUrl: configStore.get('mastraCloudUrl'),
    agentId: configStore.get('agentId'),
    openaiApiKey: configStore.get('openaiApiKey'), // NEW
  };
});

ipcMain.handle('save-config', async (_event, config) => {
  configStore.set('openaiApiKey', config.openaiApiKey);
  // ... save other config
  return true;
});

// NEW: Agent interaction handlers
ipcMain.handle('agent:generate', async (_event, { agentName, messages }) => {
  try {
    const response = await agentManager.generateResponse(agentName, messages);

    // Save to message history
    await messageStore.saveConversation(agentName, messages, response);

    return {
      success: true,
      text: response.text,
      toolResults: response.toolResults,
      steps: response.steps,
      usage: response.usage,
    };
  } catch (error) {
    return {
      success: false,
      error: error.message,
    };
  }
});

ipcMain.handle('agent:stream', async (event, { agentName, messages }) => {
  const streamId = generateStreamId();

  // Store stream handler for this connection
  activeStreams.set(streamId, {
    active: true,
    agentName,
    messages,
  });

  // Start streaming in background
  agentManager.streamResponse(
    agentName,
    messages,
    (chunk) => {
      // Send chunk back to renderer
      event.sender.send(`agent:stream:chunk:${streamId}`, chunk);
    }
  ).then(() => {
    event.sender.send(`agent:stream:complete:${streamId}`);
    activeStreams.delete(streamId);
  }).catch((error) => {
    event.sender.send(`agent:stream:error:${streamId}`, error.message);
    activeStreams.delete(streamId);
  });

  return { streamId };
});

ipcMain.handle('agent:list', async () => {
  return agentManager.listAgents();
});

// NEW: Message persistence handlers
ipcMain.handle('memory:load', async (_event, { agentName, limit = 50 }) => {
  return await messageStore.loadHistory(agentName, limit);
});

ipcMain.handle('memory:save', async (_event, { agentName, messages }) => {
  return await messageStore.saveMessages(agentName, messages);
});

ipcMain.handle('memory:clear', async (_event, { agentName }) => {
  return await messageStore.clearHistory(agentName);
});
```

##### Message Storage Service
```typescript
// electron/services/messageStore.ts

import Database from 'better-sqlite3';
import { app } from 'electron';
import path from 'path';

class MessageStore {
  private db: Database.Database;

  constructor() {
    const dbPath = path.join(app.getPath('userData'), 'messages.db');
    this.db = new Database(dbPath);
    this.initializeDatabase();
  }

  private initializeDatabase() {
    this.db.exec(`
      CREATE TABLE IF NOT EXISTS conversations (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        agent_name TEXT NOT NULL,
        role TEXT NOT NULL,
        content TEXT NOT NULL,
        timestamp INTEGER NOT NULL,
        session_id TEXT,
        metadata TEXT
      );

      CREATE INDEX IF NOT EXISTS idx_agent_timestamp
        ON conversations(agent_name, timestamp DESC);

      CREATE INDEX IF NOT EXISTS idx_session
        ON conversations(session_id);
    `);
  }

  async saveMessages(
    agentName: string,
    messages: Array<{role: string; content: string}>,
    sessionId?: string
  ) {
    const insert = this.db.prepare(`
      INSERT INTO conversations (agent_name, role, content, timestamp, session_id)
      VALUES (?, ?, ?, ?, ?)
    `);

    const timestamp = Date.now();

    for (const msg of messages) {
      insert.run(agentName, msg.role, msg.content, timestamp, sessionId || null);
    }

    return true;
  }

  async loadHistory(agentName: string, limit: number = 50) {
    const query = this.db.prepare(`
      SELECT role, content, timestamp, session_id
      FROM conversations
      WHERE agent_name = ?
      ORDER BY timestamp DESC
      LIMIT ?
    `);

    const rows = query.all(agentName, limit);
    return rows.reverse(); // Return in chronological order
  }

  async clearHistory(agentName: string) {
    const del = this.db.prepare(`
      DELETE FROM conversations WHERE agent_name = ?
    `);
    del.run(agentName);
    return true;
  }

  async saveConversation(
    agentName: string,
    messages: Array<{role: string; content: string}>,
    response: any
  ) {
    const sessionId = generateSessionId();

    // Save user messages
    await this.saveMessages(agentName, messages, sessionId);

    // Save assistant response
    await this.saveMessages(
      agentName,
      [{ role: 'assistant', content: response.text }],
      sessionId
    );

    return sessionId;
  }
}

export const messageStore = new MessageStore();
```

#### 2. Renderer Process Components (REFACTORED)

##### Agent Service Adapter
```typescript
// src/services/agentService.ts (REFACTORED from mastraService.ts)

class AgentService {
  private currentAgent: string = 'sqlAssistant';

  async initializeAgent(agentName: string) {
    this.currentAgent = agentName;
    // Verify agent exists
    const agents = await window.electronAPI.listAgents();
    if (!agents.includes(agentName)) {
      throw new Error(`Agent ${agentName} not found`);
    }
  }

  async generateResponse(prompt: string): Promise<string> {
    const messages = [{ role: 'user', content: prompt }];

    const response = await window.electronAPI.generateResponse({
      agentName: this.currentAgent,
      messages,
    });

    if (!response.success) {
      throw new Error(response.error);
    }

    return response.text;
  }

  async streamMessage(
    prompt: string,
    onChunk: (chunk: string) => void
  ): Promise<void> {
    const messages = [{ role: 'user', content: prompt }];

    const { streamId } = await window.electronAPI.streamResponse({
      agentName: this.currentAgent,
      messages,
    });

    // Listen for stream chunks
    return new Promise((resolve, reject) => {
      window.electronAPI.onStreamChunk(streamId, onChunk);

      window.electronAPI.onStreamComplete(streamId, () => {
        resolve();
      });

      window.electronAPI.onStreamError(streamId, (error) => {
        reject(new Error(error));
      });
    });
  }

  async loadHistory(limit: number = 50) {
    return await window.electronAPI.loadMemory({
      agentName: this.currentAgent,
      limit,
    });
  }

  async listAgents() {
    return await window.electronAPI.listAgents();
  }
}

export const agentService = new AgentService();
```

##### Preload Script (ENHANCED)
```typescript
// electron/preload.ts (ENHANCED)

import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {
  // EXISTING: Config methods
  getConfig: () => ipcRenderer.invoke('get-config'),
  saveConfig: (config) => ipcRenderer.invoke('save-config', config),

  // NEW: Agent methods
  generateResponse: ({ agentName, messages }) =>
    ipcRenderer.invoke('agent:generate', { agentName, messages }),

  streamResponse: ({ agentName, messages }) =>
    ipcRenderer.invoke('agent:stream', { agentName, messages }),

  listAgents: () =>
    ipcRenderer.invoke('agent:list'),

  // NEW: Stream event listeners
  onStreamChunk: (streamId, callback) => {
    ipcRenderer.on(`agent:stream:chunk:${streamId}`, (_event, chunk) => {
      callback(chunk);
    });
  },

  onStreamComplete: (streamId, callback) => {
    ipcRenderer.once(`agent:stream:complete:${streamId}`, callback);
  },

  onStreamError: (streamId, callback) => {
    ipcRenderer.once(`agent:stream:error:${streamId}`, (_event, error) => {
      callback(error);
    });
  },

  // NEW: Memory methods
  loadMemory: ({ agentName, limit }) =>
    ipcRenderer.invoke('memory:load', { agentName, limit }),

  saveMemory: ({ agentName, messages }) =>
    ipcRenderer.invoke('memory:save', { agentName, messages }),

  clearMemory: ({ agentName }) =>
    ipcRenderer.invoke('memory:clear', { agentName }),
});
```

### Data Flow Diagrams

#### Generate Response Flow
```
┌──────────────┐
│   User UI    │
│ (Renderer)   │
└──────┬───────┘
       │ 1. User types SQL query help request
       ▼
┌──────────────────────────────────────────────────┐
│  agentService.generateResponse(prompt)           │
└──────┬───────────────────────────────────────────┘
       │ 2. Call IPC handler
       ▼
┌──────────────────────────────────────────────────┐
│  window.electronAPI.generateResponse()           │
│  (Preload Bridge)                                │
└──────┬───────────────────────────────────────────┘
       │ 3. IPC invoke('agent:generate')
       ▼
┌──────────────────────────────────────────────────┐
│  Main Process IPC Handler                        │
│  ipcMain.handle('agent:generate')                │
└──────┬───────────────────────────────────────────┘
       │ 4. Call AgentManager
       ▼
┌──────────────────────────────────────────────────┐
│  agentManager.generateResponse()                 │
│  ├─ Get agent from Mastra registry               │
│  └─ Call agent.generate(messages)                │
└──────┬───────────────────────────────────────────┘
       │ 5. Agent execution
       ▼
┌──────────────────────────────────────────────────┐
│  Mastra Agent (sqlAssistant)                     │
│  ├─ Process instructions                         │
│  ├─ Execute tools if needed                      │
│  │  ├─ queryAnalyzerTool                         │
│  │  ├─ schemaExplorerTool                        │
│  │  └─ sqlFormatterTool                          │
│  └─ Generate response                            │
└──────┬───────────────────────────────────────────┘
       │ 6. LLM API call (HTTPS)
       ▼
┌──────────────────────────────────────────────────┐
│  External LLM API (OpenAI/Anthropic)             │
│  ├─ Receives prompt + context                    │
│  ├─ Generates response                           │
│  └─ Returns completion                           │
└──────┬───────────────────────────────────────────┘
       │ 7. Response + tool results
       ▼
┌──────────────────────────────────────────────────┐
│  messageStore.saveConversation()                 │
│  ├─ Save to SQLite database                      │
│  └─ Generate session ID                          │
└──────┬───────────────────────────────────────────┘
       │ 8. Return response via IPC
       ▼
┌──────────────────────────────────────────────────┐
│  Renderer receives response                      │
│  ├─ Update UI with SQL suggestion                │
│  ├─ Display tool results                         │
│  └─ Show usage statistics                        │
└──────────────────────────────────────────────────┘
```

#### Streaming Response Flow
```
User initiates stream request
       ↓
agentService.streamMessage(prompt, onChunk)
       ↓
window.electronAPI.streamResponse() → Returns streamId
       ↓
IPC: ipcMain.handle('agent:stream')
       ↓
agentManager.streamResponse() starts async
       ↓
Agent begins streaming
       ↓
For each chunk:
  agent → onChunk(chunk) → event.sender.send(`stream:chunk:${streamId}`)
       ↓
  Preload: ipcRenderer.on(`stream:chunk:${streamId}`)
       ↓
  Renderer: onChunk callback → Update UI
       ↓
Stream complete → event.sender.send(`stream:complete:${streamId}`)
       ↓
Renderer: Promise resolves
```

---

## Technical Implementation Plan

### Phase 1: Foundation Setup (Week 1-2)

#### Task 1.1: Dependency Migration
```bash
# Remove cloud client
npm uninstall @mastra/client-js

# Install core packages
npm install @mastra/core

# Install AI SDK provider (if using Vercel AI SDK approach)
npm install @ai-sdk/openai @ai-sdk/anthropic

# Install storage dependencies
npm install better-sqlite3
npm install --save-dev @types/better-sqlite3

# Optional: Vector store for RAG
npm install @mastra/rag
```

#### Task 1.2: Project Structure Reorganization
```
electron/
├── main.ts (EXISTING - ENHANCE)
├── preload.ts (EXISTING - ENHANCE)
└── services/ (NEW)
    ├── agentManager.ts (NEW)
    ├── messageStore.ts (NEW)
    ├── agents/ (NEW)
    │   ├── sqlAssistant.ts
    │   ├── queryOptimizer.ts
    │   └── schemaDesigner.ts
    └── tools/ (NEW)
        ├── queryAnalyzer.ts
        ├── schemaExplorer.ts
        ├── sqlFormatter.ts
        ├── indexAnalyzer.ts
        └── erdGenerator.ts
```

#### Task 1.3: Configuration Schema Update
```typescript
// Update ConfigSchema to include LLM API keys
interface ConfigSchema {
  // REMOVE: mastraCloudUrl (no longer needed)
  // REMOVE: agentId (managed locally)

  // ADD: LLM Provider Settings
  openaiApiKey?: string;
  anthropicApiKey?: string;
  defaultModel: string; // e.g., 'openai/gpt-4o'

  // ADD: Agent Settings
  activeAgent: string; // e.g., 'sqlAssistant'
  maxSteps: number; // Default: 5

  // ADD: Storage Settings
  enableMessageHistory: boolean;
  historyRetentionDays: number;
}
```

### Phase 2: Core Agent Implementation (Week 3-4)

#### Task 2.1: Agent Manager Service
- Create `AgentManager` class
- Initialize Mastra instance with local agents
- Implement agent registry
- Add lifecycle management (start, stop, reload)

#### Task 2.2: SQL Assistant Agent
- Define agent instructions for SQL assistance
- Configure model (OpenAI GPT-4o recommended)
- Implement SQL-specific tools:
  - Query analyzer (syntax validation)
  - Schema explorer (database structure)
  - SQL formatter (code beautification)
  - Query explainer (educational mode)

#### Task 2.3: Additional Agents (Optional)
- Query Optimizer Agent
  - Index analysis
  - Query plan visualization
  - Performance recommendations
- Schema Designer Agent
  - ERD generation
  - Schema validation
  - Migration suggestions

### Phase 3: IPC Layer Enhancement (Week 5)

#### Task 3.1: New IPC Handlers
Implement handlers for:
- `agent:generate` - Non-streaming responses
- `agent:stream` - Streaming responses
- `agent:list` - Available agents
- `agent:switch` - Change active agent
- `memory:load` - Load conversation history
- `memory:save` - Save messages
- `memory:clear` - Clear history

#### Task 3.2: Preload Script Enhancement
- Expose new IPC methods via `contextBridge`
- Add TypeScript types for API surface
- Implement stream event listeners
- Add error handling wrappers

#### Task 3.3: Stream Management
- Create stream ID generation system
- Track active streams
- Implement stream cancellation
- Handle cleanup on window close

### Phase 4: Storage Layer Implementation (Week 6)

#### Task 4.1: Message Persistence
- Initialize SQLite database
- Create schema for conversations
- Implement CRUD operations
- Add indexing for performance
- Create migration system

#### Task 4.2: Agent Memory Integration
According to Mastra docs, agents can use memory providers:
```typescript
// Optional: Implement persistent memory for agents
import { createMemoryStore } from '@mastra/core/memory';

const agentMemory = createMemoryStore({
  provider: 'file', // or 'sqlite', 'postgres'
  path: app.getPath('userData') + '/agent-memory',
});

// Attach to agent
const sqlAssistant = new Agent({
  // ...
  memory: agentMemory,
});
```

#### Task 4.3: Configuration Persistence
- Extend electron-store schema
- Add API key encryption (optional but recommended)
- Implement secure storage for sensitive data
- Add configuration validation

### Phase 5: UI Refactoring (Week 7)

#### Task 5.1: Service Layer Refactor
- Rename `mastraService.ts` → `agentService.ts`
- Replace HTTP calls with IPC calls
- Maintain same interface for components
- Add local agent selection UI

#### Task 5.2: Settings Panel Updates
```typescript
// New settings for embedded agents
interface SettingsPanelProps {
  // REMOVE: mastraCloudUrl input
  // REMOVE: remote agentId input

  // ADD: API Key inputs
  openaiApiKey: string;
  anthropicApiKey: string;

  // ADD: Agent selection dropdown
  activeAgent: 'sqlAssistant' | 'queryOptimizer' | 'schemaDesigner';

  // ADD: Model selection
  defaultModel: string;

  // ADD: Advanced settings
  maxSteps: number;
  enableHistory: boolean;
}
```

#### Task 5.3: Chat Interface Updates
- Add agent switching UI
- Display current agent name
- Show local status indicator (no cloud dependency)
- Add "Clear History" button
- Implement conversation sessions

### Phase 6: Testing & Optimization (Week 8)

#### Task 6.1: Unit Tests
- Test agent initialization
- Test IPC handlers
- Test message storage
- Test tool execution

#### Task 6.2: Integration Tests
- End-to-end agent response flow
- Streaming functionality
- History persistence
- Error handling

#### Task 6.3: Performance Optimization
- Profile agent response times
- Optimize SQLite queries
- Implement message pagination
- Add caching where appropriate

#### Task 6.4: Security Audit
- Validate IPC security
- Check API key storage
- Review context isolation
- Test input sanitization

### Phase 7: Documentation & Deployment (Week 9-10)

#### Task 7.1: Developer Documentation
- Architecture diagrams
- Agent configuration guide
- Tool development guide
- IPC API reference

#### Task 7.2: User Documentation
- Setup guide (API key configuration)
- Agent usage guide
- Troubleshooting guide
- FAQ

#### Task 7.3: Build & Package
- Update electron-builder config
- Test on Windows, macOS, Linux
- Create installers
- Implement auto-updater

---

## Benefits Analysis

### 1. Data Privacy & Security

**Benefit:** Complete data sovereignty
- SQL queries never leave the user's machine
- Database credentials stay local
- Sensitive business data remains private
- No third-party data processing

**Use Case:** Enterprise customers with strict compliance requirements (HIPAA, GDPR, SOC 2)

**Impact:** High - Critical for enterprise adoption

### 2. Offline Functionality

**Benefit:** Zero network dependency for agent execution
- Work without internet connection (except LLM API calls)
- No cloud service downtime issues
- Reliable local execution

**Use Case:** Developers working in restricted networks or on the go

**Impact:** Medium-High - Differentiator for desktop applications

### 3. Performance & Latency

**Benefit:** Reduced network overhead
- No HTTP round-trip to cloud API for agent logic
- Only LLM API calls traverse network
- Faster response times for multi-step operations

**Performance Comparison:**
```
Current (Cloud-based):
  User → Electron → Mastra Cloud → LLM API
  Latency: Network RTT + Cloud processing + LLM API time
  Typical: 500ms-2000ms

Proposed (Embedded):
  User → Electron Main Process → LLM API
  Latency: IPC (<5ms) + LLM API time
  Typical: 300ms-1500ms

Improvement: 20-40% faster for complex multi-tool operations
```

**Impact:** Medium - Noticeable in real-world usage

### 4. Cost Optimization

**Benefit:** Eliminate cloud infrastructure costs
- No Mastra Cloud API fees
- No data transfer costs
- Only LLM API costs (user's own keys)

**Cost Analysis:**
```
Current Model (Cloud):
- Mastra Cloud: $X/month per user (hypothetical)
- Data transfer: $Y/GB
- LLM API: $Z/1M tokens

Proposed Model (Embedded):
- Mastra Cloud: $0
- Data transfer: $0 (only LLM API calls)
- LLM API: $Z/1M tokens (same)

Savings: 100% of cloud infrastructure costs
```

**Impact:** High - Significant for scaling to many users

### 5. Customization & Control

**Benefit:** Full control over agent behavior
- Custom tool development without cloud deployment
- Local model experimentation (e.g., llama.cpp, Ollama)
- Fine-tuned agents per user preferences
- No vendor lock-in

**Use Case:** Power users wanting custom SQL dialects or specialized tools

**Impact:** High - Enables unique product differentiation

### 6. Compliance & Auditability

**Benefit:** Complete audit trail
- All agent interactions logged locally
- No external data sharing
- Easier compliance certifications
- Full transparency

**Impact:** High - Critical for regulated industries (finance, healthcare)

### 7. Scalability

**Benefit:** Linear scaling with users
- Each desktop app is independent
- No centralized infrastructure to manage
- No cloud resource constraints

**Impact:** High - Simplifies growth to millions of users

### 8. Development Velocity

**Benefit:** Faster iteration cycles
- No cloud deployment for agent changes
- Test agents locally
- Debug in real environment
- Immediate user updates (via app updates)

**Impact:** Medium - Faster feature delivery

---

## Risks and Mitigation Strategies

### Risk 1: Increased Application Bundle Size

**Risk Level:** Medium

**Description:**
- `@mastra/core` + dependencies adds ~50-100MB to bundle
- Agent definitions and tools add ~5-10MB
- SQLite database adds ~1-2MB
- Total increase: ~60-115MB

**Impact:**
- Larger download size
- Increased disk space usage
- Slower initial installation

**Mitigation:**
```
1. Code Splitting
   - Load agents lazily on demand
   - Tree-shake unused Mastra features
   - Use dynamic imports for tools

2. Compression
   - Use asar packaging for Electron
   - Enable compression in electron-builder
   - Optimize dependencies (remove unused code)

3. Asset Optimization
   - Minify JavaScript
   - Remove source maps in production
   - Exclude dev dependencies from bundle

Expected Result: Reduce bundle increase to ~40-60MB
```

### Risk 2: API Key Management Complexity

**Risk Level:** High

**Description:**
- Users must obtain and manage their own LLM API keys
- Risk of key exposure in local storage
- Users may misconfigure or lose keys
- Support burden for key-related issues

**Impact:**
- Friction in onboarding
- Security vulnerabilities if not handled properly
- Support ticket volume

**Mitigation:**
```
1. Secure Storage
   - Use Electron's safeStorage API for encryption
   - Store keys in OS keychain (macOS Keychain, Windows Credential Manager)
   - Never log or expose keys in UI

2. User Experience
   - Clear onboarding flow with API key setup wizard
   - Detect and validate API keys on input
   - Provide helpful error messages
   - Link to provider documentation

3. Fallback Options
   - Support multiple providers (OpenAI, Anthropic, local models)
   - Allow API key rotation
   - Implement key validation before saving

Example Implementation:
```typescript
import { safeStorage } from 'electron';

function saveApiKey(key: string) {
  const encrypted = safeStorage.encryptString(key);
  configStore.set('encryptedApiKey', encrypted.toString('base64'));
}

function getApiKey(): string {
  const encrypted = Buffer.from(
    configStore.get('encryptedApiKey'),
    'base64'
  );
  return safeStorage.decryptString(encrypted);
}
```
```

### Risk 3: Local Model Version Inconsistencies

**Risk Level:** Low-Medium

**Description:**
- Users on different app versions may have different agent behaviors
- Tool schema changes may break existing conversations
- Model upgrades may change response quality

**Impact:**
- Support complexity
- User confusion
- Breaking changes

**Mitigation:**
```
1. Versioning
   - Version agent definitions
   - Include version in conversation metadata
   - Migrate old conversations to new schemas

2. Backward Compatibility
   - Maintain old tool schemas alongside new
   - Graceful degradation for unsupported features
   - Clear migration guides

3. Testing
   - Regression testing for agent changes
   - A/B testing for model upgrades
   - User feedback collection
```

### Risk 4: Limited Collaboration Features

**Risk Level:** Medium

**Description:**
- Cloud-based agents enable sharing and collaboration
- Embedded agents are isolated per installation
- No team features (shared agents, conversations)

**Impact:**
- Limited enterprise features
- No centralized management
- Harder to implement team workflows

**Mitigation:**
```
1. Hybrid Approach (Optional)
   - Support both embedded and cloud agents
   - Allow export/import of agent configurations
   - Implement conversation sharing via file export

2. Local Collaboration
   - Export conversations as JSON/Markdown
   - Share agent definitions via Git
   - Implement conversation templates

3. Future Enhancement
   - Optional cloud sync for premium users
   - Team workspace feature (separate from core functionality)
```

### Risk 5: Debugging Complexity

**Risk Level:** Medium

**Description:**
- Agent execution happens in main process
- Harder to debug than cloud-based (no cloud logs)
- Tool failures may be opaque to users

**Impact:**
- Support burden
- User frustration
- Development overhead

**Mitigation:**
```
1. Comprehensive Logging
   - Log all agent operations to local file
   - Implement log levels (debug, info, warn, error)
   - Provide "Export Logs" feature for support

2. Developer Tools
   - Add "Agent Inspector" panel in UI
   - Show tool executions and results
   - Display token usage and costs

3. Error Handling
   - Graceful error messages
   - Retry logic for transient failures
   - Fallback to simpler models on error

Example Logging:
```typescript
import log from 'electron-log';

log.transports.file.level = 'debug';
log.transports.file.maxSize = 10 * 1024 * 1024; // 10MB

agentManager.on('generate', (agentName, messages) => {
  log.info('Agent generation started', { agentName, messageCount: messages.length });
});

agentManager.on('toolCall', (toolName, args) => {
  log.debug('Tool called', { toolName, args });
});

agentManager.on('error', (error) => {
  log.error('Agent error', error);
});
```
```

### Risk 6: Resource Consumption

**Risk Level:** Medium

**Description:**
- Agents + tools + storage may consume significant CPU/RAM
- Concurrent agent operations may slow down app
- Large conversation histories may impact performance

**Impact:**
- Poor user experience on low-end hardware
- Battery drain on laptops
- Potential crashes

**Mitigation:**
```
1. Resource Limits
   - Limit concurrent agent operations (queue requests)
   - Implement conversation history pagination
   - Set max message history per agent

2. Optimization
   - Use streaming to reduce memory usage
   - Lazy-load agents and tools
   - Implement database connection pooling

3. Monitoring
   - Track memory usage
   - Warn users on resource constraints
   - Provide "Clear Cache" functionality

Resource Limits:
- Max concurrent agents: 1-2
- Max message history: 1000 messages (with pagination)
- Max memory per agent: 500MB
- Database size limit: 1GB (with auto-cleanup)
```

### Risk 7: Update Complexity

**Risk Level:** Low

**Description:**
- Agent updates require full app updates
- No hot-reloading of agent definitions
- Breaking changes harder to roll back

**Impact:**
- Slower iteration for agent improvements
- Update fatigue for users

**Mitigation:**
```
1. Modular Agent Definitions
   - Store agent configs in separate files
   - Support hot-reloading from user directory
   - Allow custom agent extensions

2. Auto-Update
   - Implement Electron auto-updater
   - Notify users of new versions
   - Provide release notes

3. Rollback Mechanism
   - Keep previous app version
   - Allow downgrade if issues occur
```

---

## Downsides and Trade-offs

### 1. User Onboarding Friction

**Downside:**
- Users must obtain their own LLM API keys (OpenAI, Anthropic, etc.)
- More complex setup compared to cloud-based (instant login)

**Trade-off:**
- **Cloud:** Instant access, simpler onboarding
- **Embedded:** Privacy, cost control, but requires API key setup

**Quantified Impact:**
- Estimated 20-30% drop in initial conversion
- Mitigated by clear onboarding wizard

**When This Matters:**
- Consumer apps prioritizing ease of use
- Freemium models with low barrier to entry

**When This Doesn't Matter:**
- Enterprise/professional tools
- Privacy-conscious users
- Users already familiar with API keys

### 2. Limited Cross-Device Sync

**Downside:**
- Conversations and history are local to each device
- No automatic sync across machines
- Manual export/import required

**Trade-off:**
- **Cloud:** Seamless sync, access anywhere
- **Embedded:** Privacy, offline access, but isolated per device

**Mitigation Options:**
```
1. Optional Cloud Sync (Hybrid)
   - Offer optional cloud backup for premium users
   - End-to-end encryption before sync
   - User-controlled sync frequency

2. Manual Export/Import
   - Export conversations as JSON
   - Import on new device
   - Version control friendly

3. Local Network Sync
   - Sync via local network (no internet)
   - Peer-to-peer sync between user's devices
```

**When This Matters:**
- Users working across multiple machines
- Teams collaborating on queries
- Users expecting cloud-native experience

**When This Doesn't Matter:**
- Single-device workflows
- Privacy-first users
- Enterprise environments with data residency requirements

### 3. No Centralized Analytics

**Downside:**
- Cannot track aggregate usage metrics across all users
- Harder to identify popular features or issues
- No centralized logging for debugging

**Trade-off:**
- **Cloud:** Rich analytics, usage insights, proactive support
- **Embedded:** Privacy, no tracking, but limited product insights

**Mitigation Options:**
```
1. Opt-in Anonymous Telemetry
   - Request user permission for anonymous metrics
   - Aggregate locally and send periodically
   - Respect privacy regulations

2. Error Reporting
   - Implement crash reporting (e.g., Sentry)
   - User-approved error log sharing
   - Clear privacy policy

3. User Feedback
   - In-app feedback forms
   - Feature request voting
   - Community forums
```

**When This Matters:**
- Product teams relying on data-driven decisions
- Early-stage products iterating rapidly
- Support teams needing proactive issue detection

**When This Doesn't Matter:**
- Privacy-first products
- Established products with clear roadmaps
- Enterprise customers prohibiting telemetry

### 4. Harder to Deliver Agent Updates

**Downside:**
- Agent improvements require full app updates
- Slower iteration compared to cloud (instant deploys)
- Users must download and install updates

**Trade-off:**
- **Cloud:** Instant updates, A/B testing, gradual rollouts
- **Embedded:** User control, but slower updates

**Mitigation Options:**
```
1. Auto-Update
   - Electron auto-updater
   - Background downloads
   - Non-disruptive updates

2. Modular Agents
   - Load agent configs from user directory
   - Support custom agents via plugins
   - Hot-reload agent definitions

3. Release Cadence
   - Regular update schedule (e.g., bi-weekly)
   - Clear changelog
   - Beta channel for early adopters
```

**When This Matters:**
- Rapidly evolving product
- Frequent agent/tool improvements
- Need for instant bug fixes

**When This Doesn't Matter:**
- Stable, mature product
- Users preferring manual control over updates
- Enterprise environments with strict update policies

### 5. Increased Support Complexity

**Downside:**
- Users may misconfigure API keys
- Debugging local issues harder than cloud logs
- More variables (OS, local setup, etc.)

**Trade-off:**
- **Cloud:** Centralized debugging, consistent environment
- **Embedded:** Local control, but harder to support

**Mitigation Options:**
```
1. Comprehensive Logging
   - Local log files for debugging
   - "Export Logs" feature
   - Diagnostic mode

2. Self-Service Tools
   - Built-in diagnostics
   - API key validator
   - Connection tester

3. Documentation
   - Extensive troubleshooting guide
   - Video tutorials
   - Community support forum

4. Support Portal Integration
   - One-click log upload
   - Encrypted diagnostic data
   - Remote assistance (opt-in)
```

### 6. No Multi-Tenancy Benefits

**Downside:**
- Each user's agents run independently
- No shared learning or improvements across users
- Cannot leverage aggregate data for better responses

**Trade-off:**
- **Cloud:** Shared improvements, multi-tenant efficiency
- **Embedded:** Complete isolation, but no collective learning

**When This Matters:**
- Products benefiting from network effects
- Collaborative features
- Shared knowledge bases

**When This Doesn't Matter:**
- Privacy-critical applications
- Competitive intelligence tools
- Individual productivity tools

### 7. LLM API Costs Borne by Users

**Downside:**
- Users pay directly for LLM API usage
- Unpredictable costs for heavy users
- May deter price-sensitive users

**Trade-off:**
- **Cloud (API bundled):** Predictable pricing, simple billing
- **Embedded (BYOK):** Pay-per-use, transparent costs, but variable

**Mitigation Options:**
```
1. Cost Transparency
   - Display token usage and costs in UI
   - Budget alerts and limits
   - Cost optimization tips

2. Model Selection
   - Support multiple models (GPT-4o, GPT-4o-mini, Claude)
   - Let users choose cost vs. quality
   - Recommend cheaper models for simple queries

3. Optimization
   - Cache responses where appropriate
   - Implement prompt compression
   - Use smaller models for routing/classification

4. Alternative Models
   - Support local models (Ollama, llama.cpp)
   - Zero-cost option for offline use
   - Hybrid approach (local for simple, API for complex)
```

### 8. Limited by Electron's Capabilities

**Downside:**
- Cannot use browser-only APIs (if needed)
- Electron version locks Node.js and Chromium versions
- Potential compatibility issues with Mastra dependencies

**Trade-off:**
- **Cloud + Web:** Latest web standards, broader compatibility
- **Embedded + Electron:** Desktop integration, but version constraints

**Mitigation Options:**
```
1. Regular Electron Updates
   - Stay current with Electron releases
   - Test thoroughly before upgrading
   - Use LTS versions when available

2. Polyfills and Compatibility
   - Use webpack polyfills for Node.js APIs
   - Test Mastra compatibility before updates
   - Maintain compatibility matrix

3. Feature Detection
   - Gracefully degrade unsupported features
   - Provide alternatives when needed
```

---

## Recommendations

### 1. Adopt Embedded Architecture for AI SQL Editor

**Reasoning:**
- Data privacy is paramount for SQL editors (database credentials, queries)
- Offline functionality is valuable for developers
- Cost predictability (users control API costs)
- Competitive differentiation (privacy-first positioning)

**Confidence Level:** High

### 2. Implement Hybrid Approach (Recommended)

**Architecture:**
```
Primary: Embedded agents in Electron main process
Optional: Cloud sync for premium users (encrypted)
Fallback: Support both @mastra/core and @mastra/client-js
```

**Benefits:**
- Best of both worlds
- Upsell opportunity (cloud sync as premium feature)
- Flexibility for different user segments

**Implementation:**
```typescript
// Support both modes
interface AgentMode {
  type: 'embedded' | 'cloud';
  config: EmbeddedConfig | CloudConfig;
}

class AgentService {
  private mode: AgentMode;

  async initialize(mode: AgentMode) {
    if (mode.type === 'embedded') {
      // Use @mastra/core
      this.initializeEmbedded(mode.config);
    } else {
      // Use @mastra/client-js
      this.initializeCloud(mode.config);
    }
  }
}
```

### 3. Phase Implementation (Risk Mitigation)

**Phase 1 (MVP):** Single SQL Assistant agent, basic functionality
- Validate embedded architecture
- Test performance and UX
- Gather user feedback

**Phase 2 (Expansion):** Additional agents, advanced tools
- Query Optimizer agent
- Schema Designer agent
- Custom tool support

**Phase 3 (Polish):** Optimization, advanced features
- Local model support (Ollama)
- Advanced memory management
- Performance tuning

**Phase 4 (Optional):** Hybrid cloud features
- Encrypted cloud sync
- Team collaboration
- Centralized management

### 4. Technical Decisions

#### Database Choice: SQLite (better-sqlite3)
- **Pros:** Lightweight, embedded, zero-config, synchronous API
- **Cons:** Limited concurrency (not an issue for desktop app)
- **Alternative:** LevelDB for key-value storage

#### Agent Framework: Mastra Core + Vercel AI SDK
- **Pros:** Official support, active development, 600+ models
- **Cons:** Relatively new framework
- **Alternative:** LangChain (more mature, larger ecosystem)

#### Security: Electron safeStorage + OS Keychain
- **Pros:** Native encryption, OS integration, secure
- **Cons:** Requires Electron 16+ (we're on 36, so OK)

#### Update Strategy: Electron auto-updater
- **Pros:** Seamless updates, background downloads
- **Cons:** Requires code signing, update server

### 5. Success Metrics

**Technical Metrics:**
- Agent response time: < 2 seconds (p95)
- IPC overhead: < 10ms (p99)
- Memory usage: < 500MB per agent
- Database size: < 100MB for 10,000 messages

**User Metrics:**
- Onboarding completion rate: > 70%
- Daily active users (DAU): Track growth
- Feature usage: Agent switching, history, tools
- Support ticket volume: < 5% related to agent issues

**Business Metrics:**
- Conversion rate (free to premium): > 5%
- User retention (30-day): > 40%
- API cost per user: < $2/month
- App bundle size: < 200MB

### 6. Risk Prioritization

**High Priority Risks (Address First):**
1. API key management security
2. User onboarding friction
3. Resource consumption

**Medium Priority Risks (Monitor):**
1. Bundle size
2. Support complexity
3. Update delivery

**Low Priority Risks (Accept):**
1. Cross-device sync limitations
2. Analytics limitations

### 7. Development Timeline

**Aggressive (8 weeks):**
- Suitable for experienced team, simple agent requirements
- Focus on MVP, defer advanced features

**Moderate (12 weeks) - RECOMMENDED:**
- Balanced approach with testing and polish
- Time for user feedback incorporation
- Includes basic security and performance optimization

**Conservative (16 weeks):**
- Comprehensive testing and documentation
- Multiple agent types
- Advanced features (local models, hybrid cloud)

### 8. Go/No-Go Decision Criteria

**GO if:**
- Data privacy is a top user concern
- Target users are developers/technical professionals
- Offline functionality provides competitive advantage
- Team has Electron and Node.js expertise
- Budget allows 12+ weeks development

**NO-GO if:**
- Rapid iteration speed is critical
- Target users expect instant onboarding
- Cross-device sync is essential
- Limited development resources (< 8 weeks)
- Need centralized analytics for product decisions

---

## Appendices

### Appendix A: Package Comparison

| Feature | @mastra/client-js | @mastra/core |
|---------|------------------|--------------|
| **Deployment** | Cloud-based | Self-hosted |
| **Network** | Required | Only for LLM API |
| **Bundle Size** | ~2MB | ~50-100MB |
| **Configuration** | Simple (URL + key) | Complex (agents, tools) |
| **Privacy** | Data sent to cloud | Data stays local |
| **Cost** | Cloud API fees | Only LLM API fees |
| **Customization** | Limited | Full control |
| **Updates** | Instant | App updates |
| **Offline** | No | Partial (with local LLM) |

### Appendix B: Memory Usage Estimates

```
Base Electron App:        ~100MB
@mastra/core + deps:       ~50MB
Single Agent (loaded):     ~20MB
SQLite database (10k msg): ~10MB
React UI:                  ~30MB
Total Runtime:            ~210MB

Compared to current app:   ~160MB
Increase:                   ~50MB (31%)
```

### Appendix C: Supported LLM Providers

Mastra supports 600+ models via model router or Vercel AI SDK:

**Direct Support (Model Router):**
- OpenAI (GPT-4o, GPT-4o-mini, o1, o3)
- Anthropic (Claude Sonnet, Opus, Haiku)
- Google (Gemini Pro, Flash)
- Cohere, Mistral, Groq, etc.

**Local Models (via Ollama):**
- Llama 3, Mistral, Mixtral
- Code Llama, Phi, etc.
- Zero API costs, full offline

**Configuration:**
```typescript
// Using OpenAI
model: 'openai/gpt-4o'

// Using Vercel AI SDK
model: openai('gpt-4o')

// Using local Ollama
model: 'ollama/llama3'
```

### Appendix D: Storage Schema

```sql
-- Conversations table
CREATE TABLE conversations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  agent_name TEXT NOT NULL,
  role TEXT NOT NULL,           -- 'user' | 'assistant' | 'system'
  content TEXT NOT NULL,
  timestamp INTEGER NOT NULL,   -- Unix timestamp
  session_id TEXT,              -- Group related messages
  metadata TEXT,                -- JSON: {tokens, cost, tools, etc.}

  INDEX idx_agent_timestamp (agent_name, timestamp DESC),
  INDEX idx_session (session_id)
);

-- Agent state (optional)
CREATE TABLE agent_state (
  agent_name TEXT PRIMARY KEY,
  state TEXT NOT NULL,          -- JSON serialized state
  updated_at INTEGER NOT NULL
);

-- Configuration
CREATE TABLE config (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);
```

### Appendix E: Tool Example

```typescript
// electron/services/tools/queryAnalyzer.ts

import { createTool } from '@mastra/core/tools';
import { z } from 'zod';

export const queryAnalyzerTool = createTool({
  id: 'queryAnalyzer',
  description: 'Analyzes SQL queries for syntax errors and potential issues',

  inputSchema: z.object({
    query: z.string().describe('The SQL query to analyze'),
    dialect: z.enum(['postgres', 'mysql', 'sqlite', 'mssql'])
      .default('postgres')
      .describe('SQL dialect'),
  }),

  execute: async ({ context, mastra }) => {
    const { query, dialect } = context;

    // Implement SQL parsing and validation logic
    // This is a simplified example
    const result = {
      valid: true,
      warnings: [],
      suggestions: [],
      complexity: 'medium',
    };

    // Example validation
    if (query.toLowerCase().includes('select *')) {
      result.warnings.push('Avoid SELECT *, specify columns explicitly');
    }

    if (!query.toLowerCase().includes('where') &&
        query.toLowerCase().includes('delete')) {
      result.warnings.push('DELETE without WHERE clause will remove all rows');
      result.valid = false;
    }

    return {
      result,
      message: result.valid
        ? 'Query is valid'
        : 'Query has issues, see warnings',
    };
  },
});
```

### Appendix F: References

**Mastra Documentation:**
- Agents Overview: https://mastra.ai/docs/agents/overview
- Using Tools: https://mastra.ai/docs/agents/tools
- Agent Memory: https://mastra.ai/docs/agents/memory
- Runtime Context: https://mastra.ai/docs/agents/runtime-context

**Electron Documentation:**
- IPC: https://www.electronjs.org/docs/latest/tutorial/ipc
- Security: https://www.electronjs.org/docs/latest/tutorial/security
- Safe Storage: https://www.electronjs.org/docs/latest/api/safe-storage

**Related Technologies:**
- Vercel AI SDK: https://sdk.vercel.ai/docs
- better-sqlite3: https://github.com/WiseLibs/better-sqlite3
- Zod: https://zod.dev

---

## Conclusion

Embedding Mastra AI agents directly within Electron is **technically feasible and strategically sound** for an AI SQL Editor application. The primary benefits—data privacy, offline functionality, and cost control—align well with the target use case. While there are trade-offs (user onboarding friction, limited cross-device sync), these can be mitigated through thoughtful UX design and optional hybrid features.

**Recommendation: PROCEED** with embedded architecture using a phased approach, starting with a single SQL Assistant agent and expanding based on user feedback.

**Key Success Factors:**
1. Robust API key management (security)
2. Clear onboarding experience (UX)
3. Comprehensive logging and diagnostics (support)
4. Regular updates with auto-updater (maintenance)
5. Optional cloud sync for premium users (monetization)

**Next Steps:**
1. Validate technical approach with proof-of-concept (2 weeks)
2. User research on API key onboarding flow
3. Finalize agent specifications (instructions, tools)
4. Begin Phase 1 implementation (foundation setup)
