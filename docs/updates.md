# Updates und Sicherheit

Die App holt neue Inhalte direkt aus dem Ordner `spiel` dieses Repositorys. Sie nimmt nur an, was mit dem privaten Update-Schlüssel signiert ist.

## Ablauf

```mermaid
sequenceDiagram
  participant A as App
  participant G as GitHub
  participant M as Mensch
  A->>G: update.txt und update.sig holen
  A->>A: Signatur prüfen
  alt Signatur ungültig
    A->>A: abbrechen, alles bleibt wie es ist
  else Nummer nicht höher
    A->>A: nichts zu tun
  else neue Version
    A->>G: nur geänderte Dateien laden
    A->>A: SHA-256 jeder Datei prüfen
    A->>A: Version vollständig bereitlegen
    A->>M: Auf der Startseite fragen
    alt Jetzt laden
      A->>A: aktivieren und neu starten
    else Jetzt nicht
      A->>A: beim nächsten Start erneut fragen
    end
  end
```

Jede Version beschreibt den vollständigen Stand. Von jeder älteren Version geht es deshalb direkt zur neuesten, ohne Zwischenschritte.

## Dateiformat

`update.txt` ist eine einfache Textdatei. `update.sig` ist ihre Signatur (SHA-256 mit RSA, 2048 Bit).

```text
v 19                          laufende Nummer, steigt mit jedem Update
min 10                        kleinste App-Nummer, die damit umgehen kann
name 6.4                      Versionsname
note Neu: ...                 ein Satz für die Nachfrage in der App
f <sha256> <größe> <datei>    eine Zeile je Datei
```

Erlaubt sind nur Dateinamen aus Buchstaben, Ziffern und Unterstrich mit der Endung `.html` oder `.webp`, höchstens 4 MiB je Datei und 60 MiB insgesamt.

GitHub begrenzt, wie viele Abrufe in kurzer Zeit erlaubt sind. Bricht ein Update deswegen ab, beginnt es beim nächsten Mal von vorn. Darum sind die Raumbilder gebündelt: Die Zahl der Dateien soll klein bleiben, zurzeit sind es 46.

## Schutz

| Gefahr | Schutz |
| --- | --- |
| Jemand ändert Dateien auf GitHub oder unterwegs | Signatur der Liste, Prüfsumme jeder Datei, HTTPS |
| Alte Version wird untergeschoben | Es zählt nur eine höhere Nummer |
| Abbruch beim Laden | Die Version wird erst nach der letzten geprüften Datei sichtbar |
| Fehlerhaftes Update | Der Start gilt erst als gelungen, wenn auch das erste Raumbild angekommen ist. Fehlt diese Meldung zweimal hintereinander, wird die Version gesperrt und die mitgelieferte gestartet |
| Dateiname zeigt aus dem Ordner heraus | strenges Namensmuster |
| Spiel lädt fremde Inhalte nach | Netzzugriff der WebView ist gesperrt, fremde Adressen werden nicht geöffnet |

## Grenzen

- **Kein Fortschritt in Prozent.** Die App lädt im Hintergrund und meldet der Seite nur das Ergebnis. Die Seite zeigt deshalb nur einen laufenden Balken, wenn die Suche länger als 2,5 Sekunden dauert.
- **Der Update-Schlüssel ist fest in der App.** Geht er verloren oder in falsche Hände, hilft nur eine neue App-Datei.
- **Kein Zurück auf ältere Nummern.** Einen Fehler behebt man mit einer neuen, höheren Version.
- **Rückfall auf die mitgelieferte Version:** Der Spielstand bleibt erhalten. Ein angefangenes Level in einem Raum, den diese Version noch nicht kennt, lässt sich dort nicht öffnen. Auf der Seite „Levels“ kann man es neu beginnen.
- **GitHub muss erreichbar sein.** Sonst gibt es keine Updates, das Spiel läuft weiter.

## Datenschutz

Die App überträgt keine Spielstände und keine Nutzungsdaten. Beim Suchen nach Updates sieht GitHub wie bei jedem Seitenaufruf die IP-Adresse.
