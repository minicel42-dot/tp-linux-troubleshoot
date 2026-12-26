---
id: "ISSUE-008"
title: "Reparation de l'unite systemd critique tp-worker-5cbf.service"
module: "M08-systemd"
type: "incident"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-008 – Reparation de l'unite systemd critique tp-worker-5cbf.service

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M08 (`M08-systemd`) : `/etc/systemd/system/tp-worker-5cbf.service` inactif et desactive.
- **Symptome observe** : `systemd-analyze verify` signalait `nonexistent-phantom.target not found` et `/opt/tp-linux/wrong-path/worker.sh` introuvable.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /opt/tp-linux/5cbfd3/m08/
cat /etc/systemd/system/tp-worker-5cbf.service /etc/default/tp-worker-5cbf
sudo systemd-analyze verify /etc/systemd/system/tp-worker-5cbf.service
```

- `/opt/tp-linux/5cbfd3/m08/worker.sh` existe (`191` octets, `-rwxr-xr-x 1 root root`).
- `/etc/default/tp-worker-5cbf` contient `TP_TOKEN=valid_5cbfd3`.

## 3. Cause racine identifiee (Root Cause Analysis)

Cinq anomalies coexistaient dans `tp-worker-5cbf.service` : `Requires=/After=nonexistent-phantom.target`, `User=nobody_missing_user`, `EnvironmentFile=/etc/default/wrong-env-file`, `ExecStart=/opt/tp-linux/wrong-path/worker.sh` et `Restart=no`.

## 4. Solution appliquee & Justification

Reecriture avec `After=network.target`, `User=root`, `EnvironmentFile=/etc/default/tp-worker-5cbf`, `ExecStart=/opt/tp-linux/5cbfd3/m08/worker.sh` et `Restart=on-failure`, puis :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tp-worker-5cbf.service
```

- **Justification technique** : Directives conformes a `systemd.service(5)` [@man_systemd_service] permettant d'ecrire `/opt/tp-linux/5cbfd3/m08/status.out` (`26` octets).

## 5. Verification & Tests de non-recurrence

```bash
cat /opt/tp-linux/5cbfd3/m08/status.out
# READY:5cbfd3:valid_5cbfd3
./tp-cli check M08
# [PASS] M08 (4.5 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : Erreurs `systemd-analyze verify` sur `tp-worker-5cbf.service`.
- **Pistes proposees & validation sur VM** : Correction des 5 directives, verification de `status.out` (`READY:5cbfd3:valid_5cbfd3`) et `[PASS] M08 (4.5 pts)`.

### References bibliographiques (`references.bib`)

- Documentation officielle `systemd.service(5)` [@man_systemd_service].
