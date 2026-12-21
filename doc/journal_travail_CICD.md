# Journal de travail — Projet CI/CD

**Période : du 03.12.2026 au 23.12.2026**

**Horaires prévus :**

* Lundi après-midi : 12h20–15h50 (3h30)
* Jeudi matin : 08h00–11h25 (3h25)

**Séances comptabilisées : 6 — Total : 20h15**

\---

## Jeudi 03.12.2026 — 08h00 à 11h25 (3h25)

### Démarrage d'un outil de pentesting

* Définition de l'idée générale d'un outil de pentesting et de son objectif.
* Première réflexion sur les fonctionnalités qui pourraient être intégrées à l'outil.
* Analyse des besoins techniques et des grandes étapes nécessaires à sa réalisation.
* Mise en place de premières pistes de développement et recherche de solutions adaptées.
* Début de l'organisation du travail et identification des difficultés potentielles.

**Bilan :** première exploration d'un projet orienté tests de sécurité et prise en main des besoins liés au développement d'un outil de pentesting.

## Lundi 07.12.2026 — 12h20 à 15h50 (3h30)

### Poursuite du projet d'outil de pentesting

* Poursuite de la réflexion sur le fonctionnement de l'outil.
* Étude des différentes fonctionnalités possibles et de leur intérêt.
* Réflexion sur la manière d'organiser les modules et les étapes d'utilisation.
* Analyse des contraintes techniques et du temps nécessaire pour obtenir un résultat suffisamment abouti.
* Évaluation de la faisabilité du projet dans le temps disponible.

**Bilan :** le projet de pentesting a été approfondi, mais plusieurs limites de périmètre et de faisabilité sont apparues.

## Jeudi 10.12.2026 — 08h00 à 11h25 (3h25)

### Fin de l'exploration du pentesting et réorientation du projet

* Dernières réflexions sur le projet d'outil de pentesting et sur les fonctionnalités qu'il aurait fallu développer.
* Évaluation de la charge de travail et de la possibilité de terminer un outil suffisamment fiable dans le délai prévu.
* Décision d'abandonner cette première idée afin de partir sur un projet plus ciblé et réalisable.
* Réorientation vers la sécurisation du projet La Ligue et l'automatisation de contrôles de sécurité dans GitHub Actions.
* Identification des objectifs : analyser le code, contrôler les dépendances et détecter les secrets exposés.

**Bilan :** abandon du projet d'outil de pentesting au profit d'un travail de sécurisation et d'automatisation CI/CD pour La Ligue.

## Lundi 14.12.2026 — 12h20 à 15h50 (3h30)

### Analyse de La Ligue et conception du pipeline de sécurité

* Analyse de la structure du projet La Ligue et de son environnement technique.
* Étude de la configuration GitHub Actions et de la manière d'intégrer des contrôles automatisés.
* Comparaison avec le fonctionnement d'un autre projet utilisé comme référence.
* Sélection de trois outils complémentaires :

  * **Semgrep** pour l'analyse statique du code (SAST).
  * **npm audit** pour vérifier les vulnérabilités connues des dépendances.
  * **Gitleaks** pour rechercher des secrets susceptibles d'avoir été ajoutés au dépôt.
* Définition des déclencheurs envisagés : push sur `main`, pull request vers `main` et lancement manuel.
* Volonté de limiter les changements au dispositif de sécurité sans modifier le fonctionnement de l'application.

**Bilan :** définition de l'architecture du pipeline de sécurité et des outils à intégrer.

## Jeudi 17.12.2026 — 08h00 à 11h25 (3h25)

### Mise en place du pipeline de sécurité

* Préparation du workflow GitHub Actions destiné à exécuter les contrôles de sécurité.
* Organisation des jobs Semgrep, npm audit et Gitleaks.
* Configuration des étapes de récupération du dépôt et de préparation des environnements nécessaires.
* Mise en place de l'analyse Semgrep avec un jeu de règles adapté.
* Ajout du contrôle des dépendances avec npm audit.
* Ajout de l'installation et de l'exécution de Gitleaks, avec génération d'un rapport.
* Premiers essais et analyse des résultats retournés par GitHub Actions.
* Identification de vulnérabilités dans les dépendances, notamment dans Vite et source-map-js.

**Bilan :** première version du pipeline de sécurité préparée et premiers problèmes de dépendances identifiés.

## Lundi 21.12.2026 — 12h20 à 15h50 (3h30)

### Centralisation des workflows et création d'un modèle réutilisable

* Réflexion sur la manière d'éviter de recopier intégralement le fichier de sécurité dans chaque nouveau dépôt GitHub.
* Création d'un dépôt central `security-workflows` destiné à héberger le workflow de sécurité commun.
* Adaptation du workflow central pour qu'il puisse être appelé par d'autres dépôts à l'aide de `workflow\_call`.
* Préparation d'un fichier d'appel léger pour les projets, utilisant la syntaxe `uses:` de GitHub Actions.
* Réflexion sur la création d'un modèle de dépôt (template repository) afin de faciliter la création de futurs projets avec une structure de départ déjà prête.
* Configuration des paramètres d'accès du dépôt central privé pour autoriser son utilisation depuis les autres dépôts appartenant au même compte.
* Mise en place et vérification du fichier d'appel dans La Ligue.
* Tests des déclenchements dans GitHub Actions et analyse des échecs rencontrés.
* Vérification de l'affichage des statuts de réussite ou d'échec au niveau des commits.
* Identification des points restant à stabiliser, notamment les autorisations d'accès, le chemin du workflow et les résultats des jobs de sécurité.

**Bilan :** mise en place de l'architecture centralisée et préparation d'un modèle réutilisable pour les nouveaux dépôts. Les tests GitHub Actions ont été lancés, mais la configuration doit encore être stabilisée et validée.

\---

## Synthèse de la période

Le travail a commencé par l'exploration d'un outil de pentesting. Après trois séances consacrées à cette première idée, le projet a été réorienté afin de choisir un objectif plus ciblé : améliorer la sécurité du projet La Ligue au moyen d'un pipeline automatisé.

La suite du travail a porté sur l'intégration de trois contrôles complémentaires : Semgrep pour l'analyse du code, npm audit pour les dépendances et Gitleaks pour la détection de secrets. Enfin, afin de faciliter la réutilisation de cette configuration, un dépôt central `security-workflows` a été créé et adapté pour être appelé par les autres dépôts. La mise en place d'un modèle de dépôt pour les futurs projets a également été travaillée.

À la fin de la période décrite, l'architecture centralisée est préparée, mais les exécutions GitHub Actions nécessitent encore des vérifications et corrections avant de pouvoir considérer l'ensemble comme entièrement fonctionnel.

**Temps total : 20h15.**

