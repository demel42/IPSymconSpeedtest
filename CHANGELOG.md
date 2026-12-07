# Versions-Historie

- 2.14.2 @ 07.12.2026 12:34
  - Fix: Schreibfehler in der Dokumentation
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt

- 2.14.1 @ 03.12.2026 17:15
  - Fix: im Programmpfad vorangestellte Umgebungsvariablen (z. B. HOME=/root /usr/bin/speedtest) funktionierten seit 2.14 nicht mehr

- 2.14 @ 02.12.2026 14:09
  - Fix: bei Systemstart wurde der Aktualisierungs-Timer auch bei deaktivierter Instanz gesetzt
  - Fix: ungültige Programmversion wurde bei der Prüfung der Voraussetzungen nicht erkannt
  - Fix: Programmpfad und auszuschließende Server werden vor der Übergabe an die Shell geschützt bzw. geprüft (nur Server-IDs aus Ziffern)
  - Fix: fehlende Messwerte (Ping, Upload, Download) werden nicht mehr als leerer Wert geschrieben, sondern ausgelassen
  - Fix: Abbruch des Tests bei unbekannter Programmversion
  - Fix: Mindestversion von IP-Symcon in README.md an library.json angepasst (6.2)
  - Änderung: Versions-Historie aus README.md nach CHANGELOG.md verschoben
  - update submodule CommonStubs
    - GetArrayElem() korrigiert
    - MaskSecrets() (Geheimnisse im Debug ausblenden, optional unmaskiert)
    - OAuth-state-Prüfung, UnregisterOAuth(), Fix UnregisterHook()
    - Submodul .style entfernt
  - interne Änderungen

- 2.13 @ 11.05.2026 15:02
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 2.12 @ 29.03.2026 15:07
  - Fix: Anpassung für IPS 9
  - update submodule CommonStubs

- 2.11 @ 03.09.2025 17:06
  - Fix: Angabe zum "vendor" fehlte

- 2.10 @ 02.01.2025 14:28
  - interne Änderung
  - update submodule CommonStubs

- 2.9 @ 06.02.2024 09:46
  - Verbesserung: Angleichung interner Bibliotheken anlässlich IPS 7
  - update submodule CommonStubs

- 2.8 @ 03.11.2023 11:06
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 2.7 @ 04.07.2023 14:44
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 2.6.1 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 2.6 @ 05.07.2022 16:48
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert
  - update submodule CommonStubs

- 2.5.2 @ 22.06.2022 10:33
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert

- 2.5.1 @ 28.05.2022 11:37
  - update submodule CommonStubs
    Fix: Ausgabe des nächsten Timer-Zeitpunkts

- 2.5 @ 28.05.2022 08:39
  - Fix: nach IPS-Neustart wurde der Timer nicht mehr gesetzt
  - update submodule CommonStubs
  - einige Funktionen waren fehlerhafterweise "protected" und nicht "private"
  - interne Funktionen sind nun entweder private oder nur noch via IPS_RequestAction() erreichbar

- 2.4.2 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 2.4.1 @ 10.05.2022 15:06
  - update submodule CommonStubs

- 2.4 @ 06.05.2022 12:29
  - IPS-Version ist nun minimal 6.0
  - Anzeige der Modul/Bibliotheks-Informationen, Referenzen und Timer
  - Implememtierung einer Update-Logik
  - Überlagerung von Translate und Aufteilung von locale.json in 3 translation.json (Modul, libs und CommonStubs)
  - diverse interne Änderungen

- 2.3 @ 02.01.2022 11:58
  - "Original Speedtest von Ookla" akzeptiert nun die Lizenzen bei jedem Abruf
  - Anzeige der Modul/Bibliotheks-Informationen

- 2.2 @ 13.08.2021 17:36
  - Anpassungen für IPS 6
    - IPS_LogMessage(...) ersetzt durch $this->LogMessage(..., KL_MESSAGE);

- 2.1 @ 14.07.2021 18:21
  - PHP_CS_FIXER_IGNORE_ENV=1 in github/workflows/style.yml eingefügt
  - Schalter "Instanz ist deaktiviert" umbenannt in "Instanz deaktivieren"

- 2.0 @ 05.09.2020 10:43
  - LICENSE.md hinzugefügt
  - intere Funktionen sind nun "private"
  - define's durch statische Klassen-Variablen ersetzt
  - lokale Funktionen aus common.php in locale.php verlagert
  - "Original Speedtest von Ookla" als alternatives Testprogramm hinzugefügt
  - Protokollierung einer erfolgreichen Messung in den Meldungen entfernt

- 1.11 @ 01.01.2020 18:52
  - Anpassungen an IPS 5.3
    - Formular-Elemente: 'label' in 'caption' geändert
  - Schreibfehler korrigiert

- 1.10 @ 11.12.2019 08:23
  - Fix wegen strict_types=1
  - Modul-Stati für "unbekannter Server" und "Service nicht verfügbar"

- 1.9 @ 10.10.2019 17:27
  - Anpassungen an IPS 5.2
    - IPS_SetVariableProfileValues(), IPS_SetVariableProfileDigits() nur bei INTEGER, FLOAT
    - Dokumentation-URL in module.json
  - Umstellung auf strict_types=1
  - Umstellung von StyleCI auf php-cs-fixer

- 1.8 @ 09.08.2019 14:32
  - Schreibfehler korrigiert

- 1.7 @ 06.05.2019 15:32
  - Konfigurationsdialog ist reduziert, wenn Systemvoraussetzungen fehlen

- 1.6 @ 03.05.2019 16:40
  - Prüfung der Systemvoraussetzungen im Konfigurationsdialog

- 1.5 @ 29.03.2019 16:19
  - SetValue() abgesichert

- 1.4 @ 22.03.2019 09:50
  - Schalter, um ein Modul (temporär) zu deaktivieren
  - Konfigurations-Element IntervalBox -> NumberSpinner
  - Anpassung IPS 5

- 1.3 @ 22.10.2018 10:55
  - Abspaltung Branch _ips_4.4_
  - Fix im Formular (_Akulisiere Daten_ fehlte)

- 1.2 @ 06.09.2018 18:59
  - Versionshistorie dazu,
  - define's der Variablentypen,
  - Schaltfläche mit Link zu README.md im Konfigurationsdialog

- 1.1 @ 14.08.2018 16:51
  - Option '--no-pre-allocate'

- 1.0 @ 28.07.2018
  - Initiale Version
