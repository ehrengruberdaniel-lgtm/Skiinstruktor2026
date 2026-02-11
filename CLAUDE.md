# CLAUDE.md

Richtlinien fuer AI-Assistenten im Skiinstruktor2026-Repository.

## Projektuebersicht

**Ski Instruktor 2026 - Semester 2**: Lernplattform fuer die theoretischen Inhalte der oesterreichischen Ski-Instruktor-Ausbildung. Das Repository sammelt Theoriematerialien, Zusammenfassungen und Pruefungsvorbereitungen.

Dies ist ein reines Dokumentations-/Lernprojekt - kein Softwareprojekt mit Build-System oder Abhaengigkeiten.

## Repository-Struktur

```
Skiinstruktor2026/
├── theorie/                          # Theoretische Inhalte nach Themengebieten
│   ├── 01-alpiner-skilauf/           # Skitechnik & Theorie
│   ├── 02-biomechanik/              # Biomechanik im Skisport
│   ├── 03-methodik-didaktik/        # Unterrichtsmethodik & Didaktik
│   ├── 04-trainingslehre/           # Trainingslehre & Kondition
│   ├── 05-sicherheit-recht/         # Sicherheit, Recht & Pistenregeln
│   ├── 06-schneekunde/              # Schnee- & Lawinenkunde
│   ├── 07-ernaehrung-sportmedizin/  # Ernaehrung & Sportmedizin
│   └── 08-ausruestung/             # Ausruestung & Material
├── pruefungsvorbereitung/           # Pruefungsfragen & Zusammenfassungen
├── materialien/                     # Zusaetzliche Materialien (PDFs, Bilder)
├── CLAUDE.md                        # AI-Assistenz-Richtlinien (diese Datei)
└── README.md                        # Projektbeschreibung
```

## Konventionen

- **Sprache**: Inhalte auf Deutsch. Umlaute in Dateinamen vermeiden (ae, oe, ue statt Umlaute).
- **Dateinamen**: Kleinbuchstaben, Bindestriche als Trennzeichen (z.B. `alpiner-skilauf-zusammenfassung.md`).
- **Themenordner**: Nummeriert (01-08) fuer konsistente Sortierung.
- **Zusammenfassungen**: Als Markdown-Dateien (.md) im jeweiligen Themenordner ablegen.
- **Commit-Messages**: Klar und beschreibend, koennen auf Deutsch oder Englisch sein.

## Aufgaben fuer AI-Assistenten

- Beim Hinzufuegen neuer Theoriematerialien: In den passenden Themenordner einordnen.
- Zusammenfassungen als gut strukturierte Markdown-Dateien erstellen.
- Pruefungsfragen im Ordner `pruefungsvorbereitung/` ablegen.
- Bei neuen Themengebieten: Neuen nummerierten Ordner anlegen und diese Datei aktualisieren.
- Fachlich korrekte Terminologie der oesterreichischen Skilehrausbildung verwenden.
