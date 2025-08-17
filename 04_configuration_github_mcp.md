# 🎛️ Configuration & Authentication
## Make It Work Seamlessly

---

### MCP Configuration Architecture

```
Configuration Hierarchy:
┌─────────────────────────────────────────┐
│ User Scope (~/.claude/mcp_settings.json)|  ← Global settings
├─────────────────────────────────────────┤
│ Project Scope (.mcp.json)              |  ← Team-shared config  
├─────────────────────────────────────────┤
│ Local Scope (.claude/local_mcp.json)   |  ← Project-specific
└─────────────────────────────────────────┘
         ↓ (Higher priority overrides lower)
```

---

### 🔐 Authentication Methods

#### Method 1: Environment Variables (Recommended)
```bash
# Add to ~/.bashrc, ~/.zshrc, or ~/.profile
export GITHUB_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxx"
export ANTHROPIC_API_KEY="sk-ant-api03-xxxxxxxxxxxxxxxxxxxx"

# For multi-model setups
export OPENAI_API_KEY="sk-xxxxxxxxxxxxxxxxxxxx"
export GEMINI_API_KEY="xxxxxxxxxxxxxxxxxxxx"

# Reload shell
source ~/.bashrc
```

#### Method 2: Claude Config File
```bash
# Create Claude configuration
mkdir -p ~/.claude
cat > ~/.claude/config.json << EOF
{
  "api_key": "sk-ant-api03-xxxxxxxxxxxxxxxxxxxx",
  "mcp_settings": {
    "github_token": "ghp_xxxxxxxxxxxxxxxxxxxx"
  }
}
EOF
```

#### Method 3: Interactive Authentication
```bash
# Interactive setup for GitHub
claude /mcp
# Select GitHub → Follow OAuth flow

# Interactive setup for Claude
claude auth login
# Enter API key when prompted
```

---

### 📝 Configuration File Examples

#### `.mcp.json` (Team-Shared Configuration)
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@composio/mcp@latest", "setup", "github", "--client", "claude"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      },
      "timeout": 30000,
      "autoRestart": true
    },
    "claude-context": {
      "command": "npx", 
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "${OPENAI_API_KEY}",
        "MILVUS_TOKEN": "${MILVUS_TOKEN}"
      }
    }
  },
  "preferences": {
    "enableAllProjectMcpServers": true,
    "logLevel": "info"
  }
}
```

#### `CLAUDE.md` (Project Standards)
```markdown
# Claude Code Configuration

## Project Standards
- Use TypeScript for all new code
- Follow ESLint configuration in .eslintrc.js
- Write tests for all new features
- Use Conventional Commits format

## Code Review Criteria
- Security: Check for vulnerabilities
- Performance: Optimize for speed
- Maintainability: Clear, documented code
- Testing: Adequate test coverage

## Deployment Process
- Run `npm run test` before committing
- Use `npm run build` to verify builds
- Deploy via GitHub Actions workflow
```

---

### 🔧 Advanced Configuration Options

#### Server Transport Methods
```json
{
  "mcpServers": {
    "github-stdio": {
      "transport": "stdio",
      "command": "npx",
      "args": ["@composio/mcp@latest"]
    },
    "github-http": {
      "transport": "http", 
      "url": "https://mcp.composio.dev/github",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "github-sse": {
      "transport": "sse",
      "url": "https://mcp.composio.dev/sse/github",
      "reconnectInterval": 5000
    }
  }
}
```

#### Environment-Specific Configurations

**Development Environment:**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@composio/mcp@latest", "setup", "github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}",
        "DEBUG": "true",
        "LOG_LEVEL": "verbose"
      }
    }
  }
}
```

**Production Environment:**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx", 
      "args": ["@composio/mcp@latest", "setup", "github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}",
        "LOG_LEVEL": "error"
      },
      "timeout": 60000,
      "retries": 3
    }
  }
}
```

---

### 🔒 Security Best Practices

#### Token Security
```bash
# Use .env files (add to .gitignore)
echo "GITHUB_TOKEN=ghp_your_token" > .env
echo ".env" >> .gitignore

# Use dedicated service accounts
# Create GitHub App instead of personal tokens for production
```

#### Permission Scoping
```bash
# Minimal permissions for read-only operations
# repo:status, public_repo, read:org

# Full permissions for automation
# repo, workflow, admin:repo_hook
```

#### Secrets Management
```bash
# For GitHub Actions
gh secret set ANTHROPIC_API_KEY
gh secret set GITHUB_TOKEN

# For local development
echo 'export GITHUB_TOKEN="$(security find-generic-password -s github-token -w)"' >> ~/.bashrc
```

---

### 📊 Configuration Verification

#### Test MCP Server Configuration
```bash
# List configured servers
claude mcp list

# Test server health
claude mcp status github

# Check authentication  
claude "What's my GitHub username?"

# Verify repository access
claude "List my repositories"

# Test code operations
claude "Show me the package.json from my main project"
```

#### Expected Verification Output
```bash
$ claude mcp list
┌─────────────────┬───────────┬─────────┬─────────────────────────────┐
│ Server Name     │ Transport │ Status  │ Command                     │
├─────────────────┼───────────┼─────────┼─────────────────────────────┤
│ github          │ stdio     │ active  │ npx @composio/mcp@latest    │
│ claude-context  │ stdio     │ active  │ npx @zilliz/claude-context  │
└─────────────────┴───────────┴─────────┴─────────────────────────────┘

$ claude "What's my GitHub username?"
Your GitHub username is: yourusername

$ claude "List my repositories" 
Here are your repositories:
1. awesome-project (public) - Main development repository
2. claude-integration (private) - MCP server configurations  
3. docs-site (public) - Documentation and tutorials
```

---

### 🔄 Dynamic Configuration Updates

#### Hot Reload Configuration
```bash
# Reload MCP configuration without restart
claude mcp reload

# Update specific server
claude mcp restart github

# Add new server dynamically  
claude mcp add new-server -- npx new-server@latest
```

#### Configuration Validation
```bash
# Validate configuration file
claude mcp validate .mcp.json

# Test configuration
claude mcp test github
```

---

*Configuration complete! Ready for GitHub Actions integration →*