# Advanced AI Agents in IDEA

## Classic features become AI-powered

### Open a new Codex session at the path.

![img.png](img.png)

### Open a new Codex session at terminal.

![img_10.png](img_10.png)

## Turn your IDE into an agent dashboard

- List sessions on the right panel
- Work with multiple tabs in the editor
- Observe the MCP calls in the services panel

Before:

![img_2.png](img_2.png)

After:

![img_1.png](img_1.png)

## Connect to your agent in one shot

Codex is the default.

![img_3.png](img_3.png)

Integrate your existing agent with IDEA.

![img_4.png](img_4.png)

Your sessions are searchable.

![img_5.png](img_5.png)

## IDE as an MCP hub

Your unified entrance to manage your MCPs for all your projects and agents.

![img_6.png](img_6.png)

One click to add IDEA MCP to your agent.

![img_8.png](img_8.png)

Your agents can access the IDE with a rich set of builtin MCP tools.

![img_7.png](img_7.png)

Install plugins from JetBrains Marketplace to enrich the MCP toolset.

![img_9.png](img_9.png)

Check what agents had done with your IDE.

![img_11.png](img_11.png)

## IDEA empowers your agent

IDEA exposes its first-level debugger to your agents with MCP and skill.

https://www.jetbrains.com/help/idea/agentic-debugging.html#debug-with-agent

IDEA exposes its warnings and context actions to help your agents write/refactor better code.

![img_12.png](img_12.png)

Example:

```json
{
    "type": "mcp_tool_event",
    "call_id": "call_zNig5GpgBwdp9FtTeSSilGKO",
    "item_id": "fc_07f1b9981a15f106016a72fab32acc8191ba1ec492ddd7ddfd",
    "name": "lint_files",
    "namespace": "mcp__idea",
    "arguments": {
        "projectPath": "/home/stream/ACodeSpace/push/BuildKodex",
        "files": [
            "Kodex/agent-storage/filesystem/src/commonMain/kotlin/io/github/stream29/kodex/agentstorage/filesystem/FileSystemAgentStorage.kt",
            "Kodex/agent-session/filesystem/src/commonMain/kotlin/io/github/stream29/kodex/agentsession/filesystem/FileSystemKodexSessionRepository.kt",
            "Kodex/agent-session/filesystem/src/commonTest/kotlin/io/github/stream29/kodex/agentsession/filesystem/FileSystemKodexSessionRepositoryTest.kt"
        ],
        "min_severity": "warning",
        "timeout": 120000
    },
    "result": {
        "items": [
            {
                "filePath": "Kodex/agent-session/filesystem/src/commonTest/kotlin/io/github/stream29/kodex/agentsession/filesystem/FileSystemKodexSessionRepositoryTest.kt",
                "problems": [
                    {
                        "severity": "WARNING",
                        "description": "Value of parameter 'text' is always '\"copied\"'",
                        "lineText": "private fun userMessage(text: String): StableCleanEvent.UserMessage =",
                        "line": 51,
                        "column": 25
                    },
                    {
                        "severity": "WARNING",
                        "description": "Value of parameter 'callId' is always '\"call-persisted\"'",
                        "lineText": "private fun pendingTool(callId: String): PendingToolEvent =",
                        "line": 56,
                        "column": 25
                    }
                ]
            }
        ]
    },
    "isError": false
}
```

Launch your IDEA as a headless MCP server, with full code insight capabilities.

```bash
idea mcpServer --project="$PWD" --port=64342 --invocation-mode=via-router --allowed-tools='*'
```

Or it can just be a simple and lightweight CLI.

```bash
idea --list-commands
idea diff <left file> <right file> [<base file>]
idea update [plugin-id]
idea merge <local file> <remote file> [<base file>] <output file>
idea format [<options>] <path>
idea inspect <project> <inspection-profile> <output> [<options>]
remote-dev-server.sh run <project> [--ssh-link-host <host>] [--ssh-link-user <user>] [--ssh-link-port <port>] [<arguments>...]
```