# Rapport de TP – CI/CD M1

Nom(s) : Benjamin BACLE
Dépôt : https://github.com/0xBenguii/vincitask

## Jour 1 – Contrôle des changements et premier pipeline

Travail réalisé **seul**, avec relecture des pull requests par un voisin.

> Le TP a d'abord été réalisé sur GitLab.com, puis refait sur GitHub à la demande de l'enseignant. Ce rapport décrit la version GitHub. La version GitLab a servi de comparaison (voir la dernière section).

### Synthèse
| Objectif | Mise en œuvre | Preuve |
|---|---|---|
| Branche principale protégée | Ruleset actif sur `main` : PR obligatoire, suppression et push forcé interdits, liste de contournement vide | Push direct refusé (`GH013`) |
| Contrôle des contributions | `CODEOWNERS`, modèle de PR, Conventional Commits, relecture | PR « priorité » relue et approuvée par un voisin |
| Pipeline CI | `ci.yml` : job `lint` → job `test` (`needs`) en matrice Python 3.11 / 3.12, permissions minimales, rapport JUnit archivé | Exécutions GitHub Actions |
| Pipeline obligatoire | *Require status checks to pass* + *branches up to date* | PR en échec non fusionnable |
| Performance | Cache pip, annulation des exécutions obsolètes (`concurrency`) | Mesures `pip install` |

### Règles de protection choisies et justification
Ruleset `main` (Settings › Rules › Rulesets), statut **Active**, cible : branche par défaut.

<!-- TODO : vérifier que chaque ligne correspond à ce qui est réellement enregistré dans le ruleset -->

| Règle | Réglage | Risque couvert |
|---|---|---|
| Require a pull request before merging | Activé | Aucun code n'arrive sur `main` sans passer par une PR, donc sans relecture ni CI. |
| Required approvals | **0** (seul sur le dépôt) | GitHub interdit à l'auteur d'approuver sa propre PR : avec 1 approbation obligatoire, un développeur seul ne pourrait jamais fusionner. La relecture est faite par un voisin, en commentaire. |
| Dismiss stale pull request approvals | Activé | Une approbation ne vaut que pour le code relu : tout nouveau commit doit être relu à nouveau. |
| Require review from Code Owners | Désactivé (seul) | Le seul code owner étant l'auteur, cette règle bloquerait toutes les fusions. Elle est à activer en binôme. |
| Require conversation resolution | Activé | Une remarque de relecture ne peut pas être ignorée. |
| Restrict deletions | Activé | Empêche la suppression de `main` et de son historique. |
| Block force pushes | Activé | Interdit de réécrire l'historique de `main` (effacer ou masquer des commits). |
| Liste de contournement (bypass list) | **Vide** | Une règle contournable n'en est pas une : même le propriétaire passe par une PR. |

![Ruleset de la branche main](docs/captures/jour1-ruleset.png)
<!-- TODO : remplacer par une capture du ruleset enregistré (statut Active visible) -->

### Preuve du refus de push direct
```bash
git checkout main && git pull
echo "test" >> README.md
git commit -am "test: push direct interdit"
git push
```
Le push est refusé : `GH013: Repository rule violations found for refs/heads/main` et `Changes must be made through a pull request`. Le commit local est ensuite annulé avec `git reset --hard origin/main`.

![Refus du push direct sur main](docs/captures/jour1-push-refuse.png)

### CODEOWNERS et modèle de PR
- `.github/CODEOWNERS` : `*` et `/.github/workflows/` attribués à `@0xBenguii`. Les workflows sont des fichiers sensibles : modifier le pipeline revient à modifier les contrôles eux-mêmes.
- `.github/pull_request_template.md` : sections Pourquoi / Quoi / Comment tester / Impact sécurité. Le modèle pré-remplit chaque PR (utilisé dès la PR #1).

### PR « priorité des tâches »
- Branche `feat/priorite-taches`, deux commits au format Conventional Commits :
  - `feat: ajout du champ priorite` : colonne `priority TEXT NOT NULL DEFAULT 'normale'`, validation (`basse`, `normale`, `haute`, sinon 400 avec un message explicite), ajout dans `_to_dict` ;
  - `test: priorité par défaut et priorité invalide refusée` : deux tests (8 tests au total).
- Modèle de PR rempli (PR #4), relecture et **approbation par un voisin** (LeBaptouBaptiste), puis fusion une fois les 3 checks verts. La branche a été remise à jour avec `main` avant la fusion (*Update branch*), comme l'exige la règle « branches up to date ».
- Le relecteur n'étant pas collaborateur du dépôt, GitHub ne compte pas son approbation dans les règles (*No applicable reviews submitted by reviewers with write access*). C'est sans effet ici, puisque l'approbation obligatoire est à 0 (travail seul).

![PR priorité relue](docs/captures/jour1-pr-priorite.png)

### Premier pipeline (étapes 7 et 8)
Workflow `.github/workflows/ci.yml` déclenché sur `push` vers `main` et sur les PR vers `main`, avec `permissions: contents: read` : le jeton `GITHUB_TOKEN` ne peut que lire le dépôt (moindre privilège).

- Durée totale du job : **11 s**
- Durée de l'étape `pip install` : **3 s** (tous les paquets téléchargés : `Downloading ...`)

![Job du premier pipeline : étape pip install sans cache](docs/captures/jour1-etape8-sans-cache.png)

### Analyse de l'échec volontaire (étape 9)
Sur la PR #5 (`test/pr-bloquee`), `test_health` attend `"ko"` au lieu de `"ok"`. Lorsque `test_health` attend `"ko"`, pytest échoue avec `AssertionError: assert 'ok' == 'ko'`, en indiquant le test, la ligne, la valeur reçue et la valeur attendue. Le code de sortie non nul de pytest fait échouer le job, et la PR affiche une croix rouge.

**Délai entre le push et la détection : moins d'une minute.** Le job `Lint (ruff)` a réussi en 6 s, puis `Tests (Python 3.11)` a échoué au bout de 10 s : l'échec était visible sur la PR alors que le job 3.12 démarrait à peine. Grâce à `fail-fast: false`, le job 3.12 va quand même jusqu'au bout et confirme que l'échec ne dépend pas de la version de Python. Plus ce délai est court, moins l'erreur coûte cher : le développeur a encore le contexte en tête, et les commits ne s'empilent pas sur un code cassé. Une boucle de retour rapide encourage les petits commits fréquents, qui sont le principe même de l'intégration continue. C'est ce que visent le cache et l'annulation des exécutions obsolètes.

### Deux jobs et une matrice (étape 10)
- Job **`Lint (ruff)`** : `ruff check .`.
- Job **`Tests (Python 3.11 / 3.12)`** : `needs: lint`, les tests ne tournent que si le lint passe, ce qui évite de consommer des minutes de runner pour rien. Matrice `python-version: ["3.11", "3.12"]`, avec `fail-fast: false` pour voir le résultat des deux versions même si l'une échoue.
- Rapport JUnit archivé avec `actions/upload-artifact@v4` et `if: always()`, donc même en cas d'échec, c'est-à-dire quand on en a le plus besoin. Le nom de l'artefact inclut la version de Python, car `upload-artifact@v4` refuse deux artefacts du même nom dans une exécution.
- Les jobs ont un `name:` lisible, réutilisé dans les checks obligatoires (étape 12).

### Cache pip (étape 11)
`actions/setup-python` avec `cache: pip` et `cache-dependency-path: requirements-dev.txt`. La clé du cache dépend du contenu de ce fichier : le cache est réutilisé tant que les dépendances ne changent pas, et reconstruit dès qu'une version est modifiée.

Durées de l'étape `pip install`, telles qu'affichées par GitHub Actions :

| Mesure | `pip install` | Ce que montrent les logs |
|---|---|---|
| Sans cache (étape 8, Python 3.12) | 3 s | `Downloading ...` |
| Avec cache, 1er passage (cache vide, job Python 3.11) | 4 s | `Downloading ...` : le cache n'existe pas encore, il est créé en fin de job |
| Avec cache, 2e passage (cache restauré, job Python 3.12) | 2 s | `Using cached ...` pour tous les paquets |

![1er passage : cache vide, téléchargement des paquets](docs/captures/jour1-etape11-passage1.png)

![2e passage : paquets pris dans le cache](docs/captures/jour1-etape11-passage2.png)

**Analyse.** Le cache fonctionne : au 2e passage, pip ne télécharge plus rien (`Using cached`), et l'étape passe de 3-4 s à 2 s. Le 1er passage est même légèrement plus lent que sans cache, puisque le cache est vide et doit être sauvegardé. Le gain reste faible, car le projet n'a qu'une quinzaine de petits paquets (environ 2 Mo). Les durées sont arrondies à la seconde, et les deux passages ont été relevés sur des versions de Python différentes : les écarts de 1 à 2 s sont donc à prendre comme des ordres de grandeur. Le cache évite le téléchargement, mais pip doit toujours installer les paquets, et la restauration et la sauvegarde du cache ont elles-mêmes un coût. Sur GitLab, la même expérience avait donné `pip install` 5 s → 4 s → 3 s, avec des logs passant de `Downloading` à `Using cached`. Le cache devient vraiment rentable avec des dépendances lourdes (numpy, pandas, paquets à compiler). Il réduit aussi la dépendance au dépôt PyPI.

### Pipeline obligatoire (étape 12)
Dans le ruleset de `main` :
- **Require status checks to pass**, avec les checks `Lint (ruff)`, `Tests (Python 3.11)` et `Tests (Python 3.12)` : aucune PR ne peut être fusionnée si le lint ou les tests échouent, sur l'une ou l'autre des versions de Python.
- **Require branches to be up to date before merging** : la CI doit avoir tourné sur la branche **à jour avec `main`**. Deux PR vertes séparément peuvent casser `main` une fois combinées. Cette règle oblige à les retester ensemble.

![Checks obligatoires dans le ruleset](docs/captures/jour1-etape12-checks-obligatoires.png)

**Preuve.** Sur la PR #5, le check `Tests (Python 3.11)`, marqué **Required**, échoue. GitHub affiche « Some checks were not successful » et le bouton **Merge pull request est grisé**. La PR a ensuite été fermée sans fusion.

![PR bloquée par un check en échec](docs/captures/jour1-pr-bloquee.png)

### Badge et annulation des exécutions obsolètes (étape 13)
- Badge `![CI](https://github.com/0xBenguii/vincitask/actions/workflows/ci.yml/badge.svg)` en tête du README : l'état de la CI est visible d'un coup d'œil.
- Bloc `concurrency` (`group: ci-${{ github.ref }}`, `cancel-in-progress: true`) : un nouveau commit sur la même branche annule l'exécution en cours, devenue obsolète. On libère le runner et on obtient plus vite le résultat utile. C'est acceptable ici parce que les jobs n'ont aucun effet de bord. Un job de déploiement ne devrait pas être annulé en cours de route.

### Comparaison GitLab / GitHub (bonus)
| Besoin | GitLab CI (`.gitlab-ci.yml`) | GitHub Actions (`ci.yml`) |
|---|---|---|
| Déclencheurs | `workflow: rules` sur `$CI_PIPELINE_SOURCE` | `on: push / pull_request` |
| Environnement | `image: python:3.12` (conteneur) | `runs-on` + `actions/setup-python` |
| Dépendance entre jobs | `stages` + `needs: [lint]` | `needs: lint` |
| Matrice | `parallel: matrix` + variable | `strategy: matrix` + `${{ matrix.x }}` |
| Rapport JUnit | `artifacts: reports: junit` (affiché dans la MR) | `upload-artifact` (fichier à télécharger) |
| Cache pip | `PIP_CACHE_DIR` + `cache: key: files` à écrire soi-même | `cache: pip` intégré à `setup-python` |
| Annulation des exécutions obsolètes | `interruptible: true` + option du projet | bloc `concurrency` |
| Permissions du jeton | droits limités par défaut, non configurables dans le fichier | `permissions:` explicite dans le fichier |
| Pipeline obligatoire | « Pipelines must succeed » : pipeline entier | « Required status checks » : job par job |
| Règles d'approbation | bloquantes uniquement en Premium | gratuites sur un dépôt public |

GitLab est plus intégré (rapports de tests dans la MR, conteneurs natifs), tandis que GitHub repose sur des actions réutilisables, plus concises (cache en deux lignes). Sur l'offre gratuite, GitHub permet d'activer toutes les règles de l'énoncé, alors que GitLab réserve les approbations obligatoires et les code owners à Premium.

### Difficultés rencontrées
- Première version du TP réalisée sur GitLab, puis migration vers GitHub : adaptation des fichiers (`.gitlab/` → `.github/`) et des réglages (branche protégée → ruleset).
- Sur GitLab, un réglage « Pipelines must succeed » coché mais non enregistré avait laissé passer une MR en échec. D'où la leçon appliquée ici : **vérifier systématiquement qu'une règle bloque vraiment** (push refusé, PR en échec non fusionnable).
- Seul sur le dépôt : 0 approbation obligatoire et Code Owners désactivé, sinon aucune PR ne pourrait être fusionnée. La relecture est assurée par un voisin en commentaire.

## Jour 2 – Build, versionnement et déploiement continu

## Jour 3 – Sécurité dans le pipeline (secrets, SAST, SCA)

## Jour 4 – DAST, non-régression, performance du pipeline
