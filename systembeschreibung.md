# Systembeschreibung: Bewässerung Aussenbereich 1 (A1)

- **Dokumentierter Stand:** Wetterregel gemäss [ADR-001](entscheidungen/ADR-001.md), gültig ab 21. Oktober 2026
- **Vorheriger Stand:** festes Zeitprogramm gemäss Ausgangslage vom 12. Oktober 2026 (gültig bis 20. Oktober 2026)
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
| C1 | Controller (Steuergerät) | sendet Öffnungs- und Schliessbefehle an V1, führt die geplanten Läufe mit Wetterregel und das Geräteprotokoll; hat eine Handtaste |
| M1 | Wetterdienst (**neu** ab 21.10.2026) | liefert für die Umgebung von A1 zwei getrennte Angaben: ob in der vergangenen Stunde Regen beobachtet wurde und ob für die kommende Stunde ein Schauer vorhergesagt wird |

### Personen und Unterlagen

| Beteiligte | Aufgabe |
| :--------- | :------ |
| Verkaufsteam | achtet auf die Versorgung der Pflanzen; ist am frühen Morgen und gegen Abend regelmässig vor Ort, aber nicht durchgehend während des Tages |
| Verantwortliche Person | kann über die Handtaste an C1 einen zusätzlichen Lauf beginnen und beenden |
| Leitung | will unnötigen Wasserverbrauch und dauernd nasse Töpfe vermeiden; hat die Wetterregel ab 21.10.2026 übernommen |
| Betriebsjournal | papiergebundenes Journal für Handläufe und Pflanzenbeobachtungen |

## Wasserweg und Steuerung

**Wasserweg** (unverändert): Wasseranschluss (W1) → Ventil (V1) → Düsengruppe (D1) → Substrat der Töpfe in A1

**Steuerung:** Controller (C1) → Befehl «öffnen» oder «schliessen» → Ventil (V1)

**Wetterangaben** (neu): Wetterdienst (M1) → Beobachtung und Prognose → Controller (C1)

- Der Wasserweg ist für alle Läufe derselbe, automatisch wie manuell.
- C1 steuert nur V1. Eine direkte Steuerung einzelner Düsen ist nicht beschrieben.
- M1 liefert nur Angaben an C1. Er steuert kein Bauteil direkt.
- Ein gesendeter Befehl zeigt nicht, ob an jeder Düse tatsächlich Wasser ausgetreten ist. Den Austritt kann das Team nur vor Ort bestätigen.

### Systemdiagramm: Aufbau der Anlage

```mermaid
flowchart LR
    M1["Wetterdienst (M1)"]
    P([Verantwortliche Person])
    subgraph A1["Anlage Aussenbereich (A1)"]
        W1["Wasseranschluss (W1)"]
        V1["Ventil (V1)"]
        D1["Düsengruppe (D1)"]
        C1["Controller (C1)<br/>Zeitprogramm, Wetterregel,<br/>Handtaste"]
        GP[(Geräteprotokoll)]
    end
    T[Topfpflanzen in A1]
    BJ[/Betriebsjournal/]

    W1 ==>|Wasser| V1
    V1 ==>|Wasser| D1
    D1 ==>|Wasser aufs Substrat| T
    C1 -->|öffnen / schliessen| V1
    M1 -.->|"Regen beobachtet? (vergangene Stunde)<br/>Schauer vorhergesagt? (kommende Stunde)"| C1
    P -->|Handtaste: Lauf beginnen / beenden| C1
    C1 -.->|jeder Befehl: Datum, Uhrzeit, Betriebsart| GP
    P -.->|Anlass und Beobachtung| BJ
```

**Legende:** `==>` dicker Pfeil = Wasser · `-->` normaler Pfeil = Steuerbefehl · `-.->` gestrichelter Pfeil = Information. Der Rahmen zeigt, was zur Anlage gehört. Wetterdienst, Person, Pflanzen und Betriebsjournal liegen ausserhalb.

**Welche Frage beantwortet das Diagramm?** Woraus besteht die Anlage, und was fliesst zwischen den Bestandteilen: Wasser, Befehl oder Information?

**Warum dieser Typ:** Ein Systemdiagramm zeigt Bestandteile, Systemgrenze und Schnittstellen. Gerade die drei Pfeilarten machen sichtbar, was im Regenvorfall wichtig war: Der Controller sendet nur einen **Befehl** an V1. Ob Wasser bei den Pflanzen ankommt, ist ein anderer Pfeil (Wasserweg), den das Geräteprotokoll nicht erfasst. Mit ADR-001 kam der Wetterdienst (M1) als neue **Information** von aussen dazu. Er steuert kein Bauteil, sondern liefert nur Angaben an C1.

## Automatik und Handbetrieb

### Geplante Läufe mit Wetterregel (ab 21. Oktober 2026)

Die geplanten Läufe finden weiterhin täglich um **06:00 und 18:00 Uhr für je 10 Minuten** statt. Neu fragt C1 zum geplanten Termin die beiden Angaben von M1 ab und entscheidet:

| Schritt | Bedingung | Entscheid |
| :------ | :-------- | :-------- |
| 1 | Regen in der vergangenen Stunde **beobachtet** | Lauf fällt aus |
| 2 | sonst: Schauer für die kommende Stunde **vorhergesagt** | Lauf wird einmal um 60 Minuten verschoben (07:00 bzw. 19:00 Uhr) |
| 3 | sonst | Lauf findet wie geplant statt |

- Zum verschobenen Termin entscheidet nur noch die Beobachtung: Regen beobachtet → Ausfall, sonst Lauf. Ein zweites Verschieben gibt es nicht.
- Fehlt eine Angabe oder ist sie ungültig, wird sie wie «kein Regen» bzw. «kein Schauer» behandelt. Fehlen beide, läuft die Bewässerung wie im bisherigen Zeitprogramm.
- Es gibt höchstens zwei automatische Läufe pro Tag. Ein verschobener Lauf ersetzt den geplanten Lauf.

Begründung und geprüfte Alternativen: [ADR-001](entscheidungen/ADR-001.md)

#### Flussdiagramm: Entscheid zum geplanten Lauf

```mermaid
flowchart TB
    S(["Geplanter Termin<br/>06:00 oder 18:00"]) --> Q1[/Angaben von M1 abfragen/]
    Q1 --> R1{"Regen in der vergangenen<br/>Stunde beobachtet?"}
    R1 -->|Ja| AUS([Lauf fällt aus])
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

**Warum dieser Typ:** Die Wetterregel ist eine Folge von Ja/Nein-Entscheidungen. Ein Flussdiagramm zeigt jeden möglichen Weg vom Termin bis zum Ergebnis. Am Regenvorfall vom 20. Oktober lässt sich das prüfen: Um 18:00 Uhr hatte es von 17:25 bis 17:45 Uhr geregnet. Meldet M1 diesen Regen als Beobachtung, führt der erste Ja-Pfeil direkt zu «Lauf fällt aus». Unter der alten Regel lief der Lauf trotzdem.

**Was es zusätzlich zum Systemdiagramm zeigt:** Das Systemdiagramm zeigt, *woher* die Wetterangaben kommen. Das Flussdiagramm zeigt, *wie* C1 sie verwendet: Die Prognose führt nie direkt zum Ausfall, sondern höchstens zu einer einmaligen Verschiebung. Und fehlende oder ungültige Angaben führen immer auf den Weg «Lauf».

### Bisheriges Zeitprogramm (bis 20. Oktober 2026)

| Start | Dauer | Befehle an V1 |
| :---- | :---- | :------------ |
| täglich 06:00 Uhr | 10 Minuten | 06:00 öffnen, 06:10 schliessen |
| täglich 18:00 Uhr | 10 Minuten | 18:00 öffnen, 18:10 schliessen |

Die Läufe fanden unabhängig von Wetter und Zustand der Töpfe statt.

### Handbetrieb (unverändert)

- Eine verantwortliche Person kann über die **Handtaste** an C1 einen zusätzlichen Lauf beginnen und beenden, zum Beispiel wenn nach einem ausgefallenen Lauf Töpfe trocken sind.
- Ein manueller Lauf **verändert die nächsten geplanten Termine nicht**.
- Wer die Handtaste betätigt, soll **Anlass und Beobachtung im Betriebsjournal** festhalten.

## Protokolle und Beobachtungen

Das System kennt zwei getrennte Aufzeichnungen:

| | Geräteprotokoll | Betriebsjournal |
| :-- | :-------------- | :-------------- |
| Geführt von | Controller (C1), automatisch | Mitarbeitenden, von Hand auf Papier |
| Inhalt | jeder an V1 gesendete Befehl mit Datum, Uhrzeit und Betriebsart (automatisch oder manuell) | Anlass und Beobachtung bei Handläufen; Pflanzenbeobachtungen wie nasse Topfoberflächen, trockene Erde oder hängende Blätter |
| Belegt | dass C1 einen Befehl gesendet hat | was an einzelnen geprüften Töpfen beobachtet wurde |
| Belegt nicht | Wassermenge, tatsächlichen Austritt an den Düsen, Wetterangaben | Zustand aller Pflanzen in A1 |

> **Wichtig:** Ein Eintrag im Geräteprotokoll belegt einen gesendeten Befehl, nicht eine tatsächliche Bewässerung. Ein **ausgefallener Lauf** hinterlässt im Geräteprotokoll keinen Eintrag. Ein **verschobener Lauf** ist nur an der späteren Uhrzeit erkennbar.

## Daten und Grenzen

**Verarbeitete Daten:**

- geplante Termine 06:00 und 18:00 Uhr
- Wetterangaben von M1: Regen beobachtet in der vergangenen Stunde, Schauer vorhergesagt für die kommende Stunde
- Handtaste
- Geräteprotokoll mit den gesendeten Befehlen

**Nicht vorhanden:**

- keine Messwerte zu Bodenfeuchte oder Lufttemperatur
- keine Feuchtigkeit der einzelnen Töpfe
- keine Regenmenge, nur «Regen ja oder nein»
- keine gemessene Wassermenge
- keine Rückmeldung über den tatsächlichen Austritt an den Düsen

**Daraus folgt:**

- Eine Beobachtung zeigt Regen in der Umgebung von A1, nicht an jedem Standort. Ein kurzer Regen kann zum Ausfall führen, ohne die Töpfe ausreichend zu befeuchten.
- Eine Prognose ist keine Beobachtung. Sie führt deshalb nie allein zu einem Ausfall.
- Trocknen Töpfe zwischen den Terminen oder nach einem ausgefallenen Lauf aus, bemerkt C1 das nicht. Das Verkaufsteam muss dies vor Ort erkennen und bei Bedarf die Handtaste nutzen.
- Notizen im Betriebsjournal beruhen auf einzelnen geprüften Töpfen. Ohne weitere Untersuchung erlauben sie keine sichere Aussage über alle Pflanzen in A1.
- Ob die Wetterregel Wasser spart oder Pflanzen schützt, wurde nicht gemessen.

## Offene Punkte

Die Quellen machen zu folgenden Punkten keine Angaben:

- Anzahl der Mikrosprühdüsen in D1 (nur «mehrere»)
- Dauer eines manuellen Laufs (Beginn und Ende erfolgen von Hand)
- Verhalten, wenn ein manueller Lauf mit einem geplanten oder verschobenen Lauf zusammenfällt
- Ob ein automatischer Lauf über die Handtaste vorzeitig beendet werden kann
- Wer genau als «verantwortliche Person» die Handtaste bedienen darf
- Ob C1 Ausfälle, Verschiebungen und die verwendeten Wetterangaben protokolliert
- Wie lange Geräteprotokoll und Betriebsjournal aufbewahrt werden

## Berichte und Entscheide

| Dokument | Datum | Inhalt |
| :------- | :---- | :----- |
| [Vorfallbericht 01: Bewässerung nach Regen](berichte/vorfall-01.md) | 20.10.2026 | Automatischer Lauf um 18:00 Uhr kurz nach einem Regen; Beobachtungen, Protokollauszug, Schlussfolgerungen und offene Fragen |
| [Vorfallbericht 02: Trockenheit am frühen Nachmittag](berichte/vorfall-02.md) | 22.10.2026 | Trockenheit zwischen den Terminen trotz Wetterregel; manueller Lauf 14:10–14:16 Uhr; Vergleich mit Vorfall 01, fehlende Messwerte |
| [ADR-001: Wetterregel für die geplanten Läufe](entscheidungen/ADR-001.md) | gültig ab 21.10.2026 | geprüfte Möglichkeiten, gewählte Regel mit Begründung, Folgen und Grenzen |
