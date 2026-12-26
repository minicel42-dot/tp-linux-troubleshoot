---
id: "ISSUE-005"
title: "Configuration et activation du virtualhost Nginx tp-5cbfd3 (port 8643)"
module: "M05-web-nginx"
type: "build-deployment"
severity: "high"
status: "resolved"
assignee: "celian CELIAN (@minicel42-dot)"
---

# ISSUE-005 – Configuration et activation du virtualhost Nginx tp-5cbfd3 (port 8643)

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : Module M05 (`M05-web-nginx`) exposant un virtualhost Nginx dedie au tag `5cbfd3`.
- **Symptome observe** : Activation d'un bloc `server` Nginx distinct de `default`, servant `/var/www/tp-5cbfd3` sur le port `8643`.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

```bash
ls -la /etc/nginx/sites-enabled/
grep -vE '^(#|$)' /etc/nginx/sites-available/tp-5cbfd3.conf
```

- Lien actif : `/etc/nginx/sites-enabled/tp-5cbfd3.conf -> /etc/nginx/sites-available/tp-5cbfd3.conf`.
- Contenu releve :

```nginx
server {
    listen 8643;
    server_name _;
    root /var/www/tp-5cbfd3;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

## 3. Cause racine identifiee (Root Cause Analysis)

Nginx devait disposer d'un virtualhost configure dans `sites-available/`, active par lien symbolique dans `sites-enabled/` et recharge pour ecouter sur le port `8643`.

## 4. Solution appliquee & Justification

- Configuration de `/etc/nginx/sites-available/tp-5cbfd3.conf`, activation dans `/etc/nginx/sites-enabled/tp-5cbfd3.conf` et rechargement Nginx [@nginx_docs].
- **Justification technique** : L'isolation dans `sites-available/` preserve le site `default` et permet de tester la syntaxe avant rechargement.

## 5. Verification & Tests de non-recurrence

```bash
ls -la /etc/nginx/sites-enabled/
./tp-cli check
# [PASS] M05 (3.0 pts)
# Score technique indicatif : 30.0 / 30.0 pts (9/9 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Gemini (Google)
- **Blocage soumis** : Verification du virtualhost `tp-5cbfd3.conf` et consolidation du ticket 005.
- **Pistes proposees & validation sur VM** : Controle du lien `sites-enabled/tp-5cbfd3.conf`, des directives `listen 8643` / `root /var/www/tp-5cbfd3` et validation via `./tp-cli check` (`[PASS] M05 (3.0 pts)`).

### References bibliographiques (`references.bib`)

- Documentation officielle Nginx [@nginx_docs].
