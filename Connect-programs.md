<sub>🇬🇧 English · [🇩🇪 Deutsch](Programme-anbinden)</sub>

## OpenSSH, Git and VS Code

Windows comes with OpenSSH. While GrabSHellAgent is running, `ssh`, `scp`, `sftp`, Git and VS Code use its keys automatically through the `openssh-ssh-agent` pipe. You don't need to set anything up.

```
ssh user@server.example.com
git clone git@github.com:company/project.git
```

> [!NOTE]
> If the Windows service "OpenSSH Authentication Agent" is running, it occupies the same pipe. GrabSHellAgent then shows ✗ after OpenSSH. Stop and disable the service in Windows Services, and GrabSHellAgent takes over within a few seconds.

Git for Windows comes with its own OpenSSH. To make Git use the agent, switch it to the Windows OpenSSH:

```
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

## PuTTY, WinSCP and FileZilla

These programs talk to Pageant. GrabSHellAgent answers in its place. If Pageant is already running, the agent shows ✗ after PuTTY and takes over as soon as Pageant is closed.

In WinSCP and FileZilla, simply don't select a key file, and they will ask the agent.

## GrabSHell

GrabSHell asks the agent when a session has neither a password nor a key file. See [Signing in](https://docs.grabdev.net/en/grabshell/login.html).

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/agent/programs.html).</sub>
