---
id: "ISSUE-003"
title: "Arret du processus runaway_5cbfd3.sh et trace postmortem.txt"
module: "M03-processes"
type: "performance"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-003 – Arret du processus runaway_5cbfd3.sh et trace postmortem.txt

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M03 (`M03-processes`) dans `/opt/tp-linux/5cbfd3/m03/`.
- **Symptome observe** : Presence de `runaway_5cbfd3.sh` (`157` octets), `runaway.pid` (`6` octets), `runaway.log` (`3654` octets), `worker_keep_5cbfd3.sh` (`68` octets) et `keeper.pid` (`6` octets).

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /opt/tp-linux/5cbfd3/m03/
cat /opt/tp-linux/5cbfd3/m03/postmortem.txt
# PID=13470
# SIGNAL=SIGTERM
```

- Etat final confirme dans `postmortem.txt` (vous pouvez completer avec les sorties initiales `ps`/`top` si vous les avez conservees).

## 3. Cause racine identifiee (Root Cause Analysis)

Le processus lie a `runaway_5cbfd3.sh` (`PID=13470`) devait etre arrete proprement sans interrompre le processus legitime `worker_keep_5cbfd3.sh`.

## 4. Solution appliquee & Justification

- Envoi de `SIGTERM` au PID `13470` (`kill -15 13470` [@man_kill]), maintien de `worker_keep_5cbfd3.sh` (`keeper.pid`) et consignation dans `/opt/tp-linux/5cbfd3/m03/postmortem.txt` :

```text
PID=13470
SIGNAL=SIGTERM
```

- **Justification technique** : `SIGTERM` permet un arret propre et controle du processus cible avant de recourir a `SIGKILL`.

## 5. Verification & Tests de non-recurrence

```bash
cat /opt/tp-linux/5cbfd3/m03/postmortem.txt
./tp-cli check
# [PASS] M03 (3.0 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google) pour la consolidation du ticket (a ajuster si un autre modele ou aucun LLM n'a ete utilise lors de la resolution initiale de M03).
- **Blocage soumis** : Mise en forme documentaire du ticket 003 a partir des preuves relevees sur la VM.
- **Pistes proposees & validation sur VM** : Relevement de `postmortem.txt` (`PID=13470`, `SIGNAL=SIGTERM`) et controle via `./tp-cli check` (`[PASS] M03 (3.0 pts)`).

### References bibliographiques (`references.bib`)

- Envoi de signaux avec `kill(1)` [@man_kill].
