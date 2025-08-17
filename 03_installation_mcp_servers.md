# ⚙️ MCP Server Installation
## Connect Claude Code to GitHub

---

### MCP Server Types Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     MCP Server Ecosystem                    │
├─────────────────────────────────────────────────────────────┤
│  GitHub Integration                                         │
│  ├── @composio/mcp ........................ Official        │
│  ├── steipete/claude-code-mcp ............. One-shot       │
│  └── GitHub Actions integration ........... Workflows      │
├─────────────────────────────────────────────────────────────┤
│  Code Analysis                                              │
│  ├── @zilliz/claude-context ............... Search         │
│  ├── zen-mcp-server ....................... Multi-model    │
│  └── mcp-claude-code ...................... Capabilities   │
└─────────────────────────────────────────────────────────────┘
```

---

### 🎯 Method 1: GitHub Official Integration (Recommended)

#### Step 1: Install Composio GitHub MCP
```bash
# Install official GitHub MCP server
claude mcp add github \
  --env GITHUB_TOKEN=$GITHUB_TOKEN \
  -- npx @composio/mcp@latest setup github --client claude
```

#### Step 2: Verify Installation
```bash
# Check MCP server status
claude mcp list

# Expected output:
# github: @composio/mcp@latest [active]
```

#### Step 3: Test Connection
```bash
# Test GitHub connectivity
claude "List my GitHub repositories"

# Should return your repo list
```

---

### 🔧 Method 2: Claude Code MCP Server

This method allows other MCP clients to use Claude Code as a tool.

#### Installation
```bash
# Add Claude Code as MCP server
claude mcp add claude-code-mcp \
  --env CLAUDE_CLI_PATH="/path/to/claude" \
  -- npx steipete/claude-code-mcp@latest
```

#### Configuration Options
```bash
# Environment variables
export CLAUDE_CLI_PATH="$(which claude)"  # Auto-detect Claude CLI
export MCP_CLAUDE_DEBUG="true"            # Enable debug logging
```

---

### 🔍 Method 3: Advanced Code Search Integration

#### Install Claude Context (Code Search)
```bash
# Requires OpenAI API for embeddings
claude mcp add claude-context \
  -e OPENAI_API_KEY=$OPENAI_API_KEY \
  -e MILVUS_TOKEN=$MILVUS_TOKEN \
  -- npx @zilliz/claude-context-mcp@latest
```

#### Benefits
- **Semantic Code Search** - Find code by meaning, not just keywords
- **Large Codebase Support** - Handle enterprise-scale repositories  
- **Context Awareness** - Entire codebase becomes searchable context

---

### 🚀 Method 4: Multi-Model Extended Context

#### Install Zen MCP Server
```bash
# Extended context with multiple AI models
claude mcp add zen-mcp \
  --env GEMINI_API_KEY=$GEMINI_API_KEY \
  --env OPENAI_API_KEY=$OPENAI_API_KEY \
  -- npx @beehiveinnovations/zen-mcp-server@latest
```

#### Capabilities
- **Extended Token Limits** - Gemini (1M tokens), O3 (200K tokens)
- **Model-Specific Strengths** - Different models for different tasks
- **Cost Optimization** - Use cheaper models for simple tasks

---

### 📊 Installation Verification Checklist

```bash
# 1. List all installed MCP servers
claude mcp list

# 2. Check server health
claude mcp status github

# 3. Test GitHub connection
claude "What's my GitHub username?"

# 4. Verify repository access  
claude "List issues in my main repository"

# 5. Test code operations
claude "Show me the README from my latest repository"
```

### Expected Output Examples

#### Successful MCP List:
```
Server Name    | Transport | Status  | Command
github         | stdio     | active  | npx @composio/mcp@latest
claude-context | stdio     | active  | npx @zilliz/claude-context-mcp@latest
```

#### Successful GitHub Test:
```
$ claude "List my repositories"

Here are your GitHub repositories:
1. my-awesome-project (public) - JavaScript
2. private-work-repo (private) - Python  
3. documentation-site (public) - Markdown
```

---

### 🔧 Installation Scope Options

#### Local Scope (Current Project Only)
```bash
# Install in current directory only
claude mcp add --scope local github -- npx @composio/mcp@latest
```

#### Project Scope (Team Shared)
```bash
# Creates .mcp.json for team sharing
claude mcp add --scope project github -- npx @composio/mcp@latest
```

#### User Scope (All Projects)
```bash
# Available across all your projects
claude mcp add --scope user github -- npx @composio/mcp@latest
```

---

### 🐛 Troubleshooting Installation Issues

#### MCP Server Not Starting
```bash
# Check logs
claude mcp logs github

# Restart server
claude mcp restart github

# Remove and reinstall
claude mcp remove github
claude mcp add github -- npx @composio/mcp@latest
```

#### GitHub Authentication Errors
```bash
# Verify token
echo $GITHUB_TOKEN

# Test token permissions
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# Re-authenticate
gh auth login
```

#### Node.js Module Issues
```bash
# Clear npm cache
npm cache clean --force

# Update Node.js
nvm install node --latest-npm

# Global install if needed
npm install -g @composio/mcp@latest
```

---

### 📈 Performance Optimization

#### Recommended Server Combination
```bash
# For most developers
claude mcp add github -- npx @composio/mcp@latest

# For large codebases  
claude mcp add claude-context -- npx @zilliz/claude-context-mcp@latest

# For advanced workflows
claude mcp add zen-mcp -- npx @beehiveinnovations/zen-mcp-server@latest
```

---

*Installation complete! Next: Configuration and authentication →*