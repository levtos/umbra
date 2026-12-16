# Lastenheft Umbra (Rollos)

> Stand 17.12.2026 · Status: **bereit für Review** (Ping-Pong ChatGPT ↔ Claude, wie bei Luma und Somnus).

## 1. Einordnung
- Umbra ist ein **Kaleido-Plugin** (Grundsatz Benni: alle ehemaligen Einhörner werden Plugins). Es ersetzt die geplante HA-Integration `blind_engine` (Blinzel) und den Vorgänger `blind-control` (v0.7.5). Beide werden Altbestand und bleiben bis zur Ablösung als Rückfall bestehen.
- Umbra **besitzt** das Wohnzimmerrollo (ein Besitzer je Gerät, Kaleido). Es berechnet **keine Wahrheiten**: Schlafzustand, Ort, Tagesphase, Helligkeit, Medien und Fenster liest es aus Prisma (G1/G2).
- **Somnus führt Regie** bei Einschlaf- und Weckabläufen ([Somnus-Lastenheft §8](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md)). Rollo runter beim Schlaf und hoch beim Wecken kommen als Anforderung von Somnus über Prisma. Umbra führt sie unter Einhaltung seiner Schutzregeln aus. Solange Somnus keine Anforderung liefert, reagiert Umbra selbst auf den Schlafzustand aus Prisma (Rückfall, gleiche Wirkung).
- **Kein Schattenmodus** (Kaleido V1). Der Schalter „Nur berechnen“ aus blind_engine#1 entfällt. Live-Test wie bei Luma: Altbestand deaktivieren, Umbra aktivieren, bei Fehlschlag zurück.
- Hardware: Das Rollo ist ein Tageslichtrollo vor beiden Wohnzimmerfenstern. Ein **IKEA-Wandschalter** im Wohnzimmer ist montiert und dient zur manuellen Steuerung. Der Rollomotor ist derzeit nicht angeschlossen; Benni stellt vorerst von Hand ein.

## 2. Regeln (vereinfacht, Benni 16.12.2026)
Das Rollo ist ein **Tageslichtrollo** (Screen, dunkles Anthrazit, ca. 5 % Lichtdurchlass, keine reflektierende Schicht). Auch heruntergefahren bleibt das Wohnzimmer bei Sonne hell. Deshalb braucht Umbra nur wenige eigene Regeln: **Medien, Anwesenheit und extreme Hitze/Sonne.** Dazu kommen die unveränderten Schutzregeln und die Ausführung der Somnus-Anforderungen.

Von oben nach unten, die erste zutreffende Regel gewinnt:
1. **Manueller Eingriff** (Wandschalter oder jede fremde Positionsänderung) hält die Position (Override). Ende bei Kontextwechsel (der Zustand der Regeln 3–6 wechselt).
2. **Fenstersicherheit** (Opening-Safety, aus blind-control übernommen): Gefahren wird nur, wenn kein Fenster der Zone Wohnzimmerfenster **offen** (Flügel ganz geöffnet) und der Zustand nicht unklar ist. **Gekippt** ist erlaubt, dann darf das Rollo runterfahren (Benni 16.12.2026, bestätigt ADR 0028 Regel 2). Fehlt ein Eingang oder ist er unbekannt, wird keine neue Bewegung freigegeben.
3. **Schlafen und Wecken** (Regie Somnus): bei echtem `sleep` runter (nicht bei `pre_sleep`), beim Wecken hoch und oben bis `awake`. Kommt keine Anforderung von Somnus, reagiert Umbra mit derselben Wirkung auf den Schlafzustand aus Prisma.
4. **Abwesend** (Ort `away` oder `parents`): runter.
5. **Extreme Hitze oder Sonne:** runter. Abschaltbare Option, Standard aus; Schwellen stellt Benni im Sommer nach echten Messwerten ein. Eingänge (z. B. Außentemperatur, Sonneneinstrahlung) liefert Prisma.
6. **Medien aktiv** (Fernseher an oder PC aktiv): runter. Nachlauf nach Medienende einstellbar, Standard 5 min.
7. **Sonst** oben.

Entfallen gegenüber Policy v1: „abends dunkel → runter“ (beim Tageslichtrollo ohne Nutzen und hinderlich für den Fensterzugang). Kein Kälteschutz.

Positionen, Nachlauf, Cooldown und die Hitze-Option sind Umbra-Einstellungen in der Oberfläche (G3). Override, Cooldown, Apply und Opening-Safety werden aus `blind-control@52842db` übernommen (mit Tests).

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
| 16.12.2026 | **Vereinfachung:** Umbra reagiert nur auf Medien, Anwesenheit und (optional) extreme Hitze/Sonne. „Abends dunkel → runter“ entfällt, kein Kälteschutz. Hitzeschutz entscheidet Umbra selbst (nicht Calora), als abschaltbare Option. |

## 6. Zusammenspiel mit anderen Plugins
- **Luma:** Ein heruntergefahrenes Rollo macht den Raum etwas dunkler. Das ist ein gewollter, echter Raumzustand. Lumas Lux-Gate misst die tatsächliche Raumhelligkeit (Wohnzimmer-Sensor, eigener Lampenanteil eingemessen) und reagiert darauf; einen Sonderfall braucht es nicht. Während Medien gilt Lumas Einstellung je Quelle/Titel (z. B. Theater-Mode). Umbra liest keine Lichtzustände und Luma keine Rollozustände.
- **Somnus:** siehe Abschnitt 1 und Regel 3.
- **Calora:** kein Bezug. Hitzeschutz entscheidet Umbra selbst (Regel 5).

## 7. Offen (organisatorisch)
- Live-Test erst mit wieder angeschlossenem Rollomotor.
- Tagesphasen werden in Umbra nicht mehr gebraucht (Regel „abends dunkel“ entfallen).
