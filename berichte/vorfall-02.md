# Vorfallbericht 02: Trockenheit am frühen Nachmittag

- **Datum des Vorfalls:** 22. Oktober 2026
- **Ort:** Aussenbereich 1 (A1)
- **Grundlage:** Vorfallnotiz 02 einer Mitarbeiterin und gekürzter Auszug aus dem Geräteprotokoll von Controller (C1)
- **Systemstand:** Wetterregel gemäss [ADR-001](../entscheidungen/ADR-001.md), gültig seit 21. Oktober 2026, siehe [Systembeschreibung](../systembeschreibung.md)

## Kurzfassung

Am 22. Oktober lief der Morgenlauf um 06:00 Uhr regulär, weil Wetterdienst (M1) weder Regen noch einen Schauer meldete. Am frühen Nachmittag fühlte sich die Erde an mehreren geprüften Töpfen trocken an, und bei einigen Pflanzen hingen die Blätter. Die verantwortliche Person startete deshalb um 14:10 Uhr einen manuellen Lauf über die Handtaste. Die Wetterregel hat sich korrekt verhalten, konnte das Problem aber nicht erkennen: Sie kann Läufe nur auslassen oder verschieben, nicht zusätzlich auslösen. Gemessene Werte zu Bodenfeuchte und Temperatur fehlen.

## Zeitlicher Ablauf

| Zeit | Ereignis | Quelle |
| :--- | :------- | :----- |
| 22.10. früher Morgen | M1 meldet keinen beobachteten Regen in der vergangenen Stunde und keinen Schauer für die kommende Stunde | Vorfallnotiz |
| 22.10. 06:00 | Befehl «öffnen» an V1, automatisch | Geräteprotokoll C1 |
| 22.10. 06:10 | Befehl «schliessen» an V1, automatisch | Geräteprotokoll C1 |
| 22.10. früher Nachmittag | Laut verfügbaren Wetterangaben weiterhin weder Regen noch ein angekündigter Schauer | Vorfallnotiz |
| 22.10. 13:35 | Erde an mehreren geprüften Töpfen fühlt sich trocken an; bei einigen Pflanzen hängen die Blätter | Beobachtung der Mitarbeiterin |
| 22.10. 13:45 | Meldung an die verantwortliche Person: Pflanzen brauchen nach ihrer Einschätzung vor dem Abendtermin Wasser | Aussage der Mitarbeiterin |
| 22.10. 14:10 | Befehl «öffnen» an V1, manuell über die Handtaste | Geräteprotokoll C1 |
| 22.10. 14:10–14:16 | Wasser sprüht aus den Düsen von D1 in Wurzelnähe | Beobachtung der Mitarbeiterin |
| 22.10. 14:16 | Befehl «schliessen» an V1, manuell | Geräteprotokoll C1 |

## Beobachtungen und Aussagen der Mitarbeiterin

**Beobachtungen vor Ort:**

- Um 13:35 Uhr fühlte sich die Erde an **mehreren von ihr geprüften Töpfen** trocken an.
- Bei **einigen** Pflanzen hingen die Blätter.
- Während des manuellen Laufs sah sie Wasser aus den Düsen der Düsengruppe (D1) in Wurzelnähe sprühen.

**Einschätzungen und Aussagen:**

- Sie beschrieb den Tag **später** als sehr heiss und sonnig. Ein gemessener Lufttemperaturwert liegt nicht vor.
- Um 13:45 Uhr meldete sie, dass die Pflanzen in A1 **ihrer Einschätzung nach** noch vor dem geplanten Abendtermin Wasser brauchen.

**Von Hand getan:**

- Die verantwortliche Person öffnete V1 um 14:10 Uhr über die Handtaste von C1 und schloss es um 14:16 Uhr wieder. Der manuelle Lauf dauerte damit 6 Minuten.

## Protokollauszug Controller (C1)

Gekürzter Auszug, nur die Ventilbefehle, keine Wetterdaten oder anderen Einträge:

```text
2026-10-22 06:00 AUTOMATISCH V1=OEFFNEN
2026-10-22 06:10 AUTOMATISCH V1=SCHLIESSEN
2026-10-22 14:10 MANUELL V1=OEFFNEN
2026-10-22 14:16 MANUELL V1=SCHLIESSEN
```

**Was der Auszug belegt:** C1 hat um 06:00 und 06:10 Uhr automatisch sowie um 14:10 und 14:16 Uhr manuell Befehle an V1 gesendet.

**Was er nicht belegt:** ob tatsächlich Wasser an den Düsen austrat, wie viel Wasser abgegeben wurde und welche Wetterangaben C1 verwendet hat. Der Austritt ist nur für den manuellen Lauf durch die Beobachtung belegt. Für den Morgenlauf wurde er nicht beobachtet. Der Abendtermin um 18:00 Uhr ist im Auszug nicht enthalten.

## Schlussfolgerungen

| Nr. | Schlussfolgerung | Begründung |
| :-- | :--------------- | :--------- |
| S1 | Der Morgenlauf lief **gemäss Wetterregel**. | M1 meldete weder Regen noch Schauer. Nach ADR-001 findet der Lauf dann wie geplant statt. Die Befehle um 06:00 und 06:10 Uhr sind als «AUTOMATISCH» protokolliert. |
| S2 | Zwischen 06:10 und 18:00 Uhr gibt es **keinen automatischen Lauf**, und die Wetterregel kann keinen auslösen. | Die Regel kennt nur die Termine 06:00 und 18:00 Uhr und entscheidet über Ausfall oder Verschiebung. Zusätzliche Läufe gehören nicht zu ADR-001. |
| S3 | Der Wasserbedarf am Nachmittag wurde **nur durch eine Person** erkannt. | C1 verarbeitet keine Bodenfeuchte oder Temperatur. Die Meldung um 13:45 Uhr beruht auf der Prüfung einzelner Töpfe. |
| S4 | Der manuelle Lauf ist **im Protokoll und durch Beobachtung** belegt. | Die Befehle um 14:10 und 14:16 Uhr sind als «MANUELL» erfasst, und die Mitarbeiterin sah Wasser an den Düsen. |
| S5 | Für den Morgenlauf ist **nur der Befehl** belegt, nicht der Wasseraustritt. | Am Morgen wurde an den Düsen nicht beobachtet. Ein Ventilbefehl allein beweist keine Bewässerung. |

### Nachgewiesene und mögliche Folgen

| Nachgewiesen | Möglich, aber nicht belegt |
| :----------- | :------------------------- |
| Mehrere geprüfte Töpfe waren um 13:35 Uhr trocken. | Alle Töpfe in A1 waren trocken. |
| Bei einigen Pflanzen hingen die Blätter. | Die Blätter hingen wegen Wassermangels. Die Ursache steht nicht in der Notiz. |
| Ein manueller Lauf von 6 Minuten fand statt, Wasser trat an den Düsen aus. | Der manuelle Lauf hat die Pflanzen ausreichend versorgt. |
| – | Pflanzen wurden geschädigt. Ein Schaden wurde nicht ermittelt. |

## Offene Fragen und nicht belegte Vermutungen

**Offene Fragen:**

- Wie feucht waren die Töpfe am Morgen und am Nachmittag tatsächlich?
- Wie heiss war es? Der Wert «sehr heiss» beruht auf einer späteren Beschreibung, nicht auf einer Messung.
- Waren alle Töpfe gleich trocken, oder nur bestimmte Standorte?
- Warum hingen die Blätter?
- Ist am Morgen an allen Düsen Wasser ausgetreten?
- Wie viel Wasser gaben der Morgenlauf und der manuelle Lauf ab?
- Hat der Abendlauf um 18:00 Uhr stattgefunden? Er ist im gekürzten Auszug nicht enthalten.
- Wurde der manuelle Lauf im Betriebsjournal festgehalten?

**Nicht belegte Vermutungen:**

- Die Pflanzen brauchten vor dem Abendtermin Wasser.
- Die Hitze war die Ursache für die Trockenheit.

## Vergleich mit dem Regenvorfall

| | [Vorfall 01: Regen](vorfall-01.md) (20.10.) | Vorfall 02: Trockenheit (22.10.) |
| :-- | :-- | :-- |
| Systemstand | festes Zeitprogramm | Wetterregel nach ADR-001 |
| Problem | möglicherweise **zu viel** Wasser: Lauf kurz nach Regen | möglicherweise **zu wenig** Wasser: Trockenheit zwischen zwei Terminen |
| Was C1 tat | Lauf um 18:00 Uhr nach Zeitprogramm | Lauf um 06:00 Uhr nach Wetterregel, danach bis zum Abend kein Lauf |
| Eingriff von Hand | im Auszug keiner | manueller Lauf 14:10–14:16 Uhr |
| Hilft die Wetterregel? | **ja**, sofern M1 den Regen ebenfalls beobachtet: Der Lauf fällt aus | **nein**: Sie kann nur auslassen oder verschieben, aber keinen zusätzlichen Lauf auslösen |

**Was die Wetterregel abdeckt:** unnötige Läufe nach beobachtetem Regen und Läufe kurz vor einem vorhergesagten Schauer.

**Was sie nicht abdeckt:** Wasserbedarf zwischen den beiden Terminen, zum Beispiel an heissen, sonnigen Tagen. Sie kennt weder Hitze noch die Feuchte der Töpfe.

## Fehlende Messwerte

Um Vorfälle wie diesen besser zu beurteilen, fehlen:

| Messwert | Wozu |
| :------- | :--- |
| Bodenfeuchte, an mehreren Standorten | zeigt, ob und wo die Töpfe tatsächlich trocken sind; einzelne Standorte trocknen schneller ab |
| Lufttemperatur und Sonneneinstrahlung | belegt, ob es heiss und sonnig war, statt einer späteren Beschreibung |
| Abgegebene Wassermenge oder Durchfluss | zeigt, wie viel Wasser ein Lauf tatsächlich abgibt |
| Rückmeldung über den Austritt an den Düsen | belegt die Bewässerung, nicht nur den Ventilbefehl |
| Regen direkt im Aussenbereich | Wetterdienst M1 meldet nur für die Umgebung von A1 |

## Bezug zum System

Der Vorfall zeigt eine Grenze der Wetterregel, die in [ADR-001](../entscheidungen/ADR-001.md#grenzen) schon beschrieben ist: Trocknen Töpfe zwischen den Terminen aus, bemerkt C1 das nicht, und das Personal muss über die Handtaste eingreifen. Ob und wie die Anlage dafür erweitert wird, ist eine eigene Entscheidung und nicht Teil dieses Berichts.
