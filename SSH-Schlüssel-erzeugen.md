<sub>🇩🇪 Deutsch · [🇬🇧 English](Create-SSH-keys)</sub>

<img src="images/icon-keygen.webp" width="56" align="right" alt="">

![GrabKEYgen](images/de/keygen.webp)

## Was GrabKEYgen ist

Ein kleines Programm, das SSH-Schlüssel erzeugt und zwischen den Formaten von OpenSSH und PuTTY umwandelt. Alles geschieht auf deinem Computer, nichts wird übertragen. Es ist in GrabSHell enthalten und als einzelne Datei `GrabKEYgen-<Version>-portable.exe` ohne Installation erhältlich, auch für den USB-Stick. Kostenlos, privat und geschäftlich.

## Schlüssel erzeugen

1. Wähle den **Schlüsseltyp**: Ed25519, RSA 4096, RSA 3072 oder ECDSA P-256, P-384, P-521. Ed25519 ist kurz, schnell und sicher und für fast alle Server die beste Wahl. RSA gibt es für ältere Systeme.
2. Gib einen **Kommentar** ein, etwa `name@laptop`. Er hilft dir später, den Schlüssel zu erkennen.
3. Klicke auf **Erzeugen** und bewege die Maus in der Fläche, oder klicke auf **Überspringen**.
4. Vergib eine **Passphrase** und wiederhole sie.
5. Speichere den privaten Schlüssel mit **Speichern (OpenSSH) …** oder **Speichern (.ppk) …**.

## Zufall aus Mausbewegungen

Die Schlüssel nutzen die sicheren Zufallszahlen von Windows, das reicht völlig. Deine Mausbewegungen kommen zusätzlich dazu: Sie werden gemischt und mit den Zufallszahlen von Windows verknüpft. Sie können die Sicherheit also nur erhöhen, nie senken.

## Passphrase

Ohne Passphrase kann jeder, der die Datei bekommt, den Schlüssel benutzen. GrabKEYgen fragt deshalb nach, wenn du keine vergibst. Mit dem [GrabSHellAgent](Schlüssel-verwalten) gibst du sie trotzdem nur selten ein.

## Auf dem Server eintragen

Kopiere den **Öffentlichen Schlüssel** mit **Kopieren** und füge ihn auf dem Server in `~/.ssh/authorized_keys` ein. Der **Fingerabdruck** hilft beim Vergleichen.

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/keygen/index.html).</sub>
