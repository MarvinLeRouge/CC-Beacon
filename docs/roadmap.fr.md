🇫🇷 Version française | [🇬🇧 English version](roadmap.md)

---

# Feuille de route : CC-Beacon

**Type :** Feuille de route historique, entièrement close jusqu'à v2.0.0
**Source :** tags git et historique des releases

> Les deux versions majeures sont terminées. Ce fichier est conservé comme trace
> historique ; voir le [README](../README.fr.md#️-feuille-de-route) pour une synthèse
> courte et le statut actuel.

---

## v1.0.0 — nginx + rsync

- [x] **Phase 1** — Structure du repo et contenu des fichiers
- [x] **Phase 2** — Configuration VPS : nginx, labels Traefik, arborescence
- [x] **Phase 3** — Scripts et hooks : `config.example.json`, `update_work.sh`, hook `settings.json`
- [x] **Phase 4** — Interface mobile : `web/index.html`
- [x] **Phase 5** — Section CLAUDE.md décrivant CC-Beacon pour les sessions futures
- [x] **Phase 6** — Harmonisation Traefik, correction du deploy prod, CI/CD automatisé via GitHub Actions
- [x] **Phase 7** — Améliorations interface mobile : mode sombre, contraste WCAG AA, tap targets accessibles, échelle typographique unifiée
- [x] **Phase 8** — Sécurité : JS extrait dans `app.js` pour un CSP strict, correction XSS dans `badge()`, token retiré des messages d'erreur, headers de sécurité (CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy)

## v2.0.0 — FastAPI + GHCR

- [x] **Phase 1** — Container FastAPI en remplacement de nginx : package `api/` (auth, routes, storage, models), suite pytest, Dockerfile, outillage qualité ruff/mypy/pre-commit
- [x] **Phase 2** — `update_work.sh` migré de rsync/SSH vers un client HTTP de la nouvelle API
- [x] **Phase 3** — `web/app.js` : authentification Bearer (jamais transportée dans une URL), UI de suppression pour projets et sl1
- [x] **Phase 4** — Bascule CI/CD : nginx supprimé, build/push de l'image sur GHCR, `ci.yml` + `build-push.yml` remplaçant `deploy.yml`
- [x] **Phase 5** — Durcissement sécurité : correction d'une traversée de chemin dans les id de work (CWE-22), désactivation des docs API auto-générées, headers HSTS/Permissions-Policy, `pip-audit` en CI, bornage de la taille des champs, logging serveur structuré avec gestionnaire d'exception global
- [x] **Phase 6** — Consolidation design : échelle typographique unifiée, palette dark dédupliquée, couleur d'état erreur, indicateur "live" scopé à la vue, feuille de confirmation intégrée remplaçant `confirm()` natif, accessibilité clavier/lecteur d'écran, switch dark/light manuel
- [x] **Phase 7** — Documentation et préparation de la release `v2.0.0`

## Section 3 - Maintenance

- [x] CHORE-001 - Homogénéiser Python : uv, Python 3.14, dépendances à jour, Dependabot
- [x] CHORE-002 - Bloquer les montées de version mineure de l'image Python dans Dependabot
- [x] CI-001 - Lancer la CI sur la PR du bot changelog pour que son auto-merge aboutisse
- [x] CHORE-003 - Limiter Dependabot au seul uv.lock (lockfile-only)
- [x] CHORE-004 - Charger la config prod uniquement depuis shared/env, supprimer l'interpolation via compose/.env
- [x] CI-002 - Épingler chaque GitHub Action sur sa majeure actuelle par SHA de commit, workflow changelog sur Node 26, aligner la config Dependabot (groupe actions unique)
- [x] CI-003 - Renommer le workflow de déploiement en build-push-deploy.yml, deux jobs explicites (Build & push, Deploy), sans changement fonctionnel
- [x] CI-004 - Relever le seuil de couverture de 80 % à 85 % (seuils et docs)
- [x] CI-005 - Analyser les modifications indexées avec gitleaks dans le hook pre-commit
- [x] CI-006 - Un seul déploiement à la fois (groupe concurrency), pour que deux merges rapprochés ne suppriment plus les conteneurs l'un de l'autre
- [x] CHORE-005 - Modèle de pull request standard et règle de titre de PR dans CONTRIBUTING
- [x] CHORE-006 - Dependabot attend 7 jours avant de proposer une version tout juste publiée (`cooldown` sur chaque écosystème), contre les versions malveillantes ou instables reprises dès le premier jour ; les mises à jour de sécurité ne sont pas retardées
- [x] DOCS-001 - Aligner l'introduction du README sur les autres projets du portfolio (menu de langue, titre, accroche, badges de stack et de qualité, Concept)
- [x] DOCS-002 - Aligner les sections du README sur les autres projets du portfolio (noms, ordre, un pictogramme par section) et corriger le lancement local documenté (TOKEN et dossier de données)
