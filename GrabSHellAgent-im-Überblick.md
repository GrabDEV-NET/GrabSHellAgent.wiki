<sub>🇩🇪 Deutsch · [🇬🇧 English](GrabSHellAgent-at-a-glance)</sub>

<img src="images/icon-agent.webp" width="56" align="right" alt="">

![Das Fenster des GrabSHellAgent](images/de/agent.webp)

## Was der Agent macht

Statt den privaten Schlüssel jedem Programm zu geben, lädst du ihn einmal in den Agent. Programme, die sich anmelden wollen, bitten den Agent um eine Unterschrift. Der Schlüssel selbst verlässt den Agent nie.

Der GrabSHellAgent bedient drei Arten von Programmen gleichzeitig:

| Programme | Weg |
|---|---|
| GrabSHell | eigener Kanal des Agents |
| OpenSSH von Windows, Git, VS Code und alles, was darauf aufbaut | Pipe `openssh-ssh-agent` |
| PuTTY, WinSCP, FileZilla und andere PuTTY-kompatible Programme | wie Pageant |

Unten im Fenster zeigt ein ✓ hinter GrabSHell, OpenSSH und PuTTY, welche Wege aktiv sind. Ein ✗ bedeutet, dass dort bereits ein anderer Agent läuft. Den lässt der GrabSHellAgent in Ruhe und übernimmt, sobald er endet.

## Installieren

Der Agent ist in GrabSHell enthalten. Allein gibt es ihn als `GrabSHellAgent-<Version>-setup.exe` auf der [Download-Seite](https://grabdev.net/downloads.html). Er ist immer kostenlos, privat und geschäftlich, und braucht keinen Lizenzschlüssel.

Mit **Mit Windows starten** läuft er nach der Anmeldung im Infobereich der Taskleiste. Ein Klick auf das Symbol öffnet das Fenster.

## Updates

Der Agent sucht auf Wunsch selbst nach Updates und meldet sie im Infobereich. Die Einstellung steht unten im Fenster. Ein Klick auf die Meldung zeigt das Update, installiert wird erst nach deiner Bestätigung. GrabSHell nutzt dieses Ergebnis mit, damit nicht beide Programme prüfen.

## Weiter

- [Schlüssel verwalten](Schlüssel-verwalten): hinzufügen, Passphrase merken, vor der Verwendung fragen
- [Programme anbinden](Programme-anbinden): OpenSSH, Git, PuTTY und WinSCP
- [Agent-Forwarding](Agent-Forwarding-nutzen): Schlüssel auf Servern nutzen
- [Anmeldung im Browser](Anmeldung-im-Browser): mit der Browser-Erweiterung

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/agent/index.html).</sub>
