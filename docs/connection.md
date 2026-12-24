[<img src="../assets/mark.png" width="32" alt="Golden Terminal home">](https://goldenterminal.dev/) · [Overview](../README.md) · [Script verification](verify.md) · [Permissions](trust.md)

# Connect an AI app and a computer

Golden Terminal needs two connections. The AI app signs in to the hosted MCP service. The computer runs a temporary session. Signing in to your account alone leaves the computer offline.

## Check your AI app

| Setting | Value |
| --- | --- |
| Name | Golden Terminal |
| Server URL | `https://mcp.goldenterminal.dev/client-mcp` |
| Authentication | OAuth |
| Required capabilities | Remote MCP, tool discovery and command execution |

Check the app’s plan and workspace settings. Some configurations allow only read or fetch tools. If the app does not expose `exec`, it cannot run a terminal command through this connection.

For ChatGPT on the web, use the [custom MCP setup guide](https://goldenterminal.dev/help/connections/#chatgpt-custom). Authorize Golden Terminal, then select it in a new conversation. For another app, check its remote MCP and OAuth support before starting a session. Menu names vary by client.

## Choose where to run the session

| Computer | Open | Check first |
| --- | --- | --- |
| Windows | Windows PowerShell, or CMD for the published command | Use a standard user. The Windows script runs in PowerShell. |
| macOS | Terminal | The script uses the system shell, `curl`, `plutil` and `osascript`. |
| Linux | An interactive terminal, including SSH with a PTY | Check `sh`, `curl`, `python3`, `setsid` and standard shell utilities. |

[Inspect the clients](verify.md) and follow the [current setup instructions](https://goldenterminal.dev/help/connections/#install). Keep the terminal open. If the browser does not open, follow the temporary link from the terminal in your own browser. This also works when a Linux server has no graphical desktop. Keep that link out of chat.

Use the same Golden account in both places. Wait for `ONLINE`. Ask the assistant to show the Golden account reference and list the available machines. Compare it with My Account and confirm the computer. A label such as `connected-device` alone cannot establish which physical computer you intended.

## Linux over SSH

Open an interactive SSH session on the Linux host. If your SSH client does not allocate a terminal by default, request a pseudo-terminal with `ssh -t user@host`, replacing the example with your account and host.

Before starting Golden, check the terminal and prerequisites on the Linux machine.

```sh
tty
command -v sh curl python3 setsid mktemp awk sed tr tail wc
```

Expect a terminal device and a path for each utility. If a program is missing, resolve that prerequisite before continuing. A background job or a non-interactive SSH command cannot replace a foreground session.

Run the [reviewed shell script](verify.md#macos-and-linux) on the remote machine. No desktop, Node.js or background service is required. Open the temporary link in your own browser and complete pairing. Press Ctrl+C in the Golden session to disconnect. If you use `tmux` or `screen`, reattach before stopping Golden.

## Troubleshoot the first check

| Symptom | What to check |
| --- | --- |
| No Golden tools appear | Check that the connection is authorized and selected in this conversation. |
| Targets appear, but commands are unavailable | Check whether the app exposes `exec` and allows actions in your workspace. |
| No computer is online | Check the terminal window, browser confirmation and account match. |
| The account or computer is wrong | Stop the session. Reconnect both sides with the intended account. |
| A command timed out | Check the current state before repeating it. A timeout leaves the outcome uncertain. |

Press Ctrl+C in the terminal running Golden to disconnect. A detached terminal multiplexer can keep running. Existing persistent agents use a separate lifecycle.

[More troubleshooting](https://goldenterminal.dev/help/troubleshooting/) · [Back to the first check](../README.md) · [Review permissions](trust.md)
