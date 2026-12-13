<sub>🇬🇧 English · [🇩🇪 Deutsch](Schlüssel-umwandeln)</sub>

## Open a key

Click **Open key** and choose a file: OpenSSH (`id_ed25519`, `id_rsa` …) or PuTTY (`.ppk`). If it has a passphrase, GrabKEYgen asks for it. The window then shows the public key and fingerprint.

## Save in another format

| Target | Format |
|---|---|
| OpenSSH, Git, GrabSHell, most Linux tools | OpenSSH |
| PuTTY, WinSCP, FileZilla | PuTTY `.ppk` |

Save the opened key with **Save (OpenSSH) …** or **Save (.ppk) …**. The original file stays unchanged.

## Change the passphrase

Open the key, enter the new passphrase twice and save it. After that, only the new one is valid.

> [!TIP]
> GrabSHell and GrabSHellAgent read both formats. You only need to convert for programs that require a specific format.

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/keygen/convert.html).</sub>
