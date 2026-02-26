# Projet DevSecOps – Pipeline CI/CD sécurisé pour une application Node.js

## Présentation du projet

Ce projet a pour objectif de mettre en place un pipeline DevSecOps sécurisé afin de détecter et corriger automatiquement les vulnérabilités d'une application Node.js avant son déploiement.

Le pipeline est implémenté avec GitHub Actions et intègre plusieurs outils d'analyse de sécurité permettant de couvrir les principaux risques applicatifs et liés aux conteneurs.

Ce projet s'inscrit dans une démarche d'intégration de la sécurité dès le début du cycle de développement logiciel.

---

## Objectifs

Les objectifs principaux sont les suivants :

* Mettre en place un pipeline CI/CD sécurisé
* Détecter automatiquement les vulnérabilités dans le code source
* Identifier les vulnérabilités dans les dépendances
* Détecter les secrets exposés dans le dépôt
* Analyser la sécurité de l'image Docker
* Corriger les vulnérabilités identifiées
* Garantir un déploiement sécurisé

---

## Technologies utilisées

Application :

* Node.js
* Express.js
* JSON Web Token (JWT)

Conteneurisation :

* Docker

Pipeline CI/CD :

* GitHub Actions

Outils de sécurité :

* Semgrep (analyse statique du code)
* npm audit (analyse des dépendances)
* Gitleaks (détection des secrets)
* Trivy (analyse des conteneurs)

---

## Structure du projet

```
devsecops-lab/
│
├── src/
│   ├── server.js
│   └── package.json
│
├── .github/workflows/
│   └── security.yml
│
├── Dockerfile
├── .env.example
├── .gitignore
└── README.md
```

---

## Fonctionnement du pipeline

Le pipeline s'exécute automatiquement lors des événements suivants :

* push sur la branche principale
* pull request

Le pipeline comporte les étapes suivantes :

### Build

Construction de l'image Docker de l'application afin de vérifier que l'application est correctement compilable.

### Analyse SAST (Static Application Security Testing)

Analyse du code source avec Semgrep afin de détecter :

* secrets hardcodés
* failles de sécurité
* mauvaises pratiques de développement

### Analyse SCA (Software Composition Analysis)

Analyse des dépendances avec npm audit afin de détecter les vulnérabilités connues (CVE).

### Détection des secrets

Analyse complète du dépôt avec Gitleaks afin de détecter les secrets exposés :

* clés API
* mots de passe
* tokens

### Analyse du conteneur

Analyse de l'image Docker avec Trivy afin de détecter :

* vulnérabilités système
* vulnérabilités dans les bibliothèques

### Génération du rapport

Un rapport de sécurité est généré automatiquement avec le statut de chaque analyse.

---

## Améliorations de sécurité implémentées

Les corrections suivantes ont été appliquées :

* suppression des secrets hardcodés
* utilisation de variables d'environnement
* mise à jour des dépendances vulnérables
* sécurisation du Dockerfile
* utilisation d'un utilisateur non-root dans le conteneur
* ajout de validation des entrées utilisateur
* ajout de protection contre les attaques par force brute
* ajout d'en-têtes de sécurité HTTP
* suppression des endpoints exposant des informations sensibles

---

## Configuration des variables d'environnement

Créer un fichier .env basé sur .env.example :

```
JWT_SECRET=votre_secret_securise
ADMIN_USER=admin
ADMIN_PASS=mot_de_passe_securise
NODE_ENV=production
```

---

## Exécution locale

Construction de l'image Docker :

```
docker build -t secure-app .
```

Exécution du conteneur :

```
docker run -p 3000:3000 secure-app
```

---

## Résultat

Le pipeline DevSecOps permet de garantir que :

* le code est sécurisé
* aucune vulnérabilité critique n'est présente
* aucun secret n'est exposé
* l'image Docker est sécurisée

Ce projet démontre l'importance de l'intégration de la sécurité dans le cycle CI/CD.
