[<img src="../assets/mark.png" width="32" alt="Golden Terminal home">](https://goldenterminal.dev/) · [Overview](../README.md) · [Setup](connection.md) · [Permissions](trust.md)

# Check the script before running it

The [connection guide](https://goldenterminal.dev/help/connections/#install) provides shortcuts that download and run the current session script in one step. To inspect the file first, use the steps below instead. The download and hash commands do not start a session.

## Reference files

On **24 December 2026**, we compared both downloads with the corresponding source files. Both SHA-256 hashes matched. The [SHA256SUMS file](../SHA256SUMS) records that snapshot. The live downloads can change.

| Platform | Download from Golden | SHA-256 |
| --- | --- | --- |
| Windows | [session.ps1](https://mcp.goldenterminal.dev/golden-agent/session.ps1) | `2ef9bf4c16a73be95b1f4eacc0b79f87a27a19433201fa2718e83942688e9b54` |
| macOS and Linux | [session.sh](https://mcp.goldenterminal.dev/golden-agent/session.sh) | `0dd909d88f1ea6d5e3308e923b6741cf263071eb34fc48fb36437cdae4f95f3e` |

Compare **all 64 characters**. A matching hash identifies the file relative to a reference you trust. It cannot prove that the script is safe or verify the hosted service. These hashes are not digital signatures.

> [!WARNING]
> If the hash differs, stop. A new release, changed line endings or an incomplete download can change the result. Check the current reference or [contact support](../SECURITY.md) before running anything. Do not replace the reference with your own result.

## Windows

Open Windows PowerShell in an empty folder as a standard user. Save the file, print its hash and open it in a text editor. Leave the original encoding and line endings intact.

```powershell
Invoke-WebRequest -UseBasicParsing -Uri 'https://mcp.goldenterminal.dev/golden-agent/session.ps1' -OutFile '.\session.ps1'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\session.ps1' | Select-Object -ExpandProperty Hash
notepad.exe .\session.ps1
```

Hash letter case does not matter. After checking the hash and [reviewing the code](#what-to-read-in-the-code), run the local copy only if you accept the access it grants.

```powershell
powershell.exe -NoProfile -File .\session.ps1
```

If the machine blocks the script, follow your organization’s execution policy. Keep security controls in place.

## macOS and Linux

Open a foreground terminal in an empty directory. On a Linux server, [check the SSH terminal first](connection.md#linux-over-ssh). Download the file once.

```sh
curl -qfsS https://mcp.goldenterminal.dev/golden-agent/session.sh -o session.sh
```

On **macOS**, print the digest with `shasum -a 256 session.sh`. On **Linux**, use `sha256sum session.sh`. Read the script in a text editor or with `less session.sh`.

After you have compared the hash and [reviewed the code](#what-to-read-in-the-code), start that same local file if you choose to proceed.

```sh
sh ./session.sh
```

## What to read in the code

Search the file for these names. They are landmarks in the versions checked above.

| Question | Windows | macOS and Linux |
| --- | --- | --- |
| Which service receives requests? | `$Base`, `$PairStart`, `$PollUrl` | `DEFAULT_BASE`, `BASE`, `PAIR_START`, `POLL_URL` |
| Where are tasks received? | `Invoke-GoldenPoll` | `poll_once` |
| How does a command start? | `Invoke-LocalCommand` | `execute_task` |
| Where are results sent? | `$ResultUrl`, `$resultBody` | `write_exec_result`, `post_result` |

Check the destination and your local environment before pairing. The shell script allows the default service address to be overridden by `GOLDEN_TERMINAL_AGENT_URL`. If you see a destination you do not recognize, stop and investigate before signing in.

Review the local user’s permissions and any credentials available to command-line tools. A matching script can still execute a command that changes files or sends data.

[Confirm the account and computer](connection.md) · [Review the data flow](trust.md)
