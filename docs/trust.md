# What happens on my computer?

## Who runs commands?

Your AI app requests actions through Golden Terminal. The hosted service routes a request to the paired computer. The temporary script runs the command under the local account that opened the terminal. The result travels back through Golden to your AI app.

```mermaid
sequenceDiagram
    participant AI as AI app
    participant GT as Golden service
    participant PC as Local session
    AI->>GT: Request a command via MCP
    PC->>GT: Poll for work over HTTPS
    GT-->>PC: Return the pending command
    PC->>PC: Run as the terminal user
    PC->>GT: Send output and status
    GT-->>AI: Return the result
```

The client initiates outbound requests. You do not need to expose an inbound port for Session Mode. Your AI app chooses what to request. Golden Terminal does not supply its own AI model.

Existing SSH profiles, authenticated command-line tools and access to remote services can extend what a command can reach. For a first test, choose a standard account, preferably in a separate test environment.

## Can I make the session read-only?

A prompt can ask the assistant to inspect a problem first. It cannot enforce a restriction on the shell. For a real permission boundary, use an account or environment with access limited to what the task needs. Avoid elevated terminals and credentials you do not need.

## Where does the output go?

| Location | What to expect |
| --- | --- |
| Computer | Terminal activity can show a shortened command preview. macOS and Linux use temporary files during execution. Your OS and applications may keep their own logs. |
| Golden service | Requests and results pass through Golden. Account activity records limited metadata such as tool, time and outcome. Golden deletes raw call records after 30 days. Aggregate counters may remain. See [Audit and logging](https://goldenterminal.dev/help/audit-and-logging/) for the scope and retention of those records. |
| AI app | Results may enter the conversation and be handled under your provider’s policies. Avoid printing credentials, personal records and confidential files. |

A command preview is an activity indicator. It does not act as an approval prompt. The session source shows what the local client does. It cannot independently establish how a hosted service handles data.

## What does temporary access mean?

The local script handles commands while the session is connected. It does not install a persistent service. File access is possible through shell commands, even when the app shows only a device lookup and a command tool. An active session can receive commands without a separate confirmation in the terminal for every action.

A persistent agent has a different lifecycle and can stay available after a terminal closes. The checksums in this guide cover only the two foreground scripts. [Inspect the files](verify.md) to see what each does.

## What if I’m checking something sensitive?

Choose a test account without production credentials. Work on a sample folder and ask for counts or summaries rather than full file contents. Avoid requests that print environment variables, authentication headers or entire logs. If you need stronger isolation, use a disposable virtual machine with limited network access.

The account activity log does not store raw command arguments, standard output or standard error as part of its call history. That limit applies to the activity log. It says nothing about the retention policies of your AI provider, shell or other connected services.

## How do I stop access?

Press Ctrl+C in the window running Golden. Confirm that this session ends. Closing a local terminal normally ends the foreground process. Disconnecting an SSH viewer or detaching from `tmux` or `screen` can leave a process running.

Ending one session prevents new commands through it. It does not roll back changes, guarantee that detached jobs stop, revoke your AI app’s authorization or remove a separate persistent agent.

[Full permissions guide](https://goldenterminal.dev/help/permissions/) · [Report a concern privately](../SECURITY.md) · [Overview](../README.md)
