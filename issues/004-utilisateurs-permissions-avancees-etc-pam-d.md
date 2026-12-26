---
id: "ISSUE-004"
title: "Permissions avancees m04, groupe tpaudit_5cbf et controle PAM"
module: "M04-users-pam"
type: "security-pam"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-004 – Permissions avancees m04, groupe tpaudit_5cbf et controle PAM

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M04 (`M04-users-pam`) couvrant `/opt/tp-linux/5cbfd3/m04/` et `/etc/pam.d/tp-gate-5cbfd3`.
- **Symptome observe** : Controle des droits UNIX avances (groupe `tpaudit_5cbf`, `shared_drop`, `bin/helper_tool`, `secrets/vault.key`) et regle PAM `/etc/pam.d/tp-gate-5cbfd3`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /opt/tp-linux/5cbfd3/m04/
ls -l /opt/tp-linux/5cbfd3/m04/bin /opt/tp-linux/5cbfd3/m04/secrets
ls /etc/pam.d/*5cbf*
```

- `bin/helper_tool` : `-rwxr-x--- 1 root root` (`59` octets).
- `secrets/vault.key` : `-rw-r----- 1 root tpaudit_5cbf` (`24` octets).
- `shared_drop` : `drwxrws--T 2 root tpaudit_5cbf` (acces refuse pour `sabot`).
- Regle PAM presente dans `/etc/pam.d/tp-gate-5cbfd3`.

## 3. Cause racine identifiee (Root Cause Analysis)

Les permissions dans `/opt/tp-linux/5cbfd3/m04/` et la configuration `/etc/pam.d/tp-gate-5cbfd3` devaient appliquer le principe du moindre privilege pour le groupe `tpaudit_5cbf` et les bits speciaux attendus (SGID et sticky bit).

## 4. Solution appliquee & Justification

- Ajustement des droits UNIX (`drwxrws--T` sur `shared_drop`, `0750 root:root` sur `bin/helper_tool`, `0640 root:tpaudit_5cbf` sur `secrets/vault.key`) [@gnu_coreutils] et conformite de `/etc/pam.d/tp-gate-5cbfd3` [@man_pam].
- **Justification technique** : Limite la lecture de `vault.key` au groupe `tpaudit_5cbf` et protege les fichiers dans `shared_drop` contre les suppressions non autorisees.

## 5. Verification & Tests de non-recurrence

```bash
ls -la /opt/tp-linux/5cbfd3/m04/
./tp-cli check
# [PASS] M04 (4.5 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google) pour la consolidation du ticket (a ajuster si un autre modele ou aucun LLM n'a ete utilise lors de la resolution initiale de M04).
- **Blocage soumis** : Mise en forme du ticket 004 a partir des permissions relevees sur la VM.
- **Pistes proposees & validation sur VM** : Inspection des droits sous `/opt/tp-linux/5cbfd3/m04/` et validation via `./tp-cli check` (`[PASS] M04 (4.5 pts)`).

### References bibliographiques (`references.bib`)

- Configuration PAM `pam(8)` [@man_pam].
- Permissions et bits speciaux UNIX (GNU Coreutils) [@gnu_coreutils].
