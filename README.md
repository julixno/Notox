# Notox
 
Notox ist ein Notizbrett für den Desktop. Du legst Karten frei auf einer unendlichen Fläche an, verbindest sie mit Fäden und behältst auch bei vielen Einträgen den Überblick. Die App ist in Rust mit [egui](https://github.com/emilk/egui) geschrieben.
 
> **Hinweis: Notox ist kein Open-Source-Projekt.**
 
Aktuelle Version: `0.0.2`

[![Download](https://img.shields.io/badge/Download-green?style=for-the-badge&logo=github)](https://github.com/julixno/Notox/releases/tag/Notox)

| Screenschots |
| --- |
| ![](screenshots/start.png) |
| ![](screenshots/einstellungen.png) |
| ![](screenshots/beispiel.png) | 

---
 
## Tastenkürzel
 
| Kürzel | Aktion |
| --- | --- |
| `Strg` + `S` | Brett speichern |
| `Strg` + `F` | Suche öffnen |
| `Strg` + `C` / `Strg` + `V` | ausgewählten Eintrag kopieren / einfügen |
| `Strg` + `Z` | Rückgängig |
| `Strg` + `Y` oder `Strg` + `Umschalt` + `Z` | Wiederholen |
| `Strg` + `Umschalt` + `N` | Neues Fenster |
| `Esc` | Vollbild oder Suche schließen |
| Mausrad | Zoom (über einer Karte scrollt es deren Inhalt) |
 
`Strg` + `C`, `V` und `Z` wirken auf Einträge, solange kein Textfeld aktiv ist. In einem Textfeld gelten sie für den Text.

---

## Funktionen
 
### Einträge
- **Notiz:** freier Text
- **Todo-Liste:** Aufgaben mit Fortschrittsanzeige und Fälligkeitsdatum
- **Bild:** PNG, JPEG und WebP
- **Codeblock:** reiner Text zum Zwischenspeichern und Kopieren, mit Monospace-Schrift und Kopieren-Button. Der Inhalt wird weder ausgeführt noch ausgewertet.
- **Tabelle:** Zeilen und Spalten frei erweiterbar, die erste Zeile ist die Kopfzeile
- **Ordner:** fasst mehrere Einträge unter einer Überschrift zusammen. Einträge lassen sich per Drag & Drop hineinziehen und im Ordner öffnen, ein Zurück-Button führt zum Ordner.

### Ordnung auf dem Brett
- Freies Verschieben und Skalieren der Karten, optional mit **Rasterfang**
- **Kartenfarben** (8 Farben, Rechtsklick auf die Karte)
- **Tags** (Rechtsklick auf die Karte)
- **Fäden** zwischen Karten, die anderen Karten ausweichen
- **Suche** mit Trefferhervorhebung. `#tag` durchsucht nur die Tags.
- **Minimap**, Zoom und „Alles zeigen“
- **Vollbildansicht** für jeden Eintrag
- **Papierkorb** zum Wiederherstellen gelöschter Einträge

### Komfort
- **Tabs** und ein **Startbildschirm** mit der Liste der zuletzt geöffneten Bretter
- **Rückgängig / Wiederholen** (bis zu 100 Schritte pro Tab)
- **Rückfrage** vor dem Schließen bei ungespeicherten Änderungen
- **Kopieren und Einfügen** ganzer Einträge, auch von Ordnern samt Inhalt
- **Mehrere Fenster**, jedes Fenster ist ein eigener Prozess
- **Export** als Markdown oder PDF
- **10 Farbdesigns**, jeweils in hellem und dunklem Modus

---
 
## Dateiformat
 
Bretter werden als `.ntboard` gespeichert: ein Header mit Versionskennung, dahinter komprimierte Binärdaten
> Eine ältere Notox-Version kann Dateien neuerer Formate nicht öffnen

---

## Entwicklung Historie
| Version | Fortschritt |
|--- | --- |
| 0.0.2 | Erste veröffentlichte Version |
| 0.0.1 | Der Anfang |
