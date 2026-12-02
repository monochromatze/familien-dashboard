# Glossar (Ubiquitous Language)

> Ein Begriff, eine Bedeutung. Intent, Specs, Tests und Code verwenden genau diese Wörter (Coding-Regel R5).
> Quelle: `docs/event-storming.md` (Ereignisse, Regeln A1 bis A10, F1, F2) und `intent/I-001`. Stand: 2026-12-02.

**So liest du die Tabellen:**
- **Im Code** ist der Name in Kotlin und TypeScript. Er ist deutsch, ohne Umlaute (`ae`, `oe`, `ue`, `ss`). Klassen beginnen groß, Funktionen und Felder klein.
- **Nicht verwenden** sind Wörter, die dasselbe meinen. Taucht eins davon in einer Spec oder im Code auf, ist das ein Review-Befund.
- Ein neuer Begriff kommt **zuerst hierher**, erst dann in Spec oder Code.

## Bereich Familie & Zugang

| Begriff | Bedeutung | Im Code | Nicht verwenden |
|---|---|---|---|
| **Familie** | Der Haushalt, der die App gemeinsam nutzt. Alle Daten gehören genau einer Familie. Hat immer mindestens ein Elternteil (F1). | `Familie`, `familieId` | Haushalt, Gruppe, Account, Tenant |
| **Mitglied** | Eine Person in einer Familie. Hat einen Namen (Vorname oder Spitzname) und genau eine Rolle. Ist sofort nach dem Anlegen in der App verfügbar, auch ohne eigenen Zugang. | `Mitglied` | Nutzer, User, Benutzer, Person (als Fachbegriff) |
| **Rolle** | Legt fest, was ein Mitglied darf. Im MVP gibt es genau zwei: Elternteil und Kind. | `Rolle` (`ELTERNTEIL`, `KIND`) | Typ, Gruppe, Recht |
| **Elternteil** | Mitglied mit der Rolle Elternteil. Sieht alle Aufgaben, legt Aufgaben für alle an, bestätigt. Wer die Familie erstellt, ist ein Elternteil. | `Rolle.ELTERNTEIL` | Erwachsener, Admin, Mutter/Vater |
| **Kind** | Mitglied mit der Rolle Kind, unabhängig vom Alter (auch Teenager). Legt Aufgaben nur für sich und für Elternteile an (A8). | `Rolle.KIND` | Jugendlicher, Teen |
| **Einladung** | Der Weg, über den ein bereits angelegtes Mitglied einen eigenen Zugang bekommt. 7 Tage gültig, nur einmal verwendbar (F2). | `Einladung` | Invite, Registrierung |
| **Zugang** | Die Möglichkeit eines Mitglieds, sich selbst anzumelden. Entsteht durch eine angenommene Einladung. | `Zugang` | Account, Konto, Login |

## Bereich Aufgaben (Kern)

| Begriff | Bedeutung | Im Code | Nicht verwenden |
|---|---|---|---|
| **Aufgabe** | Etwas, das ein bestimmtes Mitglied bis zu einer Frist erledigen soll. Hat genau eine zugewiesene Person, eine Beschreibung und eine Frist (A1). | `Aufgabe` | Ämtchen, Task, To-do, Job, Pflicht |
| **Beschreibung** | Was zu tun ist, in Worten der Familie („Müll rausbringen“). | `beschreibung` | Titel, Name, Text |
| **Frist** | Zeitpunkt (Datum und Uhrzeit), bis zu dem die Aufgabe gemeldet sein muss. Ändert sich nach dem Anlegen nie (A2). | `frist` | Termin, Deadline, Fälligkeit, „bis abends“ |
| **zugewiesene Person** | Das Mitglied, das die Aufgabe erledigen soll. Nur sie meldet die Aufgabe (A3). | `zugewiesenAn` | verantwortlich, zuständig, Bearbeiter, Assignee |
| **anlegende Person** | Das Mitglied, das die Aufgabe angelegt hat. Nur sie darf korrigieren und zurückziehen (A10). Ein Kind sieht die Aufgaben, die es angelegt hat (A9). | `angelegtVon` | Ersteller, Autor, Besitzer |
| **anlegen** | Eine neue Aufgabe entsteht. | `anlegen()`, Ereignis „Aufgabe wurde angelegt“ | erstellen, hinzufügen |
| **korrigieren** | Person oder Beschreibung einer Aufgabe ändern, nur vor der Meldung, nie die Frist. | `korrigieren()` | bearbeiten, ändern, editieren |
| **zurückziehen** | Eine Aufgabe vor der Meldung aufheben. Sie zählt danach in keiner Auswertung (A6). | `zurueckziehen()` | löschen, stornieren, abbrechen |
| **melden** | Die zugewiesene Person sagt: „Ich habe es erledigt.“ Danach ist die Aufgabe nicht mehr änderbar, die Meldung lässt sich nicht zurücknehmen (A7). | `melden()` | abhaken, erledigen, fertig machen |
| **bestätigen** | Ein Elternteil sagt: „Ja, ist erledigt.“ Nur für gemeldete Aufgaben. Niemand bestätigt eine eigene Aufgabe: Aufgaben eines Elternteils bestätigt das andere Elternteil. Gibt es keins, gilt die Meldung als Bestätigung (A4). | `bestaetigen()` | abnehmen, freigeben, akzeptieren, prüfen |

### Zustände einer Aufgabe

Eine Aufgabe ist zu jedem Zeitpunkt in genau einem dieser Zustände:

| Zustand | Bedeutung | Im Code |
|---|---|---|
| **offen** | Angelegt, noch nicht gemeldet. Korrigieren und Zurückziehen sind möglich. | `Status.OFFEN` |
| **gemeldet** | Gemeldet, noch nicht bestätigt. Gilt noch **nicht** als erledigt (A5). | `Status.GEMELDET` |
| **erledigt** | Gemeldet und bestätigt. | `Status.ERLEDIGT` |
| **zurückgezogen** | Aufgehoben. Zählt nirgends mit (A6). | `Status.ZURUECKGEZOGEN` |

**überfällig** ist kein eigener Zustand, sondern eine Eigenschaft: Eine **offene** Aufgabe, deren Frist verstrichen ist. Sie kann trotzdem noch gemeldet werden, zählt dann aber nicht als rechtzeitig. Im Code `istUeberfaellig(jetzt)`.

### Begriffe der Auswertung

| Begriff | Bedeutung | Im Code |
|---|---|---|
| **rechtzeitig** | Eine Aufgabe ist rechtzeitig erledigt, wenn die Meldung vor der Frist lag **und** sie bestätigt ist. Die Bestätigung darf später kommen (A5, Issue #27). | `istRechtzeitig()` |
| **Pünktlichkeitsquote** | Hauptmetrik aus I-001: Anteil der rechtzeitig erledigten Aufgaben an allen Aufgaben mit verstrichener Frist, ohne zurückgezogene. Ziel: 80 %. | `puenktlichkeitsquote` |
| **Übersicht „Heute“ / „Diese Woche“** | Die Aufgaben, deren Frist heute bzw. in der laufenden Kalenderwoche (Montag bis Sonntag) liegt. | `UebersichtHeute`, `UebersichtWoche` |

## Zwischen den Bereichen

| Begriff | Bedeutung | Im Code |
|---|---|---|
| **Mitgliederauskunft** | Die einzige Stelle, über die der Bereich Aufgaben etwas über Mitglieder erfährt: Zugehörigkeit zur Familie, Rolle, Elternteile der Familie, Name. Siehe `docs/kontext-karte.md`. | `Mitgliederauskunft` |
| **Mitglieds-ID / Familien-ID** | Kennung eines Mitglieds bzw. einer Familie. Aufgaben speichert nur diese, nie Namen oder Rollen. | `MitgliedId`, `FamilieId` |

## Bewusst noch nicht im Glossar

Diese Begriffe gibt es im MVP nicht. Sie kommen erst mit einem eigenen Intent: Einkauf (Issue #6), Aufgabe ohne Termin (#26), Tauschen (#29), „an die Eltern“ zuweisen (#30), Erinnerung (#27, nach dem MVP), Punkte, Gast.
