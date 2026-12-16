# Lastenheft Umbra (Rollos)

> Stand 16.12.2026 · Status: **Entwurf in Arbeit**. Die offenen Punkte (Abschnitt 6) werden einzeln mit Benni geklärt; danach folgt das Review mit ChatGPT wie bei Luma und Somnus.

## 1. Einordnung
- Umbra ist ein **Kaleido-Plugin** (Grundsatz Benni: alle ehemaligen Einhörner werden Plugins). Es ersetzt die geplante HA-Integration `blind_engine` (Blinzel) und den Vorgänger `blind-control` (v0.7.5). Beide werden Altbestand und bleiben bis zur Ablösung als Rückfall bestehen.
- Umbra **besitzt** das Wohnzimmerrollo (ein Besitzer je Gerät, Kaleido). Es berechnet **keine Wahrheiten**: Schlafzustand, Ort, Tagesphase, Helligkeit, Medien und Fenster liest es aus Prisma (G1/G2).
- **Somnus führt Regie** bei Einschlaf- und Weckabläufen ([Somnus-Lastenheft §8](https://github.com/levtos/somnus/blob/main/docs/lastenheft-somnus.md)). Rollo runter beim Schlaf und hoch beim Wecken kommen als Anforderung von Somnus über Prisma. Umbra führt sie unter Einhaltung seiner Schutzregeln aus. Solange Somnus keine Anforderung liefert, reagiert Umbra selbst auf den Schlafzustand aus Prisma (Rückfall, gleiche Wirkung).
- **Kein Schattenmodus** (Kaleido V1). Der Schalter „Nur berechnen“ aus blind_engine#1 entfällt. Live-Test wie bei Luma: Altbestand deaktivieren, Umbra aktivieren, bei Fehlschlag zurück.
- Hardware: Das Rollo ist ein Tageslichtrollo vor beiden Wohnzimmerfenstern. Ein **IKEA-Wandschalter** im Wohnzimmer ist montiert und dient zur manuellen Steuerung. Der Rollomotor ist derzeit nicht angeschlossen; Benni stellt vorerst von Hand ein.

## 2. Regeln (Grundlage: Policy v1 vom 02.11.2026, angepasst)
Von oben nach unten, die erste zutreffende Regel gewinnt:
1. **Manueller Eingriff** (Wandschalter oder jede fremde Positionsänderung) hält die Position (Override). Ende bei Kontextwechsel (der Zustand der Regeln 3–7 wechselt).
2. **Fenstersicherheit** (Opening-Safety, aus blind-control übernommen): Gefahren wird nur, wenn kein Fenster der Zone Wohnzimmerfenster offen und der Zustand nicht unklar ist. Gekippt ist erlaubt. Fehlt ein Eingang oder ist er unbekannt, wird keine neue Bewegung freigegeben.
3. **Wecken** (`waking`, bzw. Weckschritt von Somnus): hoch und oben bleiben bis `awake`.
4. **Schlaf oder abwesend:** runter, unabhängig von der Helligkeit. Schlaf heißt nur **echtes `sleep`, nicht `pre_sleep`** (Benni 16.12.2026, Abschnitt 5). Abwesend heißt Ort `away` **oder `parents`** (Benni 02.11.2026).
5. **Abends dunkel:** draußen dunkel und Tagesphase Abend oder Nacht: runter. Morgens greift die Regel nicht. (Tagesphasen-Namen nach M9.2 abzugleichen.)
6. **Medien aktiv** (Fernseher an oder PC aktiv): runter. Ohne aktives Medium fährt das Rollo nie allein wegen Helligkeit runter. Nachlauf nach Medienende: einstellbar, Standard 5 min.
7. **Sonst** oben.

Schwellen „draußen hell/dunkel“ sind Prisma-Parameter. Positionen, Nachlauf und Cooldown sind Umbra-Einstellungen in der Oberfläche (G3). Override, Cooldown, Apply und Opening-Safety werden aus `blind-control@52842db` übernommen (mit Tests).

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
| 16.12.2026 | Rollo runter erst bei echtem `sleep`, nicht bei `pre_sleep`. Grund: Fährt das Rollo runter, kommt Benni nicht mehr an die Fenster. Bleibt `pre_sleep` 45 min ohne Lebenszeichen, wird daraus `sleep`, dann fährt es runter. Klärt den Widerspruch P4-60 (30.09.) vs. blind_engine#1 Regel 4 (02.11.) zugunsten von P4-60. **Wirkung im Alltag:** Nachts ist das Rollo durch Regel 5 (abends dunkel) ohnehin unten; die Unterscheidung greift praktisch nur bei Pre-Sleep am Tag (z. B. Vor-Schlaf-Knopf am Nachmittag). Fensterzugang nachts: Wandschalter (Override, Regel 1); ein offenes Fenster verhindert das Runterfahren (Regel 2). |
| 16.12.2026 | Nach dem Aufwachen (`sleep` → `awake`) gilt keine Sleep-Position mehr; es greifen wieder die normalen Regeln 5–7 (P4-64 R-5). |

## 6. Offene Punkte (werden einzeln geklärt)
- Hitze- und Kälteschutz: im Tageslichtrollo bisher nicht enthalten, Hitzeschutz laut 09.12. „vorgesehen“. Abgrenzung zu Calora (Klima).
- Blendung am TV über Raumhelligkeit: vertagt, bis Messdaten vorliegen.
- Zusammenspiel mit Luma: Fährt das Rollo herunter, wird der Raum dunkler. Das darf Lumas Lichtlogik nicht ungewollt auslösen.
- Tagesphasen-Abgleich auf M9.2 (Regel 5).
- Zeitpunkt: Umbra braucht den wieder angeschlossenen Motor für den Live-Test.
