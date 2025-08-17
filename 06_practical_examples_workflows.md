# 💼 Practical Examples & Workflows
## Real-World GitHub MCP Integration

---

### 🎯 Complete End-to-End Examples

#### Example 1: Feature Implementation Pipeline

**Scenario**: User creates GitHub issue requesting new authentication system

**GitHub Issue:**
```markdown
Title: Add OAuth2 authentication system
Labels: feature-request, high-priority

Description:
We need to implement OAuth2 authentication with:
- Google OAuth integration
- JWT token management  
- Protected route middleware
- User session handling
```

**Automated Workflow Response:**
```yaml
# .github/workflows/feature-implementation.yml
name: Feature Implementation
on:
  issues:
    types: [opened]
    
jobs:
  implement-feature:
    if: contains(github.event.issue.labels.*.name, 'feature-request')
    steps:
    - uses: actions/checkout@v4
    
    - name: Create Feature Branch
      run: |
        BRANCH_NAME="feature/issue-${{ github.event.issue.number }}-oauth2-auth"
        git checkout -b $BRANCH_NAME
        git push -u origin $BRANCH_NAME
        echo "BRANCH_NAME=$BRANCH_NAME" >> $GITHUB_ENV
        
    - name: Claude Implementation
      uses: anthropics/claude-code-action@v1
      with:
        anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
        prompt: |
          Implement OAuth2 authentication system based on issue #${{ github.event.issue.number }}.
          
          Requirements from issue:
          - Google OAuth integration
          - JWT token management
          - Protected route middleware  
          - User session handling
          
          Implementation guidelines:
          - Use TypeScript
          - Follow security best practices
          - Include comprehensive tests
          - Add proper error handling
          - Document all public APIs
          
          Project structure:
          - src/auth/ for authentication logic
          - src/middleware/ for route protection
          - tests/ for test files
          - docs/ for documentation
          
    - name: Run Tests
      run: npm test
      
    - name: Create Pull Request
      run: |
        gh pr create \
          --title "Implement OAuth2 authentication system (fixes #${{ github.event.issue.number }})" \
          --body "Automated implementation of OAuth2 authentication system as requested in issue #${{ github.event.issue.number }}. 
          
          ## Changes
          - ✅ Google OAuth integration
          - ✅ JWT token management  
          - ✅ Protected route middleware
          - ✅ User session handling
          - ✅ Comprehensive tests
          - ✅ Security measures
          
          ## Testing
          All tests pass. Ready for code review." \
          --head ${{ env.BRANCH_NAME }} \
          --base main
```

**Expected Implementation Result:**
```
📁 Project Structure Created:
├── src/auth/
│   ├── oauth.ts          # Google OAuth integration
│   ├── jwt.ts           # JWT token management
│   ├── session.ts       # Session handling
│   └── index.ts         # Auth module exports
├── src/middleware/
│   └── auth-guard.ts    # Route protection
├── tests/auth/
│   ├── oauth.test.ts
│   ├── jwt.test.ts
│   └── session.test.ts
└── docs/
    └── authentication.md # API documentation
```

---

#### Example 2: Bug Fix Automation

**GitHub Issue:**
```markdown
Title: Memory leak in user session cleanup
Labels: bug, critical

Description:
Users are reporting memory consumption increases over time.
Investigation shows user sessions are not being cleaned up properly.

Steps to reproduce:
1. Login multiple users
2. Let sessions expire
3. Monitor memory usage
4. Memory keeps growing

Expected: Expired sessions should be garbage collected
Actual: Sessions remain in memory indefinitely
```

**Automated Bug Fix Workflow:**
```yaml
name: Bug Fix Automation
on:
  issues:
    types: [opened]
    
jobs:
  analyze-and-fix:
    if: contains(github.event.issue.labels.*.name, 'bug')
    steps:
    - name: Code Analysis
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Analyze this bug report and provide a comprehensive fix:
          
          Bug: ${{ github.event.issue.title }}
          Description: ${{ github.event.issue.body }}
          
          Steps:
          1. Identify root cause in codebase
          2. Implement robust fix
          3. Add regression tests
          4. Update monitoring/logging
          5. Document the fix
          
          Focus on:
          - Memory management best practices
          - Proper cleanup patterns
          - Test coverage for edge cases
          - Performance considerations
```

**Generated Fix Example:**
```typescript
// src/auth/session-manager.ts - BEFORE (buggy)
class SessionManager {
  private sessions = new Map<string, Session>();
  
  createSession(userId: string): Session {
    const session = new Session(userId);
    this.sessions.set(session.id, session);
    return session;
  }
  
  // BUG: No cleanup mechanism!
}

// src/auth/session-manager.ts - AFTER (fixed)
class SessionManager {
  private sessions = new Map<string, Session>();
  private cleanupInterval: NodeJS.Timeout;
  
  constructor() {
    // Cleanup expired sessions every 5 minutes
    this.cleanupInterval = setInterval(() => {
      this.cleanupExpiredSessions();
    }, 5 * 60 * 1000);
  }
  
  createSession(userId: string): Session {
    const session = new Session(userId);
    this.sessions.set(session.id, session);
    return session;
  }
  
  private cleanupExpiredSessions(): void {
    const now = Date.now();
    for (const [sessionId, session] of this.sessions) {
      if (session.isExpired(now)) {
        this.sessions.delete(sessionId);
        session.destroy(); // Cleanup resources
      }
    }
  }
  
  destroy(): void {
    clearInterval(this.cleanupInterval);
    this.sessions.clear();
  }
}

// tests/auth/session-manager.test.ts - New regression tests
describe('SessionManager Memory Management', () => {
  test('should cleanup expired sessions', async () => {
    const manager = new SessionManager();
    
    // Create sessions that expire quickly
    const session1 = manager.createSession('user1');
    const session2 = manager.createSession('user2');
    
    // Mock time to make sessions expire
    jest.advanceTimersByTime(10 * 60 * 1000);
    
    // Trigger cleanup
    await manager.cleanupExpiredSessions();
    
    expect(manager.getActiveSessionCount()).toBe(0);
  });
});
```

---

#### Example 3: Code Review Assistant

**Pull Request Created:**
```markdown
Title: Add real-time chat feature
Files Changed:
- src/chat/websocket-handler.ts (new)
- src/chat/message-store.ts (new) 
- src/api/chat-routes.ts (new)
- package.json (dependencies updated)
```

**Automated Code Review:**
```yaml
name: Automated Code Review
on:
  pull_request:
    types: [opened, synchronize]
    
jobs:
  claude-review:
    steps:
    - name: Comprehensive Code Review  
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Perform a thorough code review of this pull request.
          
          Review criteria:
          1. **Security Analysis**
             - Input validation and sanitization
             - Authentication/authorization
             - XSS/injection vulnerabilities
             - Data exposure risks
             
          2. **Performance Review**
             - Algorithm efficiency
             - Memory usage patterns
             - Database query optimization
             - Caching strategies
             
          3. **Code Quality**
             - SOLID principles adherence
             - Error handling completeness
             - Code readability and maintainability
             - TypeScript best practices
             
          4. **Testing Assessment**
             - Test coverage completeness
             - Edge case handling
             - Integration test adequacy
             - Mock usage appropriateness
             
          5. **Documentation Check**
             - API documentation completeness
             - Code comments quality
             - README updates needed
             - Changelog entries
             
          Provide specific, actionable feedback with code examples.
```

**Generated Review Comments:**
```markdown
## 🔍 Automated Code Review

### ✅ Strengths
- Good TypeScript type definitions
- Proper error handling in websocket connections
- Clean separation of concerns

### ⚠️ Security Concerns

**High Priority:**
```typescript
// src/chat/websocket-handler.ts:23
// ISSUE: No input validation on incoming messages
handleMessage(data: any) {
  this.messageStore.save(data); // Dangerous!
}

// SUGGESTED FIX:
import { z } from 'zod';

const MessageSchema = z.object({
  content: z.string().max(1000),
  userId: z.string().uuid(),
  chatId: z.string().uuid()
});

handleMessage(data: unknown) {
  const validated = MessageSchema.parse(data);
  this.messageStore.save(validated);
}
```

**Medium Priority:**
```typescript
// src/chat/message-store.ts:15
// ISSUE: No rate limiting on message storage
async save(message: Message) {
  return this.db.messages.create(message); // Could be abused
}

// SUGGESTED FIX: Add rate limiting
async save(message: Message, userId: string) {
  await this.rateLimiter.checkLimit(userId, '10/minute');
  return this.db.messages.create(message);
}
```

### 🚀 Performance Recommendations

```typescript
// src/chat/message-store.ts:32
// ISSUE: N+1 query problem
async getMessagesWithUsers(chatId: string) {
  const messages = await this.db.messages.findMany({
    where: { chatId }
  });
  
  // This creates N additional queries!
  for (const message of messages) {
    message.user = await this.db.users.findUnique({
      where: { id: message.userId }
    });
  }
  return messages;
}

// SUGGESTED FIX: Use proper joins
async getMessagesWithUsers(chatId: string) {
  return this.db.messages.findMany({
    where: { chatId },
    include: { user: true } // Single query with join
  });
}
```

### 📝 Missing Tests

Please add tests for:
1. Websocket connection error handling
2. Message rate limiting behavior  
3. Database connection failures
4. Invalid message format handling

### 📚 Documentation Needed

- API documentation for new chat endpoints
- WebSocket event documentation
- Database schema changes in migration docs
```

---

#### Example 4: Repository Maintenance Automation

**Scheduled Maintenance Workflow:**
```yaml
name: Weekly Repository Maintenance
on:
  schedule:
    - cron: '0 9 * * MON'  # Every Monday at 9 AM
  workflow_dispatch:  # Manual trigger

jobs:
  repository-health:
    steps:
    - name: Comprehensive Repository Analysis
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Perform weekly repository maintenance and health check:
          
          1. **Dependency Analysis**
             - Check for outdated packages
             - Identify security vulnerabilities
             - Suggest upgrade paths
             
          2. **Code Quality Review**
             - Identify code smells
             - Find unused imports/variables
             - Suggest refactoring opportunities
             
          3. **Performance Analysis** 
             - Analyze bundle sizes
             - Identify performance bottlenecks
             - Suggest optimizations
             
          4. **Documentation Audit**
             - Check for outdated documentation
             - Identify missing docs
             - Suggest improvements
             
          5. **Test Coverage Analysis**
             - Identify untested code paths
             - Suggest additional test cases
             - Check test quality
             
          6. **Security Audit**
             - Scan for security issues
             - Check for hardcoded secrets
             - Validate security practices
             
          Create issues for any problems found with specific action items.
```

**Generated Maintenance Report:**
```markdown
# 📊 Weekly Repository Health Report

## 🚨 Critical Issues (Create Issues)

### Security Vulnerabilities
- `lodash@4.17.15` has known vulnerability (CVE-2021-23337)
- Hardcoded API key in `src/config/database.ts:12`

### Outdated Dependencies  
- `react@17.0.2` → `react@18.2.0` (major version behind)
- `typescript@4.5.0` → `typescript@5.3.0` (2 major versions)

## ⚠️ Medium Priority Issues

### Code Quality
- 15 unused imports across 8 files
- Duplicate code in authentication modules
- Missing error handling in async functions

### Performance
- Bundle size increased 23% since last month
- Inefficient re-renders in user dashboard
- Unoptimized database queries in reports

## ✅ Good Practices Observed

- Test coverage maintained at 85%
- Security headers properly configured
- Documentation up-to-date for public APIs

## 📋 Recommended Actions

1. **Immediate (This Week)**
   - [ ] Update lodash to latest version
   - [ ] Remove hardcoded API key, use environment variable
   - [ ] Update React to v18

2. **Short Term (Next 2 Weeks)**
   - [ ] Refactor duplicate authentication code
   - [ ] Optimize bundle size (target: reduce by 15%)
   - [ ] Add missing error handling

3. **Long Term (Next Month)**
   - [ ] Database query optimization project
   - [ ] Comprehensive TypeScript upgrade
   - [ ] Performance monitoring implementation
```

---

### 🔄 Multi-Repository Management

#### Cross-Repository Dependency Updates
```yaml
name: Sync Dependencies Across Repos
on:
  workflow_dispatch:
    inputs:
      package_name:
        description: 'Package to update'
        required: true
      new_version:
        description: 'New version'
        required: true

jobs:
  update-across-repos:
    strategy:
      matrix:
        repo: [repo1, repo2, repo3, shared-lib]
    steps:
    - name: Update Package Across Organization
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Update ${{ github.event.inputs.package_name }} to version ${{ github.event.inputs.new_version }} 
          across repository ${{ matrix.repo }}.
          
          Steps:
          1. Check if package is used in this repo
          2. Update package.json if needed
          3. Update any affected code/imports
          4. Run tests to ensure compatibility
          5. Create PR with comprehensive changelog
          
          Focus on backward compatibility and breaking change analysis.
```

---

### 📈 Analytics and Monitoring

#### Development Metrics Dashboard
```yaml
name: Generate Development Metrics
on:
  schedule:
    - cron: '0 0 1 * *'  # Monthly

jobs:
  metrics-analysis:
    steps:
    - name: Generate Monthly Metrics Report
      uses: anthropics/claude-code-action@v1
      with:
        prompt: |
          Generate comprehensive development metrics report:
          
          1. **Code Metrics**
             - Lines of code changes
             - File additions/deletions
             - Code complexity trends
             
          2. **Development Velocity**
             - Issues opened/closed
             - PR merge time analysis
             - Feature delivery timeline
             
          3. **Quality Metrics**
             - Bug introduction rate
             - Test coverage trends
             - Code review feedback patterns
             
          4. **Team Productivity**
             - Contributor activity
             - Knowledge sharing patterns
             - Collaboration metrics
             
          Create visual charts and actionable insights.
          Format as GitHub Issues with monthly goals.
```

---

*Practical examples complete! Next: Advanced troubleshooting →*