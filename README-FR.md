<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇬🇧 [English version](README.md)

🌐 **Pour découvrir Perf Sentinel, nous recommandons le site plutôt que ce README :** [perf-sentinel.dev](https://perf-sentinel.dev/fr/), avec une démo en direct, un [guide](https://perf-sentinel.dev/fr/guide), un [synoptique animé](https://perf-sentinel.dev/synoptique/?lang=fr) et la [documentation](https://perf-sentinel.dev/docs/fr/).

# Plugin Perf Sentinel pour Claude Code

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-CC785C?logo=claude&logoColor=white)](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)
[![Skills](https://img.shields.io/badge/skills-2-orange)]()
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](scripts/)
[![Licence](https://img.shields.io/badge/licence-Apache%202.0-blue)](LICENSE)

Ce plugin ajoute deux skills pour [Perf Sentinel](https://perf-sentinel.dev), qui signale les I/O N+1, redondantes et lentes.
`perf-tests` écrit des tests d'intégration de performance pour votre changement en cours, afin de détecter le gaspillage avant la production. Il part du diff, choisit l'instrumentation adaptée à votre stack et branche le contrôle dans votre CI.
`prod-findings` lit les findings de vos services de production dans Perf Sentinel Hub, les classe par I/O évitables et aide à les corriger.

## Installation

```
/plugin marketplace add Institut-du-Numerique-Responsable/perf-sentinel-claude
/plugin install perf-sentinel@perf-sentinel
```

### Mises à jour

Claude Code ne met à jour une marketplace tierce que si sa mise à jour automatique est activée, et elle est désactivée par défaut. Activez-la une fois : lancez `/plugin`, ouvrez **Marketplaces**, sélectionnez `perf-sentinel`, puis **Enable auto-update**. Claude Code met ensuite le plugin à jour en arrière-plan pendant une session et charge la nouvelle version au lancement suivant ou sur `/reload-plugins`.

Pour toute une équipe, déclarez la marketplace dans le `.claude/settings.json` du dépôt. Dès qu'une personne accepte la boîte de dialogue de confiance de l'espace de travail pour ce dossier, Claude Code enregistre la marketplace avec la mise à jour automatique activée et charge le plugin. Dans un dossier non approuvé, il ignore l'entrée sans aucun message :

```json
{
  "extraKnownMarketplaces": {
    "perf-sentinel": {
      "source": {
        "source": "github",
        "repo": "Institut-du-Numerique-Responsable/perf-sentinel-claude"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "perf-sentinel@perf-sentinel": true
  }
}
```

Pour mettre à jour à la main : `claude plugin update perf-sentinel@perf-sentinel`. `claude plugin list` affiche la version installée, c'est-à-dire le champ `version` de `.claude-plugin/plugin.json`. Claude Code ne propose une mise à jour que si ce champ change, donc chaque release l'incrémente en même temps que `CHANGELOG.md`.

## Utilisation

```
/perf-sentinel:perf-tests [precision]
```

La précision, optionnelle, restreint ce qu'il faut tester, par exemple à un module ou à un endpoint. Quand le CLI `perf-sentinel` est connecté à un Hub, `/perf-sentinel:perf-tests bugfix <signature> …` accepte des signatures de findings et lit ces findings dans le Hub.

```
/perf-sentinel:prod-findings [precision]
```

Cette commande lit dans Perf Sentinel Hub les findings de production des services du dépôt courant, via le CLI `perf-sentinel`. Connectez-vous avec `perf-sentinel login --hub <url>` : le jeton dure jusqu'à 8 heures, puis il faut se reconnecter. Le skill classe les findings des 7 derniers jours complets par I/O évitables : d'abord les N+1 et les redondants, puis les lents par risque, puis les structurels. Il travaille ensuite selon l'un des deux modes suivants :

- Classement seul : il s'arrête au classement, un tableau que vous pouvez transmettre aux équipes. Indiquez "rank only" dans la précision.
- Classement puis correction : il propose des lots d'un seul type de finding, les corrige sur une branche par lot et passe la main à `perf-tests` pour un test de non-régression qui prouve chaque correction. Il demande avant chaque modification, et avant d'acquitter un finding dans le Hub.

La précision restreint le travail à un service, un type de finding, un environnement ou une URL de Hub. Elle peut aussi être le chemin d'un fichier JSON enregistré avec `perf-sentinel hub findings --format json`, alors classé sans contacter le Hub.

## Couverture

Stacks : .NET, Python, Go, Node.js, PHP, Ruby, Rust et Java (Spring Boot, Quarkus, Micronaut).
Systèmes de CI : GitHub Actions, GitLab CI, Jenkins, Azure DevOps et CircleCI, plus une solution de repli générique pour tous les autres.

Les références .NET, Python et Spring Boot et les références Jenkins, GitHub Actions et GitLab CI ont été essayées de bout en bout (GitHub Actions avec `act` et GitLab CI avec `gitlab-ci-local`, tous deux exécutés en local). Chacune comporte une ligne qui dit ce que l'essai a couvert et ce qu'il n'a pas couvert. Les autres sont rédigées à partir de la documentation officielle et n'ont pas encore été essayées, ce que chacune indique dans sa ligne `Status:`.

`prod-findings` demande le CLI `perf-sentinel` 0.37.0 ou plus récent, connecté à Perf Sentinel Hub 0.8.6 ou plus récent pour les volumes, et Python 3 pour le script de classement. Avec des versions plus anciennes, il classe quand même, mais tous les volumes sont inconnus. Il dispose de cas d'évaluation et n'a pas encore été essayé de bout en bout.

Les deux skills demandent avant chaque modification. `perf-tests` n'exécute rien en CI de lui-même : il écrit seulement l'étape de CI, et vous décidez quand elle s'exécute.

Plus d'informations sur l'outil sur https://perf-sentinel.dev.

## Développement

```
python3 -m unittest scripts/test_check_plugin.py scripts/test_rank.py
python3 scripts/check_plugin.py .
claude plugin validate .
claude plugin eval . --scaffold --trust-plugin --threshold 0.66 --no-publish --judge-model sonnet -j 2 --allow-tools "Bash(git diff:*)" "Bash(git log:*)" "Bash(git status:*)" "Bash(git merge-base:*)" "Bash(python3:*)" Write Edit
```

Accordez `Write` et `Edit` au niveau de l'exécution, sinon les évaluateurs qui vérifient l'absence de modification ne peuvent pas échouer. Gardez une concurrence faible (`-j 1` ou `-j 2`) pour éviter les échecs dus à la limite de processus.

## Licence

Code : **Apache-2.0**. Skill, références et documentation : **CC BY 4.0**. Les exemples de code des références, comme les extraits de CI, peuvent aussi être utilisés sous Apache-2.0. [LICENSE](LICENSE) contient le texte d'Apache-2.0, [NOTICE](NOTICE) explique quelle licence couvre quoi et comment créditer l'œuvre.

© 2026 Institut du Numérique Responsable. Perf Sentinel lui-même est une œuvre distincte, sous AGPL-3.0-only.
