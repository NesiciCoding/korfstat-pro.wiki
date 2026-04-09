# Scouting Report Generator — Implementation Notes

> **Status: Implemented.** The Smart Scout feature is fully live. This page documents the design decisions and architecture.

---

## Goal

Automatically generate a comprehensive "Scouting Report" PDF that identifies an opponent's patterns, top threats, and tactical weaknesses — entirely on-device, with no external API dependency.

---

## Architecture

All analysis is calculated in two services:

### `scoutingService.ts` — Data Aggregation
Queries the last 5 matches for a given team and produces a `TeamScoutData` object containing:
- Average goals per game.
- Shooting efficiency broken down by zone (Near, Medium, Far, Penalty, Free Throw, Running-In).
- Rebound and foul averages.
- Momentum profile (first-half vs second-half goal split).
- Top players ranked by VAL score: `(Goals × 5) + (Rebounds × 2) − (Misses × 1) − (Turnovers × 3) − (Fouls × 2)`.

### `insightService.ts` — Report Generation
Converts the `TeamScoutData` into a structured 5-section Markdown report using threshold-based classification:

| Section | Logic |
|---------|-------|
| **Executive Summary** | Classifies scoring volume (high/mid/low), efficiency (clinical/average/poor), momentum profile, and foul discipline |
| **Personnel Alert** | Top 3 players with threat level derived from efficiency thresholds (≥30% = highly dangerous, ≥20% = active scorer) |
| **Shot Map Insights** | Zones sorted by efficiency; danger flags at ≥25%, advice for the weakest opponent zone |
| **Defensive Gaps** | Flags: high foul rate (>5/game), low rebound rate (<3/game), first-half slow start, second-half drop-off |
| **Tactical Verdict** | 3–4 actionable bullets drawn from the above findings |

---

## Export

The generated Markdown is exportable as a professional PDF via `reportGenerator.ts` using `jspdf`.

---

## Comparison: Original Concept vs Implemented

| Aspect | Original Concept | Implemented |
|--------|-----------------|-------------|
| **Generation method** | Google Gemini LLM prompt | Rule-based thresholds + templates |
| **Speed** | 2–5 seconds (API round-trip) | Instant (in-process) |
| **API key required** | Yes | No |
| **Report sections** | 5 (same structure) | 5 |
| **PDF export** | Planned | Done |
| **Offline support** | No | Yes |
