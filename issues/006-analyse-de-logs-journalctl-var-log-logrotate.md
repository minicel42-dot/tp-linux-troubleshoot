---
id: "ISSUE-006"
title: "Diagnostic ERR_DISK_FLOOD_5cbfd3 et rotation logrotate tp-noisy-5cbf"
module: "M06-logs-rotate"
type: "incident"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-006 – Diagnostic ERR_DISK_FLOOD_5cbfd3 et rotation logrotate tp-noisy-5cbf

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M06 (`M06-logs-rotate`) couvrant `/opt/tp-linux/5cbfd3/m06/diagnosis.txt` et `/etc/logrotate.d/tp-noisy-5cbf`.
- **Symptome observe** : Signature d'incident identifiee : `ERR_DISK_FLOOD_5cbfd3`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /opt/tp-linux/5cbfd3/m06/
cat /opt/tp-linux/5cbfd3/m06/diagnosis.txt
# ERR_DISK_FLOOD_5cbfd3
ls -la /etc/logrotate.d/*5cbf*
# /etc/logrotate.d/tp-noisy-5cbf
```

## 3. Cause racine identifiee (Root Cause Analysis)

Une emission excessive de journaux associee a `ERR_DISK_FLOOD_5cbfd3` necessitait la consignation du diagnostic dans `diagnosis.txt` et une regle `logrotate` dediee dans `/etc/logrotate.d/tp-noisy-5cbf`.

## 4. Solution appliquee & Justification

- Consignation de `ERR_DISK_FLOOD_5cbfd3` dans `/opt/tp-linux/5cbfd3/m06/diagnosis.txt` (`22` octets).
- Configuration de la rotation dans `/etc/logrotate.d/tp-noisy-5cbf` [@ubuntu_logrotate].
- **Justification technique** : `logrotate` limite la taille et la retention des journaux pour eviter la saturation disque tout en conservant les rotations recentes.

## 5. Verification & Tests de non-recurrence

```bash
cat /opt/tp-linux/5cbfd3/m06/diagnosis.txt
# ERR_DISK_FLOOD_5cbfd3
./tp-cli check
# [PASS] M06 (3.0 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : Consolidation du ticket 006 a partir des artefacts verifies pour M06.
- **Pistes proposees & validation sur VM** : Controle de `diagnosis.txt`, presence de `/etc/logrotate.d/tp-noisy-5cbf` et validation via `./tp-cli check` (`[PASS] M06 (3.0 pts)`).

### References bibliographiques (`references.bib`)

- Documentation Ubuntu Server sur `logrotate` [@ubuntu_logrotate].
