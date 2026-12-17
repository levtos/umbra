# Lastenheft Umbra (Rollos)

> Stand 17.12.2026 · Status: **Review abgeschlossen** ([umbra#1](https://github.com/levtos/umbra/issues/1)), keine offenen Fragen.
> Kennzeichnung: **(B)** = von Benni entschieden · **(A)** = abgeleitet aus einer genannten Entscheidung Bennis · ohne Kennzeichnung = technische Festlegung der KIs.

## 1. Einordnung
- Umbra ist ein **Kaleido-Plugin** (B, Grundsatz: alle ehemaligen Einhörner werden Plugins). Es ersetzt die geplante HA-Integration `blind_engine` (Blinzel) und den Vorgänger `blind-control` (v0.7.5). Beide bleiben bis zur Ablösung als Rückfall bestehen.
- Umbra **besitzt** das Wohnzimmerrollo (ein Besitzer je Gerät). Es berechnet **keine Wahrheiten**; Schlafzustand, Ort, Medien, Fenster und (nur für die Hitzeoption) die Außentemperatur liest es aus Prisma (G1/G2). Tagesphase und Helligkeit braucht Umbra nicht.
- **Somnus führt Regie** bei Einschlaf- und Weckabläufen (B, 16.12., [Somnus-Lastenheft §8](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md)). Wie Umbra damit umgeht, regelt Regel 3.
- **Kein Schattenmodus** (B, Kaleido V1). Live-Test: Altbestand deaktivieren, Umbra aktivieren, bei Fehlschlag zurück (7.2).
- Hardware: Tageslichtrollo (Screen, dunkles Anthrazit, ca. 5 % Lichtdurchlass) vor beiden Wohnzimmerfenstern. **IKEA-Wandschalter** montiert. Rollomotor derzeit nicht angeschlossen.

## 2. Regeln
Umbra hat nur drei eigene Fachregeln: **Medien, Anwesenheit, Hitze** (B, 16.12./17.12.). Dazu kommen Fenstersicherheit, manueller Eingriff und die Ausführung der Somnus-Regie.

**Schritt A – Fenstersicherheit** (B, über allem, auch über dem manuellen Eingriff; P4-64 R-6b, P4-65). Sie ist kein fachlicher Gewinner, sondern gibt Bewegungen frei oder sperrt sie. Zone Wohnzimmerfenster:
- **frisch belegt ganz offen** (mindestens ein Fenster): nie nach unten. Liegt das Rollo unter der Schutzposition (Standard 100 %), fährt es **automatisch nur nach oben** bis dorthin, auch gegen Override und Cooldown; eine laufende Abwärtsfahrt wird dadurch ersetzt. Liegt es auf oder über der Schutzposition, erzeugt die Sicherheit nie eine Abwärtsfahrt; eine laufende Abwärtsfahrt wird gestoppt.
- **gekippt oder zu** (vollständige Zone, `any_open=false`, `unclear=false`, `any_held=false`): jede Bewegung frei (B, gekippt 16.12.). `all_closed` ist nicht Pflicht.
- **unklar, held, unvollständig oder fehlend:** keine neue **automatische** Bewegung, in keine Richtung; eine laufende automatische Fahrt wird gestoppt, soweit der Aktor Stop kann. **Manuell nach oben** (Wandschalter über Umbra) bleibt erlaubt, weil eine Aufwärtsfahrt das Fenster nie blockiert; manuell nach unten ist gesperrt.

**Schritt B – Manueller Eingriff** (Wandschalter oder jede nicht von Umbra stammende Positionsänderung; Herkunft nur aus Prisma) hält die Position (Override). Er **endet** (A, P4-64 R-6 und blind_engine#1 R1):
- durch eine Sicherheitsfahrt (Schritt A),
- durch einen echten Ortswechsel (zuhause ↔ `away`/`parents`),
- durch Schlafbeginn (`sleep`) oder `awake` nach Schlaf/Wecken,
- durch Wechsel der gewinnenden Fachregel (Regeln 1–4 unten) samt Zielposition.
Kein Ende durch: zusätzliches Medium bei weiter aktiven Medien, `pre_sleep`, reinen Qualitäts- oder Verbindungsverlust, unentscheidbaren Kontext (dann bleibt der Override bestehen, aber keine neue Fahrt).

**Schritt C – Fachregeln**, von oben nach unten, die erste zutreffende gewinnt:
1. **Schlafen und Wecken** (Regie Somnus):
   - bei echtem `sleep` runter; `pre_sleep` ist neutral (B, 16.12.).
   - **während eines laufenden Somnus-Ablaufs** (Einschlafen oder Wecken) gilt nur, was Somnus anfordert. Ist der Rollo-Schritt noch nicht fällig oder bewusst ausgelassen, **hält Umbra die aktuelle Position** (A, Regie-Beschluss 16.12.: Somnus bestimmt, was wann passiert). Die übrigen Fachregeln greifen dann nicht.
   - Wecken nur, wenn Benni **zuhause** ist (A, wie Luma).
   - Eine Somnus-Anforderung wirkt nur, wenn sie zur **aktuellen Episode und zum aktuellen Schlafzustand** passt (Weckwunsch nur in `waking`, Schlafwunsch nur in `sleep`) und gültig ist; mit `awake` erlischt sie (B, 16.12.: danach normale Regeln).
   - **Rückfall** auf den Schlafzustand aus Prisma (sleep runter, waking hoch bis awake): Umbra hat die Einstellung **„Somnus-Regie verwenden“** (Standard aus, solange Somnus nicht installiert ist). Ist sie aus, reagiert Umbra direkt auf den Schlafzustand. Ist sie an, gilt der Rückfall nur, wenn Prisma den Somnus-Status als `deaktiviert` oder `gestört` meldet; ein fehlender oder unbekannter Status ist **kein** Ausfallbeleg (dann keine neue Fahrt aus Regel 1).
2. **Abwesend** (`away` oder `parents`, B 02.11.): runter.
3. **Hitze** (abschaltbare Option): Außentemperatur ≥ 24 °C (Startwert) → runter. Siehe 2.1.
4. **Medien aktiv:** Fernseher an **oder** PC aktiv; Pause bei eingeschaltetem TV zählt als aktiv. Runter. **Nachlauf** (Standard 5 min, B 02.11.) beginnt erst, wenn das **letzte** Medium belegt endet; wird währenddessen ein Medium aktiv, endet der Nachlauf, beim nächsten vollständigen Ende startet er neu.
5. **Sonst** oben.

Entfallen (B, 16.12.): „abends dunkel → runter“, Kälteschutz, allgemeine Sonnen-/Blendungslogik.

### 2.1 Hitzeoption (Regel 3)
- **Auslöser: Außentemperatur** (`climate.outdoor_temperature`, Prisma) ≥ Schwelle (B, 17.12.2026). Eine Strahlungsbedingung gibt es nicht.
- **Schwelle Startwert 24 °C** (B, 17.12.: „über 24 Grad würde ich schon als sehr warm empfinden“), in der Oberfläche änderbar. Die Option ist abschaltbar (B, 02.11.).
- Gegen Flattern: Austritt erst unter 23 °C (Austrittsschwelle, änderbar) **und** frühestens 30 min nach Eintritt (Mindesthaltedauer, änderbar).

### 2.2 Einstellungen (G3)
Positionen logisch: 0 % = geschlossen, 100 % = offen; die Geräteachse wird genau einmal an der Gerätegrenze umgerechnet. Einstellbar mit Standardwerten: „oben“ 100 %, „unten“ 0 %, Schutzposition 100 % (Validierung oben > unten), Nachlauf 5 min, Cooldown, Positions-Toleranz, Settling/Recovery-Zeit, Bewegungs-Timeout, Hitzeoption an/aus, Eintrittsschwelle 24 °C, Austrittsschwelle 23 °C, Mindesthaltedauer 30 min. Eine Änderung der Nachlaufdauer wirkt auf eine laufende Frist ab Änderungszeitpunkt (neue Frist = belegtes Ende + neue Dauer).

## 3. Sichtbare Begründung und Diagnose
Getrennt angezeigt: fachlicher Gewinner, Sicherheitsfreigabe/-sperre, gewünschtes Ziel, gesendete Aktion, Ist-Position, deutscher Satz (z. B. „Runter: Fernseher an seit 20:14“). Je verwendeter Wahrheit: Wert, Status, Qualität, Seit-Zeit. Dazu: Override aktiv/seit/Endgrund, Restnachlauf, Restcooldown, Blockierungsgrund, Bewegungs-/Recovery-Status, letzte Rückmeldung des Sendewegs, Fehlerkennung (Kaleido G4).

## 4. Quellen
- [blind_engine#1](https://github.com/levtos/blind_engine/issues/1) Policy v1 (02.11.2026), [blind_engine#2](https://github.com/levtos/blind_engine/issues/2) Arbeitsbasis Blinzel, [control#31](https://github.com/levtos/control/issues/31)
- Kaleido: [`docs/lastenheft.md`](https://github.com/levtos/kaleido/blob/main/docs/lastenheft.md), [`docs/entscheidungsakte.md`](https://github.com/levtos/kaleido/blob/main/docs/entscheidungsakte.md), [`docs/plugin-sdk.md`](https://github.com/levtos/kaleido/blob/main/docs/plugin-sdk.md)
- Somnus: [`docs/lastenheft-somnus.md`](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md), Luma: [`docs/lastenheft-luma.md`](https://github.com/levtos/luma/blob/main/docs/lastenheft-luma.md)

## 5. Entscheidungen Bennis
| Datum | Entscheidung |
|---|---|
| 16.12.2026 | Umbra wird Kaleido-Plugin, eigenes Repo `levtos/umbra`. |
| 16.12.2026 | Schlaf-Runterfahren (Regel 1) erst bei echtem `sleep`, nicht bei `pre_sleep`. Grund: Fensterzugang. Klärt P4-60 vs. blind_engine#1 Regel 4 zugunsten von P4-60. |
| 16.12.2026 | Nach `awake` gilt keine Schlaf-/Weckposition mehr; normale Regeln (P4-64 R-5). |
| 16.12.2026 | Vereinfachung: Umbra reagiert nur auf Medien, Anwesenheit und (optional) extreme Hitze/Sonne. „Abends dunkel“ entfällt, kein Kälteschutz. Hitzeschutz entscheidet Umbra selbst (nicht Calora). |
| 16.12.2026 | Fenster gekippt: Rollo darf runterfahren; ganz offen: nicht. |
| 01.10.2026 | Fenstersicherheit steht über dem manuellen Eingriff (P4-64 R-6b); manuelle Ausnahme endet durch Safety, echten Ortswechsel, Schlaf (P4-64 R-6). |
| 02.11.2026 | `parents` wie `away`; Nachlauf Standard 5 min (blind_engine#1). |
| 17.12.2026 | Hitzeschutz löst über die Außentemperatur aus, Startwert 24 °C (änderbar). |

## 6. Zusammenspiel mit anderen Plugins
- **Luma:** Ein heruntergefahrenes Rollo macht den Raum dunkler; das ist ein gewollter, echter Zustand. Die Helligkeitsbewertung liegt in Prisma (Tageslichtanteil = Messwert minus Lampenbeitrag, mit Rückfallkette gemäß Luma §5.2/E2). Keine Rollostellung in dieser Rechnung, keine Kopplungsregel; ein Rollostand dient Luma höchstens als Erklärung und nur als Prisma-Istwert. Umbra liest keine Lichtzustände.
- **Somnus:** Regel 1.
- **Calora:** kein Bezug.

## 7. Technische Festlegungen
Verbindlich; Begründungen in [umbra#1](https://github.com/levtos/umbra/issues/1).

### 7.0 Qualität je Eingang
| Eingang | verwertbar | held | stale / unknown / unresolved / fehlt | Wirkung bei ODER |
|---|---|---|---|---|
| Fensterzone | `valid` | nie | keine neue automatische Bewegung (Schritt A) | – |
| Schlafzustand | `valid` | nur wo Prisma es für Schlaf ausdrücklich erlaubt | Regel 1 unentscheidbar → keine neue Fahrt | – |
| Somnus-Status/-Anforderung | `valid` | nein | kein Wunsch, kein Ausfallbeleg | – |
| Ort | `valid` | nein | Regel 2 unentscheidbar → keine neue Fahrt | – |
| TV an, PC aktiv | `valid` | nein | unbekannt | **aktiv**, wenn eines belegt aktiv; **Ende** nur, wenn beide belegt inaktiv |
| Außentemperatur | `valid` | nein | Regel 3 unbekannt (bei Option aus: ignoriert) | – |

Grundsätze: Unbekannt wird nie still zu „aus“. Ein sicher belegter höherer Gewinner reicht, auch wenn tiefere Regeln unbrauchbar sind; ist eine höhere Regel unentscheidbar, gibt es keine neue Fahrt. Unentscheidbarer Kontext löst keinen Override auf. Ausfall und Recovery erzeugen keine Medienende-Flanke. Die Nachlauffrist wird aus dem letzten **belegten** gemeinsamen Ende rekonstruiert und gespeichert; ein beim Wiederanlauf neu erscheinender Seit-Zeitpunkt ersetzt sie nicht. Ohne Beleg bleibt Regel 4 aktiv (runter), bis ein belegtes Ende vorliegt. Fällt eine Wahrheit weg, wird ein noch nicht gesendeter Wunsch widerrufen.

### 7.0.1 Override, Herkunft, Ausführung
- Herkunft nur aus Prisma (`origin`, `producer_id`). Herkunft `unknown` sperrt neue automatische Fahrten; Ausnahme: die Sicherheitsfahrt nach oben (Schritt A). „Fremd“ ist jede nicht von Umbra stammende Änderung, auch fremde Automatik. Ein belegter manueller Eingriff während der eigenen Fahrt erzeugt einen Override. Doppelte Beobachtung startet keinen neuen Override. Eine nachträgliche Herkunftskorrektur darf einen fälschlich erzeugten Override aufheben, nie einen neueren echten.
- Sollzustand an den Kaleido-Sendeweg; kein alter HA-Ausführer. Äquivalent zu Lease/Generation: Was nach der Berechnung, aber vor dem Senden blockiert wird, geht nicht raus; ein blockiertes Ergebnis widerruft eine ausstehende ältere Bewegung.
- Vor der ersten normalen Fahrt nach Start/Reconnect/Neuzuordnung eine ruhende Ist-Baseline. Cooldown ab akzeptiertem Senden, nur das neueste Ziel, `rejected` ≠ `unknown_outcome` (letzteres erst nach aktueller Ist-/Bewegungsevidenz neu entscheiden). Toleranz, Timeout, Recovery mit frischer Ruhe und Fehler-Latch bleiben; Fristen als UTC-Zeitpunkte gespeichert; keine Wiederholung alter Ziele nach Neustart. Ohne angeschlossenen Motor nie „Ziel erreicht“.
- **Sicherheitsfahrt** darf umgehen: Ruhe-Baseline, Cooldown, Override, Herkunftssperre. Sie darf **nicht** umgehen: fehlende Hoheit, fehlende Verbindung zu HA, Aktor nicht verfügbar.
- Übernommene Alt-Tests: `blind-control@52842db` `tests/test_ap3_invariants.py`, `tests/test_apply.py`, `tests/test_ap3_hardening.py` sowie die Override- und Cooldown-Tests, angepasst an Kaleido; entfallene Fachregeln als superseded gekennzeichnet.

### 7.1 Bedarfsliste Prisma (G2)
| Wahrheit | Prisma | Status |
|---|---|---|
| Schlafzustand | `sleep.state_view` (Instanz: `sleep.state`) | vorhanden; seit 14.12. eingefroren → [prisma#290](https://github.com/levtos/prisma/issues/290) |
| Ort | `presence.location` (Instanz: `presence.benni.location`, Werte `home`/`parents`/`away`) | vorhanden, geprüft 17.12. |
| Fensterzone Wohnzimmer | `opening_zone.facts` (`any_open`, `any_tilted`, `unclear`, `any_held`, Vollständigkeit) (Instanz: `opening_zone.living_windows`) | vorhanden, geprüft 17.12. |
| **frische** OPEN-Evidenz je Zone (für die Sicherheitsfahrt; heute zählt `any_open` auch gehaltene Werte) | neu in `opening_zone` | fehlt |
| TV an | `device.power.value` (Boolean), mit `since_at` (Instanz: `device.tv.power`) | vorhanden, geprüft 17.12. |
| PC aktiv | `device.pc_state.value` (kanonisch: Hostzustand + Grace + 20/6-W-Hysterese; **nicht** `device.pc_power`), mit `since_at` (Instanz: `device.pc.power`) | vorhanden; seit 14.12. eingefroren → [prisma#290](https://github.com/levtos/prisma/issues/290) |
| Außentemperatur (nur Hitzeoption) | `climate.outdoor_temperature` (Instanz: `climate.outdoor.temperature`) | vorhanden, geprüft 17.12. |
| Rollo-Ressource (Steuerziel, Ist, Bewegung, Herkunft) | K8 / prisma#277-Muster | fehlt |
| Tasterereignis Wandschalter | wie prisma#281 | fehlt |
| Somnus-Status (`nicht_installiert`, `deaktiviert`, `gestört`, `gesund`, unbekannt) | M1′ | fehlt |
| Somnus-Anforderung (Produzent, Ressource, Episode, Schritt/ID, Aktion, Gültigkeit von/bis, Rücknahme, Abbruch/Ablauf, Restore) | M1′ | fehlt |
| Aktor-Verfügbarkeit/Bereitschaft, Ist-Position, Bewegungszustand | Teil der Rollo-Ressource (K8) | fehlt |

### 7.2 Umstieg und Rückkehr (U26)
Inventar aller tatsächlich aktiven Alt-Schreiber (blind-control, alte Policy, HA-Automationen, Schalter-Kopplung) → deaktivieren → Hoheit auf Umbra → erst nach bestätigter Gerätebereitschaft aktivieren. Bei Fehlschlag in umgekehrter Reihenfolge zurück, dann aus dem aktuellen Ist neu bewerten. Kein paralleler Schreiber, kein Schattenbetrieb. Live/Live Verified gibt Benni frei.
**Live-Gates (Abnahmebedingungen):** Kann der Motor stoppen und die Richtung wechseln? Ist der Wandschalter direkt an den Motor gekoppelt oder läuft er über HA? Kann die Sicherheitsfahrt technisch nicht gewährleistet werden, bleibt das als offene Abnahmebedingung sichtbar.

### 7.3 Abnahme (U27)
Pflicht-Replays mit synthetischen Eingängen und fester Uhrzeit: jede Regel und ihre Vorrangkonflikte; Sleep/Pre-Sleep/Waking/Awake und Abwesenheit; Somnus-Wunsch fällig/nicht fällig/widerrufen; Fenster offen/gekippt/unklar/held, auch während einer Fahrt; Override, Kontextwechsel, Herkunftskorrektur; kombinierte Medien und exakte Nachlaufgrenze; Hitze aus/an; Cooldown, nur neuestes Ziel; Neustart, Resync, HA-Ausfall, fehlende Quittung, Aktorfehler, Neuzuordnung, Hoheitsverlust. Jede Replay-Ausgabe prüft: Sollposition, Regel-ID, gesendete bzw. unterdrückte Aktion mit Grund, Zustand (Override, Nachlauf, Cooldown) und nächste Frist. Zusätzlich: gemischte Fensterzustände (frisch offen + held/unklar), Sicherheitsfahrt über der Schutzposition, Override-Ende durch Safety/Ortswechsel, Somnus-Ablauf mit noch nicht fälligem Rollo-Schritt, gemeinsames Szenario mit Luma (Medien schließen Rollo → echter Lichtabfall → Prisma/Luma reagieren; im Waking ignoriert Luma das Lux-Gate). Live-Nachweis erst mit angeschlossenem Motor.

## 8. Offen (organisatorisch)
- Live-Test erst mit wieder angeschlossenem Rollomotor.
- Tagesphasen werden in Umbra nicht mehr gebraucht (Regel „abends dunkel“ entfallen).
