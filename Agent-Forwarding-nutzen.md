<sub>🇩🇪 Deutsch · [🇬🇧 English](Agent-forwarding)</sub>

## Wozu

Arbeitest du auf einem Server und willst von dort weiter, etwa `git pull` von einem privaten Repository oder `ssh` auf den nächsten Server, braucht der Server einen Schlüssel. Mit Agent-Forwarding fragt er deinen Agent auf dem PC um eine Unterschrift. Der Schlüssel selbst bleibt auf dem PC.

## Welche Schlüssel

- Der Schlüssel, mit dem du dich an dieser Sitzung angemeldet hast.
- Zusätzlich alle Schlüssel, bei denen im GrabSHellAgent **In allen Sitzungen weiterleiten** angehakt ist. Diese stehen auch nach einer Anmeldung mit Passwort zur Verfügung. Standardmäßig ist das aus.

Änderungen im Agent gelten sofort.

## Rückfrage

Bevor ein Programm auf dem Server deinen Schlüssel nutzt, fragt GrabSHell: **Einmal**, **Für diese Verbindung** (nur dieser Schlüssel) oder **Ablehnen**.

Signaturen für Dateien, etwa signierte Git-Commits, erkennt GrabSHell und nennt sie in der Rückfrage. Sie werden jedes Mal einzeln erfragt, auch wenn die Rückfrage aus ist. Anmeldungen bei Webseiten über die [Browser-Erweiterung](Anmeldung-im-Browser) kann ein Server nie unterschreiben lassen.

## Ein- und ausschalten

Forwarding ist für neue Sitzungen aus, die Rückfrage an. Übernimmst du Sitzungen aus PuTTY, SecureCRT oder einer SSH-Konfiguration, gilt deren Einstellung. Du schaltest beides hier um:

- für eine Sitzung im Verbindungsdialog
- für einen Ordner oder eine Sitzung im Kontextmenü
- im Menü eines Tabs, dann nach einem Neuverbinden
- für Serverlisten aus Datenbanken, mit Ausnahmen für einzelne Server

Eine Team-Datei oder Datenbank-Datei kann die Rückfrage nie abschalten.

## Grenzen

- Jump-Hosts und Dateifenster bekommen den Schlüssel nie.
- Angeboten wird er nur OpenSSH- und Dropbear-Servern.

> [!WARNING]
> Wer auf dem Server Administratorrechte hat, kann deinen weitergeleiteten Agent benutzen, solange die Verbindung besteht. Lass die Rückfrage deshalb an, besonders bei Servern, die du nicht selbst verwaltest.

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/agent/forwarding.html).</sub>
