# WinCheck

[English](README.en.md)

Mit WinCheck kann ich unter Windows prüfen, wie viel Speicherplatz frei ist und welchen Status bestimmte Dienste haben. Ich sehe das Ergebnis direkt in der Konsole. Für Skripte gibt es einen Exitcode, und die Details stehen in einem lokalen JSON-Bericht.

Das Tool liest nur den aktuellen Zustand aus. Es startet keine Dienste, ändert keine Einstellungen und führt keine Reparaturen aus. Geschrieben wird der JSON-Bericht.

## Demo ausprobieren

Die Demo vom Repository-Stamm aus mit dem .NET 10 SDK starten.

```powershell
dotnet run --project src/WinCheck -- --demo --output reports/demo.json
```

Mit den mitgelieferten Einstellungen meldet die Demo anhand fester Beispieldaten eine Warnung und liefert Exitcode 1. [JSON-Beispielbericht](examples/demo.json)

## Auf Windows ausführen

```powershell
dotnet run --project src/WinCheck
```

In `settings.json` lege ich fest, wie viel Platz mindestens frei sein soll und welche Dienste WinCheck prüft. In der Standardkonfiguration sind `EventLog` und `LanmanWorkstation` eingetragen. Mit `--config` kann ich eine andere Konfigurationsdatei angeben. Mit `--output` lege ich fest, wo der Bericht landet. Wenn ein Dienst fehlt oder WinCheck seinen Status nicht lesen kann, meldet das Tool einen Fehler.

| Exitcode | Bedeutung |
|---|---|
| 0 | Alle Prüfungen erfolgreich |
| 1 | Mindestens eine Warnung |
| 2 | Fehler bei einer Prüfung oder der Ausführung |

Reale Berichte können den Rechnernamen und lokale Systeminformationen enthalten. Nutze für öffentliche Beispiele den Demo-Bericht. Wähle einen neuen Ausgabepfad, wenn ältere Berichte erhalten bleiben sollen.

## Tests und Lizenz

`dotnet test tests/WinCheck.Tests` prüft Einstellungen, Grenzwerte und Exitcodes. Die Windows-CI führt außerdem die Demo und eine Prüfung des Runner-Systems aus.

[Release Notes](RELEASE-NOTES.md) · [MIT-Lizenz](LICENSE) · [Drittanbieterhinweise](THIRD-PARTY-NOTICES.md)
