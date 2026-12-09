# GRAFIT — guide de travail (Claude Code)

## Le projet
GRAFIT OS Mobile : console de bord « Soyuz » du téléphone. Une page unique `index.html` (PWA, sans dépendance, ~550 Ko,
hors ligne via `sw.js`) + coquille Android native (`android/`, package `fr.orbitalvkl.grafit`, Java, ~2 100 lignes :
MainActivity, LoggerService journal continu, Alerts, Klad (ContentProvider finance), Probes, Updater, widget…).
Le S-16 (PC) est alimenté par `tools/s16-link.ps1` (diffusion UDP 47616). Antennes ANFR : `cells/` régénéré chaque vendredi
par `.github/workflows/cells.yml` (ne pas éditer à la main). Doc fonctionnelle : `README.md` (notes de version, plus récent en tête
de la section 1.21.x ; codes de format M + adresse).

## Invariants
- Version : `VERSION: 'x.y.z'` dans `index.html` (une seule source ; `apk.yml` la lit). Chaque livraison = bump + note dans README + `sw.js` si le cache change.
- Un push sur `main` touchant `index.html` ou `android/**` publie web (Pages) + APK signé (release `apk-vX.Y.Z`). Ne jamais pousser sur `main` sans revue.
- La logique pure est dans le bloc `// <logic> … // </logic>` de `index.html`, testée par `node tools/test_logic.js` (65 tests verts à la 1.21.2). Toute nouvelle règle métier y va, avec test.
- Aucun secret, aucune donnée personnelle dans le dépôt. Clé de signature : `android/signing.p12.enc` + secret `GRAFIT_SIGNING_PASSPHRASE`.
- Réponses et notes de version en français ; libellés de l'interface en anglais court de console (ex. `ACK FINANCE`).

## Méthode : coordinateur + sous-agents (comme Strela / Rasbor)
Le Claude principal est **coordinateur** : il comprend la demande, découpe en lots, délègue, vérifie, intègre. Il ne code lui-même que les petites retouches.
1. **Cadrage** (coordinateur) : lire README/CLAUDE.md, lister les fichiers touchés, définir critères d'acceptation et tests.
2. **Délégation par niveau de modèle** (économie de tokens) :
   - Haiku : recherches/greps, inventaires, relecture de textes, mise à jour README, bump de version.
   - Sonnet : implémentation courante (écran, format, correctif localisé, tests).
   - Opus : conception complexe, refonte de logique (alarmes, finance, météo, trajet), bugs difficiles, revue finale des lots risqués.
   Chaque brief de sous-agent : objectif, fichiers, contraintes (invariants ci-dessus), critère « terminé », format de retour court.
3. **Boucle d'autocontrôle** avant toute livraison : (a) `node tools/test_logic.js` ; (b) contrôle de syntaxe de `index.html` (extraction du `<script>` + `node --check`) ; (c) pour l'Android, vérification que le workflow `apk` compile (build sur la PR/branche) ; (d) relecture par un sous-agent distinct de l'auteur (correction, régressions, invariants) ; (e) correction puis re-boucle, au plus 3 tours, sinon remonter au propriétaire.
4. **Livraison** : branche `claude/…`, PR (jamais push direct sur `main`), description = changements + tests lancés + points à valider sur le téléphone. Le propriétaire fait la recette sur appareil ; on ne déclare « fini » qu'après son accord.
5. **Mémoire** : décisions et préférences durables dans la mémoire du projet ; ne pas y copier ce que le dépôt dit déjà.
