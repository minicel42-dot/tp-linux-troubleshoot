---
id: "ISSUE-009"
title: "Restauration de l'environnement Wayland et du bridge PipeWire utilisateur"
module: "M09-wayland-pipewire"
type: "incident"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-009 – Restauration de l'environnement Wayland et du bridge PipeWire utilisateur

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M09 (`M09-wayland-pipewire`) : variables Wayland corrompues et unite `tp-pipewire-bridge-5cbfd3.service` masquee.
- **Symptome observe** : `masked` puis, apres `unmask`, `Unit file tp-pipewire-bridge-5cbfd3.service does not exist`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

- Lien `tp-pipewire-bridge-5cbfd3.service -> /dev/null` et fichier renomme `tp-pipewire-bridge-5cbfd3.service.broken` (`252` octets).
- `99-tp-wayland-5cbfd3.conf` contenait `WAYLAND_DISPLAY=wayland-broken-5cbfd3` et `XDG_RUNTIME_DIR=/tmp/invalid-runtime-5cbfd3` (UID reel `1000`, `/run/user/1000`).
- **Impasse rencontree** : Apres renommage du `.broken`, correction du `.conf` et creation de `session_check.txt`, `./tp-cli check M09` echouait encore (`inactive`), revelant dans l'unite `Environment=XDG_RUNTIME_DIR=/tmp/invalid-runtime-5cbfd3` et `Type=oneshot` sans `RemainAfterExit=yes`.

## 3. Cause racine identifiee (Root Cause Analysis)

1. Unite masquee (`/dev/null`) et renommee en `.service.broken`.
2. Variables invalides dans `~/.config/environment.d/99-tp-wayland-5cbfd3.conf`.
3. `XDG_RUNTIME_DIR` invalide et absence de `RemainAfterExit=yes` dans `tp-pipewire-bridge-5cbfd3.service`.

## 4. Solution appliquee & Justification

- Mise a jour de `99-tp-wayland-5cbfd3.conf` (`WAYLAND_DISPLAY=wayland-0`, `XDG_RUNTIME_DIR=/run/user/1000`) [@man_environment_d].
- Renommage du `.broken`, correction de `XDG_RUNTIME_DIR=/run/user/1000`, ajout de `RemainAfterExit=yes` [@man_systemd_service], puis :

```bash
systemctl --user daemon-reload
systemctl --user restart tp-pipewire-bridge-5cbfd3.service
printf 'XDG_RUNTIME_DIR=/run/user/1000\nPIPEWIRE_OK_5cbfd3\n' | sudo tee /opt/tp-linux/5cbfd3/m09/session_check.txt
```

- **Justification technique** : `RemainAfterExit=yes` maintient l'unite `Type=oneshot` a l'etat `active` apres son execution, et `/run/user/1000` correspond au repertoire runtime systemd reel de l'UID `1000`.

## 5. Verification & Tests de non-recurrence

```bash
systemctl --user is-active tp-pipewire-bridge-5cbfd3.service
# active
./tp-cli check M09
# [PASS] M09 (4.5 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : Unite introuvable apres `unmask`, puis `[FAIL] M09 (4.5 pts)` persistant.
- **Pistes proposees & validation sur VM** : Premiere piste limitee au `.conf` insuffisante ; inspection `is-active`/`cat` de l'unite revelant `XDG_RUNTIME_DIR` invalide et l'absence de `RemainAfterExit=yes`, valide par `active` et `[PASS] M09 (4.5 pts)`.

### References bibliographiques (`references.bib`)

- `systemd.service(5)` [@man_systemd_service] et `environment.d(5)` [@man_environment_d].
