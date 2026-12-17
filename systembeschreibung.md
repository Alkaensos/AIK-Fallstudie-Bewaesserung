# Systembeschreibung: Bewässerung Aussenbereich 1 (A1)

- **Dokumentierter Stand:** Bodenfeuchte und Zusatzlauf gemäss [ADR-002](entscheidungen/ADR-002.md), gültig ab 26. Oktober 2026, zusammen mit der Wetterregel gemäss [ADR-001](entscheidungen/ADR-001.md)
- **Vorherige Stände:** Wetterregel nach ADR-001 (21. bis 25. Oktober 2026); festes Zeitprogramm gemäss Ausgangslage vom 12. Oktober 2026 (bis 20. Oktober 2026)
- **Geltungsbereich:** Bewässerung des Aussenbereichs (A1) des Gartencenters

## Inhalt

- [Zweck und Abgrenzung](#zweck-und-abgrenzung)
- [Bestandteile und Beteiligte](#bestandteile-und-beteiligte)
- [Wasserweg und Steuerung](#wasserweg-und-steuerung)
- [Automatik und Handbetrieb](#automatik-und-handbetrieb)
- [Protokolle und Beobachtungen](#protokolle-und-beobachtungen)
- [Daten und Grenzen](#daten-und-grenzen)
- [Offene Punkte](#offene-punkte)
- [Berichte und Entscheide](#berichte-und-entscheide)

## Zweck und Abgrenzung

Im Aussenbereich (A1) stehen **ungefähr 180 Topfpflanzen**, vor allem Stauden und junge Sträucher. Sie werden tagsüber zum Verkauf präsentiert. Die Töpfe stehen im Freien und sind Sonne, Wind und Regen ausgesetzt. Einzelne Standorte trocknen schneller ab als andere.

Die Bewässerung verfolgt zwei Ziele:

- Die Pflanzen bleiben bis zum Verkauf versorgt. Darauf achtet das Verkaufsteam.
- Unnötige Bewässerung wird vermieden. Die Leitung will weder Wasser verschwenden noch Töpfe, die über längere Zeit nass bleiben.

**Nicht Teil dieser Beschreibung:** andere Verkaufsflächen des Gartencenters. Sie werden getrennt betreut.

## Bestandteile und Beteiligte

### Geräte, Bauteile und Dienste

| Kennung | Bezeichnung | Aufgabe |
| :------ | :---------- | :------ |
| A1 | Aussenbereich 1 | Fläche mit den rund 180 Topfpflanzen |
| W1 | Wasseranschluss | liefert das Wasser für A1 |
| V1 | Ventil, elektrisch schaltbar | gibt den Wasserweg frei oder sperrt ihn |
| D1 | Düsengruppe | mehrere bodennahe Mikrosprühdüsen; sprühen auf das Substrat nahe den Wurzeln, Blätter werden nicht gezielt benetzt |
| C1 | Controller (Steuergerät) | sendet Öffnungs- und Schliessbefehle an V1; führt die geplanten Läufe mit Wetterregel, die Prüfung am Mittag, die Meldung ans Personal und das Geräteprotokoll; hat eine Handtaste |
| M1 | Wetterdienst (seit 21.10.2026) | liefert für die Umgebung von A1 zwei getrennte Angaben: ob in der vergangenen Stunde Regen beobachtet wurde und ob für die kommende Stunde ein Schauer vorhergesagt wird |
| F1, F2, F3 | Bodenfeuchtesensoren (**neu** ab 26.10.2026) | messen die Feuchte der Erde in je einem Topf an drei Standorten; C1 ordnet die Werte als trocken, feucht oder nass ein |

### Personen und Unterlagen

| Beteiligte | Aufgabe |
| :--------- | :------ |
| Verkaufsteam | achtet auf die Versorgung der Pflanzen; ist am frühen Morgen und gegen Abend regelmässig vor Ort, aber nicht durchgehend während des Tages |
| Verantwortliche Person | kann über die Handtaste an C1 einen zusätzlichen Lauf beginnen und beenden; erhält ab 26.10.2026 Meldungen von C1 und prüft dann vor Ort |
| Leitung | will unnötigen Wasserverbrauch und dauernd nasse Töpfe vermeiden; hat die Wetterregel ab 21.10.2026 und die Erweiterung ab 26.10.2026 übernommen |
| Betriebsjournal | papiergebundenes Journal für Handläufe und Pflanzenbeobachtungen |

## Wasserweg und Steuerung

**Wasserweg** (unverändert): Wasseranschluss (W1) → Ventil (V1) → Düsengruppe (D1) → Substrat der Töpfe in A1

**Steuerung:** Controller (C1) → Befehl «öffnen» oder «schliessen» → Ventil (V1)

**Informationen an C1:** Wetterdienst (M1) → Beobachtung und Prognose; Bodenfeuchtesensoren (F1–F3) → Messwerte

**Information von C1:** Meldung an die verantwortliche Person, sobald bei einer Prüfung (06:00, 13:00, 18:00 Uhr) mindestens ein Sensor keinen gültigen Wert liefert

- Der Wasserweg ist für alle Läufe derselbe: geplant, Zusatzlauf und manuell.
- C1 steuert nur V1. Eine direkte Steuerung einzelner Düsen ist nicht beschrieben.
- M1 und F1–F3 liefern nur Angaben an C1. Sie steuern kein Bauteil direkt.
- Ein gesendeter Befehl zeigt nicht, ob an jeder Düse tatsächlich Wasser ausgetreten ist. Den Austritt kann das Team nur vor Ort bestätigen.

### Systemdiagramm: Aufbau der Anlage

```mermaid
flowchart LR
    M1["Wetterdienst (M1)"]
    P([Verantwortliche Person])
    subgraph A1["Anlage Aussenbereich (A1)"]
        F["Bodenfeuchtesensoren<br/>(F1, F2, F3)"]
        W1["Wasseranschluss (W1)"]
        V1["Ventil (V1)"]
        D1["Düsengruppe (D1)"]
        C1["Controller (C1)<br/>Termine, Wetterregel,<br/>Mittagsprüfung, Handtaste"]
        GP[(Geräteprotokoll)]
    end
    T[Topfpflanzen in A1]
    BJ[/Betriebsjournal/]

    W1 ==>|Wasser| V1
    V1 ==>|Wasser| D1
    D1 ==>|Wasser aufs Substrat| T
    C1 -->|öffnen / schliessen| V1
    M1 -.->|"Regen beobachtet? (vergangene Stunde)<br/>Schauer vorhergesagt? (kommende Stunde)"| C1
    F -.->|Bodenfeuchte: trocken, feucht, nass| C1
    P -->|Handtaste| C1
    C1 -.->|Meldung| P
    C1 -.->|jeder Befehl: Datum, Uhrzeit, Betriebsart| GP
    P -.->|Anlass und Beobachtung| BJ
```

**Legende:** `==>` dicker Pfeil = Wasser · `-->` normaler Pfeil = Steuerbefehl · `-.->` gestrichelter Pfeil = Information. Der Rahmen zeigt, was zur Anlage gehört. Wetterdienst, Person, Pflanzen und Betriebsjournal liegen ausserhalb. Die Sensoren stecken in drei Töpfen, gehören aber zur Anlage.

**Welche Frage beantwortet das Diagramm?** Woraus besteht die Anlage, und was fliesst zwischen den Bestandteilen: Wasser, Befehl oder Information?

**Warum dieser Typ:** Ein Systemdiagramm zeigt Bestandteile, Systemgrenze und Schnittstellen. Die drei Pfeilarten machen sichtbar, was in beiden Vorfällen wichtig war: Der Controller sendet nur einen **Befehl** an V1. Ob Wasser bei den Pflanzen ankommt, ist ein anderer Pfeil (Wasserweg), den das Geräteprotokoll nicht erfasst. Mit ADR-001 kam der Wetterdienst (M1) als **Information** von aussen dazu, mit ADR-002 die Bodenfeuchtesensoren F1–F3 als Information von innen. Neu ist auch der Pfeil «Meldung» von C1 zur Person: Die Anlage meldet sich, wenn ihr gültige Sensorwerte fehlen. Über die «Handtaste» beginnt und beendet die Person weiterhin manuelle Läufe.

## Automatik und Handbetrieb

### Geplante Läufe um 06:00 und 18:00 Uhr (ab 26. Oktober 2026)

Die geplanten Läufe finden täglich um **06:00 und 18:00 Uhr für je 10 Minuten** statt. C1 fragt zum Termin die Sensorwerte F1–F3 und die Angaben von M1 ab und entscheidet:

| Schritt | Bedingung | Entscheid |
| :------ | :-------- | :-------- |
| Sensorprüfung | Mindestens ein Sensor ungültig (ADR-002) | Meldung ans Personal, weiter mit Schritt 0 |
| 0 | **Alle** gültigen Sensoren melden **nass**, und mindestens ein Sensor ist gültig (ADR-002) | Lauf fällt aus |
| 1 | sonst: Regen in der vergangenen Stunde **beobachtet** (ADR-001) | Lauf fällt aus |
| 2 | sonst: Schauer für die kommende Stunde **vorhergesagt** (ADR-001) | Lauf wird einmal um 60 Minuten verschoben (07:00 bzw. 19:00 Uhr) |
| 3 | sonst | Lauf findet wie geplant statt |

- Zum verschobenen Termin entscheidet nur noch die Beobachtung von M1: Regen beobachtet → Ausfall, sonst Lauf. Ein zweites Verschieben gibt es nicht.
- Fehlt eine Angabe von M1 oder ist sie ungültig, wird sie wie «kein Regen» bzw. «kein Schauer» behandelt.
- Liefert kein Sensor einen gültigen Wert, entfällt Schritt 0, und es gilt die Wetterregel aus ADR-001. Fehlen zusätzlich beide Angaben von M1, läuft die Bewässerung wie im früheren Zeitprogramm.

#### Flussdiagramm: Entscheid zum geplanten Lauf

```mermaid
flowchart TB
    S(["Geplanter Termin<br/>06:00 oder 18:00"]) --> Q0[/Sensorwerte F1–F3 und<br/>Angaben von M1 abfragen/]
    Q0 --> U{"Alle Sensoren<br/>F1–F3 gültig?"}
    U -->|Nein| MEL[Meldung ans Personal]
    MEL --> N
    U -->|Ja| N{"Alle gültigen Sensoren nass?<br/>(mindestens einer gültig)"}
    N -->|Ja| AUS([Lauf fällt aus])
    N -->|"Nein oder kein Sensor gültig"| R1{"Regen in der vergangenen<br/>Stunde beobachtet?"}
    R1 -->|Ja| AUS
    R1 -->|"Nein, fehlt oder ungültig"| R2{"Schauer für die kommende<br/>Stunde vorhergesagt?"}
    R2 -->|"Nein, fehlt oder ungültig"| LAUF[V1 öffnen,<br/>nach 10 Minuten schliessen]
    R2 -->|Ja| WARTE["60 Minuten warten<br/>(07:00 oder 19:00)"]
    WARTE --> Q2[/Beobachtung von M1 abfragen/]
    Q2 --> R3{"Regen in der vergangenen<br/>Stunde beobachtet?"}
    R3 -->|Ja| AUS
    R3 -->|"Nein, fehlt oder ungültig"| LAUF
    LAUF --> ENDE([Lauf beendet])
```

**Welche Frage beantwortet das Diagramm?** Findet ein geplanter Lauf statt, fällt er aus oder wird er verschoben, und was gilt, wenn Angaben fehlen?

**Warum dieser Typ:** Die Regel ist eine Folge von Ja/Nein-Entscheidungen. Ein Flussdiagramm zeigt jeden möglichen Weg vom Termin bis zum Ergebnis. Am Regenvorfall vom 20. Oktober lässt sich das prüfen: Um 18:00 Uhr hatte es von 17:25 bis 17:45 Uhr geregnet. Melden alle gültigen Sensoren «nass», fällt der Lauf schon bei der Frage nach der Bodenfeuchte aus, auch wenn M1 den Regen nicht gemeldet hätte. Ob die Sensortöpfe nach 20 Minuten Regen tatsächlich «nass» gemeldet hätten, ist nicht bekannt. Sonst führt die Beobachtung von M1 zum Ausfall.

**Was es zusätzlich zum Systemdiagramm zeigt:** Das Systemdiagramm zeigt, *woher* Sensorwerte und Wetterangaben kommen. Das Flussdiagramm zeigt, *wie* C1 sie verwendet: Ein ungültiger Sensor löst eine Meldung aus, die Bodenfeuchte entscheidet zuerst, die Prognose führt nie direkt zum Ausfall, und fehlende Angaben führen auf den Weg «Lauf».

### Prüfung und Zusatzlauf um 13:00 Uhr (ab 26. Oktober 2026)

Neu prüft C1 täglich um **13:00 Uhr** die Bodenfeuchte und startet bei Bedarf einen **Zusatzlauf von 5 Minuten**:

| Schritt | Bedingung | Entscheid |
| :------ | :-------- | :-------- |
| 1 | Mindestens ein Sensor ungültig | **Meldung ans Personal**, weiter mit Schritt 2 |
| 2 | Kein Sensor gültig | kein Zusatzlauf |
| 3 | Regen in der vergangenen Stunde beobachtet (M1) | kein Zusatzlauf |
| 4 | Mindestens ein gültiger Sensor meldet **trocken** | Zusatzlauf 5 Minuten |
| 5 | sonst | kein Zusatzlauf |

- Höchstens ein Zusatzlauf pro Tag. Er ändert die Termine 06:00 und 18:00 Uhr nicht.
- Ein vorhergesagter Schauer zählt um 13:00 Uhr bewusst nicht. Der Zusatzlauf ist bis zum Abend die einzige automatische Bewässerung, und eine Prognose kann falsch sein (Begründung in ADR-002).
- Ein Messwert ist ungültig, wenn er fehlt, ausserhalb des Messbereichs liegt oder älter als 30 Minuten ist (Annahme aus ADR-002).

#### Flussdiagramm: Prüfung um 13:00 Uhr

```mermaid
flowchart TB
    S([13:00 Uhr]) --> U{"Alle Sensoren<br/>F1–F3 gültig?"}
    U -->|Nein| MEL[Meldung ans Personal]
    MEL --> G{"Mindestens ein<br/>Sensor gültig?"}
    U -->|Ja| R
    G -->|Nein| KEIN([Kein Zusatzlauf])
    G -->|Ja| R{"Regen in der vergangenen<br/>Stunde beobachtet? (M1)"}
    R -->|Ja| KEIN
    R -->|"Nein, fehlt oder ungültig"| T{"Mindestens ein gültiger<br/>Sensor meldet trocken?"}
    T -->|Nein| KEIN
    T -->|Ja| LAUF[V1 öffnen,<br/>nach 5 Minuten schliessen]
    LAUF --> ENDE([Zusatzlauf beendet])
```

**Welche Frage beantwortet das Diagramm?** Wann startet die Anlage zwischen den Terminen selbst einen Lauf, und was geschieht, wenn die Sensoren keine gültigen Werte liefern?

**Bezug zum Trockenheitsvorfall:** Am 22. Oktober fühlte sich die Erde um 13:35 Uhr an mehreren Töpfen trocken an. Meldet ein Sensor um 13:00 Uhr «trocken», führt der Weg über «Ja» direkt zum Zusatzlauf, ohne dass eine Person die Trockenheit zuerst bemerken muss. Das ist die erwartete Wirkung von ADR-002. Gemessen ist sie nicht.

Begründung und geprüfte Alternativen: [ADR-001](entscheidungen/ADR-001.md) (Wetterregel), [ADR-002](entscheidungen/ADR-002.md) (Bodenfeuchte und Zusatzlauf)

### Frühere Stände

| Zeitraum | Regel |
| :------- | :---- |
| bis 20.10.2026 | festes Zeitprogramm: täglich 06:00 und 18:00 Uhr, je 10 Minuten, unabhängig von Wetter und Töpfen |
| 21.–25.10.2026 | Wetterregel nach ADR-001: Schritte 1–3 ohne Schritt 0, keine Prüfung am Mittag |

### Handbetrieb (unverändert)

- Eine verantwortliche Person kann über die **Handtaste** an C1 einen zusätzlichen Lauf beginnen und beenden, zum Beispiel nach einer Meldung von C1 oder wenn Töpfe trocken sind.
- Ein manueller Lauf **verändert die nächsten geplanten Termine nicht**.
- Wer die Handtaste betätigt, soll **Anlass und Beobachtung im Betriebsjournal** festhalten.

## Protokolle und Beobachtungen

Das System kennt zwei getrennte Aufzeichnungen:

| | Geräteprotokoll | Betriebsjournal |
| :-- | :-------------- | :-------------- |
| Geführt von | Controller (C1), automatisch | Mitarbeitenden, von Hand auf Papier |
| Inhalt | jeder an V1 gesendete Befehl mit Datum, Uhrzeit und Betriebsart (automatisch oder manuell) | Anlass und Beobachtung bei Handläufen; Pflanzenbeobachtungen wie nasse Topfoberflächen, trockene Erde oder hängende Blätter |
| Belegt | dass C1 einen Befehl gesendet hat | was an einzelnen geprüften Töpfen beobachtet wurde |
| Belegt nicht | Wassermenge, tatsächlichen Austritt an den Düsen, Wetterangaben, Sensorwerte | Zustand aller Pflanzen in A1 |

> **Wichtig:** Ein Eintrag im Geräteprotokoll belegt einen gesendeten Befehl, nicht eine tatsächliche Bewässerung. Ein **ausgefallener Lauf** hinterlässt keinen Eintrag, ein **verschobener Lauf** ist nur an der späteren Uhrzeit erkennbar. Ein **Zusatzlauf** erscheint als automatischer Befehl um 13:00 und 13:05 Uhr.

## Daten und Grenzen

**Verarbeitete Daten:**

- Termine 06:00, 13:00 und 18:00 Uhr
- Wetterangaben von M1: Regen beobachtet in der vergangenen Stunde, Schauer vorhergesagt für die kommende Stunde
- Bodenfeuchte von F1–F3, eingeordnet als trocken, feucht oder nass
- Handtaste
- Geräteprotokoll mit den gesendeten Befehlen

**Nicht vorhanden:**

- keine Messwerte zur Lufttemperatur
- Bodenfeuchte nur an drei Töpfen, nicht für alle rund 180 Töpfe
- keine Regenmenge, nur «Regen ja oder nein»
- keine gemessene Wassermenge
- keine Rückmeldung über den tatsächlichen Austritt an den Düsen

**Daraus folgt:**

- Drei Sensoren zeigen den Zustand von drei Töpfen. Andere Standorte können trockener oder nasser sein.
- Ein Zusatzlauf bewässert alle Töpfe, auch wenn nur ein Standort trocken ist.
- Eine Beobachtung von M1 zeigt Regen in der Umgebung von A1, nicht an jedem Standort. Eine Prognose führt nie allein zu einem Ausfall.
- Fallen alle Sensoren aus, gibt es keinen Zusatzlauf. Das Personal wird gemeldet und muss vor Ort entscheiden.
- Messorte, Grenzwerte und die Dauer des Zusatzlaufs sind Annahmen aus ADR-002 und müssen im Betrieb geprüft werden.
- Notizen im Betriebsjournal beruhen auf einzelnen geprüften Töpfen. Ohne weitere Untersuchung erlauben sie keine sichere Aussage über alle Pflanzen in A1.
- Ob Wetterregel und Erweiterung Wasser sparen oder Pflanzen schützen, wurde nicht gemessen.

## Offene Punkte

Die Quellen machen zu folgenden Punkten keine Angaben:

- Anzahl der Mikrosprühdüsen in D1 (nur «mehrere»)
- Dauer eines manuellen Laufs (Beginn und Ende erfolgen von Hand)
- Verhalten, wenn ein manueller Lauf mit einem geplanten, verschobenen oder Zusatzlauf zusammenfällt
- Ob ein automatischer Lauf über die Handtaste vorzeitig beendet werden kann
- Wer genau als «verantwortliche Person» die Handtaste bedienen darf
- Ob C1 Ausfälle, Verschiebungen, Wetterangaben und Sensorwerte protokolliert
- Genaue Messorte und Grenzwerte der Sensoren (in ADR-002 als Annahmen festgelegt)
- Wie die Meldung ans Personal technisch erfolgt
- Wie lange Geräteprotokoll und Betriebsjournal aufbewahrt werden

## Berichte und Entscheide

| Dokument | Datum | Inhalt |
| :------- | :---- | :----- |
| [Vorfallbericht 01: Bewässerung nach Regen](berichte/vorfall-01.md) | 20.10.2026 | Automatischer Lauf um 18:00 Uhr kurz nach einem Regen; Beobachtungen, Protokollauszug, Schlussfolgerungen und offene Fragen |
| [Vorfallbericht 02: Trockenheit am frühen Nachmittag](berichte/vorfall-02.md) | 22.10.2026 | Trockenheit zwischen den Terminen trotz Wetterregel; manueller Lauf 14:10–14:16 Uhr; Vergleich mit Vorfall 01, fehlende Messwerte |
| [ADR-001: Wetterregel für die geplanten Läufe](entscheidungen/ADR-001.md) | gültig ab 21.10.2026 | geprüfte Möglichkeiten, gewählte Regel mit Begründung, Folgen und Grenzen |
| [ADR-002: Bodenfeuchte messen und Zusatzlauf am Mittag](entscheidungen/ADR-002.md) | gültig ab 26.10.2026 | drei Möglichkeiten, Sensoren F1–F3, Prüfung um 13:00 Uhr, neuer Schritt 0 für 06:00/18:00 Uhr, Verhalten bei fehlenden Werten, Folgen und Grenzen |
