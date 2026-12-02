# Intent I-001: Familien-Dashboard

- **Autor:** PM (Nutzer), Entwurf mit Claude · **Datum:** 2026-11-16 · **Status:** Akzeptiert (2026-11-16)
- **Auslöser:** Interview (5 Interviews) + eigene Erfahrung

## Problem
In Familien mit Schulkindern und Teenagern ist oft unklar, **wer welche Aufgabe bis wann macht**. Zuständigkeiten werden nebenbei im Familienchat oder mündlich verteilt, gehen unter oder werden unterschiedlich verstanden. Die Folge: Aufgaben bleiben liegen, es wird mehrfach nachgefragt, und das Nachfragen selbst nervt alle.

Belege aus den Interviews (Details in `docs/interviews.md`):
- Müll: Zwei Eltern sehen die Zuständigkeit verschieden, die Tonne bleibt stehen (I1).
- „Ich hatte gar nicht gesagt, wer backt.“ Spülmaschine dreimal erfragt, dann selbst gemacht und sauer (I2).
- „Bis abends“ ohne Uhrzeit führt zum Streit; die Müllnachricht ging in der stummgeschalteten Gruppe unter (I3).
- Tausch unter Geschwistern bleibt unsichtbar, später heißt es, einer habe nichts gemacht (I4).

Begleitende Probleme aus denselben Interviews: kurzfristige Termine/Abholzeiten stehen im Chat statt im Kalender (Job 2), Einkaufswünsche ohne Sorte und Menge (Job 3). *Der Einkauf wurde am 2026-11-19 aus dem MVP genommen (siehe „Entschieden“).*

> Stichprobe: alle Interviews stammen aus einer Familie.

## Gewünschtes Ergebnis
Jede Aufgabe hat eine **verantwortliche Person und eine Frist**, ist für alle sichtbar und wird **erledigt gemeldet und von einem Elternteil bestätigt**. Niemand muss nachfragen, wer dran ist.

**Erfolgsmaß (Hauptmetrik):** Anteil der **rechtzeitig erledigten Aufgaben** an allen Aufgaben mit Frist. Eine Aufgabe zählt als rechtzeitig, wenn sie bis zur Frist als erledigt **gemeldet** wurde **und** diese Meldung bestätigt ist (die Bestätigung darf nach der Frist kommen). Ohne Bestätigung zählt sie nicht als erledigt. *(Geändert am 2026-12-02, Issue #27)*
**Zielwert nach 3 Monaten Nutzung:** mindestens **80 %**. *(Vorläufig: Es gibt noch keine Basismessung. Der Wert wird nach den ersten 4 Wochen Nutzung überprüft.)*

Die North Star aus dem Kurs („Erledigte Aufgaben pro aktiver Familie und Woche“) bleibt als Begleitmetrik für Aktivität.

## Betroffene Nutzer und Systeme
- **Elternteil:** legt Aufgaben mit Person und Frist an, bestätigt Erledigtes, lädt Mitglieder ein.
- **Kind / Teenager:** sieht eigene Aufgaben, legt Aufgaben für sich und für Elternteile an, meldet eigene Aufgaben als erledigt.
- **Geräte:** Smartphones, ein gemeinsames Tablet (auch für Kinder ohne Handy), Laptop/PC. Zugriff **nur im Heim-WLAN**.
- **Bounded Contexts (Vorarbeit für Modul 6):** Familie & Zugang · Aufgaben.

## Im Umfang des MVP
1. Familie anlegen, Mitglieder anlegen (sofort in der App verfügbar) und danach einladen, Rollen (Elternteil, Kind)
2. Aufgaben mit **Person und Frist (Pflicht)**, bearbeiten (außer der Frist), zurückziehen, erledigt melden, Elternteil bestätigt
3. Übersicht **„Heute“ und „Diese Woche“** (kein vollständiger Kalender)

## Einschränkungen
- **Datenschutz:** Alles läuft lokal, keine Cloud, keine Weitergabe. Kein Tracking durch Dritte. **Kinderdaten minimal** (Vorname oder Spitzname, kein Geburtsdatum, kein Foto, kein Standort). Eine Familie ist **exportierbar**. *(Vollständiges Löschen kommt nach dem MVP, siehe unten.)*
- **Kosten:** Keine kostenpflichtigen Dienste.
- **Zeit:** 5–8 Stunden pro Woche, ca. 12 Wochen bis zur ersten Version auf Prod.
- **Ausdrücklich NICHT dabei:**
  - vollständiger Kalender
  - Punkte und Belohnungen
  - **Einkaufsliste** (Issue #6)
  - **Aufgaben ohne Termin** (Issue #26)
  - Rezepte und Essensplanung (Job 5, nach dem MVP, siehe `docs/interviews.md`)
  - Zugriff von außerhalb des Heimnetzes
  - **Fristverschiebung:** Im MVP kann eine Frist nach dem Anlegen nicht verschoben werden. Wie oft Fristen verschoben werden, messen wir erst später (Folgeversion).
  - Rolle **Gast**
  - **Familie vollständig löschen** (Issue #39, entschieden am 2026-12-02)

## Offene Fragen
- **80 %** ist ein Schätzwert ohne Basismessung. Wie messen wir den heutigen Stand (z. B. vier Wochen Aufgaben notieren)?
- **Export:** Im MVP-Umfang gibt es dafür weder ein Ereignis noch eine Funktion. Gehört er in den MVP oder wie das Löschen nach dem MVP?
- Kinder ohne Smartphone: Reicht ein Tablet im Heimnetz, oder braucht es einen PIN-Login pro Kind?

## Entschieden (2026-11-16)
- Keine Fristverschiebung im MVP, Messung später.
- Rolle Gast entfällt im MVP.

## Entschieden (2026-11-19, Event Storming)
- **Einkauf** ist nicht Teil des MVP (Issue #6, Label `idee`).
- **Aufgaben ohne Termin** gibt es im MVP nicht, Person und Frist bleiben Pflicht (Issue #26).
- **Aufgaben sind bearbeitbar** (Person, Beschreibung) und können zurückgezogen werden. Die **Frist bleibt unveränderlich**; bei einem Fehler: zurückziehen und neu anlegen.
- **Nicht bestätigt gilt als nicht erledigt.** Bekanntes Problem, ~~Entscheidung später~~ entschieden am 2026-12-02 (Issue #27, siehe unten).
- **Mitglieder** werden von einem Elternteil angelegt und sind sofort in der App verfügbar. Die Einladung folgt danach und ist der Weg zum eigenen Zugang.
- **Familie anlegen** geschieht auf dem Startscreen. Wer sie anlegt, ist ein Elternteil.
- **Kinder dürfen Aufgaben anlegen**, für sich selbst und für Elternteile. Das ändert die Aussage oben („Elternteil legt Aufgaben an").
- **Sichtbarkeit:** Elternteile sehen alle Aufgaben der Familie, Kinder nur ihre eigenen (und seit 2026-12-02 auch die, die sie selbst angelegt haben). Das schränkt das Ziel „für alle sichtbar" für Kinder ein. Tauschen von Aufgaben ist eine spätere Idee (Issue #29), ebenso „Kind weist Aufgabe den Eltern zu, ohne bestimmte Person" (Issue #30).
- **Korrigieren und Zurückziehen** darf nur, wer die Aufgabe angelegt hat, und nur vor der Meldung.
- **Gemeldet = nicht mehr bearbeitbar.** Eine Meldung lässt sich im MVP nicht zurücknehmen.
- ~~Offen: Wer bestätigt eine Aufgabe, die einem Elternteil zugewiesen ist?~~ Entschieden am 2026-12-02, siehe unten.

## Entschieden (2026-12-02)
- **Metrik zählt den Meldezeitpunkt** (Issue #27): Rechtzeitig ist eine Aufgabe, die bis zur Frist gemeldet und danach (auch später) bestätigt wurde. Bleibt die Bestätigung ganz aus, zählt sie nicht als erledigt. Eine **Erinnerung** an das Elternteil kommt erst nach dem MVP.
- **Aufgaben für ein Elternteil bestätigt das andere Elternteil** (Issue #28). Gibt es kein anderes Elternteil in der Familie, gilt die Aufgabe mit der Meldung als erledigt.
- **Ein Kind sieht die Aufgaben, die es selbst angelegt hat**, auch wenn sie einem Elternteil zugewiesen sind. Es darf sie ja auch korrigieren und zurückziehen.
- **Familie vollständig löschen** ist nicht Teil des MVP (Issue #39). Aufgefallen beim Schreiben der Kontext-Karte: Es gab dafür weder Ereignis noch Regel.
