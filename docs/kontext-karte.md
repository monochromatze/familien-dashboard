# Kontext-Karte (Modul 6)

> Welche Bereiche (Bounded Contexts) gibt es, wer hängt von wem ab, und was geht über die Grenze?
> Quelle: `docs/event-storming.md`, Begriffe aus `docs/glossar.md`. Stand: 2026-12-02.

## Überblick

```mermaid
flowchart LR
    subgraph FZ["Familie & Zugang<br/>(unterstützend)"]
        F[Familie]
        M[Mitglied + Rolle]
        E[Einladung / Zugang]
    end
    subgraph A["Aufgaben<br/>(Kern)"]
        AU[Aufgabe]
        UE[Übersicht Heute / Woche]
        PQ[Pünktlichkeitsquote]
    end
    FZ -- "Mitgliederauskunft<br/>(Wer ist das? Welche Rolle?<br/>Welche Elternteile gibt es?)" --> A
    S((Anmeldung<br/>Session)) -- "familieId + angemeldetes Mitglied" --> A
    FZ --> S
```

**Leserichtung:** Der Pfeil zeigt, woher die Information kommt. **Familie & Zugang ist vorgelagert** (upstream), **Aufgaben ist nachgelagert** (downstream). Aufgaben braucht Familie, Familie braucht Aufgaben nicht.

## Die zwei Bereiche

| | **Familie & Zugang** | **Aufgaben** |
|---|---|---|
| **Art** | Unterstützend: nötig, aber kein Grund, die App zu nutzen | **Kern:** löst das Problem aus I-001 |
| **Ereignisse** | 1 bis 5 (Familie erstellt, Mitglied angelegt, Einladung versendet/angenommen/abgelaufen) | 6 bis 11 (Aufgabe angelegt, korrigiert, zurückgezogen, gemeldet, bestätigt, überfällig) |
| **Regeln** | F1, F2 | A1 bis A10 |
| **Bauweise** | Schlicht: einfache Prüfungen, kein Aggregat nötig | Aggregat `Aufgabe` schützt A1 bis A10 (Begründung kommt im ADR) |
| **Besitzt die Daten** | Familie, Mitglied, Rolle, Einladung, Zugang | Aufgabe mit Zustand, Frist, Meldung, Bestätigung |

## Was geht über die Grenze?

Aufgaben kennt Mitglieder **nur über ihre ID** (`MitgliedId`, `FamilieId`). Es speichert keine Namen und keine Rollen ab und liest nie direkt aus den Tabellen von Familie & Zugang.

| Aufgaben fragt … | weil … | Antwort von Familie & Zugang |
|---|---|---|
| Gehört dieses Mitglied zur Familie? | Eine Aufgabe darf nur einem Mitglied derselben Familie zugewiesen werden (R7) | ja / nein |
| Welche Rolle hat das Mitglied? | Kind legt nur für sich und Elternteile an (A8), nur Elternteile bestätigen (A4), Sichtbarkeit (A9) | Elternteil / Kind |
| Welche Elternteile hat die Familie? | Aufgaben eines Elternteils bestätigt das andere. Gibt es keins, gilt die Meldung als Bestätigung (A4) | Liste der Elternteile |
| Wie heißt das Mitglied? | Anzeige in der Übersicht | Name |

Diese Fragen bündelt **eine** schmale Schnittstelle, die **Mitgliederauskunft**. Aufgaben legt fest, was es wissen will (Kunde), Familie & Zugang liefert es (Lieferant). In DDD heißt diese Beziehung *Customer/Supplier*.

**Die Anmeldung (Session)** liefert bei jeder Anfrage die `familieId` und das angemeldete Mitglied. Jede Abfrage filtert danach (R7). Aufgaben vertraut nur diesen Werten, nie Angaben aus der Anfrage selbst.

## Was bewusst nicht über die Grenze geht

- **Kein Zugriff von Familie & Zugang auf Aufgaben.** Familie weiß nicht, ob ein Mitglied Aufgaben hat.
- **Keine gemeinsamen Klassen** außer den IDs. `Mitglied` gibt es nur in Familie & Zugang. Aufgaben spricht von `zugewiesenAn: MitgliedId`.
- **Keine Ereignisse als Code** zwischen den Bereichen (DDD-Lite, siehe `KURS.md` Modul 6). Ein direkter Aufruf der Mitgliederauskunft reicht.

## Offene Fragen

1. **Familie löschen:** Der Intent verlangt, dass eine Familie vollständig löschbar (und exportierbar) ist. Im Event Storming fehlt dafür ein Ereignis. Das Löschen müsste dann auch die Aufgaben entfernen, und damit ginge zum ersten Mal ein Pfeil von Familie zu Aufgaben. Gehört es in den MVP, oder kommt es später?
2. **Mitglied entfernen:** Gibt es im MVP nicht (kein Ereignis). Was passiert später mit seinen offenen Aufgaben? Erst klären, wenn es gebraucht wird.

## Folge für den Code (Entscheidung im ADR)

Heute ist das Backend nach Schichten geordnet (`domain/`, `application/`, `infrastructure/`, `web/`). Die Kontext-Karte legt nahe, zuerst nach **Bereich** zu ordnen und darin nach Schicht (`familie/…`, `aufgaben/…`), also einen *modularen Monolithen*. Das entscheidet der nächste ADR.
