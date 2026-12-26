---
id: "ISSUE-002"
title: "Pipeline d'analyse de raw_events.log et generation de summary.env"
module: "M02-pipes-vars"
type: "automation"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-002 – Pipeline d'analyse de raw_events.log et generation de summary.env

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : `./tp-cli check M02` et le bilan global `./tp-cli check` affichaient `[FAIL] M02 (3.0 pts)`.
- **Symptome observe** : `/opt/tp-linux/5cbfd3/m02/` ne contenait que `raw_events.log` (`2704` octets, `32` lignes), sans `top_errors.txt` ni `summary.env`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
wc -l /opt/tp-linux/5cbfd3/m02/raw_events.log
awk '$2=="LEVEL=ERROR" {print $3, $4}' /opt/tp-linux/5cbfd3/m02/raw_events.log | sort | uniq -c | sort -nr
#       7 HOST=srv-alpha-5c CODE=E503
#       4 HOST=srv-beta-bf CODE=E500
#       3 HOST=srv-gamma-d3 CODE=E404
```

- Sur `32` lignes, `14` sont en `LEVEL=ERROR`, `12` en `LEVEL=INFO` (`CODE=OK`) et `6` en `LEVEL=WARN` (`CODE=W201`) a exclure.

## 3. Cause racine identifiee (Root Cause Analysis)

Les fichiers de synthese `top_errors.txt` et `summary.env` n'avaient pas encore ete produits a partir de `raw_events.log`.

## 4. Solution appliquee & Justification

```bash
M02="/opt/tp-linux/5cbfd3/m02"
TEAM_TAG="5cbfd3"

grep 'LEVEL=ERROR' "$M02/raw_events.log" \
  | sed -n 's/.*HOST=\([^ ]*\).*/\1/p' \
  | sort | uniq -c | sort -nr \
  | sudo tee "$M02/top_errors.txt"

TOTAL_ERRORS="$(grep -c 'LEVEL=ERROR' "$M02/raw_events.log")"
TOP_HOST="$(awk 'NR==1 {print $2}' "$M02/top_errors.txt")"
printf 'TOTAL_ERRORS=%s\nTOP_HOST=%s\nTEAM_TAG=%s\n' \
  "$TOTAL_ERRORS" "$TOP_HOST" "$TEAM_TAG" \
  | sudo tee "$M02/summary.env"
```

- **Justification technique** : Filtrage strict `LEVEL=ERROR` [@gnu_grep], extraction via `sed`, agregation/tri decroissant (`sort`, `uniq -c`, `sort -nr`) [@gnu_coreutils] et substitutions `$(...)` sans editeur interactif (`TOTAL_ERRORS=14`, `TOP_HOST=srv-alpha-5c`, `TEAM_TAG=5cbfd3`).

## 5. Verification & Tests de non-recurrence

```bash
./tp-cli check
# [PASS] M02 (3.0 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : `./tp-cli check M02` affichait `[FAIL] M02 (3.0 pts)` avec seul `raw_events.log` present.
- **Pistes proposees & validation sur VM** : Comptage `awk` en lecture seule pour exclure `INFO` et `WARN`, puis generation non interactive de `top_errors.txt` et `summary.env`, validee par `[PASS] M02 (3.0 pts)`.

### References bibliographiques (`references.bib`)

- Filtrage de lignes avec GNU `grep` [@gnu_grep].
- Tri et comptage avec GNU Coreutils [@gnu_coreutils].
