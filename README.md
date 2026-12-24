[![Golden Terminal](assets/cover.webp)](https://goldenterminal.dev/)

# Golden Terminal

Connect the AI assistant you already use to a computer or server you’re authorized to manage. Ask why a service failed, which files are filling a drive, or whether a deployment worked. Your assistant can run commands and check results directly from chat.

**Windows · macOS · Linux** &nbsp; | &nbsp; Temporary terminal sessions over the Model Context Protocol (MCP)

[Get started](docs/connection.md) · [Inspect the scripts](docs/verify.md) · [Review permissions](docs/trust.md) · [Try an example](examples.md)

## Is Golden Terminal open source?

The two [temporary session clients](https://github.com/goldenterminal/golden-terminal-client) are open source under the [MIT license](https://github.com/goldenterminal/golden-terminal-client/blob/main/session/LICENSE). The hosted service and persistent agent remain closed source. The MIT license covers only the two scripts listed below. It does not cover the documentation or branding.

| Platform | Inspect the source | Verify the download |
| --- | --- | --- |
| Windows | [session.ps1](https://github.com/goldenterminal/golden-terminal-client/blob/main/session/session.ps1) | [PowerShell instructions](docs/verify.md#windows) |
| macOS and Linux | [session.sh](https://github.com/goldenterminal/golden-terminal-client/blob/main/session/session.sh) | [Shell instructions](docs/verify.md#macos-and-linux) |

Before you connect, [download the script without running it](docs/verify.md) and compare its SHA-256 hash with the [client checksums](https://github.com/goldenterminal/golden-terminal-client/blob/main/SHA256SUMS). You can review how the script receives commands, runs them and returns results to your assistant.

> [!IMPORTANT]
> A command can read or change anything your terminal account can access. Output can reach your AI provider. Use a standard account on a test machine first. Asking for a read-only check in chat does not enforce read-only access.

## Try a result you can verify

1. **Connect your AI app.** Add Golden Terminal as a remote MCP server with OAuth. Your app and workspace must allow command execution. [Connection settings](docs/connection.md#check-your-ai-app)
2. **Start a temporary session.** Review the script, run the local copy and confirm the connection in your browser. Keep the terminal open. Session Mode requires no Node.js or background service.
3. **Confirm the computer.** Ask the assistant to list Golden Terminal targets and show your Golden account reference. Compare it with My Account on the computer. Stop if the account or device is unexpected.

Send this request in your chat.

> Check the system drive on the computer I confirmed. Show its name, total capacity and free space, including units. Tell me which command you ran. Don’t change anything.

Compare the answer with your storage settings. On macOS or Linux you can also run `df -h /` in a second terminal. Check that both readings refer to the same volume.

**To disconnect**, press Ctrl+C in the terminal running Golden. This stops new requests through that session. Completed changes remain and work already started may continue.

## Choose your platform

| Platform | Where to start | Inspect before use |
| --- | --- | --- |
| Windows | Windows PowerShell under your usual account | [Review session.ps1](docs/verify.md#windows) |
| macOS | Terminal | [Review session.sh](docs/verify.md#macos-and-linux) |
| Linux | A local terminal or interactive SSH session with a PTY | [Linux setup and disconnect](docs/connection.md#linux-over-ssh) |

## Two checks from the field

| [![Three rack servers](assets/server.svg)](https://goldenterminal.dev/blog/ai-server-diagnostics/) | [![Graphics card with two fans](assets/gpu.svg)](https://goldenterminal.dev/blog/gpu-repair-with-ai/) |
| --- | --- |
| **Linux · Two reachable servers** | **Windows · A GPU reading of 0 °C** |
| Both machines had spare capacity, yet systemd reported a degraded state. The next step was to identify the failed units and check the affected applications. | A second reading showed **37 °C** before any repair. The comparison pointed to a problem in the monitoring software and driver stack. |
| [Read the server checks](https://goldenterminal.dev/blog/ai-server-diagnostics/) | [Read the GPU diagnosis](https://goldenterminal.dev/blog/gpu-repair-with-ai/) |

[Try these tasks on your own machine](examples.md) · [Troubleshoot a connection](docs/connection.md#troubleshoot-the-first-check)

## How the connection works

Your AI app decides which commands to request. The hosted Golden service routes them to the paired session. The local script runs them with the permissions of the user who opened the terminal. Results travel back through Golden to the AI app.

[What gets recorded?](docs/trust.md#where-does-the-output-go) · [What happens when I disconnect?](docs/trust.md#how-do-i-stop-access) · [How can I review the code?](docs/verify.md#what-to-read-in-the-code)

## Help and feedback

- **Setup and account support** · [Help center](https://goldenterminal.dev/help/) or [support@goldenterminal.dev](mailto:support@goldenterminal.dev). Include your OS and a short description. Keep credentials and logs private.
- **Subscriptions and billing** · [billing@goldenterminal.dev](mailto:billing@goldenterminal.dev). Include your order reference if available. Never send card details.
- **Documentation** · [Suggest a correction](CONTRIBUTING.md).
- **Security** · [Report a concern privately](SECURITY.md).
