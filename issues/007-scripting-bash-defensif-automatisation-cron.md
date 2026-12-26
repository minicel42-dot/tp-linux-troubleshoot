---
id: "ISSUE-007"
title: "Script de sauvegarde defensif tp-backup-5cbf.sh et planification cron"
module: "M07-bash-cron"
type: "automation"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-007 – Script de sauvegarde defensif tp-backup-5cbf.sh et planification cron

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M07 (`M07-bash-cron`) demandant un script de sauvegarde dans `/opt/tp-linux/5cbfd3/m07/` et sa planification dans `/etc/cron.d/tp-backup-5cbf`.
- **Symptome observe** : Archivage de `source_data/` (`config.ini` et `state.dat`) dans `backups/`, journalisation dans `backup.log` et droits conformes pour `cron`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /opt/tp-linux/5cbfd3/m07/ /opt/tp-linux/5cbfd3/m07/backups/ /etc/cron.d/tp-backup-5cbf
cat /opt/tp-linux/5cbfd3/m07/backup.log
tar -tzf /opt/tp-linux/5cbfd3/m07/backups/backup-5cbf-*.tar.gz
```

## 3. Cause racine identifiee (Root Cause Analysis)

Sans script executable (`0755`), archive `tar.gz` horodatee valide, trace dans `backup.log` et table `/etc/cron.d/tp-backup-5cbf` en droits `0644`, la sauvegarde automatisee ne peut pas s'executer de maniere fiable.

## 4. Solution appliquee & Justification

- Deploiement de `/opt/tp-linux/5cbfd3/m07/tp-backup-5cbf.sh` (`-rwxr-xr-x root:root`, `736` octets) [@gnu_bash] et de `/etc/cron.d/tp-backup-5cbf` (`-rw-r--r-- root:root`, `184` octets) [@man_cron].
- Test manuel : creation de `/opt/tp-linux/5cbfd3/m07/backups/backup-5cbf-20261218-140555.tar.gz` (`222` octets).
- **Justification technique** : `0644` assure la prise en compte par `cron`, et `0755` autorise l'execution directe du script avec journalisation.

## 5. Verification & Tests de non-recurrence

```text
[2026-12-18 14:05:55] OK: archive creee /opt/tp-linux/5cbfd3/m07/backups/backup-5cbf-20261218-140555.tar.gz (222 octets)
source_data/
source_data/config.ini
source_data/state.dat
[PASS] M07 (3.0 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : Validation technique des droits/archive pour M07 et suivi Git.
- **Pistes proposees & validation sur VM** : Verification `0644`/`0755`, lecture de `backup.log`, listing `tar -tzf` et `[PASS] M07 (3.0 pts)`.

### References bibliographiques (`references.bib`)

- Manuel GNU Bash [@gnu_bash] et `crontab(5)` [@man_cron].
