# 📋 Prerequisites & Setup
## Get Ready for GitHub MCP Integration

---

### System Requirements

#### ✅ Essential Software
- **Claude Code CLI** - Latest version (install from [claude.ai](https://claude.ai))
- **Node.js** - v18.0.0 or higher (for MCP servers)
- **Git** - v2.25+ (configured with your credentials)
- **GitHub Account** - With repository access permissions

#### 🔑 API Provider Setup
Choose your authentication method:

| Provider | Best For | Setup Complexity |
|----------|----------|------------------|
| **Anthropic API** | Direct access, fastest setup | ⭐ Easy |
| **AWS Bedrock** | Enterprise, compliance | ⭐⭐⭐ Complex |
| **Google Vertex AI** | GCP integration | ⭐⭐ Medium |

---

### Installation Verification

```bash
# Check Claude Code installation
claude --version
# Expected: claude-code version X.X.X

# Verify Node.js (required for MCP servers)
node --version
# Expected: v18.0.0 or higher

# Check Git configuration
git --version
git config --global user.name
git config --global user.email

# Optional: GitHub CLI
gh --version
gh auth status
```

---

### GitHub Token Setup

#### Step 1: Generate Personal Access Token
1. Go to **GitHub.com** → **Settings** → **Developer settings**
2. Click **Personal access tokens** → **Tokens (classic)**
3. Click **Generate new token (classic)**
4. Set expiration and select scopes:

**Required Permissions:**
```
✅ repo (Full control of private repositories)
  ├── repo:status (Access commit status)
  ├── repo_deployment (Access deployment status)  
  ├── public_repo (Access public repositories)
  └── repo:invite (Access repository invitations)

✅ workflow (Update GitHub Action workflows)

✅ read:org (Read org and team membership)

✅ user:email (Access user email addresses)
```

#### Step 2: Environment Variables
```bash
# Add to your shell profile (.bashrc, .zshrc, etc.)
export GITHUB_TOKEN="ghp_your_token_here"
export ANTHROPIC_API_KEY="sk-ant-your_key_here"

# Reload your shell
source ~/.bashrc  # or ~/.zshrc
```

---

### Claude Code Authentication

#### Method 1: Interactive Setup
```bash
claude auth login
# Follow prompts to enter API key
```

#### Method 2: Environment Variable
```bash
# Set in your shell profile
export ANTHROPIC_API_KEY="sk-ant-your_api_key_here"
```

#### Method 3: Config File
```bash
# Create Claude config directory
mkdir -p ~/.claude

# Add API key to config
echo '{"api_key": "sk-ant-your_key_here"}' > ~/.claude/config.json
```

---

### Pre-Installation Checklist

```
□ Claude Code CLI installed and authenticated
□ Node.js v18+ installed  
□ Git configured with user details
□ GitHub token generated with correct permissions
□ Environment variables set
□ Network access to github.com and api.anthropic.com
```

---

### Troubleshooting Common Issues

**Claude Code not found:**
```bash
# Install Claude Code CLI
curl -fsSL https://claude.ai/install.sh | sh
```

**Node.js version too old:**
```bash
# Install Node Version Manager
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18
```

**Git not configured:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

*Prerequisites complete! Ready for MCP server installation →*