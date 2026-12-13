<sub>🇬🇧 English · [🇩🇪 Deutsch](GrabSHellAgent-im-Überblick)</sub>

<img src="images/icon-agent.webp" width="56" align="right" alt="">

![The GrabSHellAgent window](images/en/agent.webp)

## What the agent does

Instead of giving the private key to every program, you load it into the agent once. Programs that want to sign in ask the agent for a signature. The key itself never leaves the agent.

GrabSHellAgent serves three kinds of programs at the same time:

| Programs | Route |
|---|---|
| GrabSHell | the agent's own channel |
| Windows OpenSSH, Git, VS Code and everything built on them | pipe `openssh-ssh-agent` |
| PuTTY, WinSCP, FileZilla and other PuTTY-compatible programs | like Pageant |

At the bottom of the window, a ✓ after GrabSHell, OpenSSH and PuTTY shows which routes are active. An ✗ means another agent is already running there. GrabSHellAgent leaves it alone and takes over as soon as it ends.

## Install

The agent is included in GrabSHell. On its own, it's available as `GrabSHellAgent-<Version>-setup.exe` on the [download page](https://grabdev.net/downloads.html). It's always free of charge, for personal and business use, and needs no license key.

With **Start with Windows**, it runs in the notification area of the taskbar after you sign in. Click the icon to open the window.

## Updates

If you want, the agent looks for updates itself and reports them in the notification area. The setting is at the bottom of the window. Click the notification to see the update; it's only installed after you confirm. GrabSHell uses this result too, so both programs don't have to check.

## Next steps

- [Manage keys](Manage-keys): add keys, remember passphrases, ask before use
- [Connect programs](Connect-programs): OpenSSH, Git, PuTTY and WinSCP
- [Agent forwarding](Agent-forwarding): use keys on servers
- [Signing in with the browser](Signing-in-with-the-browser): with the browser extension

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/agent/index.html).</sub>
