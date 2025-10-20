# Claude Agent SDK Developer Guide

**Complete Developer Documentation for Building Production-Ready AI Agents**

*Last Updated: October 2025*

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [Core Concepts](#core-concepts)
4. [API Reference](#api-reference)
5. [Building Agents](#building-agents)
6. [Model Context Protocol (MCP)](#model-context-protocol-mcp)
7. [Permissions & Security](#permissions--security)
8. [Hooks System](#hooks-system)
9. [Session Management](#session-management)
10. [Subagents](#subagents)
11. [Best Practices](#best-practices)
12. [Examples & Use Cases](#examples--use-cases)
13. [Troubleshooting](#troubleshooting)
14. [Resources](#resources)

---

## Overview

### What is the Claude Agent SDK?

The Claude Agent SDK (formerly Claude Code SDK) is a production-ready framework for building autonomous AI agents powered by Claude. It's built on the same infrastructure that powers Claude Code, Anthropic's agentic coding assistant.

**Key Capabilities:**
- **Context Management**: Automatic compaction and context management to prevent overflow
- **Rich Tool Ecosystem**: File operations, code execution, web search, and MCP extensibility
- **Advanced Permissions**: Fine-grained control over agent capabilities
- **Production Essentials**: Built-in error handling, session management, and monitoring
- **Optimized Integration**: Automatic prompt caching and performance optimizations

### What Can You Build?

The SDK enables a wide range of agent types:

**Coding Agents:**
- SRE agents that diagnose and fix production issues
- Security review bots that audit code for vulnerabilities
- Code review agents that enforce style and best practices
- Test suite builders

**Business Agents:**
- Legal assistants that review contracts and compliance
- Finance advisors that analyze reports and forecasts
- Customer support agents that resolve technical issues
- Content creation assistants for marketing teams

**Research Agents:**
- Deep research agents that analyze large document collections
- Data analysis and visualization agents
- Video creation and note-taking assistants

### Architecture

The SDK provides three core components:

1. **Agent Harness**: The execution engine with context management and tool orchestration
2. **Multi-Language SDKs**: TypeScript and Python with shared concepts
3. **Tool Integration**: Built-in tools plus Model Context Protocol (MCP) extensibility

### The Agent Loop

Agents operate in a feedback loop:
1. **Gather Context**: Search files, read documents, fetch data
2. **Take Action**: Edit files, run commands, call APIs
3. **Verify Work**: Lint code, run tests, validate output
4. **Repeat**: Iterate until the task is complete

---

## Installation & Setup

### Prerequisites

**For Python SDK:**
- Python 3.10 or higher
- Node.js 18+ (required for Claude Code CLI)
- Claude API key

**For TypeScript SDK:**
- Node.js 18 or higher
- npm or yarn
- Claude API key

### Installing Claude Code CLI

The Claude Code CLI is required for both SDKs:

```bash
# Install via npm globally
npm install -g @anthropic-ai/claude-code

# Verify installation
claude --version
```

**Windows Users:** Add `C:\Users\<user>\.local\bin` to your PATH after installation.

### Python SDK Installation

```bash
# Install the SDK
pip install claude-agent-sdk --break-system-packages

# Verify installation
python -c "import claude_agent_sdk; print('SDK installed successfully')"
```

### TypeScript SDK Installation

```bash
# Install the SDK
npm install @anthropic-ai/claude-agent-sdk

# Or with yarn
yarn add @anthropic-ai/claude-agent-sdk
```

### Authentication Setup

**Option 1: Basic Authentication (Recommended)**

```bash
# Set your API key as an environment variable
export ANTHROPIC_API_KEY="your_api_key_here"
```

Get your API key from the [Claude Console](https://console.anthropic.com/).

**Option 2: Amazon Bedrock**

```bash
# Enable Bedrock
export CLAUDE_CODE_USE_BEDROCK=1

# Configure AWS credentials (standard AWS methods)
aws configure
```

**Option 3: Google Vertex AI**

```bash
# Enable Vertex AI
export CLAUDE_CODE_USE_VERTEX=1

# Configure Google Cloud credentials
gcloud auth application-default login
```

### Verify Installation

**Python:**

```python
import asyncio
from claude_agent_sdk import query

async def test():
    async for message in query(prompt="Hello, Claude!"):
        print(message)

asyncio.run(test())
```

**TypeScript:**

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

(async () => {
  for await (const message of query({ prompt: "Hello, Claude!" })) {
    console.log(message);
  }
})();
```

---

## Core Concepts

### 1. System Prompts

System prompts define your agent's role, expertise, and behavior. This is where you specify what kind of agent you're building.

**Python Example:**

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    system_prompt="""You are an expert Python developer specializing in web applications.
    You write clean, well-documented code following PEP 8 standards.
    Always explain your changes and suggest tests."""
)
```

**TypeScript Example:**

```typescript
import { ClaudeAgentOptions } from "@anthropic-ai/claude-agent-sdk";

const options: ClaudeAgentOptions = {
  systemPrompt: `You are an expert TypeScript developer.
  You follow best practices and write type-safe code.`,
};
```

### 2. Tool Permissions

Control which tools your agent can use with three levels of control:

- **allowedTools**: Explicitly allow specific tools
- **disallowedTools**: Block specific tools
- **permissionMode**: Set overall permission strategy

**Built-in Tools:**
- `Read`: Read file contents
- `Write`: Create new files
- `Edit`: Modify existing files
- `MultiEdit`: Edit multiple files simultaneously
- `Bash`: Execute shell commands
- `WebSearch`: Search the web
- `WebFetch`: Fetch web page contents
- `Grep`: Search file contents
- `Glob`: List files matching patterns
- `Agent`: Launch subagents

### 3. Permission Modes

The SDK supports four permission modes:

| Mode | Description | Use Case |
|------|-------------|----------|
| `default` | Prompts for approval on sensitive operations | Production environments |
| `acceptEdits` | Auto-approves file edits, asks for other operations | Local development |
| `bypassPermissions` | Bypasses all permission checks | Sandboxed testing only |
| `manual` | Requires approval for all operations | High-security scenarios |

**Permission Processing Order:**
1. PreToolUse Hook
2. Deny Rules
3. Allow Rules
4. Ask Rules
5. Permission Mode Check
6. canUseTool Callback
7. PostToolUse Hook

### 4. Working Directory

Specify where your agent operates:

**Python:**

```python
from pathlib import Path

options = ClaudeAgentOptions(
    cwd="/path/to/project"  # or Path("/path/to/project")
)
```

**TypeScript:**

```typescript
const options = {
  cwd: "/path/to/project",
};
```

### 5. Setting Sources

Control which configuration files the agent loads:

```python
options = ClaudeAgentOptions(
    setting_sources=["project"]  # Load .claude/CLAUDE.md, settings.json
)
```

Options:
- `"project"`: Project-level settings (`.claude/` directory)
- `"local"`: Local user settings
- `"user"`: User-level settings
- `None`: No automatic loading (explicit control)

### 6. Claude.md Files

The `CLAUDE.md` file provides persistent context and instructions:

**Project-level:** `.claude/CLAUDE.md` or `CLAUDE.md` in project root
**User-level:** `~/.claude/CLAUDE.md`

Example `CLAUDE.md`:

```markdown
# Project Context

This is a React TypeScript application using Next.js 14.

## Coding Standards
- Use functional components with hooks
- Follow Airbnb style guide
- Write unit tests for all components
- Use Tailwind for styling

## Project Structure
- `/app` - Next.js app directory
- `/components` - Reusable React components
- `/lib` - Utility functions
- `/tests` - Test files

## Important Notes
- Always update tests when modifying components
- Run `npm run lint` before committing
- Use the design system from `/components/ui`
```

---

## API Reference

### Python SDK

#### query() Function

Creates a new session for each interaction. Returns an async iterator.

```python
async def query(
    *,
    prompt: str | AsyncIterable[dict[str, Any]],
    options: ClaudeAgentOptions | None = None
) -> AsyncIterator[Message]
```

**Parameters:**
- `prompt`: User prompt or async iterable of messages
- `options`: Configuration options

**Example:**

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    options = ClaudeAgentOptions(
        system_prompt="You are a helpful coding assistant",
        permission_mode='acceptEdits',
        allowed_tools=["Read", "Write", "Bash"]
    )
    
    async for message in query(
        prompt="Create a Python web server",
        options=options
    ):
        print(message)

asyncio.run(main())
```

#### ClaudeSDKClient Class

Supports bidirectional, interactive conversations with session continuity.

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions

options = ClaudeAgentOptions(
    system_prompt="You are a code reviewer"
)

async with ClaudeSDKClient(options=options) as client:
    # Start session
    await client.start(prompt="Review the authentication module")
    
    # Receive responses
    async for message in client.receive_response():
        print(message)
    
    # Continue conversation
    await client.send("Now check the database layer")
    async for message in client.receive_response():
        print(message)
```

#### ClaudeAgentOptions

Complete configuration object:

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    # Core settings
    model="claude-sonnet-4-20250514",
    system_prompt="Your agent's instructions",
    
    # Working directory
    cwd="/path/to/project",
    
    # Permissions
    permission_mode='default',  # 'default', 'acceptEdits', 'bypassPermissions', 'manual'
    allowed_tools=["Read", "Write", "Bash"],
    disallowed_tools=["WebFetch"],
    
    # Context
    setting_sources=["project"],  # Load .claude/ settings
    max_turns=100,  # Maximum conversation turns
    
    # MCP servers
    mcp_servers={
        "database": {
            "type": "stdio",
            "command": "python",
            "args": ["db_server.py"]
        }
    },
    
    # Hooks
    hooks={
        'PreToolUse': [HookMatcher(matcher='Bash', hooks=[validate_command])],
        'PostToolUse': [HookMatcher(hooks=[log_tool_use])]
    },
    
    # Callback
    can_use_tool=prompt_for_approval
)
```

#### Custom Tools with @tool Decorator

```python
from claude_agent_sdk import tool
from typing import Any

@tool("calculate_sum", "Add two numbers", {"a": float, "b": float})
async def add_numbers(args: dict[str, Any]) -> dict[str, Any]:
    result = args['a'] + args['b']
    return {
        "content": [{
            "type": "text",
            "text": f"Sum: {result}"
        }]
    }
```

#### SDK MCP Server

```python
from claude_agent_sdk import create_sdk_mcp_server, tool

@tool("greet", "Greet a user", {"name": str})
async def greet(args):
    return {
        "content": [{"type": "text", "text": f"Hello, {args['name']}!"}]
    }

server = create_sdk_mcp_server(
    name="utilities",
    version="1.0.0",
    tools=[greet]
)

options = ClaudeAgentOptions(
    mcp_servers={"utils": server},
    allowed_tools=["mcp__utils__greet"]
)
```

#### Error Handling

```python
from claude_agent_sdk import (
    ClaudeSDKError,
    CLINotFoundError,
    CLIConnectionError,
    ProcessError,
    CLIJSONDecodeError
)

try:
    async for message in query(prompt="Hello"):
        print(message)
except CLINotFoundError:
    print("Claude Code CLI not installed")
except ProcessError as e:
    print(f"Process failed with exit code: {e.exit_code}")
except CLIJSONDecodeError as e:
    print(f"Failed to parse response: {e}")
```

### TypeScript SDK

#### query() Function

```typescript
function query({
  prompt,
  options,
}: {
  prompt: string | AsyncIterable<SDKUserMessage>;
  options?: Options;
}): Query;
```

Returns a `Query` object that extends `AsyncGenerator<SDKMessage, void>`.

**Example:**

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Create a TypeScript interface for a user",
  options: {
    systemPrompt: "You are a TypeScript expert",
    permissionMode: "acceptEdits",
    allowedTools: ["Read", "Write"],
  },
})) {
  if (message.type === "assistant") {
    console.log(message.content);
  }
}
```

#### Streaming Input

```typescript
async function* streamInput() {
  yield {
    type: "user",
    message: {
      role: "user",
      content: "Start with this task",
    },
  };

  // Later in conversation
  yield {
    type: "user",
    message: {
      role: "user",
      content: "Now do this next step",
    },
  };
}

for await (const message of query({
  prompt: streamInput(),
  options: { /* ... */ },
})) {
  console.log(message);
}
```

#### tool() Function

Create type-safe MCP tools:

```typescript
import { tool } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const addTool = tool(
  "add",
  "Add two numbers",
  {
    a: z.number(),
    b: z.number(),
  },
  async (args) => {
    return {
      content: [
        {
          type: "text",
          text: `Sum: ${args.a + args.b}`,
        },
      ],
    };
  }
);
```

#### createSdkMcpServer()

```typescript
import { createSdkMcpServer, tool } from "@anthropic-ai/claude-agent-sdk";

const mathServer = createSdkMcpServer({
  name: "math",
  version: "1.0.0",
  tools: [addTool, subtractTool],
});

const options = {
  mcpServers: {
    math: mathServer,
  },
  allowedTools: ["mcp__math__add", "mcp__math__subtract"],
};
```

#### Options Interface

```typescript
interface Options {
  // Core settings
  model?: string;
  systemPrompt?: string;

  // Working directory
  cwd?: string;

  // Permissions
  permissionMode?: "default" | "acceptEdits" | "bypassPermissions" | "manual";
  allowedTools?: string[];
  disallowedTools?: string[];

  // Context
  settingSources?: ("project" | "local" | "user")[];
  maxTurns?: number;

  // MCP servers
  mcpServers?: Record<string, McpServerConfig>;

  // Hooks
  hooks?: {
    PreToolUse?: HookMatcher[];
    PostToolUse?: HookMatcher[];
    // ... other hook types
  };

  // Callback
  canUseTool?: (toolName: string, input: any) => Promise<"allow" | "deny">;
}
```

---

## Building Agents

### Design Principles

1. **Single Responsibility**: Each agent should have one clear purpose
2. **Explicit Permissions**: Always specify exactly what tools an agent needs
3. **Progressive Enhancement**: Start with read-only, add write permissions as needed
4. **Verification Built-In**: Include checks and validations in your agent loop
5. **Context Engineering**: Use file structure and CLAUDE.md to guide behavior

### Basic Agent Pattern

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def build_test_writer():
    """Agent that writes unit tests for Python code."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a Python testing expert.
        Write comprehensive unit tests using pytest.
        Follow these rules:
        1. Test all edge cases
        2. Use descriptive test names
        3. Include docstrings
        4. Mock external dependencies""",
        
        allowed_tools=["Read", "Write", "Bash"],
        permission_mode='acceptEdits',
        cwd="./src"
    )
    
    async for message in query(
        prompt="Write tests for the authentication module",
        options=options
    ):
        # Process responses
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == 'text':
                    print(block.text)
                elif block.type == 'tool_use':
                    print(f"Using tool: {block.tool_name}")

asyncio.run(build_test_writer())
```

### Interactive Agent Pattern

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions

async def interactive_code_reviewer():
    """Interactive code review agent."""
    
    options = ClaudeAgentOptions(
        system_prompt="You are a code reviewer. Focus on security, performance, and maintainability.",
        allowed_tools=["Read", "Grep"],
        permission_mode='default'
    )
    
    async with ClaudeSDKClient(options=options) as client:
        print("Code Review Agent Ready")
        
        while True:
            user_input = input("\nYou: ")
            if user_input.lower() in ["exit", "quit"]:
                break
            
            await client.send(user_input)
            
            async for message in client.receive_response():
                if hasattr(message, 'content'):
                    for block in message.content:
                        if block.type == 'text':
                            print(f"Agent: {block.text}")

asyncio.run(interactive_code_reviewer())
```

### Multi-Step Agent Pattern

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

async function buildDeploymentAgent() {
  const options = {
    systemPrompt: `You are a deployment automation agent.
    Follow these steps:
    1. Run tests
    2. Build the application
    3. Create a deployment package
    4. Verify the package`,

    allowedTools: ["Read", "Bash", "Write"],
    permissionMode: "default" as const,
  };

  console.log("Starting deployment process...");

  for await (const message of query({
    prompt: "Deploy the application to staging",
    options,
  })) {
    // Handle responses
    console.log(message);
  }
}
```

### Feedback Loop Pattern

```python
async def code_generator_with_verification():
    """Generate code and verify it works."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a code generator.
        For each piece of code you write:
        1. Write the code
        2. Run linter
        3. Run tests
        4. Fix any issues
        5. Repeat until all checks pass""",
        
        allowed_tools=["Read", "Write", "Bash"],
        permission_mode='acceptEdits'
    )
    
    async for message in query(
        prompt="Create a REST API endpoint for user registration",
        options=options
    ):
        # Agent will automatically iterate based on test results
        print(message)
```

### Context Management

**File Structure as Context:**

```
project/
├── CLAUDE.md              # Project instructions
├── src/
│   ├── README.md          # Module documentation
│   └── api/
│       └── README.md      # API-specific context
└── .claude/
    ├── settings.json      # Tool permissions
    └── agents/
        └── reviewer.md    # Specialized agent
```

**Dynamic Context Loading:**

```python
async def research_agent():
    """Agent that builds context dynamically."""
    
    options = ClaudeAgentOptions(
        system_prompt="""Research the topic by:
        1. Using grep to find relevant files
        2. Reading the most relevant files
        3. Searching the web for additional context
        4. Synthesizing findings""",
        
        allowed_tools=["Read", "Grep", "WebSearch", "WebFetch"],
        setting_sources=["project"]
    )
    
    async for message in query(
        prompt="Research best practices for API rate limiting",
        options=options
    ):
        print(message)
```

---

## Model Context Protocol (MCP)

### Overview

MCP is an open standard for connecting AI agents to external tools and services. It provides:
- Standardized tool definitions
- Automatic authentication handling
- Resource access (files, databases, APIs)
- Bidirectional communication

### MCP Server Types

1. **External Process (stdio)**: Separate process communicating via stdin/stdout
2. **HTTP/SSE**: Remote server with HTTP endpoints
3. **SDK In-Process**: Runs directly in your application

### Configuring External MCP Servers

**.mcp.json in project root:**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem"],
      "env": {
        "ALLOWED_PATHS": "/Users/me/projects"
      }
    },
    "database": {
      "command": "python",
      "args": ["db_mcp_server.py"],
      "env": {
        "DB_CONNECTION": "postgresql://localhost/mydb"
      }
    }
  }
}
```

**Python SDK:**

```python
options = ClaudeAgentOptions(
    mcp_servers={
        "filesystem": {
            "type": "stdio",
            "command": "npx",
            "args": ["@modelcontextprotocol/server-filesystem"],
            "env": {"ALLOWED_PATHS": "/Users/me/projects"}
        }
    },
    allowed_tools=["mcp__filesystem__list_files", "mcp__filesystem__read_file"]
)
```

**TypeScript SDK:**

```typescript
const options = {
  mcpServers: {
    filesystem: {
      command: "npx",
      args: ["@modelcontextprotocol/server-filesystem"],
      env: { ALLOWED_PATHS: "/Users/me/projects" },
    },
  },
  allowedTools: ["mcp__filesystem__list_files"],
};
```

### HTTP/SSE MCP Servers

```json
{
  "mcpServers": {
    "api-server": {
      "type": "sse",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}",
        "X-API-Key": "${API_KEY}"
      }
    }
  }
}
```

Environment variables in headers are automatically interpolated.

### SDK In-Process MCP Servers

**Python:**

```python
from claude_agent_sdk import tool, create_sdk_mcp_server

@tool("calculate", "Perform calculations", {"expression": str})
async def calculate(args):
    result = eval(args['expression'])  # Use safely in production!
    return {
        "content": [{
            "type": "text",
            "text": f"Result: {result}"
        }]
    }

@tool("get_weather", "Get current weather", {"city": str})
async def get_weather(args):
    # Call weather API
    weather = f"Sunny in {args['city']}"
    return {
        "content": [{
            "type": "text",
            "text": weather
        }]
    }

# Create server
server = create_sdk_mcp_server(
    name="utilities",
    version="1.0.0",
    tools=[calculate, get_weather]
)

# Use in options
options = ClaudeAgentOptions(
    mcp_servers={"utils": server},
    allowed_tools=[
        "mcp__utils__calculate",
        "mcp__utils__get_weather"
    ]
)
```

**TypeScript:**

```typescript
import { tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const calculateTool = tool(
  "calculate",
  "Perform calculations",
  {
    expression: z.string(),
  },
  async (args) => {
    const result = eval(args.expression); // Use safely!
    return {
      content: [{ type: "text", text: `Result: ${result}` }],
    };
  }
);

const server = createSdkMcpServer({
  name: "utilities",
  version: "1.0.0",
  tools: [calculateTool],
});

const options = {
  mcpServers: { utils: server },
  allowedTools: ["mcp__utils__calculate"],
};
```

### MCP Resources

MCP servers can also provide resources (read-only data):

```typescript
for await (const message of query({
  prompt: "What resources are available?",
  options: {
    mcpServers: {
      database: {
        command: "npx",
        args: ["@modelcontextprotocol/server-database"],
      },
    },
    allowedTools: ["mcp__list_resources", "mcp__read_resource"],
  },
})) {
  console.log(message);
}
```

### Popular MCP Servers

- **@modelcontextprotocol/server-filesystem**: File system access
- **@modelcontextprotocol/server-github**: GitHub API integration
- **@modelcontextprotocol/server-google-drive**: Google Drive access
- **@modelcontextprotocol/server-slack**: Slack integration
- **@modelcontextprotocol/server-postgres**: PostgreSQL database access
- **@modelcontextprotocol/server-puppeteer**: Browser automation

Find more at: https://github.com/modelcontextprotocol/servers

---

## Permissions & Security

### Permission System Architecture

The permission system processes requests in this order:
1. **PreToolUse Hook** - First line of defense
2. **Deny Rules** - Explicit blocks
3. **Allow Rules** - Explicit permissions
4. **Ask Rules** - Conditional prompts
5. **Permission Mode** - Global policy
6. **canUseTool Callback** - Dynamic decisions
7. **PostToolUse Hook** - Audit and logging

### Permission Modes Explained

#### default Mode
```python
options = ClaudeAgentOptions(
    permission_mode='default',
    allowed_tools=["Read", "Bash"]
)
```
- Prompts for file edits
- Asks before destructive operations
- Safe for production

#### acceptEdits Mode
```python
options = ClaudeAgentOptions(
    permission_mode='acceptEdits',
    allowed_tools=["Read", "Write", "Edit"]
)
```
- Auto-approves file edits
- Still asks for bash commands
- Good for local development

#### bypassPermissions Mode
```python
options = ClaudeAgentOptions(
    permission_mode='bypassPermissions'  # ⚠️ DANGEROUS
)
```
- No permission checks
- Only use in isolated sandboxes
- Not recommended for production

#### manual Mode
```python
options = ClaudeAgentOptions(
    permission_mode='manual',
    can_use_tool=custom_approval_function
)
```
- Requires approval for everything
- Use with canUseTool callback
- Maximum security

### Tool-Specific Permissions

```python
options = ClaudeAgentOptions(
    # Explicitly allow these tools
    allowed_tools=[
        "Read",
        "Write", 
        "Grep",
        "mcp__database__query"
    ],
    
    # Block these tools
    disallowed_tools=[
        "Bash",  # No shell access
        "WebFetch"  # No external requests
    ]
)
```

### Dynamic Permission Callback

```python
async def custom_approval(tool_name: str, tool_input: dict) -> str:
    """Dynamic permission decisions."""
    
    # Auto-approve read operations
    if tool_name == "Read":
        return "allow"
    
    # Block dangerous bash commands
    if tool_name == "Bash":
        command = tool_input.get("command", "")
        if any(danger in command for danger in ["rm -rf", "sudo", "> /dev/"]):
            return "deny"
    
    # Ask for file writes
    if tool_name in ["Write", "Edit"]:
        file_path = tool_input.get("path", "")
        print(f"Agent wants to modify: {file_path}")
        response = input("Allow? (y/n): ")
        return "allow" if response.lower() == "y" else "deny"
    
    return "allow"

options = ClaudeAgentOptions(
    permission_mode='manual',
    can_use_tool=custom_approval
)
```

**TypeScript:**

```typescript
const customApproval = async (
  toolName: string,
  toolInput: any
): Promise<"allow" | "deny"> => {
  if (toolName === "Bash") {
    const command = toolInput.command || "";
    if (command.includes("rm -rf")) {
      console.log("Blocked dangerous command");
      return "deny";
    }
  }
  return "allow";
};

const options = {
  permissionMode: "manual" as const,
  canUseTool: customApproval,
};
```

### Settings.json Configuration

Project-level permissions in `.claude/settings.json`:

```json
{
  "permissions": {
    "rules": [
      {
        "type": "deny",
        "tool": "Bash",
        "pattern": "rm -rf*",
        "reason": "Prevent accidental deletion"
      },
      {
        "type": "deny",
        "tool": "Bash",
        "pattern": "*sudo*",
        "reason": "No elevated privileges"
      },
      {
        "type": "ask",
        "tool": "Write",
        "pattern": "*.env*",
        "reason": "Confirm changes to environment files"
      },
      {
        "type": "allow",
        "tool": "Read",
        "pattern": "*"
      }
    ]
  }
}
```

### Security Best Practices

1. **Principle of Least Privilege**: Only grant necessary tools
2. **Layer Security**: Use multiple permission mechanisms
3. **Audit All Actions**: Log every tool use
4. **Secrets Management**: Never expose secrets in context
5. **Sandbox Testing**: Test with bypassPermissions in isolated environment
6. **Regular Reviews**: Audit permission logs regularly

**Secure Agent Pattern:**

```python
async def secure_production_agent():
    options = ClaudeAgentOptions(
        # Restrictive base
        permission_mode='default',
        
        # Minimal toolset
        allowed_tools=["Read", "Grep"],
        
        # Explicit blocks
        disallowed_tools=["Bash", "WebFetch"],
        
        # Audit hook
        hooks={
            'PostToolUse': [
                HookMatcher(hooks=[audit_all_actions])
            ]
        },
        
        # Load security rules
        setting_sources=["project"]
    )
    
    async for message in query(
        prompt="Analyze the codebase for security issues",
        options=options
    ):
        print(message)
```

---

## Hooks System

### Overview

Hooks are deterministic callbacks that execute at specific points in the agent loop. They enable:
- Custom validation logic
- Action blocking
- Automated logging
- State management
- Feedback injection

### Hook Types

| Hook Event | When It Fires | Common Uses |
|------------|---------------|-------------|
| `PreToolUse` | Before any tool is used | Validation, blocking, modification |
| `PostToolUse` | After tool completes successfully | Logging, formatting, notifications |
| `SessionStart` | When session begins | Initialization, context loading |
| `UserPromptSubmit` | When user sends message | Input validation, context injection |
| `Notification` | When agent sends notification | Alert routing, UI updates |
| `Stop` | When agent finishes response | Cleanup, metrics |
| `SubagentStart` | When subagent launches | Delegation logging |
| `SubagentStop` | When subagent completes | Result aggregation |
| `ErrorEscalation` | When error occurs | Error handling, human escalation |

### Hook Structure

**Python:**

```python
from claude_agent_sdk import HookMatcher, HookContext
from typing import Any

async def my_hook(
    input_data: dict[str, Any],
    tool_use_id: str | None,
    context: HookContext
) -> dict[str, Any]:
    """
    Hook function signature.
    
    Args:
        input_data: Tool input or event data
        tool_use_id: Unique ID for this tool use (PreToolUse/PostToolUse only)
        context: Hook context with session info
        
    Returns:
        Hook output dict with optional fields
    """
    # Your logic here
    return {}
```

**TypeScript:**

```typescript
type HookCallback = (
  inputData: any,
  toolUseId: string | null,
  context: HookContext
) => Promise<HookOutput>;
```

### PreToolUse Hooks

Block or modify tool calls before execution.

**Python Example - Bash Command Validation:**

```python
from claude_agent_sdk import ClaudeAgentOptions, HookMatcher

async def validate_bash(input_data, tool_use_id, context):
    """Block dangerous bash commands."""
    
    if input_data['tool_name'] != 'Bash':
        return {}
    
    command = input_data['tool_input'].get('command', '')
    
    # Check for dangerous patterns
    dangerous_patterns = [
        'rm -rf /',
        'sudo',
        '> /dev/',
        'mkfs',
        'dd if=',
        'curl', # Block if you don't want external requests
        'wget'
    ]
    
    for pattern in dangerous_patterns:
        if pattern in command:
            return {
                'hookSpecificOutput': {
                    'hookEventName': 'PreToolUse',
                    'permissionDecision': 'deny',
                    'permissionDecisionReason': f'Blocked dangerous command containing: {pattern}'
                }
            }
    
    # Log approved command
    print(f"✓ Approved command: {command[:50]}...")
    return {}

# Apply hook
options = ClaudeAgentOptions(
    hooks={
        'PreToolUse': [
            HookMatcher(
                matcher='Bash',  # Only apply to Bash tool
                hooks=[validate_bash]
            )
        ]
    }
)
```

**TypeScript Example - File Protection:**

```typescript
const protectImportantFiles = async (inputData, toolUseId, context) => {
  if (!["Write", "Edit", "MultiEdit"].includes(inputData.tool_name)) {
    return {};
  }

  const path = inputData.tool_input.path || "";
  const protectedPaths = [
    "package-lock.json",
    ".env",
    "database.sqlite",
    ".git/",
  ];

  if (protectedPaths.some((p) => path.includes(p))) {
    return {
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "deny",
        permissionDecisionReason: `Protected file: ${path}`,
      },
    };
  }

  return {};
};

const options = {
  hooks: {
    PreToolUse: [
      {
        matcher: "Write|Edit|MultiEdit",
        hooks: [protectImportantFiles],
      },
    ],
  },
};
```

### PostToolUse Hooks

Execute after successful tool use for logging, formatting, or automation.

**Python Example - Auto-format on Edit:**

```python
async def auto_format_code(input_data, tool_use_id, context):
    """Run formatter after code edits."""
    
    if input_data['tool_name'] not in ['Write', 'Edit']:
        return {}
    
    file_path = input_data['tool_input'].get('path', '')
    
    # Only format code files
    if not any(file_path.endswith(ext) for ext in ['.py', '.js', '.ts']):
        return {}
    
    # Run appropriate formatter
    if file_path.endswith('.py'):
        import subprocess
        subprocess.run(['black', file_path], capture_output=True)
        print(f"✓ Formatted Python file: {file_path}")
    
    return {}

async def log_all_tools(input_data, tool_use_id, context):
    """Log every tool use for audit."""
    
    import json
    from datetime import datetime
    
    log_entry = {
        'timestamp': datetime.now().isoformat(),
        'session_id': context.get('session_id'),
        'tool_name': input_data.get('tool_name'),
        'tool_input': input_data.get('tool_input'),
        'tool_output': input_data.get('tool_output')
    }
    
    with open('agent_audit.log', 'a') as f:
        f.write(json.dumps(log_entry) + '\n')
    
    return {}

options = ClaudeAgentOptions(
    hooks={
        'PostToolUse': [
            HookMatcher(
                matcher='Write|Edit',
                hooks=[auto_format_code]
            ),
            HookMatcher(
                hooks=[log_all_tools]  # Applies to all tools
            )
        ]
    }
)
```

### Multi-Hook Pattern

Apply multiple hooks to create complex workflows:

```python
async def validate_test_files(input_data, tool_use_id, context):
    """Ensure test files follow naming convention."""
    if input_data['tool_name'] != 'Write':
        return {}
    
    path = input_data['tool_input'].get('path', '')
    if '/tests/' in path and not path.endswith('_test.py'):
        return {
            'hookSpecificOutput': {
                'hookEventName': 'PreToolUse',
                'permissionDecision': 'deny',
                'permissionDecisionReason': 'Test files must end with _test.py'
            }
        }
    return {}

async def run_tests_after_edit(input_data, tool_use_id, context):
    """Automatically run tests after code changes."""
    import subprocess
    
    if input_data['tool_name'] in ['Write', 'Edit']:
        path = input_data['tool_input'].get('path', '')
        if path.endswith('.py') and '/src/' in path:
            # Run relevant tests
            result = subprocess.run(
                ['pytest', '-xvs', path.replace('/src/', '/tests/')],
                capture_output=True,
                text=True
            )
            
            if result.returncode != 0:
                print(f"⚠️ Tests failed for {path}")
                print(result.stdout)
    
    return {}

options = ClaudeAgentOptions(
    hooks={
        'PreToolUse': [
            HookMatcher(matcher='Write', hooks=[validate_test_files])
        ],
        'PostToolUse': [
            HookMatcher(matcher='Write|Edit', hooks=[run_tests_after_edit])
        ]
    }
)
```

### Hook Context

The `HookContext` provides session information:

```python
async def use_context(input_data, tool_use_id, context):
    session_id = context.get('session_id')
    turn_number = context.get('turn_number', 0)
    
    print(f"Session {session_id}, Turn {turn_number}")
    print(f"Tool: {input_data.get('tool_name')}")
    
    return {}
```

### Hook Best Practices

1. **Keep Hooks Fast**: Avoid expensive operations
2. **Handle Errors**: Wrap in try-except
3. **Be Specific**: Use matchers to target specific tools
4. **Return Consistently**: Always return a dict
5. **Log Important Events**: Use PostToolUse for audit trails
6. **Test Thoroughly**: Hooks can block legitimate operations

**Production Hook Pattern:**

```python
async def production_safety_hook(input_data, tool_use_id, context):
    """Comprehensive safety hook."""
    
    try:
        tool_name = input_data.get('tool_name')
        tool_input = input_data.get('tool_input', {})
        
        # Deny list check
        if tool_name == 'Bash':
            command = tool_input.get('command', '')
            deny_patterns = ['rm -rf', 'sudo', 'curl', 'wget']
            for pattern in deny_patterns:
                if pattern in command:
                    return {
                        'hookSpecificOutput': {
                            'hookEventName': 'PreToolUse',
                            'permissionDecision': 'deny',
                            'permissionDecisionReason': f'Blocked: {pattern}'
                        }
                    }
        
        # File protection
        if tool_name in ['Write', 'Edit', 'MultiEdit']:
            path = tool_input.get('path', '')
            protected = ['.env', 'database.db', '.git/']
            if any(p in path for p in protected):
                return {
                    'hookSpecificOutput': {
                        'hookEventName': 'PreToolUse',
                        'permissionDecision': 'ask',
                        'permissionDecisionReason': f'Modifying protected file: {path}'
                    }
                }
        
        return {}
        
    except Exception as e:
        print(f"Hook error: {e}")
        return {}  # Don't block on hook errors
```

---

## Session Management

### Understanding Sessions

Every agent interaction creates a session with:
- Unique session ID
- Full conversation history
- Context window state
- Tool use history

### Session Operations

**Python:**

```python
from claude_agent_sdk import ClaudeSDKClient

async with ClaudeSDKClient(options=options) as client:
    # Start returns session info
    response = await client.start(prompt="Initial prompt")
    session_id = response.get('session_id')
    
    print(f"Session started: {session_id}")
    
    # Session continues through conversation
    await client.send("Follow-up message")
    async for message in client.receive_response():
        print(message)
```

### Resuming Sessions

Resume a previous session to continue where you left off:

```python
async def resume_agent_session(saved_session_id: str):
    """Resume a previous session."""
    
    options = ClaudeAgentOptions(
        system_prompt="You are a code reviewer",
        allowed_tools=["Read", "Grep"]
    )
    
    async with ClaudeSDKClient(options=options) as client:
        # Resume from saved session ID
        await client.resume_session(session_id=saved_session_id)
        
        # Continue conversation
        await client.send("Let's continue the review")
        async for message in client.receive_response():
            print(message)
```

### Forking Sessions

Create a branch from a specific point in conversation:

```python
async def explore_alternatives(session_id: str, turn_number: int):
    """Fork session to explore different approaches."""
    
    async with ClaudeSDKClient(options=options) as client:
        # Fork creates new session from specified turn
        new_session = await client.fork_session(
            session_id=session_id,
            turn_number=turn_number
        )
        
        print(f"Forked to new session: {new_session['session_id']}")
        
        # Explore alternative implementation
        await client.send("Try using GraphQL instead of REST")
        async for message in client.receive_response():
            print(message)
```

**Use Cases for Forking:**
- Compare different implementation strategies
- Test alternative solutions without losing original
- A/B test different prompts
- Explore "what if" scenarios

### Session Persistence

Save and restore sessions:

```python
import json

class SessionManager:
    """Manage agent sessions."""
    
    def __init__(self, storage_path: str):
        self.storage_path = storage_path
    
    async def save_session(self, client: ClaudeSDKClient):
        """Save current session state."""
        session_data = {
            'session_id': client.session_id,
            'conversation_history': client.get_history(),
            'context': client.get_context()
        }
        
        with open(f"{self.storage_path}/{client.session_id}.json", 'w') as f:
            json.dump(session_data, f)
    
    async def load_session(self, session_id: str) -> dict:
        """Load saved session."""
        with open(f"{self.storage_path}/{session_id}.json", 'r') as f:
            return json.load(f)

# Usage
manager = SessionManager('./sessions')

async with ClaudeSDKClient(options=options) as client:
    # Do work
    await client.send("Complete task")
    
    # Save session
    await manager.save_session(client)
    
    # Later, restore
    session_data = await manager.load_session(session_id)
```

### Context Compaction

The SDK automatically manages context to prevent overflow:

```python
options = ClaudeAgentOptions(
    max_turns=50,  # Limit conversation length
    # SDK handles automatic context compaction
)
```

The SDK will:
- Summarize older conversation turns
- Preserve recent context
- Maintain tool use history
- Keep important file contents

### Long-Running Sessions

For tasks that span multiple hours or days:

```python
async def long_running_research_agent():
    """Agent that works over extended period."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a research agent.
        Work on this project incrementally.
        Save progress regularly.""",
        allowed_tools=["Read", "Write", "WebSearch", "WebFetch"],
        max_turns=1000  # Allow long conversations
    )
    
    async with ClaudeSDKClient(options=options) as client:
        # Initial task
        await client.start(
            prompt="Research AI safety over the next week. Save findings daily."
        )
        
        # Agent can work autonomously with periodic check-ins
        while True:
            async for message in client.receive_response():
                if message.type == 'notification':
                    print(f"Agent update: {message.content}")
                
                # Check if task complete
                if "research complete" in str(message.content).lower():
                    break
            
            # Periodic check-in
            await asyncio.sleep(3600)  # Every hour
            await client.send("Status update?")
```

---

## Subagents

### Overview

Subagents are specialized agents that can be delegated specific tasks. They have:
- **Isolated Context**: Separate memory per subagent
- **Specialized Tools**: Different tool access per agent
- **YAML Configuration**: Defined in `.claude/agents/` directory
- **Automatic Delegation**: Claude routes tasks to appropriate subagent

### Creating Subagents

Subagents are Markdown files with YAML frontmatter in `.claude/agents/`:

**`.claude/agents/test-writer.md`:**

```markdown
---
name: test-writer
description: Writes comprehensive unit tests for Python code
allowed_tools:
  - Read
  - Write
  - Bash
model: claude-sonnet-4-20250514
---

You are a Python testing expert specializing in pytest.

## Your Responsibilities
- Write comprehensive unit tests
- Test all edge cases and error conditions
- Use descriptive test names (test_<feature>_<condition>_<expectation>)
- Mock external dependencies
- Ensure 100% code coverage

## Testing Standards
- One assertion per test when possible
- Use pytest fixtures for setup
- Use parametrize for multiple test cases
- Include docstrings for complex tests
- Follow AAA pattern: Arrange, Act, Assert

## Example Test Structure
```python
def test_user_login_with_valid_credentials_succeeds():
    """Test that valid login credentials authenticate successfully."""
    # Arrange
    user = create_test_user()
    
    # Act
    result = login(user.email, user.password)
    
    # Assert
    assert result.success
    assert result.user.id == user.id
```

Always run tests after writing them to verify they pass.
```

**`.claude/agents/security-reviewer.md`:**

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
allowed_tools:
  - Read
  - Grep
model: claude-sonnet-4-20250514
disallowed_tools:
  - Write
  - Bash
---

You are a security expert specializing in application security.

## Review Checklist
- [ ] SQL injection vulnerabilities
- [ ] XSS (Cross-Site Scripting)
- [ ] Authentication flaws
- [ ] Authorization issues
- [ ] Secrets in code
- [ ] Insecure dependencies
- [ ] CSRF protection
- [ ] Input validation
- [ ] Output encoding

## Report Format
For each issue found:
1. **Severity**: Critical/High/Medium/Low
2. **Location**: File and line number
3. **Description**: What the vulnerability is
4. **Impact**: Potential consequences
5. **Recommendation**: How to fix it

Only report actual vulnerabilities, not theoretical issues.
```

### Using Subagents Programmatically

**Python:**

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    system_prompt="You are a project manager. Delegate tasks to specialized subagents.",
    allowed_tools=["Agent"],  # Allow subagent delegation
    setting_sources=["project"]  # Load subagents from .claude/agents/
)

async for message in query(
    prompt="Write tests for the authentication module",
    options=options
):
    # Claude will automatically delegate to test-writer subagent
    print(message)
```

**TypeScript:**

```typescript
const options = {
  systemPrompt:
    "You are an orchestrator. Use specialized subagents for each task.",
  allowedTools: ["Agent"],
  settingSources: ["project"],
};

for await (const message of query({
  prompt: "Review security of the payment processing code",
  options,
})) {
  // Delegates to security-reviewer subagent
  console.log(message);
}
```

### Multi-Agent Workflows

Create orchestrated workflows with multiple subagents:

**`.claude/agents/orchestrator.md`:**

```markdown
---
name: orchestrator
description: Coordinates multi-step development workflow
allowed_tools:
  - Agent
  - Read
---

You coordinate development tasks using specialized subagents:

1. **test-writer**: Writes unit tests
2. **security-reviewer**: Reviews for security issues
3. **code-generator**: Implements features
4. **documentation-writer**: Writes documentation

## Workflow
For each feature request:
1. Use test-writer to create tests (TDD approach)
2. Use code-generator to implement feature
3. Use security-reviewer to check for vulnerabilities
4. Use documentation-writer to document the feature

Always verify each step completes before moving to next.
```

**Using the orchestrator:**

```python
async def build_feature_with_workflow():
    options = ClaudeAgentOptions(
        setting_sources=["project"],
        allowed_tools=["Agent"]
    )
    
    async for message in query(
        prompt="Implement a user registration feature with tests, security review, and docs",
        options=options
    ):
        if message.type == 'agent_start':
            print(f"Delegating to: {message.agent_name}")
        elif message.type == 'agent_complete':
            print(f"Completed: {message.agent_name}")
        else:
            print(message)
```

### Subagent Context Isolation

Each subagent has its own context window:

```python
# Main agent
options_main = ClaudeAgentOptions(
    max_turns=100,
    allowed_tools=["Agent", "Read"]
)

# This subagent can't see main agent's history
# It only sees the task delegation and relevant files
```

**Benefits:**
- **Focus**: Subagent only sees relevant context
- **Token Efficiency**: Doesn't carry over unnecessary history
- **Specialization**: Can have different system prompts
- **Parallel Execution**: Multiple subagents can work simultaneously

### Tracking Subagent Activity

```python
from claude_agent_sdk import HookMatcher

async def log_subagent_activity(input_data, tool_use_id, context):
    """Track subagent delegation."""
    
    if input_data.get('tool_name') == 'Agent':
        agent_name = input_data['tool_input'].get('agent_name')
        task = input_data['tool_input'].get('task')
        
        print(f"📤 Delegating to {agent_name}: {task[:50]}...")
    
    return {}

async def capture_subagent_results(input_data, tool_use_id, context):
    """Capture subagent outputs."""
    
    if input_data.get('tool_name') == 'Agent':
        result = input_data.get('tool_output', {})
        print(f"📥 Subagent completed with result")
    
    return {}

options = ClaudeAgentOptions(
    hooks={
        'PreToolUse': [
            HookMatcher(matcher='Agent', hooks=[log_subagent_activity])
        ],
        'PostToolUse': [
            HookMatcher(matcher='Agent', hooks=[capture_subagent_results])
        ]
    }
)
```

### Best Practices for Subagents

1. **Single Responsibility**: Each subagent should have one clear purpose
2. **Minimal Tools**: Only grant necessary tools
3. **Clear Instructions**: Detailed system prompts in the .md file
4. **Explicit Handoffs**: Main agent should clearly state what to delegate
5. **Result Verification**: Check subagent outputs before proceeding
6. **Context Boundaries**: Don't assume subagent has main agent's context

---

## Best Practices

### 1. Agent Design Patterns

#### The Specialist Pattern
Create focused agents with narrow scope:

```python
async def create_specialist_agent(role: str, tools: list):
    """Template for specialist agents."""
    
    prompts = {
        "tester": "You write comprehensive unit tests. Always verify tests pass.",
        "reviewer": "You review code for bugs, security, and style. Be thorough but constructive.",
        "documenter": "You write clear, comprehensive documentation. Include examples.",
        "refactorer": "You refactor code for clarity and maintainability. Preserve functionality."
    }
    
    return ClaudeAgentOptions(
        system_prompt=prompts[role],
        allowed_tools=tools,
        permission_mode='acceptEdits',
        setting_sources=["project"]
    )

# Usage
tester_options = await create_specialist_agent("tester", ["Read", "Write", "Bash"])
```

#### The Orchestrator Pattern
Coordinate multiple agents:

```python
async def orchestrator_agent():
    """Main agent that delegates to specialists."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a project orchestrator.
        Break down complex tasks and delegate to specialists:
        - test-writer for tests
        - security-reviewer for security checks
        - documenter for documentation
        
        Verify each step before moving forward.""",
        
        allowed_tools=["Agent", "Read"],
        setting_sources=["project"]
    )
    
    return options
```

#### The Iterative Improvement Pattern
Build feedback loops into agents:

```python
async def self_improving_agent():
    options = ClaudeAgentOptions(
        system_prompt="""For each task:
        1. Generate initial solution
        2. Run tests and linters
        3. Fix any issues found
        4. Repeat until all checks pass
        5. Run final verification
        
        Never settle for code with failures.""",
        
        allowed_tools=["Read", "Write", "Bash"],
        permission_mode='acceptEdits'
    )
    
    return options
```

### 2. Context Management Strategies

#### Use File Structure as Context

```
project/
├── CLAUDE.md                  # Top-level instructions
├── src/
│   ├── README.md              # Module overview
│   ├── api/
│   │   ├── README.md          # API documentation
│   │   └── endpoints.py
│   └── database/
│       ├── README.md
│       └── models.py
└── .claude/
    ├── settings.json          # Permissions
    └── agents/
        ├── api-developer.md
        └── db-specialist.md
```

#### Dynamic Context Building

```python
async def build_context_dynamically():
    """Let agent discover relevant context."""
    
    options = ClaudeAgentOptions(
        system_prompt="""When given a task:
        1. Use grep to find relevant files
        2. Read the most important files
        3. Check for related documentation
        4. Only then begin implementation
        
        Don't assume context - discover it.""",
        
        allowed_tools=["Read", "Grep", "WebSearch"]
    )
```

### 3. Tool Usage Patterns

#### Progressive Tool Access

```python
# Start restrictive
initial_options = ClaudeAgentOptions(
    allowed_tools=["Read", "Grep"],
    permission_mode='default'
)

# After verification, expand access
verified_options = ClaudeAgentOptions(
    allowed_tools=["Read", "Write", "Bash"],
    permission_mode='acceptEdits'
)
```

#### Tool Composition

```python
async def composed_workflow():
    """Combine tools for powerful workflows."""
    
    options = ClaudeAgentOptions(
        system_prompt="""Research workflow:
        1. WebSearch to find relevant articles
        2. WebFetch to retrieve full content
        3. Grep local files for related information
        4. Synthesize findings
        5. Write comprehensive report""",
        
        allowed_tools=["WebSearch", "WebFetch", "Read", "Grep", "Write"]
    )
```

### 4. Error Handling and Resilience

```python
async def resilient_agent():
    """Agent with robust error handling."""
    
    async def error_recovery_hook(input_data, tool_use_id, context):
        """Recover from tool failures."""
        
        error = input_data.get('error')
        if error:
            print(f"Error occurred: {error}")
            
            # Inject recovery context
            return {
                'hookSpecificOutput': {
                    'hookEventName': 'PostToolUse',
                    'additionalContext': f"""
                    The previous operation failed with: {error}
                    Try an alternative approach.
                    """
                }
            }
        return {}
    
    options = ClaudeAgentOptions(
        system_prompt="If operations fail, try alternative approaches.",
        hooks={
            'PostToolUse': [HookMatcher(hooks=[error_recovery_hook])]
        }
    )
    
    try:
        async for message in query(prompt="Build feature", options=options):
            print(message)
    except Exception as e:
        print(f"Agent failed: {e}")
        # Implement fallback or retry logic
```

### 5. Testing Strategies

```python
import pytest

@pytest.mark.asyncio
async def test_agent_response():
    """Test agent behavior."""
    
    options = ClaudeAgentOptions(
        system_prompt="You are a calculator. Only return numbers.",
        allowed_tools=[],  # No tools for simple test
        max_turns=1
    )
    
    response_text = ""
    async for message in query(prompt="What is 2+2?", options=options):
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == 'text':
                    response_text += block.text
    
    assert "4" in response_text

@pytest.mark.asyncio
async def test_agent_tool_usage():
    """Test that agent uses correct tools."""
    
    tools_used = []
    
    async def track_tools(input_data, tool_use_id, context):
        tools_used.append(input_data['tool_name'])
        return {}
    
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Grep"],
        hooks={
            'PreToolUse': [HookMatcher(hooks=[track_tools])]
        }
    )
    
    async for _ in query(prompt="Find all TODO comments", options=options):
        pass
    
    assert "Grep" in tools_used
```

### 6. Production Deployment

#### Configuration Management

```python
import os
from dataclasses import dataclass

@dataclass
class AgentConfig:
    environment: str
    permission_mode: str
    allowed_tools: list
    max_turns: int

def get_config() -> AgentConfig:
    """Environment-specific configuration."""
    
    env = os.getenv("ENVIRONMENT", "development")
    
    configs = {
        "development": AgentConfig(
            environment="development",
            permission_mode="acceptEdits",
            allowed_tools=["Read", "Write", "Bash", "WebSearch"],
            max_turns=100
        ),
        "staging": AgentConfig(
            environment="staging",
            permission_mode="default",
            allowed_tools=["Read", "Write", "Bash"],
            max_turns=50
        ),
        "production": AgentConfig(
            environment="production",
            permission_mode="default",
            allowed_tools=["Read", "Grep"],
            max_turns=30
        )
    }
    
    return configs[env]

# Usage
config = get_config()
options = ClaudeAgentOptions(
    permission_mode=config.permission_mode,
    allowed_tools=config.allowed_tools,
    max_turns=config.max_turns
)
```

#### Monitoring and Observability

```python
import time
import json
from datetime import datetime

class AgentMetrics:
    """Track agent performance."""
    
    def __init__(self):
        self.start_time = time.time()
        self.tool_uses = []
        self.errors = []
    
    async def track_tool_use(self, input_data, tool_use_id, context):
        """Track tool usage metrics."""
        
        self.tool_uses.append({
            'timestamp': datetime.now().isoformat(),
            'tool': input_data.get('tool_name'),
            'duration': input_data.get('duration_ms', 0)
        })
        
        return {}
    
    async def track_errors(self, input_data, tool_use_id, context):
        """Track errors."""
        
        if input_data.get('error'):
            self.errors.append({
                'timestamp': datetime.now().isoformat(),
                'error': input_data['error']
            })
        
        return {}
    
    def report(self):
        """Generate metrics report."""
        
        total_time = time.time() - self.start_time
        
        return {
            'total_duration_seconds': total_time,
            'tool_use_count': len(self.tool_uses),
            'error_count': len(self.errors),
            'tools_used': list(set(t['tool'] for t in self.tool_uses)),
            'errors': self.errors
        }

# Usage
metrics = AgentMetrics()

options = ClaudeAgentOptions(
    hooks={
        'PostToolUse': [
            HookMatcher(hooks=[metrics.track_tool_use, metrics.track_errors])
        ]
    }
)

async for message in query(prompt="Task", options=options):
    print(message)

print(json.dumps(metrics.report(), indent=2))
```

### 7. Cost Optimization

```python
async def cost_aware_agent():
    """Optimize for token usage."""
    
    options = ClaudeAgentOptions(
        system_prompt="""Be concise in responses.
        Only read files when necessary.
        Use grep before reading entire files.
        Avoid redundant tool calls.""",
        
        max_turns=20,  # Limit conversation length
        allowed_tools=["Read", "Grep", "Write"]
    )
```

### 8. Security Checklist

- [ ] Use `permission_mode='default'` in production
- [ ] Explicitly define `allowed_tools`
- [ ] Block dangerous tools in `disallowed_tools`
- [ ] Implement PreToolUse hooks for validation
- [ ] Log all tool usage with PostToolUse hooks
- [ ] Never expose secrets in system prompts or context
- [ ] Use short-lived tokens for authentication
- [ ] Implement rate limiting
- [ ] Run in sandboxed environments when possible
- [ ] Regular security audits of agent logs

---

## Examples & Use Cases

### Example 1: Code Review Agent

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher

async def code_review_agent(file_path: str):
    """Comprehensive code review agent."""
    
    async def log_findings(input_data, tool_use_id, context):
        """Log review findings."""
        with open('review_log.txt', 'a') as f:
            f.write(f"Reviewed: {file_path}\n")
        return {}
    
    options = ClaudeAgentOptions(
        system_prompt="""You are an expert code reviewer.
        
        Review checklist:
        1. Code quality and style
        2. Potential bugs
        3. Security vulnerabilities
        4. Performance issues
        5. Test coverage
        
        Provide constructive feedback with examples.""",
        
        allowed_tools=["Read", "Grep", "Bash"],
        permission_mode='default',
        hooks={
            'PostToolUse': [HookMatcher(hooks=[log_findings])]
        }
    )
    
    async for message in query(
        prompt=f"Review {file_path} and provide detailed feedback",
        options=options
    ):
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == 'text':
                    print(block.text)

asyncio.run(code_review_agent("src/api/auth.py"))
```

### Example 2: Documentation Generator

```python
async def documentation_generator():
    """Generate comprehensive documentation."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a technical writer.
        
        For each module:
        1. Read the code
        2. Identify public APIs
        3. Document parameters and return values
        4. Provide usage examples
        5. Add to README.md
        
        Write clear, beginner-friendly documentation.""",
        
        allowed_tools=["Read", "Write", "Grep"],
        permission_mode='acceptEdits',
        setting_sources=["project"]
    )
    
    async for message in query(
        prompt="Generate documentation for all modules in src/",
        options=options
    ):
        print(message)

asyncio.run(documentation_generator())
```

### Example 3: Test Generator with Verification

```python
async def test_generator_with_verification():
    """Generate tests and verify they pass."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a test engineer.
        
        For each function:
        1. Write comprehensive tests
        2. Run the tests
        3. If tests fail, fix them
        4. Verify 100% pass rate
        5. Check code coverage
        
        Don't move to next function until tests pass.""",
        
        allowed_tools=["Read", "Write", "Bash"],
        permission_mode='acceptEdits'
    )
    
    async for message in query(
        prompt="Write and verify tests for src/utils.py",
        options=options
    ):
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == 'tool_use' and block.tool_name == 'Bash':
                    print(f"Running: {block.tool_input.get('command')}")

asyncio.run(test_generator_with_verification())
```

### Example 4: Research Assistant with Web Search

```python
async def research_assistant(topic: str):
    """Comprehensive research agent."""
    
    options = ClaudeAgentOptions(
        system_prompt="""You are a research assistant.
        
        Research process:
        1. WebSearch for recent articles
        2. WebFetch promising sources
        3. Read local documentation
        4. Cross-reference information
        5. Synthesize findings
        6. Write detailed report
        
        Cite all sources.""",
        
        allowed_tools=["WebSearch", "WebFetch", "Read", "Write"],
        permission_mode='acceptEdits'
    )
    
    print(f"Researching: {topic}")
    
    async for message in query(
        prompt=f"Research '{topic}' and create a comprehensive report",
        options=options
    ):
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == 'text':
                    print(block.text)

asyncio.run(research_assistant("AI safety best practices"))
```

### Example 5: Database Migration Generator

```python
async def migration_generator():
    """Generate database migrations."""
    
    # Custom MCP tool for database inspection
    from claude_agent_sdk import tool, create_sdk_mcp_server
    
    @tool("inspect_db", "Inspect database schema", {"table": str})
    async def inspect_database(args):
        # Your database inspection logic
        return {
            "content": [{
                "type": "text",
                "text": f"Schema for {args['table']}: ..."
            }]
        }
    
    db_server = create_sdk_mcp_server(
        name="database",
        tools=[inspect_database]
    )
    
    options = ClaudeAgentOptions(
        system_prompt="""You generate database migrations.
        
        Process:
        1. Inspect current schema
        2. Compare with desired state
        3. Generate migration SQL
        4. Include rollback script
        5. Add tests for migration""",
        
        mcp_servers={"db": db_server},
        allowed_tools=["Read", "Write", "mcp__db__inspect_db"],
        permission_mode='acceptEdits'
    )
    
    async for message in query(
        prompt="Create migration to add user_preferences table",
        options=options
    ):
        print(message)

asyncio.run(migration_generator())
```

### Example 6: Multi-Agent Pipeline

```python
async def documentation_pipeline():
    """Multi-agent documentation pipeline."""
    
    # Main orchestrator
    orchestrator_options = ClaudeAgentOptions(
        system_prompt="""Coordinate documentation workflow:
        1. Delegate analysis to code-analyzer
        2. Delegate documentation to doc-writer
        3. Delegate diagram creation to diagram-generator
        4. Compile final document""",
        
        allowed_tools=["Agent", "Read", "Write"],
        setting_sources=["project"]
    )
    
    async for message in query(
        prompt="Create complete documentation for the project",
        options=orchestrator_options
    ):
        if hasattr(message, 'type'):
            if message.type == 'subagent_start':
                print(f"\n→ Starting: {message.agent_name}")
            elif message.type == 'subagent_complete':
                print(f"✓ Completed: {message.agent_name}")
            elif message.type == 'text':
                print(message.content)

asyncio.run(documentation_pipeline())
```

### Example 7: Interactive Development Assistant

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
import readline from "readline";

async function interactiveDevelopmentAssistant() {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
  });

  const question = (prompt: string): Promise<string> =>
    new Promise((resolve) => rl.question(prompt, resolve));

  const options = {
    systemPrompt: `You are a development assistant.
      Help with coding tasks, debugging, and architecture decisions.
      Always explain your reasoning.`,

    allowedTools: ["Read", "Write", "Edit", "Bash", "Grep"],
    permissionMode: "default" as const,
    settingSources: ["project" as const],
  };

  console.log("Development Assistant Ready (type 'exit' to quit)");

  async function* chatLoop() {
    while (true) {
      const userInput = await question("\nYou: ");

      if (userInput.toLowerCase() === "exit") {
        break;
      }

      yield {
        type: "user",
        message: {
          role: "user",
          content: userInput,
        },
      };
    }
  }

  for await (const message of query({ prompt: chatLoop(), options })) {
    if (message.type === "assistant") {
      console.log("\nAssistant:", message.content);
    }
  }

  rl.close();
}

interactiveDevelopmentAssistant();
```

---

## Troubleshooting

### Common Issues

#### CLINotFoundError

**Problem:** `CLINotFoundError: Claude Code CLI not found`

**Solutions:**
1. Install Claude Code CLI:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. Verify installation:
   ```bash
   claude --version
   ```

3. Check PATH (Windows):
   - Add `C:\Users\<user>\.local\bin` to PATH
   - Restart terminal

4. Check PATH (Mac/Linux):
   ```bash
   which claude
   echo $PATH
   ```

#### Authentication Errors

**Problem:** `API key not found` or `Authentication failed`

**Solutions:**
1. Set API key:
   ```bash
   export ANTHROPIC_API_KEY="your_key_here"
   ```

2. Verify key is set:
   ```bash
   echo $ANTHROPIC_API_KEY
   ```

3. Check key validity at https://console.anthropic.com/

#### Context Overflow

**Problem:** `Context window exceeded` or `Token limit reached`

**Solutions:**
1. Reduce max_turns:
   ```python
   options = ClaudeAgentOptions(max_turns=20)
   ```

2. Use more specific prompts to reduce exploration

3. Enable aggressive context compaction

4. Break task into smaller subtasks

#### Tool Permission Denied

**Problem:** `Permission denied for tool: Bash`

**Solutions:**
1. Add tool to allowed_tools:
   ```python
   options = ClaudeAgentOptions(
       allowed_tools=["Bash"]
   )
   ```

2. Check permission mode:
   ```python
   permission_mode='acceptEdits'  # More permissive
   ```

3. Review PreToolUse hooks for blocks

4. Check .claude/settings.json for deny rules

#### MCP Server Connection Failed

**Problem:** `Failed to connect to MCP server`

**Solutions:**
1. Verify server is installed:
   ```bash
   npx @modelcontextprotocol/server-filesystem --version
   ```

2. Check server command and args:
   ```python
   mcp_servers={
       "fs": {
           "type": "stdio",
           "command": "npx",  # Correct command
           "args": ["@modelcontextprotocol/server-filesystem"]
       }
   }
   ```

3. Test server manually:
   ```bash
   npx @modelcontextprotocol/server-filesystem
   ```

4. Check server logs for errors

#### Slow Performance

**Problem:** Agent is slow or timing out

**Solutions:**
1. Use streaming mode for faster feedback:
   ```python
   async for message in query(...):  # Streaming
   ```

2. Reduce file reads - use grep first:
   ```python
   system_prompt="Always use grep before reading large files"
   ```

3. Limit tool access:
   ```python
   allowed_tools=["Read", "Grep"]  # Remove slow tools
   ```

4. Check for infinite loops in agent behavior

5. Set reasonable max_turns

#### Missing Project Settings

**Problem:** `CLAUDE.md not being loaded`

**Solutions:**
1. Enable setting sources:
   ```python
   options = ClaudeAgentOptions(
       setting_sources=["project"]  # Must explicitly enable
   )
   ```

2. Verify file location:
   - `.claude/CLAUDE.md` OR
   - `CLAUDE.md` in project root

3. Check file permissions

#### Hook Errors

**Problem:** Hooks not executing or causing errors

**Solutions:**
1. Wrap hooks in try-except:
   ```python
   async def safe_hook(input_data, tool_use_id, context):
       try:
           # Your logic
           return {}
       except Exception as e:
           print(f"Hook error: {e}")
           return {}  # Don't block on errors
   ```

2. Return proper structure:
   ```python
   return {}  # Valid
   return None  # Invalid
   ```

3. Check matcher syntax:
   ```python
   HookMatcher(matcher='Bash')  # Tool name
   HookMatcher(matcher='Bash|Write')  # Multiple tools
   HookMatcher(hooks=[...])  # All tools
   ```

### Debug Mode

Enable verbose logging:

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger('claude_agent_sdk')
logger.setLevel(logging.DEBUG)
```

**TypeScript:**

```typescript
process.env.DEBUG = "claude-agent-sdk:*";
```

### Getting Help

1. **Documentation**: https://docs.claude.com/en/api/agent-sdk/overview
2. **GitHub Issues**:
   - Python: https://github.com/anthropics/claude-agent-sdk-python/issues
   - TypeScript: https://github.com/anthropics/claude-agent-sdk-typescript/issues
3. **Discord**: Join Claude Developers Discord
4. **Support**: https://support.claude.com

---

## Resources

### Official Documentation

- **Agent SDK Overview**: https://docs.claude.com/en/api/agent-sdk/overview
- **Python SDK Reference**: https://docs.claude.com/en/api/agent-sdk/python
- **TypeScript SDK Reference**: https://docs.claude.com/en/api/agent-sdk/typescript
- **Claude Code Docs**: https://docs.claude.com/en/docs/claude-code

### GitHub Repositories

- **Python SDK**: https://github.com/anthropics/claude-agent-sdk-python
- **TypeScript SDK**: https://github.com/anthropics/claude-agent-sdk-typescript
- **MCP Servers**: https://github.com/modelcontextprotocol/servers

### API and Tools

- **Claude Console**: https://console.anthropic.com/
- **API Documentation**: https://docs.anthropic.com/en/api
- **MCP Documentation**: https://modelcontextprotocol.io/

### Community Resources

- **Awesome Claude Code Subagents**: Community-curated subagent library
- **MCP Community**: https://www.claudemcp.com/
- **Discord**: Claude Developers Discord server

### Blog Posts and Guides

- **Building Agents with Claude Agent SDK** (Anthropic Engineering)
- **Claude Code Best Practices** (Anthropic)
- **Agent SDK Tutorial** (DataCamp)

### Learning Path

1. **Start Here**: Install SDK and run quick start example
2. **Learn Core Concepts**: System prompts, permissions, tools
3. **Build Simple Agent**: Create a read-only code reviewer
4. **Add Complexity**: Implement hooks and custom tools
5. **Multi-Agent**: Build orchestrator with subagents
6. **Production**: Deploy with monitoring and security

### Example Projects

Check the GitHub examples directories for:
- Quick start examples
- Streaming mode examples
- Hook implementations
- MCP server integration
- Multi-agent workflows
- Production deployment patterns

---

## Appendix: Quick Reference

### Python SDK Quick Reference

```python
# Basic query
from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(
    system_prompt="You are...",
    allowed_tools=["Read", "Write"],
    permission_mode='acceptEdits'
)

async for message in query(prompt="Task", options=options):
    print(message)

# Interactive client
from claude_agent_sdk import ClaudeSDKClient

async with ClaudeSDKClient(options=options) as client:
    await client.start(prompt="Initial")
    async for message in client.receive_response():
        print(message)
    
    await client.send("Follow-up")
    async for message in client.receive_response():
        print(message)

# Custom tool
from claude_agent_sdk import tool, create_sdk_mcp_server

@tool("name", "description", {"arg": type})
async def my_tool(args):
    return {"content": [{"type": "text", "text": "result"}]}

server = create_sdk_mcp_server(name="server", tools=[my_tool])

# Hook
async def my_hook(input_data, tool_use_id, context):
    return {}

options = ClaudeAgentOptions(
    hooks={'PreToolUse': [HookMatcher(hooks=[my_hook])]}
)
```

### TypeScript SDK Quick Reference

```typescript
// Basic query
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Task",
  options: {
    systemPrompt: "You are...",
    allowedTools: ["Read", "Write"],
    permissionMode: "acceptEdits",
  },
})) {
  console.log(message);
}

// Custom tool
import { tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const myTool = tool(
  "name",
  "description",
  { arg: z.string() },
  async (args) => ({
    content: [{ type: "text", text: "result" }],
  })
);

const server = createSdkMcpServer({
  name: "server",
  tools: [myTool],
});
```

### Permission Modes

| Mode | Edits | Bash | Prompts | Use Case |
|------|-------|------|---------|----------|
| `default` | Ask | Ask | Sensitive ops | Production |
| `acceptEdits` | Auto | Ask | File writes | Development |
| `bypassPermissions` | Auto | Auto | None | Testing only |
| `manual` | Ask | Ask | Everything | High security |

### Built-in Tools

| Tool | Description | Risk Level |
|------|-------------|------------|
| Read | Read file contents | Low |
| Write | Create new files | Medium |
| Edit | Modify existing files | Medium |
| MultiEdit | Edit multiple files | Medium |
| Bash | Execute shell commands | High |
| WebSearch | Search the web | Low |
| WebFetch | Fetch web pages | Low |
| Grep | Search file contents | Low |
| Glob | List files | Low |
| Agent | Launch subagents | Medium |

### Hook Events

- `PreToolUse` - Before tool execution
- `PostToolUse` - After successful tool use
- `SessionStart` - Session initialization
- `UserPromptSubmit` - User sends message
- `Notification` - Agent sends notification
- `Stop` - Response complete
- `SubagentStart` - Subagent launches
- `SubagentStop` - Subagent completes
- `ErrorEscalation` - Error occurs

---

**End of Guide**

*For the latest updates, visit: https://docs.claude.com/en/api/agent-sdk/overview*

*This guide covers Claude Agent SDK as of October 2025. Features and APIs may change in future versions.*
