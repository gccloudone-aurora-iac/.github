[(Français)](#actions-github-partagées)

## Shared GitHub Actions

This repository holds the GitHub Actions and organization settings shared by the `gccloudone-aurora-iac` repositories.

| Action                                                            | What it does                                                                                 |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [`check-pr-labels`](.github/actions/check-pr-labels/action.yml)   | Checks that a pull request has exactly one release label, and outputs it as the release type |
| [`create-release`](.github/actions/create-release/action.yml)     | Creates the next semantic version tag and a GitHub release with generated notes              |
| [`create-app-token`](.github/actions/create-app-token/action.yaml) | Creates a GitHub App token for workflows                                                     |

### Create releases automatically

Together, `check-pr-labels` and `create-release` version a repository every time a pull request is merged into `main`. The version follows [Semantic Versioning](https://semver.org/).

#### Release labels

Give every pull request **exactly one** of these labels. A pull request with no labels, or with more than one label, fails the check.

| Label   | When to use it                                                                | Example                   |
|---------|-------------------------------------------------------------------------------|---------------------------|
| `MAJOR` | A breaking change, such as a removed or renamed variable                      | `v1.4.2` becomes `v2.0.0` |
| `MINOR` | A new feature that doesn't break existing users                               | `v1.4.2` becomes `v1.5.0` |
| `PATCH` | A fix or small change that doesn't add features                               | `v1.4.2` becomes `v1.4.3` |
| `SKIP`  | A change that shouldn't create a release, such as documentation or CI changes | No release                |

The new version is based on the highest existing tag. Tags must have the form `vMAJOR.MINOR.PATCH`. In a repository with no tags, the first release is `v0.0.1`, `v0.1.0` or `v1.0.0`.

#### Add release automation to a repository

1. Create the four labels in the repository: `MAJOR`, `MINOR`, `PATCH` and `SKIP`.
2. Add this workflow as `.github/workflows/trigger_release.yml`:

   ```yaml
   name: Check Label and Trigger Release
   run-name: "PR #${{ github.event.pull_request.number }} [${{ github.event.action }}]: ${{ github.event.pull_request.title }}"

   on:
     pull_request:
       types: [opened, reopened, synchronize, labeled, unlabeled, closed]
       branches:
         - main

   permissions:
     contents: write

   jobs:
     publish_release:
       name: Check Label and Trigger Release
       runs-on: ubuntu-latest
       steps:
         - name: Check PR labels
           id: label
           uses: gccloudone-aurora-iac/.github/.github/actions/check-pr-labels@main

         - name: Create release
           if: github.event.pull_request.merged == true
           uses: gccloudone-aurora-iac/.github/.github/actions/create-release@main
           with:
             release_type: ${{ steps.label.outputs.release_type }}
             release_branch: main
   ```

3. To stop pull requests from merging without a release label, make the **Check Label and Trigger Release** job a required status check in the branch ruleset for `main`.

The label check runs whenever a pull request is opened, updated or relabelled. The release is only created when the pull request is merged. The actions use the workflow's built-in `GITHUB_TOKEN`, so you don't need to add a secret. The `contents: write` permission lets the workflow push the tag and create the release.

The workflow uses the actions from `@main`, so repositories get fixes to the actions straight away.

### How to Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md)

### License

Unless otherwise noted, the source code of this project is covered under Crown Copyright, Government of Canada, and is distributed under the [MIT License](LICENSE).

The Canada wordmark and related graphics associated with this distribution are protected under trademark law and copyright law. No permission is granted to use them outside the parameters of the Government of Canada's corporate identity program. For more information, see [Federal identity requirements](https://www.canada.ca/en/treasury-board-secretariat/topics/government-communications/federal-identity-requirements.html).

______________________

## Actions GitHub partagées

Ce dépôt contient les actions GitHub et les paramètres d'organisation partagés par les dépôts de `gccloudone-aurora-iac`.

| Action                                                            | Ce qu'elle fait                                                                                                  |
|-------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`check-pr-labels`](.github/actions/check-pr-labels/action.yml)   | Vérifie qu'une demande de tirage porte exactement une étiquette de version, et la transmet comme type de version |
| [`create-release`](.github/actions/create-release/action.yml)     | Crée la prochaine étiquette de version sémantique et une version GitHub avec des notes générées                  |
| [`create-app-token`](.github/actions/create-app-token/action.yaml) | Crée un jeton d'application GitHub pour les flux de travail                                                      |

### Créer des versions automatiquement

Ensemble, `check-pr-labels` et `create-release` attribuent une version à un dépôt chaque fois qu'une demande de tirage est fusionnée dans `main`. La version suit la [gestion sémantique de version](https://semver.org/lang/fr/).

#### Étiquettes de version

Donnez à chaque demande de tirage **exactement une** de ces étiquettes. Une demande de tirage sans étiquette, ou avec plus d'une étiquette, échoue à la vérification.

| Étiquette | Quand l'utiliser                                                                                 | Exemple                   |
|-----------|--------------------------------------------------------------------------------------------------|---------------------------|
| `MAJOR`   | Un changement incompatible, comme une variable supprimée ou renommée                             | `v1.4.2` devient `v2.0.0` |
| `MINOR`   | Une nouvelle fonctionnalité qui ne nuit pas aux utilisateurs existants                           | `v1.4.2` devient `v1.5.0` |
| `PATCH`   | Une correction ou un petit changement qui n'ajoute pas de fonctionnalité                         | `v1.4.2` devient `v1.4.3` |
| `SKIP`    | Un changement qui ne doit pas créer de version, comme la documentation ou l'intégration continue | Aucune version            |

La nouvelle version est calculée à partir de l'étiquette existante la plus élevée. Les étiquettes doivent avoir la forme `vMAJOR.MINOR.PATCH`. Dans un dépôt sans étiquette, la première version est `v0.0.1`, `v0.1.0` ou `v1.0.0`.

#### Ajouter l'automatisation des versions à un dépôt

1. Créez les quatre étiquettes dans le dépôt : `MAJOR`, `MINOR`, `PATCH` et `SKIP`.
2. Ajoutez le flux de travail présenté dans la section anglaise ci-dessus sous le nom `.github/workflows/trigger_release.yml`.
3. Pour empêcher la fusion de demandes de tirage sans étiquette de version, faites de la tâche **Check Label and Trigger Release** une vérification d'état obligatoire dans l'ensemble de règles de la branche `main`.

La vérification des étiquettes s'exécute chaque fois qu'une demande de tirage est ouverte, mise à jour ou réétiquetée. La version n'est créée qu'à la fusion de la demande de tirage. Les actions utilisent le `GITHUB_TOKEN` intégré au flux de travail : vous n'avez pas besoin d'ajouter de secret. L'autorisation `contents: write` permet au flux de travail de pousser l'étiquette et de créer la version.

Le flux de travail utilise les actions de `@main` : les dépôts reçoivent donc immédiatement les corrections apportées aux actions.

### Comment contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md)

### Licence

Sauf indication contraire, le code source de ce projet est protégé par le droit d'auteur de la Couronne du gouvernement du Canada et distribué sous la [licence MIT](LICENSE).

Le mot-symbole « Canada » et les éléments graphiques connexes liés à cette distribution sont protégés en vertu des lois portant sur les marques de commerce et le droit d'auteur. Aucune autorisation n'est accordée pour leur utilisation à l'extérieur des paramètres du programme de coordination de l'image de marque du gouvernement du Canada. Pour obtenir davantage de renseignements à ce sujet, veuillez consulter les [Exigences pour l'image de marque](https://www.canada.ca/fr/secretariat-conseil-tresor/sujets/communications-gouvernementales/exigences-image-marque.html).
