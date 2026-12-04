# Vorfallbericht 01: Bewässerung nach Regen

- **Datum des Vorfalls:** 20. Oktober 2026
- **Ort:** Aussenbereich 1 (A1)
- **Grundlage:** Vorfallnotiz 01 einer Mitarbeiterin und Auszug aus dem Geräteprotokoll von Controller (C1)
- **Systemstand:** festes Zeitprogramm ohne Wetterdaten, siehe [Systembeschreibung](../systembeschreibung.md)

## Kurzfassung

Nach einem Regen von etwa 17:25 bis 17:45 Uhr lief um 18:00 Uhr der geplante automatische Lauf. Das Geräteprotokoll belegt die Befehle zum Öffnen und Schliessen von Ventil (V1). Die Mitarbeiterin sah um 18:03 Uhr Wasser an den Düsen. Am nächsten Morgen waren einige geprüfte Töpfe noch auffällig nass. Ob zu viel gegossen wurde und ob Pflanzen Schaden nahmen, ist **nicht belegt**.

## Zeitlicher Ablauf

| Zeit | Ereignis | Quelle |
| :--- | :------- | :----- |
| 20.10. ca. 17:25–17:45 | Regen im Aussenbereich, Menge nicht gemessen | Beobachtung der Mitarbeiterin |
| 20.10. 17:55 | Wasser steht auf mehreren Topfoberflächen | Beobachtung der Mitarbeiterin |
| 20.10. vor 18:00 (genaue Zeit nicht angegeben) | Privater Wetterbildschirm kündigt für die nächste Stunde einen weiteren Schauer an | Aussage der Mitarbeiterin |
| 20.10. 18:00 | Befehl «öffnen» an V1, automatisch | Geräteprotokoll C1 |
| 20.10. 18:03 | Wasser sprüht an den Düsen von D1 in Wurzelnähe | Beobachtung der Mitarbeiterin |
| 20.10. 18:10 | Befehl «schliessen» an V1, automatisch | Geräteprotokoll C1 |
| 21.10. morgens | Einige geprüfte Töpfe noch auffällig nass | Beobachtung beim Rundgang |

## Beobachtungen und Aussagen der Mitarbeiterin

**Beobachtungen vor Ort:**

- Regen von etwa 17:25 bis 17:45 Uhr. Eine Regenmenge wurde nicht gemessen.
- Um 17:55 Uhr stand auf mehreren Topfoberflächen Wasser.
- Um 18:03 Uhr sprühte an den Düsen der Düsengruppe (D1) Wasser in Wurzelnähe.
- Am folgenden Morgen waren einige der geprüften Töpfe noch auffällig nass.

**Einschätzungen und Aussagen:**

- Auf ihrem **privaten Wetterbildschirm** war für die nächste Stunde ein weiterer Schauer angekündigt. Diese Anzeige ist nicht mit Controller (C1) verbunden.
- Sie hielt den Lauf um 18:00 Uhr deshalb für unnötig.
- Ihre Notiz: «Wir haben wahrscheinlich zu viel gegossen. Das kostet Wasser und kann den Pflanzen schaden.»

## Protokollauszug Controller (C1)

Später aus Controller (C1) gelesen, unverändert übernommen:

```text
2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN
2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN
```

Der Auszug enthält nur Befehle an Ventil (V1). Er enthält keine Wetterangaben, keine Messung der Feuchtigkeit in den Töpfen und keine Wassermenge.

## Schlussfolgerungen

| Nr. | Schlussfolgerung | Begründung |
| :-- | :--------------- | :--------- |
| S1 | Der Lauf um 18:00 Uhr war ein **regulärer automatischer Lauf** des Zeitprogramms. | Die Befehle um 18:00 und 18:10 Uhr sind als «AUTOMATISCH» protokolliert und entsprechen dem Zeitprogramm (täglich 18:00 Uhr, 10 Minuten). |
| S2 | C1 hat sich **so verhalten, wie das System beschrieben ist**. Ein Gerätefehler ist nicht erkennbar. | C1 verarbeitet laut Systembeschreibung keine Wetterdaten. Er läuft deshalb auch nach Regen. |
| S3 | An den beobachteten Düsen ist **tatsächlich Wasser ausgetreten**. | Das Protokoll belegt nur den Befehl. Der Austritt ist durch die Beobachtung um 18:03 Uhr belegt, aber nur für die gesehenen Düsen. |
| S4 | Im Auszug ist **kein manueller Eingriff** protokolliert. | Beide Befehle sind als «AUTOMATISCH» erfasst. Ob der Auszug alle Einträge des Abends enthält, geht aus der Quelle nicht hervor. |
| S5 | Die Bewässerung erfolgte auf Töpfe, von denen **zumindest mehrere bereits Wasser vom Regen erhalten hatten**. | Regen bis 17:45 Uhr und stehendes Wasser auf mehreren Topfoberflächen um 17:55 Uhr, kurz vor dem Lauf. |

### Nachgewiesene und mögliche Folgen

| Nachgewiesen | Möglich, aber nicht belegt |
| :----------- | :------------------------- |
| Der Lauf fand statt, die Befehle wurden gesendet. | Es wurde mehr Wasser verbraucht als nötig. |
| An den beobachteten Düsen trat Wasser aus. | Pflanzen wurden durch Nässe geschädigt. |
| Einige geprüfte Töpfe waren am nächsten Morgen noch auffällig nass. | Die Nässe am Morgen stammt vom Lauf. Sie kann auch vom Regen oder von einem weiteren Schauer kommen. |

Die Aussage «Wir haben wahrscheinlich zu viel gegossen» ist eine **Vermutung**. Weder die Wassermenge noch ein Schaden an Pflanzen wurde untersucht.

## Offene Fragen und nicht belegte Vermutungen

**Offene Fragen:**

- Wie viel Regen fiel zwischen 17:25 und 17:45 Uhr?
- Trat der angekündigte weitere Schauer tatsächlich ein?
- Wie viele und welche Töpfe wurden am Morgen geprüft?
- Wie viel Wasser gab der Lauf ab?
- Kann ein automatischer Lauf über die Handtaste vorzeitig beendet werden? Die Systembeschreibung nennt nur Beginn und Ende manueller Läufe.
- Wurden die Beobachtungen im Betriebsjournal festgehalten?

**Nicht belegte Vermutungen:**

- Es wurde zu viel gegossen.
- Die Nässe kann den Pflanzen schaden.
- Der Lauf um 18:00 Uhr war unnötig.

## Bezug zum System

Der Vorfall zeigt die in der [Systembeschreibung](../systembeschreibung.md#daten-und-grenzen) beschriebene Grenze: C1 kennt kein Wetter und bewässert nach festem Zeitprogramm. Ob und wie Wetterangaben künftig berücksichtigt werden, ist eine eigene Entscheidung und nicht Teil dieses Berichts.
