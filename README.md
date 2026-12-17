# Bewässerung Gartencenter – Aussenbereich 1

Dokumentation der automatischen Bewässerung im Aussenbereich (A1) des Gartencenters.

## Zweck und Zielgruppe

Diese Dokumentation richtet sich an das **Verkaufsteam**, die **Leitung** und an Personen, die das Bewässerungssystem **betreuen oder weiterentwickeln**. Sie erklärt, wie die Bewässerung aufgebaut ist, wie sie gesteuert wird und welche Aussagen die vorhandenen Aufzeichnungen erlauben.

**Dokumentierter Stand:** Bodenfeuchte und Zusatzlauf gemäss ADR-002, gültig ab 26. Oktober 2026, zusammen mit der Wetterregel gemäss ADR-001

## Das System in Kürze

- Rund **180 Topfpflanzen** im Aussenbereich (A1), vor allem Stauden und junge Sträucher.
- Wasserweg: **Wasseranschluss (W1) → Ventil (V1) → Düsengruppe (D1)**.
- **Controller (C1)** öffnet und schliesst V1 zu den geplanten Terminen **06:00 und 18:00 Uhr, je 10 Minuten**.
- Seit 21.10.2026 berücksichtigt C1 den **Wetterdienst (M1)**: Nach beobachtetem Regen fällt der Lauf aus. Ist nur ein Schauer vorhergesagt, wird er einmal um 60 Minuten verschoben.
- Seit 26.10.2026 messen drei **Bodenfeuchtesensoren (F1–F3)**: Sind alle nass, fällt der Lauf um 06:00 oder 18:00 Uhr aus. Um 13:00 Uhr startet C1 einen **Zusatzlauf von 5 Minuten**, wenn ein Sensor «trocken» meldet. Liefert ein Sensor keinen gültigen Wert, erhält das Personal eine Meldung.
- Zusätzliche Läufe sind über die **Handtaste** an C1 möglich. Sie ändern die geplanten Termine nicht.
- C1 protokolliert jeden Befehl an V1 (Datum, Uhrzeit, automatisch oder manuell). Pflanzenbeobachtungen stehen im papiergebundenen **Betriebsjournal**.
- **Grenzen:** Bodenfeuchte nur an drei Töpfen, keine Messung der Wassermenge. Ein protokollierter Befehl beweist nicht, dass Wasser ausgetreten ist. Ein ausgefallener Lauf steht nicht im Geräteprotokoll.

## Weiterlesen

| Dokument | Inhalt |
| :------- | :----- |
| [Systembeschreibung](systembeschreibung.md) | Bestandteile und Kennungen, Wasserweg und Steuerung, geplante Läufe und Prüfung am Mittag mit Mermaid-Diagrammen, frühere Stände, Handbetrieb, Protokolle, Daten und Grenzen, offene Punkte |
| [Vorfallbericht 01: Bewässerung nach Regen](berichte/vorfall-01.md) | Lauf um 18:00 Uhr am 20.10.2026 kurz nach Regen; Beobachtungen, Schlussfolgerungen, offene Fragen |
| [Protokollauszug zum Vorfall 01](berichte/vorfall-01.md#protokollauszug-controller-c1) | die beiden Befehle von Controller (C1) an Ventil (V1) |
| [Vorfallbericht 02: Trockenheit am frühen Nachmittag](berichte/vorfall-02.md) | manueller Lauf am 22.10.2026 trotz Wetterregel; Vergleich mit Vorfall 01, fehlende Messwerte |
| [ADR-001: Wetterregel](entscheidungen/ADR-001.md) | warum die Wetterregel so gewählt wurde: Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen |
| [ADR-002: Bodenfeuchte und Zusatzlauf](entscheidungen/ADR-002.md) | warum die Anlage mit Bodenfeuchtesensoren und einer Prüfung am Mittag erweitert wurde |

Berichte zu Vorfällen liegen im Ordner `berichte/`, technische Entscheide im Ordner `entscheidungen/`.

## Dateien lokal lesen

Die Dateien sind in Markdown geschrieben und lassen sich mit jedem Texteditor öffnen. Für die formatierte Ansicht:

1. Repository klonen oder den Ordner herunterladen.
2. Den Ordner in **Visual Studio Code** öffnen.
3. Eine `.md`-Datei öffnen und mit `Ctrl+Shift+V` die Vorschau anzeigen (Windows).

Auf GitHub werden die Dateien direkt formatiert angezeigt, und die relativen Links funktionieren dort ebenfalls.
