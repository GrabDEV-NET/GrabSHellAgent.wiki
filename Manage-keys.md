<sub>🇬🇧 English · [🇩🇪 Deutsch](Schlüssel-verwalten)</sub>

## Add a key

1. Click **Add key** and choose the private key file (OpenSSH or PuTTY `.ppk`).
2. If the key has a passphrase, the agent only asks for it the first time it is used.

The agent only remembers the path, public key and settings. So after a restart, the keys are ready again without you having to enter anything.

No key? Create one with [GrabKEYgen](Create-SSH-keys).

## The columns

| Column | Meaning |
|---|---|
| Name, Key type, Fingerprint | Identify the key |
| Status | **Ready**, **Ready until …** or **Locked** |
| Remember passphrase | How long the decrypted key stays in memory |
| Ask before every use | A confirmation prompt appears at every login |
| Forward in all sessions | See [Agent forwarding](Agent-forwarding) |

## Order {#order}

Programs offer servers the keys in the order of the list. Many servers give up after about six refused keys, so move the ones you use most to the top with ▲/▼ or [[Alt+↑]]/[[Alt+↓]]. The order is saved.

## Remember passphrase

The passphrase is never saved. After you enter it, only the decrypted key stays in memory, for as long as you choose: **Ask every time**, 30 minutes, 2, 4 or 8 hours, or **Until the agent restarts**. After that, the agent asks again the next time the key is used.

**Lock now** forgets all decrypted keys immediately, for example before you leave your desk.

## Ask before every use

If this option is on, every login shows "A program wants to use the key … Allow?". This way, you notice when a program uses your key that shouldn't.

The prompt names the program (for `ssh`, Git and GrabSHell with its process number, for PuTTY and WinSCP only the way it came), for logins the account and for signatures the purpose, such as `git`. After three refusals in a row, the agent refuses for 30 seconds without asking.

## Copy the public key

Select a key and click **Copy public key**. Paste it into `~/.ssh/authorized_keys` on the server:

```
echo "ssh-ed25519 AAAA… name@pc" >> ~/.ssh/authorized_keys
```

## Remove

**Remove** takes the key out of the agent. The file on the disk stays unchanged.

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/agent/keys.html).</sub>
