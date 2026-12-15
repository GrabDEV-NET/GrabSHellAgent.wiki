<sub>🇬🇧 English · [🇩🇪 Deutsch](Agent-Forwarding-nutzen)</sub>

## What for

If you're working on a server and want to go on from there, for example `git pull` from a private repository or `ssh` to the next server, the server needs a key. With agent forwarding, it asks the agent on your PC for a signature. The key itself stays on your PC.

## Which keys

- The key you used to sign in to this session.
- In addition, all keys with **Forward in all sessions** checked in GrabSHellAgent. These are also available after signing in with a password. This is off by default.

Changes in the agent apply immediately.

## Confirmation prompt

Before a program on the server uses your key, GrabSHell asks: **Once**, **For this connection** (only this key) or **Refuse**.

GrabSHell recognizes signatures of files, such as signed Git commits, and names them in the prompt. They are asked for every time, even if the prompt is turned off. A server can never get a signature for a login on a web site through the [browser extension](Signing-in-with-the-browser).

## Turn on and off

Forwarding is off for new sessions, the prompt is on. Sessions taken over from PuTTY, SecureCRT or an SSH config keep their setting. You switch both here:

- for a session in the connection dialog
- for a folder or a session in the context menu
- in a tab's menu, then after reconnecting
- for server lists from databases, with exceptions for individual servers

A team file or database file can never turn off the prompt.

## Limits

- Jump hosts and file windows never get the key.
- It is only offered to OpenSSH and Dropbear servers.

> [!WARNING]
> Anyone with administrator rights on the server can use your forwarded agent while the connection is open. So leave the prompt on, especially for servers you don't manage yourself.

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/agent/forwarding.html).</sub>
