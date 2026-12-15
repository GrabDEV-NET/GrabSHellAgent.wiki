<sub>🇩🇪 Deutsch · [🇬🇧 English](Manage-keys)</sub>

## Schlüssel hinzufügen

1. Klicke auf **Schlüssel hinzufügen** und wähle die Datei des privaten Schlüssels (OpenSSH oder PuTTY `.ppk`).
2. Hat der Schlüssel eine Passphrase, fragt der Agent erst bei der ersten Verwendung danach.

Der Agent merkt sich nur Pfad, öffentlichen Schlüssel und Einstellungen. Nach einem Neustart stehen die Schlüssel also wieder bereit, ohne dass du etwas eingeben musst.

Keinen Schlüssel? Erzeuge einen mit [GrabKEYgen](SSH-Schlüssel-erzeugen).

## Die Spalten

| Spalte | Bedeutung |
|---|---|
| Name, Schlüsseltyp, Fingerabdruck | Erkennungsmerkmale des Schlüssels |
| Status | **Bereit**, **Bereit bis …** oder **Gesperrt** |
| Passphrase merken | Wie lange der entschlüsselte Schlüssel im Speicher bleibt |
| Vor jeder Verwendung fragen | Bei jeder Anmeldung erscheint eine Rückfrage |
| In allen Sitzungen weiterleiten | Siehe [Agent-Forwarding](Agent-Forwarding-nutzen) |

## Reihenfolge {#order}

Programme bieten Servern die Schlüssel in der Reihenfolge der Liste an. Viele Server brechen nach etwa sechs abgelehnten Schlüsseln ab. Schiebe die meistgenutzten deshalb mit ▲/▼ oder [[Alt+↑]]/[[Alt+↓]] nach oben. Die Reihenfolge bleibt gespeichert.

## Passphrase merken

Die Passphrase wird nie gespeichert. Nach der Eingabe bleibt nur der entschlüsselte Schlüssel im Speicher, und zwar so lange, wie du wählst: **Jedes Mal fragen**, 30 Minuten, 2, 4 oder 8 Stunden, oder **Bis zum Neustart des Agents**. Danach fragt der Agent bei der nächsten Verwendung wieder.

**Jetzt sperren** vergisst alle entschlüsselten Schlüssel sofort, etwa bevor du den Platz verlässt.

## Vor jeder Verwendung fragen

Ist die Option an, erscheint bei jeder Anmeldung „Ein Programm möchte den Schlüssel … verwenden. Erlauben?“. So merkst du, wenn ein Programm deinen Schlüssel nutzt, das es nicht soll.

Die Rückfrage nennt das Programm (bei `ssh`, Git und GrabSHell mit Prozessnummer, bei PuTTY und WinSCP nur den Weg), bei Anmeldungen das Konto und bei Signaturen den Zweck, etwa `git`. Nach drei Ablehnungen in Folge lehnt der Agent 30 Sekunden lang ohne Rückfrage ab.

## Öffentlichen Schlüssel kopieren

Markiere einen Schlüssel und klicke auf **Öffentlichen Schlüssel kopieren**. Füge ihn auf dem Server in `~/.ssh/authorized_keys` ein:

```
echo "ssh-ed25519 AAAA… name@pc" >> ~/.ssh/authorized_keys
```

## Entfernen

**Entfernen** nimmt den Schlüssel aus dem Agent. Die Datei auf der Festplatte bleibt unverändert.

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/agent/keys.html).</sub>
