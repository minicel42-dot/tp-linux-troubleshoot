# Tableau de Bord — TP Administration Systeme Linux

**Date limite de rendu** : `dimanche 3 janvier 2027 a 23h59 (Europe/Paris)` (horodatage Git faisant foi).

## Equipe (1 a 3 membres maximum)

| NOM | Prenom | GitHub |
| :--- | :--- | :--- |
| CELIAN | celian | `@minicel42-dot` |

- **Identifiant deterministe (graine)** : `5cbfd3`
- **Port Web attribue (M05)** : `8643`

## Issue Tracker (`issues/`)

<!-- >>> issues-index >>> -->
| ID | Titre | Module | Type | Severite | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ISSUE-001 | [Liens symboliques casses et nettoyage de staging dans m01](issues/001-commandes-de-base-arborescence-liens-symboliques.md) | `M01-fs-links` | `incident` | `high` | `resolved` |
| ISSUE-002 | [Pipeline d'analyse de raw_events.log et generation de summary.env](issues/002-ligne-de-commande-avancee-pipes-variables-nested.md) | `M02-pipes-vars` | `automation` | `high` | `resolved` |
| ISSUE-003 | [Arret du processus runaway_5cbfd3.sh et trace postmortem.txt](issues/003-gestion-des-processus-fuites-cpu-zombies.md) | `M03-processes` | `performance` | `high` | `resolved` |
| ISSUE-004 | [Permissions avancees m04, groupe tpaudit_5cbf et controle PAM](issues/004-utilisateurs-permissions-avancees-etc-pam-d.md) | `M04-users-pam` | `security-pam` | `high` | `resolved` |
| ISSUE-005 | [Configuration et activation du virtualhost Nginx tp-5cbfd3 (port 8643)](issues/005-construction-service-web-nginx-virtualhost.md) | `M05-web-nginx` | `build-deployment` | `high` | `resolved` |
| ISSUE-006 | [Diagnostic ERR_DISK_FLOOD_5cbfd3 et rotation logrotate tp-noisy-5cbf](issues/006-analyse-de-logs-journalctl-var-log-logrotate.md) | `M06-logs-rotate` | `incident` | `high` | `resolved` |
| ISSUE-007 | [Script de sauvegarde defensif tp-backup-5cbf.sh et planification cron](issues/007-scripting-bash-defensif-automatisation-cron.md) | `M07-bash-cron` | `automation` | `high` | `resolved` |
| ISSUE-008 | [Reparation de l'unite systemd critique tp-worker-5cbf.service](issues/008-systemd-severe-unite-critique-defaillante.md) | `M08-systemd` | `incident` | `high` | `resolved` |
| ISSUE-009 | [Restauration de l'environnement Wayland et du bridge PipeWire utilisateur](issues/009-session-graphique-audio-wayland-pipewire.md) | `M09-wayland-pipewire` | `incident` | `high` | `resolved` |
<!-- <<< issues-index <<< -->

## Bilan reflexif de l'equipe

<!-- >>> bilan-equipe >>> -->
(A completer par l'equipe avant le rendu final : ce qui a bien fonctionne, les plus gros blocages rencontres, et ce que vous retenez de la demarche de diagnostic.)
<!-- <<< bilan-equipe <<< -->
