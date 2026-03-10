# API Integration Guide

This guide provides detailed instructions for integrating the Master Control Center with VSCode Void, Antigravity IDE, and AnythingLLM.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [VSCode Void Integration](#vscode-void-integration)
- [Antigravity IDE Integration](#antigravity-ide-integration)
- [AnythingLLM Integration](#anythingllm-integration)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)

## Prerequisites

- Node.js 16+ or Python 3.8+ (depending on your implementation)
- Git installed
- Active accounts on the platforms you want to integrate

## Quick Start

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone https://github.com/themedexperiencesusa/Master-Control-Center.git
   cd Master-Control-Center
   ```

2. **Set up environment variables**:
   ```bash
   cp .env.example .env
   ```

3. **Add your API keys** to the `.env` file (see sections below for obtaining keys)

4. **Install dependencies** (adjust based on your tech stack):
   ```bash
   npm install
   # or
   pip install -r requirements.txt
   ```

5. **Start the application**:
   ```bash
   npm start
   # or
   python main.py
   ```

## VSCode Void Integration

### Obtaining Your API Key

1. Visit [VSCode Void](https://voideditor.com)
2. Sign in to your account
3. Navigate to Settings > API Keys
4. Click "Generate New API Key"
5. Copy the key and save it securely

### Configuration

Add the following to your `.env` file:

```env
VSCODE_VOID_API_KEY=vv_your_actual_api_key_here
VSCODE_VOID_API_URL=https://api.voideditor.com/v1
VSCODE_VOID_WORKSPACE_ID=your_workspace_id
```

### Available Features

- **Code Completion**: AI-powered code suggestions
- **Chat Interface**: Ask coding questions directly in the editor
- **Code Analysis**: Get insights and recommendations
- **Refactoring**: Automated code improvements

### Example Usage

```javascript
// Example: Using VSCode Void API
const voidClient = require('./integrations/vscode-void');

const completion = await voidClient.getCompletion({
  code: 'function calculateSum',
  language: 'javascript',
  context: 'Create a function that sums an array'
});
```

## Antigravity IDE Integration

### Obtaining Your API Key

1. Visit [Antigravity IDE](https://antigravity.dev)
2. Log in to your account
3. Go to Settings > Developer > API Access
4. Create a new API token
5. Set appropriate permissions (read/write)
6. Copy the token

### Configuration

Add the following to your `.env` file:

```env
ANTIGRAVITY_API_KEY=ag_your_actual_api_key_here
ANTIGRAVITY_API_URL=https://api.antigravity.dev/v1
ANTIGRAVITY_PROJECT_ID=your_project_id
```

### Available Features

- **Real-time Collaboration**: Work with team members simultaneously
- **Cloud Sync**: Sync your workspace across devices
- **One-click Deploy**: Deploy directly from the IDE
- **AI Debugging**: Intelligent error detection and fixes

### Example Usage

```javascript
// Example: Using Antigravity IDE API
const antigravityClient = require('./integrations/antigravity');

const syncStatus = await antigravityClient.syncWorkspace({
  projectId: process.env.ANTIGRAVITY_PROJECT_ID,
  files: ['src/**/*.js'],
  mode: 'bidirectional'
});
```

## AnythingLLM Integration

### Obtaining Your API Key

1. Open your AnythingLLM instance (local or hosted)
2. Navigate to Settings (gear icon)
3. Click on "API Keys" tab
4. Click "Generate New API Key"
5. Give it a descriptive name (e.g., "Master Control Center")
6. Copy the generated key

### Configuration

Add the following to your `.env` file:

```env
ANYTHINGLLM_API_KEY=allm_your_actual_api_key_here
ANYTHINGLLM_API_URL=http://localhost:3001/api
ANYTHINGLLM_WORKSPACE_SLUG=default-workspace
```

**Note**: If using a hosted instance, update the `ANYTHINGLLM_API_URL` to your hosted URL.

### Available Features

- **Multi-model LLM Support**: Use different AI models
- **Document Embedding**: Upload and query documents
- **RAG (Retrieval-Augmented Generation)**: Context-aware responses
- **Custom Workspaces**: Organize different contexts

### Example Usage

```javascript
// Example: Using AnythingLLM API
const anythingLLMClient = require('./integrations/anythingllm');

const response = await anythingLLMClient.chat({
  workspace: process.env.ANYTHINGLLM_WORKSPACE_SLUG,
  message: 'What are the key features of this codebase?',
  mode: 'query'
});
```

## Troubleshooting

### Common Issues

#### API Key Not Working

- **Check expiration**: Some API keys expire after a certain period
- **Verify permissions**: Ensure your key has the necessary scopes
- **Check format**: Make sure there are no extra spaces or quotes
- **Regenerate**: If all else fails, generate a new key

#### Connection Timeout

```bash
# Increase timeout in config/api-integrations.json
{
  "settings": {
    "timeout": 60000  // Increase from 30000 to 60000
  }
}
```

#### Rate Limiting

If you encounter rate limit errors:

1. Check your API plan limits
2. Implement request throttling
3. Use caching for frequently accessed data
4. Consider upgrading your API plan

#### CORS Issues (for web-based integrations)

Add the following headers to your requests:

```javascript
headers: {
  'Content-Type': 'application/json',
  'Origin': 'http://localhost:3000'
}
```

### Debug Mode

Enable debug logging in your `.env` file:

```env
LOG_LEVEL=debug
```

This will output detailed information about API requests and responses.

## Security Best Practices

### 1. Never Commit API Keys

- Always use `.env` files for sensitive data
- Add `.env` to `.gitignore`
- Use environment variables in production

### 2. Rotate Keys Regularly

- Change API keys every 90 days
- Revoke unused keys immediately
- Use different keys for development and production

### 3. Limit Key Permissions

- Only grant necessary permissions to each key
- Use separate keys for different services
- Monitor key usage for suspicious activity

### 4. Secure Storage

- Store production keys in a secrets manager
- Use encrypted storage for local keys
- Never share keys in chat, email, or documentation

### 5. Monitor Usage

- Set up alerts for unusual API activity
- Review API logs regularly
- Track key usage metrics

## Additional Resources

- [VSCode Void Documentation](https://docs.voideditor.com)
- [Antigravity IDE Developer Portal](https://developer.antigravity.dev)
- [AnythingLLM GitHub](https://github.com/Mintplex-Labs/anything-llm)

## Support

If you encounter issues not covered in this guide:

1. Check the project's [GitHub Issues](https://github.com/themedexperiencesusa/Master-Control-Center/issues)
2. Review the FAQ in the main README
3. Open a new issue with detailed information about your problem

## Contributing

Contributions to improve this integration guide are welcome! Please submit a pull request with your suggested changes.
