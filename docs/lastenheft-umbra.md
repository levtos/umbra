# Lastenheft Umbra (Rollos)

> Stand 17.12.2026 · Status: Review Runde 1 beantwortet ([umbra#1](https://github.com/levtos/umbra/issues/1)).

## 1. Einordnung
- Umbra ist ein **Kaleido-Plugin** (Grundsatz Benni: alle ehemaligen Einhörner werden Plugins). Es ersetzt die geplante HA-Integration `blind_engine` (Blinzel) und den Vorgänger `blind-control` (v0.7.5). Beide werden Altbestand und bleiben bis zur Ablösung als Rückfall bestehen.
- Umbra **besitzt** das Wohnzimmerrollo (ein Besitzer je Gerät, Kaleido). Es berechnet **keine Wahrheiten**: Schlafzustand, Ort, Tagesphase, Helligkeit, Medien und Fenster liest es aus Prisma (G1/G2).
- **Somnus führt Regie** bei Einschlaf- und Weckabläufen ([Somnus-Lastenheft §8](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md)). Rollo runter beim Schlaf und hoch beim Wecken kommen als Anforderung von Somnus über Prisma. Umbra führt sie unter Einhaltung seiner Schutzregeln aus. Solange Somnus keine Anforderung liefert, reagiert Umbra selbst auf den Schlafzustand aus Prisma (Rückfall, gleiche Wirkung).
- **Kein Schattenmodus** (Kaleido V1). Der Schalter „Nur berechnen“ aus blind_engine#1 entfällt. Live-Test wie bei Luma: Altbestand deaktivieren, Umbra aktivieren, bei Fehlschlag zurück.
- Hardware: Das Rollo ist ein Tageslichtrollo vor beiden Wohnzimmerfenstern. Ein **IKEA-Wandschalter** im Wohnzimmer ist montiert und dient zur manuellen Steuerung. Der Rollomotor ist derzeit nicht angeschlossen; Benni stellt vorerst von Hand ein.

## 2. Regeln (vereinfacht, Benni 16.12.2026)
Das Rollo ist ein **Tageslichtrollo** (Screen, dunkles Anthrazit, ca. 5 % Lichtdurchlass, keine reflektierende Schicht). Auch heruntergefahren bleibt das Wohnzimmer bei Sonne hell. Deshalb braucht Umbra nur wenige eigene Regeln: **Medien, Anwesenheit und extreme Hitze/Sonne.** Dazu kommen die unveränderten Schutzregeln und die Ausführung der Somnus-Anforderungen.

Von oben nach unten, die erste zutreffende Regel gewinnt:
1. **Fenstersicherheit** (über allen Regeln, auch über dem manuellen Eingriff; P4-64 R-6b, P4-65). Zone Wohnzimmerfenster:
   - **ganz offen** (sicher belegt): nie nach unten. Liegt das Rollo unter der Schutzposition (Standard 100 %), fährt es nur nach oben bis dorthin, auch gegen Override und Cooldown. Eine laufende Abwärtsfahrt wird durch die Schutzfahrt ersetzt.
   - **gekippt:** jede Bewegung erlaubt (Benni 16.12.2026).
   - **unklar, held oder fehlend:** keine neue Bewegung; eine laufende Fahrt wird gestoppt, soweit der Aktor Stop kann.
2. **Manueller Eingriff** (Wandschalter oder jede nicht von Umbra stammende Positionsänderung, Herkunft aus Prisma) hält die Position (Override) bis zum nächsten Kontextwechsel (Wechsel der gewinnenden Regel 3–7 mit ihrer Zielposition). Fahrten über den Wandschalter unterliegen Regel 1 (nach oben immer, nach unten nicht bei offenem/unklarem Fenster).
3. **Schlafen und Wecken** (Regie Somnus): bei echtem `sleep` runter; `pre_sleep` ist neutral. Beim Wecken hoch und oben bis `awake`, **nur wenn Benni zuhause ist**. Eine Somnus-Anforderung gilt nur in ihrer Episode und erlischt mit `awake`. Rückfall auf den Schlafzustand aus Prisma nur, wenn Somnus fehlt, deaktiviert ist oder sein Anforderungskanal gestört ist.
4. **Abwesend** (Ort `away` oder `parents`): runter.
5. **Extreme Hitze oder Sonne** (Option, Standard aus): Außentemperatur ≥ Schwelle **oder** Strahlung ≥ Schwelle, einzeln zuschaltbar, mit Ein-/Austrittsschwelle und Mindesthaltedauer. Werte stellt Benni im Sommer ein.
6. **Medien aktiv** (TV an oder PC aktiv; Pause bei eingeschaltetem TV zählt als aktiv): runter. Nachlauf beginnt erst, wenn das letzte Medium endet (Standard 5 min, absolute UTC-Frist); wird währenddessen ein Medium aktiv, endet der Nachlauf.
7. **Sonst** oben.

Entfallen gegenüber Policy v1: „abends dunkel → runter“ (beim Tageslichtrollo ohne Nutzen und hinderlich für den Fensterzugang). Kein Kälteschutz.

Positionen, Nachlauf, Cooldown und die Hitze-Option sind Umbra-Einstellungen in der Oberfläche (G3). Übernommen aus `blind-control@52842db` werden die **Schutzinvarianten und Tests** von Override, Cooldown, Apply und Opening-Safety, nicht der alte HA-Ausführer. Positionen logisch: 0 % = geschlossen, 100 % = offen; „oben“ Standard 100 %, „unten“ Standard 0 %, Schutzposition Standard 100 %; oben > unten.

## 3. Sichtbare Begründung
Zielposition, gewinnende Regel als deutscher Satz (z. B. „Runter: Fernseher an seit 20:14“), verwendete Wahrheiten mit Wert und Zustand, Override aktiv/seit. Fehler werden protokolliert (Kaleido G4).

## 4. Quellen
- [blind_engine#1](https://github.com/levtos/blind_engine/issues/1) Policy v1 (02.11.2026), [blind_engine#2](https://github.com/levtos/blind_engine/issues/2) Arbeitsbasis Blinzel, [control#31](https://github.com/levtos/control/issues/31)
- Kaleido: [`docs/lastenheft.md`](https://github.com/levtos/kaleido/blob/main/docs/lastenheft.md), [`docs/entscheidungsakte.md`](https://github.com/levtos/kaleido/blob/main/docs/entscheidungsakte.md)
- Somnus: [`docs/lastenheft-somnus.md`](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md), Luma: [`docs/lastenheft-luma.md`](https://github.com/levtos/luma/blob/main/docs/lastenheft-luma.md)

## 5. Entscheidungen
| Datum | Entscheidung |
|---|---|
| 16.12.2026 | Umbra wird Kaleido-Plugin, eigenes Repo `levtos/umbra`. |
| 16.12.2026 | Rollo runter erst bei echtem `sleep`, nicht bei `pre_sleep`. Grund: Fährt das Rollo runter, kommt Benni nicht mehr an die Fenster. Bleibt `pre_sleep` 45 min ohne Lebenszeichen, wird daraus `sleep`, dann fährt es runter. Klärt den Widerspruch P4-60 (30.09.) vs. blind_engine#1 Regel 4 (02.11.) zugunsten von P4-60. Fensterzugang: Wandschalter (Override, Regel 1); ein offenes Fenster verhindert das Runterfahren (Regel 2). |
| 16.12.2026 | Nach dem Aufwachen (`sleep` → `awake`) gilt keine Sleep-Position mehr; es greifen wieder die normalen Regeln (P4-64 R-5). |
| 17.12.2026 | Review Runde 1: Fenstersicherheit steht über dem manuellen Eingriff (bestehende Beschlüsse P4-64 R-6b, P4-65); Wecken nur zuhause; Hitze-Auslöser „Temperatur oder Strahlung“. |
| 16.12.2026 | **Vereinfachung:** Umbra reagiert nur auf Medien, Anwesenheit und (optional) extreme Hitze/Sonne. „Abends dunkel → runter“ entfällt, kein Kälteschutz. Hitzeschutz entscheidet Umbra selbst (nicht Calora), als abschaltbare Option. |

## 6. Zusammenspiel mit anderen Plugins
- **Luma:** Ein heruntergefahrenes Rollo macht den Raum etwas dunkler. Das ist ein gewollter, echter Raumzustand. Lumas Lux-Gate misst die tatsächliche Raumhelligkeit (Wohnzimmer-Sensor, eigener Lampenanteil eingemessen) und reagiert darauf; einen Sonderfall braucht es nicht. Während Medien gilt Lumas Einstellung je Quelle/Titel (z. B. Theater-Mode). Umbra liest keine Lichtzustände und Luma keine Rollozustände.
- **Somnus:** siehe Abschnitt 1 und Regel 3.
- **Calora:** kein Bezug. Hitzeschutz entscheidet Umbra selbst (Regel 5).

## 7. Präzisierungen aus Review #1
Verbindlich; Begründungen in [umbra#1](https://github.com/levtos/umbra/issues/1#issuecomment-7789278722).
- **Qualität (U12, U13):** verwertbar nur `valid` (`held` nie für Fenster). Unbekannt wird nie still zu „aus“. Ein sicher belegter höherer Gewinner reicht; ist ein höherer Eingang unentscheidbar, gibt es keine neue Fahrt. Abgeschaltete Hitzeoption blockiert nichts. Fällt eine Wahrheit weg, wird ein noch nicht gesendeter Wunsch widerrufen. Fenster-Freigabe: `any_open=false`, `unclear=false`, `any_held=false`.
- **Override (U8, U9, U18):** Kontext = gewinnende Regel + Zielposition. Gespeichert mit Kontext, übersteht Neustart/Pause, solange der Kontext nachweislich gleich ist. Qualitätsverlust ist kein Kontextwechsel. Herkunft nur aus Prisma; doppelte Beobachtung startet keinen neuen Override.
- **Ausführung (U17, U19–U21):** Sollzustand an den Kaleido-Sendeweg. Äquivalent zu Lease/Generation: nichts Veraltetes senden. Ruhende Ist-Baseline vor der ersten Fahrt; Cooldown ab akzeptiertem Senden; nur das neueste Ziel; `rejected` ≠ `unknown_outcome`; Toleranz, Timeout, Recovery und Fehler-Latch bleiben. Ohne angeschlossenen Motor nie „Ziel erreicht“ annehmen.
- **Begründung (U25):** fachlicher Gewinner, Sicherheitsfreigabe, gewünschtes Ziel, gesendete Aktion und Ist-Position getrennt anzeigen.
- **Somnus (U6, U7, U23):** M1′ ist Voraussetzung für den integrierten Betrieb. Ein blockierter Schritt gilt nie als ausgeführt.
- **Luma (U24):** kein Rollostand in Lumas Helligkeitsrechnung, keine Kopplungsregel.

### 7.1 Bedarfsliste Prisma (G2)
| Wahrheit | Prisma | Status |
|---|---|---|
| Schlafzustand | `sleep.state_view` | vorhanden |
| Ort | `presence.location` | vorhanden |
| Fensterzone Wohnzimmer | `opening_zone.facts` | vorhanden (Instanz prüfen) |
| TV an | `device.power`/`device.active` | Vorlage vorhanden, Instanz prüfen |
| PC aktiv (20/6 W) | `device.pc_state` | Vorlage vorhanden, Instanz prüfen |
| Außentemperatur, Strahlung (nur Hitzeoption) | `climate.outdoor_temperature`, `climate.expected_radiation` | Vorlage vorhanden, Instanz prüfen |
| Rollo-Ressource (Steuerziel, Ist, Bewegung, Herkunft) | K8 / prisma#277-Muster | fehlt |
| Tasterereignis Wandschalter | wie prisma#281 | fehlt |
| Somnus-Anforderung | M1′ | fehlt |

### 7.2 Umstieg und Rückkehr (U26)
Inventar aller tatsächlich aktiven Alt-Schreiber (blind-control, alte Policy, HA-Automationen, Schalter-Kopplung) → deaktivieren → Hoheit auf Umbra → erst nach bestätigter Gerätebereitschaft aktivieren. Bei Fehlschlag in umgekehrter Reihenfolge zurück, dann aus dem aktuellen Ist neu bewerten. Kein paralleler Schreiber, kein Schattenbetrieb. Live/Live Verified gibt Benni frei.

### 7.3 Abnahme (U27)
Pflicht-Replays mit synthetischen Eingängen und fester Uhrzeit: jede Regel und ihre Vorrangkonflikte; Sleep/Pre-Sleep/Waking/Awake und Abwesenheit; Somnus-Wunsch fällig/nicht fällig/widerrufen; Fenster offen/gekippt/unklar/held, auch während einer Fahrt; Override, Kontextwechsel, Herkunftskorrektur; kombinierte Medien und exakte Nachlaufgrenze; Hitze aus/an; Cooldown, nur neuestes Ziel; Neustart, Resync, HA-Ausfall, fehlende Quittung, Aktorfehler, Neuzuordnung, Hoheitsverlust. Live-Nachweis erst mit angeschlossenem Motor.

## 8. Offen (organisatorisch)
- Live-Test erst mit wieder angeschlossenem Rollomotor.
- Tagesphasen werden in Umbra nicht mehr gebraucht (Regel „abends dunkel“ entfallen).
