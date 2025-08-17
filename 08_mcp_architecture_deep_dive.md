# 🏗️ MCP Architecture Deep Dive
## Understanding the Foundation

---

### 🧠 Model Context Protocol (MCP) Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP Ecosystem Overview                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │    Host     │    │   Client    │    │      Servers        │ │
│  │             │    │             │    │                     │ │
│  │ Claude Code │◄──►│ MCP Runtime │◄──►│ ┌─────────────────┐ │ │
│  │             │    │             │    │ │     GitHub      │ │ │
│  │ - Prompts   │    │ - Protocol  │    │ │    - Issues     │ │ │
│  │ - Context   │    │ - Transport │    │ │    - PRs        │ │ │
│  │ - Response  │    │ - Security  │    │ │    - Actions    │ │ │
│  │             │    │             │    │ └─────────────────┘ │ │
│  └─────────────┘    └─────────────┘    │ ┌─────────────────┐ │ │
│                                        │ │   Code Search   │ │ │
│                                        │ │    - Semantic   │ │ │
│                                        │ │    - Indexing   │ │ │
│                                        │ │    - Vector DB  │ │ │
│                                        │ └─────────────────┘ │ │
│                                        │ ┌─────────────────┐ │ │
│                                        │ │   File System  │ │ │
│                                        │ │    - Read/Write │ │ │
│                                        │ │    - Watch      │ │ │
│                                        │ │    - Sync       │ │ │
│                                        │ └─────────────────┘ │ │
│                                        └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

### 🔌 Transport Layer Details

#### 1. Standard I/O (stdio) Transport
```
┌─────────────────┐  JSON-RPC over  ┌─────────────────┐
│   Claude Code   │  stdin/stdout   │   MCP Server    │
│                 │◄──────────────►│                 │
│  Process A      │                 │   Process B     │
└─────────────────┘                 └─────────────────┘

Characteristics:
✅ Simple process-to-process communication
✅ Low latency, high throughput
✅ Built-in process lifecycle management
❌ Limited to local machine
❌ No load balancing capabilities
```

#### 2. HTTP Transport
```
┌─────────────────┐   HTTP/HTTPS    ┌─────────────────┐
│   Claude Code   │   POST/GET      │   MCP Server    │
│                 │◄──────────────►│                 │
│   HTTP Client   │   JSON-RPC      │   HTTP Server   │
└─────────────────┘                 └─────────────────┘

Characteristics:
✅ Network-based, can be remote
✅ Standard web protocols
✅ Load balancing and scaling
✅ Caching and middleware support
❌ Higher latency than stdio
❌ More complex error handling
```

#### 3. Server-Sent Events (SSE) Transport
```
┌─────────────────┐  SSE Connection ┌─────────────────┐
│   Claude Code   │                 │   MCP Server    │
│                 │◄────────────────│                 │
│   SSE Client    │  Real-time      │   SSE Endpoint  │
└─────────────────┘  Events         └─────────────────┘

Characteristics:
✅ Real-time bidirectional communication
✅ Automatic reconnection
✅ Event streaming capabilities
✅ Works through firewalls/proxies
❌ More complex implementation
❌ Browser compatibility considerations
```

---

### 🔧 MCP Protocol Specification

#### Message Format (JSON-RPC 2.0)
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "github_create_issue",
    "arguments": {
      "title": "Bug: Memory leak in session cleanup",
      "body": "Detailed description...",
      "labels": ["bug", "priority-high"]
    }
  },
  "id": "req-123"
}
```

#### Response Format
```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Created issue #42: Bug: Memory leak in session cleanup"
      },
      {
        "type": "resource",
        "resource": {
          "uri": "github://issues/42",
          "mimeType": "application/json"
        }
      }
    ]
  },
  "id": "req-123"
}
```

---

### 🛠️ Core MCP Capabilities

#### 1. Tools (Function Calling)
```typescript
interface Tool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}

// Example: GitHub Issue Creation Tool
const createIssueTool: Tool = {
  name: "github_create_issue",
  description: "Create a new GitHub issue",
  inputSchema: {
    type: "object",
    properties: {
      title: { type: "string", maxLength: 255 },
      body: { type: "string" },
      labels: { 
        type: "array", 
        items: { type: "string" }
      },
      assignees: {
        type: "array",
        items: { type: "string" }
      }
    },
    required: ["title", "body"]
  }
};
```

#### 2. Resources (Data Access)
```typescript
interface Resource {
  uri: string;
  name: string;
  description?: string;
  mimeType?: string;
}

// Example: Repository File Resource
const packageJsonResource: Resource = {
  uri: "github://repo/owner/project/blob/main/package.json",
  name: "package.json",
  description: "Project package configuration",
  mimeType: "application/json"
};
```

#### 3. Prompts (Reusable Templates)
```typescript
interface Prompt {
  name: string;
  description: string;
  arguments?: PromptArgument[];
}

// Example: Code Review Prompt
const codeReviewPrompt: Prompt = {
  name: "code_review",
  description: "Comprehensive code review template",
  arguments: [
    {
      name: "pull_request_url",
      description: "URL of the pull request to review",
      required: true
    },
    {
      name: "focus_areas", 
      description: "Specific areas to focus on (security, performance, etc.)",
      required: false
    }
  ]
};
```

---

### 🔍 GitHub MCP Server Implementation

#### Server Initialization
```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { GitHubAPI } from './github-api.js';

class GitHubMCPServer {
  private server: Server;
  private github: GitHubAPI;
  
  constructor() {
    this.server = new Server(
      {
        name: 'github-mcp-server',
        version: '1.0.0'
      },
      {
        capabilities: {
          tools: {},
          resources: {},
          prompts: {}
        }
      }
    );
    
    this.github = new GitHubAPI(process.env.GITHUB_TOKEN);
    this.setupHandlers();
  }
  
  private setupHandlers() {
    // Tool handlers
    this.server.setRequestHandler('tools/list', this.listTools.bind(this));
    this.server.setRequestHandler('tools/call', this.callTool.bind(this));
    
    // Resource handlers
    this.server.setRequestHandler('resources/list', this.listResources.bind(this));
    this.server.setRequestHandler('resources/read', this.readResource.bind(this));
    
    // Prompt handlers
    this.server.setRequestHandler('prompts/list', this.listPrompts.bind(this));
    this.server.setRequestHandler('prompts/get', this.getPrompt.bind(this));
  }
}
```

#### Tool Implementation Example
```typescript
async callTool(request: CallToolRequest): Promise<CallToolResult> {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case 'github_create_issue':
      return await this.createIssue(args);
    case 'github_list_repositories':
      return await this.listRepositories(args);
    case 'github_get_pull_request':
      return await this.getPullRequest(args);
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
}

private async createIssue(args: any): Promise<CallToolResult> {
  try {
    const issue = await this.github.issues.create({
      owner: args.owner,
      repo: args.repo,
      title: args.title,
      body: args.body,
      labels: args.labels || [],
      assignees: args.assignees || []
    });
    
    return {
      content: [
        {
          type: 'text',
          text: `✅ Created issue #${issue.number}: ${issue.title}`
        },
        {
          type: 'resource',
          resource: {
            uri: `github://issues/${issue.number}`,
            name: `Issue #${issue.number}`,
            mimeType: 'application/json'
          }
        }
      ]
    };
  } catch (error) {
    return {
      content: [
        {
          type: 'text',
          text: `❌ Failed to create issue: ${error.message}`
        }
      ],
      isError: true
    };
  }
}
```

---

### 🔐 Security & Authentication

#### Token Management Flow
```
┌─────────────────┐    1. Request    ┌─────────────────┐
│   Claude Code   │──────────────────►│   MCP Server    │
│                 │    with token    │                 │
└─────────────────┘                  └─────────────────┘
         ▲                                     │
         │                                     │ 2. Validate
         │                                     ▼
         │                            ┌─────────────────┐
         │ 4. Return result           │  GitHub API     │
         │                            │                 │
         └────────────────────────────│  - Check token  │
                  3. API call         │  - Verify perms │
                                     │  - Execute      │
                                     └─────────────────┘
```

#### Security Best Practices Implementation
```typescript
class SecureGitHubMCP {
  private validateToken(token: string): boolean {
    // Token format validation
    if (!token.startsWith('ghp_') && !token.startsWith('github_pat_')) {
      throw new Error('Invalid GitHub token format');
    }
    
    // Token expiration check
    const decoded = this.decodeToken(token);
    if (decoded.exp && decoded.exp < Date.now() / 1000) {
      throw new Error('Token has expired');
    }
    
    return true;
  }
  
  private sanitizeInput(input: any): any {
    // Remove potentially dangerous characters
    if (typeof input === 'string') {
      return input
        .replace(/[<>]/g, '') // Prevent XSS
        .replace(/[;&|`$]/g, '') // Prevent command injection
        .trim();
    }
    
    if (typeof input === 'object') {
      const sanitized: any = {};
      for (const [key, value] of Object.entries(input)) {
        sanitized[this.sanitizeInput(key)] = this.sanitizeInput(value);
      }
      return sanitized;
    }
    
    return input;
  }
  
  private async rateLimitCheck(userId: string): Promise<void> {
    const key = `rate_limit:${userId}`;
    const current = await this.redis.get(key) || 0;
    
    if (current >= 100) { // 100 requests per hour
      throw new Error('Rate limit exceeded');
    }
    
    await this.redis.incr(key);
    await this.redis.expire(key, 3600); // 1 hour
  }
}
```

---

### 📊 Performance & Scalability

#### Connection Pooling
```typescript
class GitHubAPIPool {
  private pool: GitHubAPI[] = [];
  private maxConnections = 10;
  private activeConnections = 0;
  
  async getConnection(): Promise<GitHubAPI> {
    if (this.pool.length > 0) {
      return this.pool.pop()!;
    }
    
    if (this.activeConnections < this.maxConnections) {
      this.activeConnections++;
      return new GitHubAPI(process.env.GITHUB_TOKEN);
    }
    
    // Wait for available connection
    return new Promise((resolve) => {
      const check = () => {
        if (this.pool.length > 0) {
          resolve(this.pool.pop()!);
        } else {
          setTimeout(check, 100);
        }
      };
      check();
    });
  }
  
  releaseConnection(connection: GitHubAPI): void {
    this.pool.push(connection);
  }
}
```

#### Caching Strategy
```typescript
class CachedGitHubMCP {
  private cache = new Map<string, CacheEntry>();
  private readonly TTL = 5 * 60 * 1000; // 5 minutes
  
  async getCachedResult<T>(
    key: string, 
    fetcher: () => Promise<T>
  ): Promise<T> {
    const cached = this.cache.get(key);
    
    if (cached && Date.now() - cached.timestamp < this.TTL) {
      return cached.data as T;
    }
    
    const result = await fetcher();
    this.cache.set(key, {
      data: result,
      timestamp: Date.now()
    });
    
    return result;
  }
  
  async listRepositories(args: any): Promise<any> {
    const cacheKey = `repos:${args.owner}:${JSON.stringify(args.filters)}`;
    
    return this.getCachedResult(cacheKey, async () => {
      return await this.github.repos.listForOwner({
        owner: args.owner,
        type: args.type || 'all',
        sort: args.sort || 'updated',
        per_page: args.per_page || 30
      });
    });
  }
}
```

---

### 🔄 Error Handling & Resilience

#### Retry Mechanism
```typescript
class ResilientGitHubMCP {
  private async withRetry<T>(
    operation: () => Promise<T>,
    maxRetries = 3,
    baseDelay = 1000
  ): Promise<T> {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        if (attempt === maxRetries) {
          throw error;
        }
        
        // Exponential backoff with jitter
        const delay = baseDelay * Math.pow(2, attempt - 1) + 
                     Math.random() * 1000;
        await this.sleep(delay);
      }
    }
    
    throw new Error('Max retries exceeded');
  }
  
  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
  
  async createIssue(args: any): Promise<CallToolResult> {
    return this.withRetry(async () => {
      return await this.github.issues.create(args);
    });
  }
}
```

#### Circuit Breaker Pattern
```typescript
class CircuitBreaker {
  private failures = 0;
  private lastFailTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  
  constructor(
    private threshold = 5,
    private timeout = 60000 // 1 minute
  ) {}
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailTime < this.timeout) {
        throw new Error('Circuit breaker is open');
      }
      this.state = 'half-open';
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess(): void {
    this.failures = 0;
    this.state = 'closed';
  }
  
  private onFailure(): void {
    this.failures++;
    this.lastFailTime = Date.now();
    
    if (this.failures >= this.threshold) {
      this.state = 'open';
    }
  }
}
```

---

*Architecture deep dive complete! You now understand the full MCP ecosystem! 🏗️*