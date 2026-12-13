<sub>🇩🇪 Deutsch · [🇬🇧 English](Connect-programs)</sub>

## OpenSSH, Git und VS Code

Windows bringt OpenSSH mit. Läuft der GrabSHellAgent, nutzen `ssh`, `scp`, `sftp`, Git und VS Code seine Schlüssel automatisch über die Pipe `openssh-ssh-agent`. Einrichten musst du nichts.

```
ssh benutzer@server.example.com
git clone git@github.com:firma/projekt.git
```

> [!NOTE]
> Läuft der Windows-Dienst „OpenSSH Authentication Agent“, belegt er dieselbe Pipe. Der GrabSHellAgent zeigt dann ✗ hinter OpenSSH. Beende und deaktiviere den Dienst in den Windows-Diensten, dann übernimmt der GrabSHellAgent innerhalb weniger Sekunden.

Git für Windows bringt ein eigenes OpenSSH mit. Damit Git den Agent nutzt, stelle es auf das OpenSSH von Windows um:

```
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

## PuTTY, WinSCP und FileZilla

Diese Programme sprechen mit Pageant. Der GrabSHellAgent antwortet an dessen Stelle. Läuft Pageant schon, zeigt der Agent ✗ hinter PuTTY und übernimmt, sobald Pageant beendet ist.

In WinSCP und FileZilla wählst du einfach keine Schlüsseldatei aus, dann fragen sie den Agent.

## GrabSHell

GrabSHell fragt den Agent, wenn eine Sitzung weder Passwort noch Schlüsseldatei hat. Siehe [Anmeldung](https://docs.grabdev.net/de/grabshell/login.html).

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/agent/programs.html).</sub>
