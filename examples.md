# Four tasks to try after pairing

Start each task by confirming the Golden account and computer. Use data you’re allowed to share with your AI provider. The requests below describe your intent. Operating system permissions determine what a command can do.

## A Linux server answers SSH, but is the application healthy?

> Check whether the service manager reports any failed units. Show their names and states. Explain which ones might affect my application. Don’t restart services or print full logs.

**Check the answer.** Compare the unit list with the application you actually run. On a systemd host, a degraded system state can coexist with a working website. Test the user-facing page separately before drawing conclusions.

[See what two server checks found](https://goldenterminal.dev/blog/ai-server-diagnostics/)

## GPU monitoring shows zero degrees

> Identify my graphics card and the installed display driver. Compare the temperature readings from two tools already available, if possible. Tell me what you could not verify. Don’t install tools or change drivers.

**Check the answer.** If an independent tool reports a plausible reading, investigate the monitoring software and driver versions before treating the sensor as faulty. If only one reading is available, the cause remains open.

[See the Windows GPU investigation](https://goldenterminal.dev/blog/gpu-repair-with-ai/)

## Did the intended version reach my VPS?

> In the application directory I specify, compare the checked-out revision with the version reported by the running app, if available. Check the health endpoint I give you. Don’t print environment variables, pull code or restart anything.

**Check the answer.** A successful HTTP response proves reachability. A matching build identifier is separate evidence that the expected version is running. If the app exposes no version, ask what evidence is still missing.

[Read the GitHub-to-VPS walkthrough](https://goldenterminal.dev/blog/deploy-github-repository-to-server/)

## Which folders are taking up space on my Mac?

> On this Mac, check free space on the startup volume. Compare the total sizes of Downloads and Movies, if accessible. Show folder totals only. Don’t list individual filenames or delete anything.

**Check the answer.** Compare each folder’s size with Finder’s Get Info panel. A permission error means the size is unknown. Scanning files can take time and macOS can account for shared storage differently.

[Back to Golden Terminal](README.md) · [Review access first](docs/trust.md)
