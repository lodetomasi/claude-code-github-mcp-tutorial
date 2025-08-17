# 🔄 GitHub Actions Integration
## Automate Everything with AI

---

### GitHub Actions + Claude Code Architecture

```
GitHub Repository
├── Issue Created/Updated
│   └── Webhook Trigger
├── GitHub Actions Workflow
│   ├── Runner Environment
│   │   ├── Claude Code Action
│   │   ├── Repository Context
│   │   └── MCP Server Access
│   └── AI Processing
│       ├── Issue Analysis
│       ├── Code Generation
│       ├── Testing
│       └── PR Creation
└── Automated Outcomes
    ├── Pull Request
    ├── Code Review
    └── Documentation
```

---

### 🚀 Quick Setup Methods

#### Method 1: One-Command Setup (Recommended)
```bash
# Automatic GitHub app installation
claude /install-github-app

# Follows interactive prompts:
# 1. Creates GitHub App
# 2. Installs to repositories  
# 3. Sets up required secrets
# 4. Configures workflow files
```

#### Method 2: Manual GitHub App Setup
1. **Create GitHub App**
   - Go to Settings → Developer settings → GitHub Apps
   - Click "New GitHub App"
   - Set permissions and webhook events

2. **Install App to Repositories**
   - Select repositories for integration
   - Configure app permissions

3. **Add Secrets to Repository**
   ```bash
   gh secret set ANTHROPIC_API_KEY --body "sk-ant-your-key"
   gh secret set GITHUB_TOKEN --body "ghp-your-token"
   ```

---

### 📋 Workflow Configuration Files

#### Basic Claude Code Workflow
`.github/workflows/claude-assistant.yml`
```yaml
name: Claude Code Assistant
on:
  issues:
    types: [opened, edited]
  issue_comment:
    types: [created, edited]
  pull_request:
    types: [opened, edited]

jobs:
  claude-assist:
    runs-on: ubuntu-latest
    permissions:
      issues: write
      pull-requests: write
      contents: write
      
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4
      
    - name: Claude Code Action
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        github_token: ${{ secrets.GITHUB_TOKEN }}
        enableAllProjectMcpServers: true
        prompt: |
          Analyze this issue and provide implementation.
          Follow project standards in CLAUDE.md.
          Create comprehensive solution with tests.
```

#### Advanced Workflow with Custom Triggers
```yaml
name: Advanced Claude Integration
on:
  issues:
    types: [opened, edited, labeled]
  issue_comment:
    types: [created]
  workflow_dispatch:
    inputs:
      custom_prompt:
        description: 'Custom instruction for Claude'
        required: true
        type: string

jobs:
  conditional-claude:
    if: contains(github.event.issue.labels.*.name, 'claude-assist') || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
        
    - name: Setup Node.js for MCP
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        
    - name: Install MCP Dependencies
      run: |
        npm install -g @composio/mcp@latest
        npm install -g @zilliz/claude-context-mcp@latest
        
    - name: Claude Code with Custom Prompt
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        github_token: ${{ secrets.GITHUB_TOKEN }}
        prompt: ${{ github.event.inputs.custom_prompt || 'Implement the requested feature with full testing and documentation' }}
        timeout: 300
        max_iterations: 5
```

---

### 🎯 Trigger Patterns and Use Cases

#### @claude Mention Triggers
```yaml
# Responds to "@claude" mentions in issues/PRs
on:
  issue_comment:
    types: [created]
    
jobs:
  claude-mention:
    if: contains(github.event.comment.body, '@claude')
    steps:
    - name: Extract command
      run: |
        COMMAND=$(echo "${{ github.event.comment.body }}" | grep -o '@claude.*')
        echo "CLAUDE_COMMAND=$COMMAND" >> $GITHUB_ENV
        
    - name: Execute Claude Command
      uses: anthropics/claude-code-action@v1
      with:
        prompt: ${{ env.CLAUDE_COMMAND }}
```

#### Label-Based Automation
```yaml
# Triggers on specific labels
on:
  issues:
    types: [labeled]
    
jobs:
  label-actions:
    strategy:
      matrix:
        include:
        - label: "bug"
          prompt: "Analyze this bug report and create a fix with tests"
        - label: "feature-request" 
          prompt: "Implement this feature request with documentation"
        - label: "refactor"
          prompt: "Refactor the mentioned code for better maintainability"
          
    if: contains(github.event.label.name, matrix.label)
    steps:
    - uses: anthropics/claude-code-action@v1
      with:
        prompt: ${{ matrix.prompt }}
```

---

### 🔧 Advanced Configuration Options

#### Multi-Provider Setup
```yaml
name: Multi-Provider Claude
jobs:
  claude-anthropic:
    if: contains(github.event.issue.labels.*.name, 'claude-direct')
    steps:
    - uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        
  claude-bedrock:
    if: contains(github.event.issue.labels.*.name, 'claude-bedrock')
    steps:
    - uses: anthropics/claude-code-action@v1
      with:
        aws_access_key_id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws_secret_access_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws_region: us-east-1
        
  claude-vertex:
    if: contains(github.event.issue.labels.*.name, 'claude-vertex')
    steps:
    - uses: anthropics/claude-code-action@v1
      with:
        google_credentials: ${{ secrets.GOOGLE_CREDENTIALS }}
        google_project_id: ${{ secrets.GOOGLE_PROJECT_ID }}
```

#### Custom MCP Server Integration
```yaml
name: Custom MCP Integration
jobs:
  claude-with-mcp:
    steps:
    - name: Setup Custom MCP Servers
      run: |
        # Install custom MCP servers
        npm install -g @company/internal-mcp-server
        npm install -g database-mcp-server
        
    - name: Configure MCP Environment
      run: |
        echo '{"mcpServers": {"internal": {"command": "internal-mcp-server"}}}' > .mcp.json
        
    - name: Claude with Extended Context
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        enable_mcp_servers: true
        mcp_config_path: .mcp.json
```

---

### 📊 Real-World Workflow Examples

#### Example 1: Issue to PR Automation
```yaml
name: Issue to PR
on:
  issues:
    types: [opened]
    
jobs:
  create-implementation:
    if: contains(github.event.issue.labels.*.name, 'auto-implement')
    steps:
    - uses: actions/checkout@v4
    
    - name: Create Implementation Branch
      run: |
        git checkout -b feature/issue-${{ github.event.issue.number }}
        git push -u origin feature/issue-${{ github.event.issue.number }}
        
    - name: Claude Implementation
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        prompt: |
          Implement the feature described in issue #${{ github.event.issue.number }}.
          
          Requirements:
          - Follow coding standards in CLAUDE.md
          - Include comprehensive tests
          - Update documentation
          - Create detailed PR description
          
          Issue Details:
          Title: ${{ github.event.issue.title }}
          Body: ${{ github.event.issue.body }}
```

#### Example 2: Code Review Assistant
```yaml
name: PR Review Assistant
on:
  pull_request:
    types: [opened, synchronize]
    
jobs:
  claude-review:
    steps:
    - name: Code Analysis
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Review this pull request for:
          1. Security vulnerabilities
          2. Performance issues  
          3. Code quality and maintainability
          4. Test coverage
          5. Documentation completeness
          
          Provide specific, actionable feedback.
          
    - name: Post Review Comments
      uses: actions/github-script@v7
      with:
        script: |
          // Post review comments based on Claude's analysis
          const { data: review } = await github.rest.pulls.createReview({
            owner: context.repo.owner,
            repo: context.repo.repo,
            pull_number: context.issue.number,
            body: process.env.CLAUDE_REVIEW,
            event: 'COMMENT'
          });
```

#### Example 3: Documentation Generator
```yaml
name: Auto Documentation
on:
  push:
    paths: ['src/**/*.ts', 'src/**/*.js']
    
jobs:
  update-docs:
    steps:
    - name: Generate Documentation
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Analyze the changed code files and update documentation:
          
          1. Update API documentation for new/changed functions
          2. Update README if public interface changed
          3. Generate/update code examples
          4. Update CHANGELOG.md with changes
          
          Focus on clarity and completeness for developers.
```

---

### 🔍 Monitoring and Debugging

#### Workflow Debugging
```yaml
name: Debug Claude Integration
jobs:
  debug-claude:
    steps:
    - name: Enable Debug Logging
      run: echo "ACTIONS_STEP_DEBUG=true" >> $GITHUB_ENV
      
    - name: Claude with Debugging
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        debug: true
        log_level: verbose
        
    - name: Upload Debug Logs
      if: failure()
      uses: actions/upload-artifact@v4
      with:
        name: claude-debug-logs
        path: /tmp/claude-debug.log
```

#### Cost Monitoring
```yaml
- name: Track API Usage
  run: |
    echo "Workflow started at $(date)" >> usage.log
    echo "Issue: ${{ github.event.issue.title }}" >> usage.log
    
- name: Claude Code Action
  id: claude
  uses: anthropics/claude-code-action@v1
  # ... configuration
  
- name: Log Usage
  run: |
    echo "Tokens used: ${{ steps.claude.outputs.tokens_used }}" >> usage.log
    echo "Cost estimate: ${{ steps.claude.outputs.cost_estimate }}" >> usage.log
```

---

### 🚨 Security and Best Practices

#### Secret Management
```yaml
# Use GitHub secrets for sensitive data
secrets:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  
# Use OIDC for cloud providers (no long-lived secrets)
permissions:
  id-token: write
  contents: read
```

#### Rate Limiting and Quotas
```yaml
- name: Rate Limit Check
  run: |
    if [ ${{ github.event_name }} == "issue_comment" ]; then
      COMMENTS_COUNT=$(gh issue view ${{ github.event.issue.number }} --json comments --jq '.comments | length')
      if [ $COMMENTS_COUNT -gt 10 ]; then
        echo "Too many comments, skipping Claude response"
        exit 0
      fi
    fi
```

#### Approval Workflows
```yaml
name: Claude with Approval
jobs:
  request-approval:
    environment: claude-approval
    steps:
    - name: Request Manual Approval
      run: echo "Waiting for approval to run Claude Code"
      
  claude-execution:
    needs: request-approval
    steps:
    - uses: anthropics/claude-code-action@v1
```

---

*GitHub Actions integration complete! Ready for practical examples →*