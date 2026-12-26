---
id: "ISSUE-001"
title: "Liens symboliques casses et nettoyage de staging dans m01"
module: "M01-fs-links"
type: "incident"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-001 – Liens symboliques casses et nettoyage de staging dans m01

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Le bilan global `./tp-cli check` affichait `[FAIL] M01 (1.5 pts)` (score bloque a `25.5 / 30.0 pts`).
- **Symptome observe** : Dans `/opt/tp-linux/5cbfd3/m01/`, les deux liens symboliques etaient casses (`current -> releases/v99-missing` et `etc_link -> /nonexistent/legacy/app.conf`), et le dossier `staging/` contenait deux fichiers temporaires orphelins (`orphan_1.tmp` et `orphan_2.tmp`).

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -laR /opt/tp-linux/5cbfd3/m01/
head -n 10 /opt/tp-linux/5cbfd3/m01/releases/*/app.conf /opt/tp-linux/5cbfd3/m01/staging/*
```

- `releases/v1/app.conf` : `VERSION=1.0-deprecated` (23 octets).
- `releases/v2/app.conf` : `VERSION=2.0-5cbfd3` et `MODE=production` (35 octets).
- `staging/keep.conf` : `KEEP=true` et `TEAM=5cbfd3` (a conserver).
- `staging/orphan_1.tmp` (`stale temp 1`, 13 octets) et `staging/orphan_2.tmp` (`stale temp 2`, 13 octets) : fichiers temporaires obsoletes.

## 3. Cause racine identifiee (Root Cause Analysis)

Les liens symboliques `current` et `etc_link` pointaient vers des cibles inexistantes, et les fichiers `*.tmp` n'avaient pas ete nettoyes dans `staging/` apres le deploiement initial du 14 decembre.

## 4. Solution appliquee & Justification

```bash
M01="/opt/tp-linux/5cbfd3/m01"
sudo ln -sfn releases/v2 "$M01/current"
sudo ln -sfn releases/v2/app.conf "$M01/etc_link"
sudo rm -f "$M01/staging/"*.tmp
```

- **Justification technique** : `ln -sfn` remplace proprement les liens casses par des cibles relatives valides (`releases/v2` et `releases/v2/app.conf`) [@man_ln], et `rm -f` cible uniquement le motif `*.tmp` afin de preserver `keep.conf`.

## 5. Verification & Tests de non-recurrence

```bash
./tp-cli check
# [PASS] M01 (1.5 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : `./tp-cli check` affichait `[FAIL] M01 (1.5 pts)` apres validation de M03 a M09.
- **Pistes proposees & validation sur VM** : Inspection en lecture seule de `releases/v1`, `releases/v2` et `staging/`, puis application de `ln -sfn` et `rm -f` validee par `[PASS] M01 (1.5 pts)`.

### References bibliographiques (`references.bib`)

- Manuel de creation de liens symboliques `ln(1)` [@man_ln].
