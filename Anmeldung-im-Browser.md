<sub>🇩🇪 Deutsch · [🇬🇧 English](Signing-in-with-the-browser)</sub>

Manche Webseiten erlauben die Anmeldung mit einer SSH-Signatur statt eines Passworts. Die Browser-Erweiterung verbindet solche Seiten mit dem GrabSHellAgent.

![Der Agent fragt, mit welchem Schlüssel die Anmeldung erfolgen soll](images/de/agent-login.webp)

## Einrichten

1. Installiere den [GrabSHellAgent](GrabSHellAgent-im-Überblick). Der Installer bietet die Erweiterung für Firefox auf der letzten Seite an, wenn Firefox installiert ist. Sie ist von Mozilla signiert.
2. Bestätige die Installation in Firefox.
3. Öffne auf der gewünschten Webseite das Popup der Erweiterung und erlaube die Seite.

Die Erweiterung läuft nur auf Seiten, die du so erlaubt hast. Für Chrome und Edge gibt es die Erweiterung im [Chrome Web Store](https://chromewebstore.google.com/detail/grabshellagent/gbmbjhophcgbipnikccchegkgcifjhak). Edge fragt dabei, ob du Erweiterungen aus anderen Stores erlauben willst: Bestätige das.

## Anmelden

1. Die Webseite fragt nach einer Anmeldung mit SSH-Schlüssel. Daneben erscheint ein Knopf mit dem Symbol des Agents.
2. Klicke ihn an. Der Agent zeigt die Adresse der Seite und deine Schlüssel.
3. Wähle den Schlüssel und klicke auf **Anmelden**.

Die Seite bekommt deinen öffentlichen Schlüssel und genau eine Unterschrift. Beim ersten Mal fragt der Agent zusätzlich, ob das wirklich die Seite ist, auf der du dich anmelden willst, und merkt sich die Verbindung.

## Konto anlegen

Bei der Registrierung läuft es genauso: Du prüfst den Namen und legst das Konto auf der Seite an. Der öffentliche Schlüssel wird dort hinterlegt.

## Erlaubte Seiten verwalten

Im Agent zeigt **Webseiten** alle Seiten, die nach einer Anmeldung mit Schlüssel fragen dürfen. Entfernst du eine, muss sie neu erlaubt werden.

## Sicherheit

- Eine Unterschrift gilt nur für eine Anmeldung auf einer Seite.
- Ein Namensraum der Signatur ist an die Seiten gebunden, die du erlaubt hast.
- Der private Schlüssel verlässt den Agent nie. Seiten, die eine Schlüsseldatei hochladen wollen, werden deshalb nicht unterstützt.

---
<sub>Diese Seite in 24 Sprachen, zusammen mit GrabSHell, auf [docs.grabdev.net](https://docs.grabdev.net/de/agent/browser.html).</sub>
