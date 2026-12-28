# PoE2 Wealth Tracker

Private Downloads für Windows 11 x64. Dieses Repository enthält die Anleitung. Die Anwendung und ihre Prüfsumme liegen im Bereich **Releases**.

**[Aktuelle Version herunterladen](https://github.com/gwerhard-92/poe2-wealthtracker-releases/releases/latest)**

## Installation

1. Im Release unter **Assets** die Datei mit dem Namen `PoE2WealthTracker-…-win-x64.zip` auswählen. Die automatisch erzeugten „Source code“-Archive enthalten nur diese Anleitung.
2. Beim Update die bisherige App schließen und den Ordner `%LOCALAPPDATA%\PoE2WealthTracker` sichern.
3. Das ZIP vollständig in einen neuen Ordner entpacken und **PoE2WealthTracker.App.exe** starten. Alle Begleitdateien im selben Ordner lassen. Die .NET-Laufzeit liegt bei.
4. Zum ersten Laden der Marktpreise ist Internet erforderlich. Hinweise zu Einstellungen, Icons, Offline-Start und Datensicherung stehen in `LIESMICH.txt` und `docs/PHASE6.md` im Paket.

## Prüfsumme

Die passende Datei mit der Endung `.zip.sha256` im selben Release herunterladen. Mit PowerShell im Downloadordner die Prüfsumme berechnen und mit dem Wert in der Datei vergleichen.

```powershell
Get-FileHash -Algorithm SHA256 .\PoE2WealthTracker-1.0.0-win-x64.zip
```

Der Windows-Build ist nicht digital signiert. Bei einer abweichenden Prüfsumme die Datei nicht starten.

## Erste Schritte

Im Hauptfenster die Liga auswählen. Unter **Stash scanner** einen Screenshot importieren und vor **Save scan** die erkannten Items und Mengen prüfen. **Dashboard** zeigt den Bestand. Unter **Farming sessions** lassen sich Runs und Erträge vergleichen.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
