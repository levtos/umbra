# Umsetzungsplan Umbra

> **Stand:** 17.12.2026 · **Status:** Issues angelegt; Start mit U0.1 (Design) · Agent: Claude
> **Grundlage:** [Lastenheft Umbra](lastenheft-umbra.md) (Review [#1](https://github.com/levtos/umbra/issues/1) abgeschlossen), Kaleido-Lastenheft und -Entscheidungsakte, [Arbeitsregeln](https://github.com/levtos/control/blob/main/docs/workflow/working-rules.md).
> Dieser Plan ist **keine** Implementierungs- oder Live-Freigabe.

## 1. Grundsätze
1. **Eine Veröffentlichung am Ende:** Umbra erscheint als Beta mit U3.1. Bis dahin prüfen CI und Replay jede Phase.
2. **G2 vor Fachlogik:** Jede Phase beginnt erst, wenn ihre Prisma-/Kaleido-Voraussetzungen nachweislich vorhanden sind. Fehlt eine, wird sie gemeldet, nicht umgangen.
3. **Codex baut, Claude prüft.** Ein Issue = ein Codex-Auftrag in einer frischen Sitzung.
4. **Großer Auftrag:** ein Design-PR in U0.1, danach jedes Issue als Paket (bauen → CI grün → Claude-Review → mergen, kein Release). Go je Phase erteilt Benni im Issue, auch indirekt.
5. Paket `kaleido_umbra`, Plugin-ID `umbra`, feste `producer_id` `kaleido.umbra`. `blind-control` und `blind_engine` bleiben unverändert bis zur Ablösung.

## 2. Voraussetzungen außerhalb von Umbra (G2)
| Paket | Inhalt | Issues | gebraucht ab |
|---|---|---|---|
| K-A | Kaleido Plugin-Readiness (SDK, Replay, Lifecycle, Konfiguration, Journal) | [kaleido#11–#14](https://github.com/levtos/kaleido/issues/11) | U0 |
| P-1 | Instanzprüfung der vorhandenen Wahrheiten (Claude) | [prisma#289](https://github.com/levtos/prisma/issues/289) | U1.2 |
| P-2 | Rollo-Ressource: Ist, Bewegung, Bereitschaft, Herkunft (K8 generisch) | [prisma#277](https://github.com/levtos/prisma/issues/277) | U1.1 |
| P-3 | frische „ganz offen“-Evidenz | [prisma#288](https://github.com/levtos/prisma/issues/288) | U1.1 |
| P-4 | Tasterereignis Wandschalter | [prisma#281](https://github.com/levtos/prisma/issues/281) | U1.1 |
| K-M | Rückkanal M1′ (Somnus-Status und -Anforderungen) | [kaleido#24](https://github.com/levtos/kaleido/issues/24) | U4 |

Sammelstand: [prisma#289](https://github.com/levtos/prisma/issues/289). P-2 und P-4 teilt Umbra mit Luma.

## 3. Phasen und Issues
| Issue | Inhalt | Lastenheft | Fertig, wenn … |
|---|---|---|---|
| [U0.1](https://github.com/levtos/umbra/issues/2) | Design-PR: Aufbau, Fachzustand, Datenmodell, Teststrategie | §1, §2, §7 | Benni gibt Go |
| [U0.2](https://github.com/levtos/umbra/issues/3) | Gerüst, Konfiguration, Qualitätsmatrix, Replay-Rahmen | §2.2, §7.0 | Plugin lädt, Replay läuft |
| [U1.1](https://github.com/levtos/umbra/issues/4) | Fenstersicherheit und manueller Eingriff | §2 A/B, §7.0.1 | Replay Sicherheit/Override |
| [U1.2](https://github.com/levtos/umbra/issues/5) | Fachregeln: Schlaf/Wecken (ohne Somnus), Abwesend, Hitze, Medien | §2 C, §2.1 | Replay aller Regeln |
| [U2.1](https://github.com/levtos/umbra/issues/6) | Ausführung, Baseline, Cooldown, Recovery, Neustart | §7.0.1 | Replay Ausfälle |
| [U2.2](https://github.com/levtos/umbra/issues/7) | Begründung und Diagnose | §3 | Warum-Ansicht vollständig |
| [U3.1](https://github.com/levtos/umbra/issues/8) | Abnahme, Umstieg, Beta | §7.2, §7.3 | Beta veröffentlicht |
| [U4.1](https://github.com/levtos/umbra/issues/9) | Somnus-Regie über M1′ | §2 Regel 1 | Replay Somnus-Fälle |

**Reihenfolge:** K-A → U0.1 → U0.2 · P-2/P-3/P-4 → U1.1 · P-1 → U1.2 → U2.1 → U2.2 → U3.1 (Live-Test erst mit angeschlossenem Motor) · K-M und Somnus → U4.1.
