# PoE2 Wealth Tracker

PoE2 Wealth Tracker wertet manuell erfasste Stash-Tabs lokal aus und berechnet deren Wert mit Marktpreisen von poe.ninja. Dieses Repository enthält die Download-Anleitung für Windows 11 x64. Die Anwendung und ihre Prüfsumme liegen im Bereich **Releases**.

**[Aktuelle Version herunterladen](https://github.com/gwerhard-92/poe2-wealthtracker-releases/releases/latest)**

## Installation

1. Im Release unter **Assets** die Datei mit dem Namen `PoE2WealthTracker-…-win-x64.zip` auswählen. Die automatisch erzeugten „Source code“-Archive enthalten nur diese Anleitung.
2. Beim Update die bisherige App schließen und den Ordner `%LOCALAPPDATA%\PoE2WealthTracker` sichern.
3. Das ZIP vollständig in einen neuen Ordner entpacken und **PoE2WealthTracker.App.exe** starten. Alle Begleitdateien im selben Ordner lassen. Die .NET-Laufzeit liegt bei.
4. Zum ersten Laden der Marktpreise ist Internet erforderlich. Hinweise zu Einstellungen, Icons, Offline-Start und Datensicherung stehen in `LIESMICH.txt` und `docs/PHASE6.md` im Paket.

## Prüfsumme

Die passende Datei mit der Endung `.zip.sha256` im selben Release herunterladen. Mit PowerShell im Downloadordner die Prüfsumme berechnen und mit dem Wert in der Datei vergleichen.

```powershell
Get-FileHash -Algorithm SHA256 .\PoE2WealthTracker-1.0.1-win-x64.zip
```

Der Windows-Build ist nicht digital signiert. Bei einer abweichenden Prüfsumme die Datei nicht starten.

## Erste Schritte

Im Hauptfenster die Liga auswählen und **Stash scanner** öffnen. Einen Screenshot importieren oder **Auto** wählen, **Enable hotkey** aktivieren und im Spiel bei geöffnetem Stash einmal F8 drücken. Falls Referenzen fehlen, **Prepare icons** für das gewünschte Fach verwenden.

Ab v1.0.1 nutzt der Scanner bei Currency und Abyss zusätzlich die Slot-Hintergründe zur Ausrichtung. Vor **Save scan** die Rahmen, Items und Stapelmengen prüfen. **Dashboard** zeigt den Bestand. Unter **Farming sessions** lassen sich Runs und Erträge vergleichen.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
