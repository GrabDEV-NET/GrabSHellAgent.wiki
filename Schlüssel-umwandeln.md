<sub>🇩🇪 Deutsch · [🇬🇧 English](Convert-keys)</sub>

## Schlüssel öffnen

Klicke auf **Schlüssel öffnen** und wähle eine Datei: OpenSSH (`id_ed25519`, `id_rsa` …) oder PuTTY (`.ppk`). Hat sie eine Passphrase, fragt GrabKEYgen danach. Danach zeigt das Fenster öffentlichen Schlüssel und Fingerabdruck.

## In ein anderes Format speichern

| Ziel | Format |
|---|---|
| OpenSSH, Git, GrabSHell, die meisten Linux-Werkzeuge | OpenSSH |
| PuTTY, WinSCP, FileZilla | PuTTY `.ppk` |

Speichere den geöffneten Schlüssel mit **Speichern (OpenSSH) …** oder **Speichern (.ppk) …**. Die Originaldatei bleibt unverändert.

## Passphrase ändern

Öffne den Schlüssel, trag die neue Passphrase zweimal ein und speichere ihn. Danach gilt nur noch die neue.

> [!TIP]
> GrabSHell und der GrabSHellAgent lesen beide Formate. Umwandeln musst du nur für Programme, die ein bestimmtes Format verlangen.

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/keygen/convert.html).</sub>
