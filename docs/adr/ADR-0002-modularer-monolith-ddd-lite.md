# ADR-0002: Modularer Monolith und DDD-Lite

- **Datum:** 2026-12-02 · **Status:** Vorgeschlagen
- **Basiert auf:** `docs/kontext-karte.md`, `docs/glossar.md`, `docs/event-storming.md`, `KURS.md` Modul 6

## Kontext
Die Kontext-Karte hat zwei Bereiche ergeben: **Familie & Zugang** (unterstützend, schlichte Regeln F1, F2) und **Aufgaben** (Kern, zehn Regeln A1 bis A10). Aufgaben hängt von Familie ab, nicht umgekehrt, und erfährt alles über Mitglieder nur über die **Mitgliederauskunft**.

Heute ist das Backend nach **Schichten** geordnet (`domain/`, `application/`, `infrastructure/`, `web/`). Darin liegt bisher nur der Health-Check. Weitere Kräfte:

- Der Agent schreibt den Code, der Nutzer prüft ihn. Jede Struktur muss sich **automatisch prüfen** lassen (ArchUnit, Coding-Regeln R3, R4, R6), sonst verwässert sie unbemerkt.
- Die Aufmerksamkeit des Nutzers ist der Engpass. Jedes Muster kostet Lesezeit im Review und muss sich durch eine Regel rechtfertigen (`KURS.md`, Modul 6).
- Ein Mac, ein Docker-Image, eine Datenbank (ADR-0001). Getrennter Betrieb mehrerer Dienste wäre reiner Mehraufwand.

## Optionen

### Schnitt des Backends
1. **Schichten zuerst (heute):** `domain/`, `application/` … mit allen Bereichen darin. *Vorteil:* bekannt, schon da. *Nachteil:* Die Grenze zwischen Familie und Aufgaben ist im Code unsichtbar. Nichts hindert Aufgaben daran, direkt `Mitglied` zu benutzen.
2. **Modularer Monolith (Bereich zuerst, darin Schichten):** `familie/…`, `aufgaben/…`, jeweils mit `domain/`, `application/`, `infrastructure/`, `web/`. *Vorteil:* Die Kontext-Karte steht im Ordnerbaum, die Grenze ist per ArchUnit prüfbar. Ein Prozess, ein Image, eine Datenbank. *Nachteil:* etwas mehr Ordner, und der Health-Check zieht um.
3. **Microservices (ein Dienst pro Bereich):** *Vorteil:* harte Grenzen. *Nachteil:* zwei Deployments, Netzwerkaufrufe, verteilte Fehler. Für eine Familien-App auf einem Mac weit überdimensioniert.
4. **Vertical Slices (ein Ordner pro Funktion, z. B. `aufgabe-melden/`):** *Vorteil:* wenig Struktur, schnell. *Nachteil:* Regeln wie A4 oder A7 gelten für mehrere Funktionen und würden verstreut oder doppelt geschrieben.

### Umfang der DDD-Muster
1. **Volles DDD:** Aggregat, Value Object, Repository-Interface und Domain Events überall. *Nachteil:* viel Code ohne schützende Regel, besonders in Familie & Zugang.
2. **DDD-Lite:** Glossar, Bereiche und Kontext-Karte immer. Aggregat und Value Object **nur, wo es echte Regeln gibt**. *Vorteil:* Muster nur dort, wo sie etwas schützen.
3. **Kein DDD (Transaction Script):** Logik in Services. *Nachteil:* Die Regeln A1 bis A10 landen in Controllern und Services und sind schwer zu testen (verletzt R4).

### Prüfung der Grenzen
1. **ArchUnit:** Architekturregeln als normale Tests, laufen in `./gradlew test` und damit im Stop-Hook und in der CI. Ist für R3 und R6 ohnehin geplant.
2. **Spring Modulith:** erkennt Module automatisch und prüft sie. *Nachteil:* eine weitere Abhängigkeit mit eigenen Konventionen, die der Nutzer lernen müsste. Bietet mehr, als wir brauchen.

## Entscheidung
Wir wählen den **modularen Monolithen (Schnitt 2)** mit **DDD-Lite (Umfang 2)** und prüfen die Grenzen mit **ArchUnit (Prüfung 1)**, weil so die Kontext-Karte im Code sichtbar und automatisch überwacht wird, ohne einen zweiten Dienst zu betreiben.

**Paketstruktur** (unter `de.familiendashboard`):

```
familie/                  Bereich Familie & Zugang
  api/                    Mitgliederauskunft, MitgliedId, FamilieId, Rolle: das Einzige, was andere Bereiche benutzen dürfen
  domain/  application/  infrastructure/  web/
aufgaben/                 Bereich Aufgaben (Kern)
  domain/  application/  infrastructure/  web/
betrieb/                  Technisches ohne Fachbezug (Health-Check, Umgebung)
```

**Wo welche Muster gelten:**

| Bereich | Muster | Grund |
|---|---|---|
| `aufgaben/domain` | **Aggregat** `Aufgabe` mit `anlegen()`, `korrigieren()`, `zurueckziehen()`, `melden()`, `bestaetigen()`. Value Object `Frist`. Zustände als `Status` | schützt A1 bis A10. Jede Regel ist ein Unit-Test ohne Datenbank |
| `familie/domain` | schlichte Klassen `Familie`, `Mitglied`, `Einladung` mit einfachen Prüfungen | nur F1 und F2, kein Aggregat nötig |
| überall | **kein** Domain Event als Code, **kein** CQRS, **kein** Repository-Interface pro Tabelle | keine Regel, die es schützen würde |

**Regeln, die ArchUnit prüft:**
- **G1:** `*.domain` importiert nichts aus Spring, JPA, `infrastructure`, `web` (= R3, pro Bereich).
- **G2:** `aufgaben` benutzt aus `familie` **nur** `familie.api`.
- **G3:** `familie` benutzt nichts aus `aufgaben` (Einbahnstraße der Kontext-Karte).
- **G4:** `betrieb` benutzt keinen Fachbereich, und kein Fachbereich benutzt `betrieb`.

## Konsequenzen
- **Leichter:** Die Kontext-Karte und der Code sehen gleich aus. Ein Verstoß gegen die Grenze macht einen Test rot und stoppt den Agenten über den Stop-Hook, nicht erst im Review. Die Regeln der Aufgabe lassen sich ohne Datenbank und ohne Spring testen.
- **Schwerer:** Der Health-Check zieht von `web/`, `application/`, `infrastructure/` nach `betrieb/` um (eigener `chore/`-PR vor dem ersten Fachcode). Für Familie & Zugang muss die Mitgliederauskunft gepflegt werden, statt `Mitglied` direkt zu benutzen.
- **Zu beobachten:** Bekommt Familie & Zugang echte Regeln (z. B. Familie löschen, Issue #39), prüfen wir, ob dort ein Aggregat nötig wird. Braucht Aufgaben eine fünfte Frage an die Mitgliederauskunft, gehört dazu eine neue Regel in `docs/event-storming.md`.
- **Coding-Regeln:** R3 und R4 werden um G2 bis G4 ergänzt, sobald die ArchUnit-Tests existieren (Modul 7).
