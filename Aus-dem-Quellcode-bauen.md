<sub>🇩🇪 Deutsch · [🇬🇧 English](Building-from-source)</sub>

Das brauchst du nur, wenn du die Programme ändern oder nachprüfen willst, was sie tun. Für die normale Nutzung
nimm die signierten Versionen von der [Download-Seite](https://grabdev.net/downloads.html).

## Was du brauchst

- das [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- `bash` und `zip`: unter Windows Git Bash oder WSL, unter Linux jede Distribution. Für Windows bauen geht auch unter Linux.

## Bauen

```sh
git clone https://github.com/GrabDEV-NET/GrabSHellAgent.git
cd GrabSHellAgent
./build.sh
```

Danach liegt in `dist/`:

| Datei | Inhalt |
|---|---|
| `dist/GrabSHellAgent/` | der Agent mit der Bridge für die Browser-Erweiterung, eigenständig (läuft ohne .NET-Installation) |
| `dist/GrabKEYgen.exe` | GrabKEYgen als eine portable Datei |
| `dist/GrabSHellAgent-extension.zip` | die Browser-Erweiterung, unsigniert |

## Gut zu wissen

- Selbst gebaute Programme sind **nicht signiert**, deshalb warnt Windows SmartScreen eventuell.
- Die Update-Prüfung eines selbst gebauten Programms schaut trotzdem auf updates.grabdev.net und bietet die offizielle,
  signierte Version an. Updates werden vor der Installation mit dem öffentlichen Schlüssel in
  `src/Keys/Updates/UpdatePublicKey.cs` geprüft.
- Firefox installiert nur signierte Erweiterungen dauerhaft. Eine geänderte Erweiterung lädst du zum Testen unter
  `about:debugging` vorübergehend. In Chrome und Edge geht das im Entwicklermodus mit „Entpackte Erweiterung laden“.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/Keys` | Bibliothek: Agent-Protokoll und Schlüsselspeicher, Schlüsselwerkzeuge, SSH-Signaturen, Texte in 24 Sprachen, Update-Prüfung, Einstellungen |
| `src/Agent` | GrabSHellAgent (WPF) |
| `src/KeyGen` | GrabKEYgen (WPF) |
| `src/Bridge` | Native-Messaging-Host zwischen Browser-Erweiterung und Agent |
| `src/Shared` | Fenster und Hilfen, die die Programme gemeinsam nutzen |
| `extension/` | Browser-Erweiterung für Firefox, Chrome und Edge |
| `legal/` | Nutzungsbedingungen, Datenschutzhinweise und Lizenzen fremder Bibliotheken, die die Programme anzeigen |

Der SSH-Client GrabSHell nutzt dieselbe Bibliothek, ist aber nicht Open Source.

## Änderungen und Namen

Pull Requests sind willkommen, siehe [CONTRIBUTING.md](https://github.com/GrabDEV-NET/GrabSHellAgent/blob/main/CONTRIBUTING.md) (englisch). Der Code steht
unter der [Apache License 2.0](https://github.com/GrabDEV-NET/GrabSHellAgent/blob/main/LICENSE). Die Namen GrabDEV, GrabSHell, GrabSHellAgent und GrabKEYgen
und die Logos gehören nicht dazu, geänderte Versionen, die du weitergibst, brauchen also andere Namen und Icons.
