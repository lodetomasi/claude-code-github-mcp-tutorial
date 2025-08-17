# 🔧 Troubleshooting & Advanced Tips
## Master GitHub MCP Integration

---

### 🚨 Common Issues & Solutions

#### Issue 1: MCP Server Connection Failures

**Symptoms:**
```bash
$ claude "List my repositories"
Error: MCP server 'github' is not responding
Connection timeout after 30 seconds
```

**Diagnosis Steps:**
```bash
# Check server status
claude mcp status github
claude mcp logs github

# Test connectivity
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# Check environment variables
echo $GITHUB_TOKEN | wc -c  # Should be ~40 characters
echo $ANTHROPIC_API_KEY | wc -c  # Should be ~100+ characters
```

**Solutions:**
```bash
# Solution 1: Restart MCP server
claude mcp restart github

# Solution 2: Reinstall with debug mode
claude mcp remove github
claude mcp add github --env DEBUG=true --env GITHUB_TOKEN=$GITHUB_TOKEN \
  -- npx @composio/mcp@latest setup github --client claude

# Solution 3: Check firewall/proxy
export https_proxy=http://your-proxy:8080
export HTTPS_PROXY=http://your-proxy:8080
```

---

#### Issue 2: GitHub Actions Workflow Failures

**Symptoms:**
```yaml
Error: Input required and not supplied: anthropic_api_key
Error: The runner has received a shutdown signal
```

**Debug Workflow:**
```yaml
name: Debug GitHub Actions
jobs:
  debug:
    steps:
    - name: Environment Debug
      run: |
        echo "Runner OS: $RUNNER_OS"
        echo "GitHub Event: ${{ github.event_name }}"
        echo "Repository: ${{ github.repository }}"
        echo "Secrets available:"
        echo "- ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY != '' }}"
        echo "- GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN != '' }}"
        
    - name: API Connectivity Test
      run: |
        # Test Anthropic API
        curl -H "Authorization: Bearer ${{ secrets.ANTHROPIC_API_KEY }}" \
             -H "Content-Type: application/json" \
             https://api.anthropic.com/v1/complete
             
        # Test GitHub API  
        curl -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
             https://api.github.com/user
```

**Common Fixes:**
```bash
# Fix 1: Verify secrets are set
gh secret list

# Fix 2: Update secret values
gh secret set ANTHROPIC_API_KEY --body "sk-ant-your-new-key"

# Fix 3: Check repository permissions
gh api repos/:owner/:repo/actions/permissions
```

---

#### Issue 3: Token Permission Errors

**Symptoms:**
```
Error: Resource not accessible by integration
Error: You don't have permission to access this resource
```

**Permission Debugging:**
```bash
# Check current token permissions
curl -H "Authorization: token $GITHUB_TOKEN" \
     -H "Accept: application/vnd.github.v3+json" \
     https://api.github.com/user | jq '.scopes'

# Test specific permissions
curl -H "Authorization: token $GITHUB_TOKEN" \
     https://api.github.com/repos/owner/repo/actions/workflows
```

**Required Permissions Matrix:**
```
┌─────────────────────┬─────────┬──────────┬───────────┬─────────────┐
│ Operation           │ repo    │ workflow │ read:org  │ admin:repo  │
├─────────────────────┼─────────┼──────────┼───────────┼─────────────┤
│ Read repositories   │ ✅      │          │           │             │
│ Create issues       │ ✅      │          │           │             │
│ Create PRs          │ ✅      │          │           │             │
│ Modify workflows    │ ✅      │ ✅       │           │             │
│ Access org repos    │ ✅      │          │ ✅        │             │
│ Manage webhooks     │         │          │           │ ✅          │
└─────────────────────┴─────────┴──────────┴───────────┴─────────────┘
```

---

#### Issue 4: Rate Limiting Problems

**Symptoms:**
```
Error: API rate limit exceeded for user ID xxxxxx
Retry-After: 3600
```

**Rate Limit Monitoring:**
```bash
# Check current rate limit status
curl -H "Authorization: token $GITHUB_TOKEN" \
     https://api.github.com/rate_limit | jq

# Expected output:
{
  "rate": {
    "limit": 5000,
    "remaining": 4999,
    "reset": 1640995200
  }
}
```

**Rate Limiting Solutions:**
```yaml
# Add rate limiting to workflows
- name: Rate Limit Check
  run: |
    REMAINING=$(curl -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
                     https://api.github.com/rate_limit | jq '.rate.remaining')
    
    if [ $REMAINING -lt 100 ]; then
      echo "Rate limit low: $REMAINING requests remaining"
      echo "Waiting for reset..."
      sleep 60
    fi

# Use GitHub App tokens (higher limits)
- name: Get GitHub App Token
  id: app-token
  uses: actions/create-github-app-token@v1
  with:
    app-id: ${{ vars.APP_ID }}
    private-key: ${{ secrets.PRIVATE_KEY }}
    
- name: Use App Token
  uses: anthropics/claude-code-action@v1
  with:
    github_token: ${{ steps.app-token.outputs.token }}
```

---

### 🔍 Advanced Debugging Techniques

#### MCP Server Debugging

**Enable Verbose Logging:**
```bash
# Set debug environment variables
export DEBUG=mcp:*
export MCP_CLAUDE_DEBUG=true
export LOG_LEVEL=debug

# Restart with debugging
claude mcp restart github
```

**Custom Debug MCP Server:**
```javascript
// debug-mcp-server.js
const { Server } = require('@modelcontextprotocol/sdk/server/index.js');

const server = new Server(
  { name: 'debug-server', version: '1.0.0' },
  { capabilities: { tools: {} } }
);

server.setRequestHandler('tools/list', async () => {
  console.log('Tools list requested');
  return { tools: [] };
});

server.setRequestHandler('tools/call', async (request) => {
  console.log('Tool called:', JSON.stringify(request, null, 2));
  return { content: [{ type: 'text', text: 'Debug response' }] };
});

// Run: node debug-mcp-server.js
```

#### Network Troubleshooting

**Proxy Configuration:**
```bash
# Corporate proxy setup
export HTTP_PROXY=http://proxy.company.com:8080
export HTTPS_PROXY=http://proxy.company.com:8080
export NO_PROXY=localhost,127.0.0.1,.company.com

# Test proxy connectivity
curl --proxy $HTTP_PROXY https://api.github.com/user
```

**SSL Certificate Issues:**
```bash
# Disable SSL verification (development only)
export NODE_TLS_REJECT_UNAUTHORIZED=0

# Add custom CA certificates
export SSL_CERT_FILE=/path/to/company-ca.pem
export SSL_CERT_DIR=/etc/ssl/certs
```

---

### ⚡ Performance Optimization

#### MCP Server Performance

**Connection Pooling:**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@composio/mcp@latest"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}",
        "CONNECTION_POOL_SIZE": "10",
        "KEEP_ALIVE_TIMEOUT": "60000"
      }
    }
  }
}
```

**Caching Configuration:**
```json
{
  "mcpServers": {
    "claude-context": {
      "command": "npx",
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "CACHE_TTL": "3600",
        "CACHE_SIZE": "1000",
        "ENABLE_PERSISTENT_CACHE": "true"
      }
    }
  }
}
```

#### Claude Code Performance

**Optimize Context Usage:**
```bash
# Use specific file patterns
claude "Analyze only TypeScript files in src/auth/"

# Limit context scope
claude --context-limit 50000 "Review this specific function"

# Use incremental analysis
claude "Continue analysis from previous conversation"
```

**Parallel Processing:**
```yaml
# Process multiple repositories concurrently
strategy:
  matrix:
    repo: [repo1, repo2, repo3]
  max-parallel: 3
```

---

### 🛡️ Security Hardening

#### Token Security

**Rotate Tokens Regularly:**
```bash
#!/bin/bash
# rotate-github-token.sh

# Generate new token
NEW_TOKEN=$(gh auth token)

# Update in CI/CD
gh secret set GITHUB_TOKEN --body "$NEW_TOKEN"

# Update MCP configuration
claude mcp update github --env GITHUB_TOKEN="$NEW_TOKEN"

# Revoke old token
curl -X DELETE -H "Authorization: token $OLD_TOKEN" \
     https://api.github.com/applications/client_id/tokens/$OLD_TOKEN
```

**Least Privilege Access:**
```json
{
  "github_app": {
    "permissions": {
      "contents": "read",
      "issues": "write", 
      "pull_requests": "write",
      "metadata": "read"
    },
    "events": ["issues", "pull_request"]
  }
}
```

#### Audit Logging

**Enable Comprehensive Logging:**
```yaml
name: Security Audit
on: [push, pull_request]

jobs:
  audit:
    steps:
    - name: Log Security Events
      run: |
        echo "Event: ${{ github.event_name }}" >> security.log
        echo "Actor: ${{ github.actor }}" >> security.log
        echo "Repository: ${{ github.repository }}" >> security.log
        echo "Ref: ${{ github.ref }}" >> security.log
        echo "SHA: ${{ github.sha }}" >> security.log
        
    - name: Upload Audit Logs
      uses: actions/upload-artifact@v4
      with:
        name: security-audit-${{ github.run_id }}
        path: security.log
```

---

### 📊 Monitoring & Observability

#### Health Checks

**MCP Server Health Monitoring:**
```bash
#!/bin/bash
# mcp-health-check.sh

SERVERS=("github" "claude-context" "zen-mcp")

for server in "${SERVERS[@]}"; do
  status=$(claude mcp status $server)
  if [[ $status == *"active"* ]]; then
    echo "✅ $server: healthy"
  else
    echo "❌ $server: unhealthy - $status"
    claude mcp restart $server
  fi
done
```

**GitHub Actions Monitoring:**
```yaml
name: Monitor Claude Usage
on:
  workflow_run:
    workflows: ["*"]
    types: [completed]

jobs:
  metrics:
    steps:
    - name: Collect Metrics
      run: |
        echo "Workflow: ${{ github.event.workflow_run.name }}" >> metrics.log
        echo "Status: ${{ github.event.workflow_run.conclusion }}" >> metrics.log
        echo "Duration: ${{ github.event.workflow_run.run_time }}" >> metrics.log
        echo "API calls: $(jq '.api_calls' workflow_stats.json)" >> metrics.log
```

#### Cost Tracking

**API Usage Monitoring:**
```javascript
// cost-tracker.js
const usageLog = {
  anthropic: {
    requests: 0,
    tokens: 0,
    estimated_cost: 0
  },
  github: {
    requests: 0,
    rate_limit_remaining: 5000
  }
};

function trackAnthropicUsage(tokens) {
  usageLog.anthropic.requests++;
  usageLog.anthropic.tokens += tokens;
  // Claude 3.5 Sonnet: $3 per 1M input tokens, $15 per 1M output tokens
  usageLog.anthropic.estimated_cost += (tokens * 15) / 1000000;
}

function generateReport() {
  console.log('Monthly Usage Report:');
  console.log(`Anthropic: ${usageLog.anthropic.requests} requests`);
  console.log(`Tokens: ${usageLog.anthropic.tokens.toLocaleString()}`);
  console.log(`Estimated cost: $${usageLog.anthropic.estimated_cost.toFixed(2)}`);
}
```

---

### 🚀 Advanced Integration Patterns

#### Multi-Model Orchestration

**Use Different Models for Different Tasks:**
```yaml
jobs:
  code-analysis:
    steps:
    - name: Quick Analysis (Claude 3 Haiku)
      uses: anthropics/claude-code-action@v1
      with:
        model: claude-3-haiku-20240307
        prompt: "Quick code smell detection"
        
    - name: Deep Analysis (Claude 3.5 Sonnet)  
      if: steps.quick-analysis.outputs.issues_found > 0
      uses: anthropics/claude-code-action@v1
      with:
        model: claude-3-5-sonnet-20241022
        prompt: "Comprehensive code review and refactoring suggestions"
```

#### Custom MCP Server Development

**Build Organization-Specific MCP Server:**
```typescript
// company-mcp-server.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';

const server = new Server(
  { name: 'company-tools', version: '1.0.0' },
  { capabilities: { tools: {} } }
);

// Add company-specific tools
server.setRequestHandler('tools/list', async () => ({
  tools: [
    {
      name: 'deploy_to_staging',
      description: 'Deploy application to staging environment',
      inputSchema: {
        type: 'object',
        properties: {
          service: { type: 'string' },
          version: { type: 'string' }
        }
      }
    },
    {
      name: 'query_logs',
      description: 'Query application logs from Elasticsearch',
      inputSchema: {
        type: 'object', 
        properties: {
          query: { type: 'string' },
          timeframe: { type: 'string' }
        }
      }
    }
  ]
}));

// Implement tool handlers
server.setRequestHandler('tools/call', async (request) => {
  switch (request.params.name) {
    case 'deploy_to_staging':
      return await deployToStaging(request.params.arguments);
    case 'query_logs':
      return await queryLogs(request.params.arguments);
    default:
      throw new Error(`Unknown tool: ${request.params.name}`);
  }
});
```

---

### 📚 Best Practices Summary

#### Development Workflow
1. **Start Small**: Begin with basic issue-to-PR automation
2. **Iterate**: Add complexity gradually based on team needs
3. **Monitor**: Track usage, costs, and effectiveness
4. **Secure**: Follow security best practices from day one
5. **Document**: Maintain clear documentation for team

#### Production Deployment
1. **Environment Separation**: Different configs for dev/staging/prod
2. **Gradual Rollout**: Test with small repositories first
3. **Monitoring**: Comprehensive logging and alerting
4. **Backup Plans**: Manual override capabilities
5. **Team Training**: Ensure team understands the system

#### Continuous Improvement
1. **Regular Reviews**: Weekly assessment of automation effectiveness
2. **Feedback Loops**: Collect team feedback on AI suggestions
3. **Updates**: Keep MCP servers and actions updated
4. **Optimization**: Continuously optimize for cost and performance
5. **Innovation**: Experiment with new MCP servers and capabilities

---

*Troubleshooting complete! You're now ready to master GitHub MCP integration! 🚀*