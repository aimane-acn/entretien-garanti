
# Entretien Garanti — AI Job Application Agent

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-8A2BE2?style=for-the-badge)
![LLM](https://img.shields.io/badge/Generative%20AI-412991?style=for-the-badge)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)

## 📌 Présentation du projet

**Entretien Garanti** est un prototype d'agent intelligent conçu pour automatiser et optimiser le processus de recherche d'emploi et de candidature.

La plateforme combine l'analyse intelligente de CV, la collecte d'offres d'emploi multi-sources, le matching entre les profils des candidats et les offres disponibles, ainsi que la génération de lettres de motivation personnalisées à l'aide de modèles de langage (LLM).

L'objectif est de centraliser les différentes étapes du processus de candidature, depuis l'analyse du profil du candidat jusqu'au suivi des candidatures et à l'obtention d'un premier entretien.

Le projet repose sur une architecture modulaire associant un backend FastAPI, une base de données PostgreSQL, une interface React et des composants d'intelligence artificielle et de traitement automatique du langage naturel (NLP).

Ce projet a été réalisé dans le cadre du Master en Analytique des Données et Intelligence Artificielle (ADIA) à l'Université Ibn Zohr — Faculté des Sciences d'Agadir.

---

## 🎯 Objectifs du projet

### 1. Analyse intelligente de CV

- Importer des CV aux formats PDF et DOCX.
- Extraire automatiquement les informations professionnelles.
- Identifier les compétences techniques et linguistiques.
- Extraire les expériences professionnelles et les formations.
- Transformer les informations extraites en profils structurés.
- Valider les données à l'aide de schémas Pydantic.

### 2. Collecte et traitement des offres d'emploi

- Centraliser les offres provenant de plusieurs plateformes.
- Collecter et normaliser les informations des offres.
- Détecter et supprimer les offres dupliquées.
- Optimiser les requêtes grâce à des mécanismes de cache.
- Prendre en compte les directives robots.txt.
- Assurer une gestion robuste des erreurs de collecte.

### 3. Intelligence artificielle et matching

- Comparer les compétences du candidat aux exigences des offres.
- Calculer un score de pertinence candidat-offre.
- Identifier les opportunités adaptées au profil.
- Générer des lettres de motivation personnalisées à l'aide de LLM.
- Exploiter les informations du CV et de l'offre pour contextualiser les documents générés.

### 4. Gestion et suivi des candidatures

- Centraliser les candidatures dans une interface unique.
- Suivre l'évolution des statuts.
- Consulter l'historique des candidatures.
- Gérer les documents générés.
- Appliquer une logique d'arrêt du processus automatisé.

### 5. Développement et déploiement

- Développer une API REST modulaire et sécurisée.
- Concevoir une interface utilisateur moderne et responsive.
- Assurer la persistance des données avec PostgreSQL.
- Conteneuriser les services avec Docker.
- Faciliter la collaboration et la maintenance du projet.

---

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Développement backend et intelligence artificielle |
| FastAPI | Développement de l'API REST |
| React | Interface utilisateur interactive |
| Vite | Environnement de développement frontend |
| Tailwind CSS | Design responsive de l'interface |
| PostgreSQL | Stockage des utilisateurs, profils, offres et candidatures |
| SQLAlchemy | Mapping objet-relationnel et gestion des transactions |
| Alembic | Gestion des migrations de la base de données |
| Pydantic | Validation et structuration des données |
| spaCy | Traitement automatique du langage naturel |
| scikit-learn | Traitement des données et matching |
| LLM | Analyse intelligente et génération de documents |
| pdfplumber | Extraction du contenu des CV PDF |
| python-docx | Extraction du contenu des documents Word |
| Camoufox | Collecte de données web |
| JWT | Authentification et gestion des sessions |
| bcrypt | Hachage sécurisé des mots de passe |
| Docker & Docker Compose | Conteneurisation et déploiement |
| Pytest | Tests unitaires et d'intégration |
| Git / GitHub | Gestion de versions et collaboration |

---

## 🏗️ Architecture globale

L'application repose sur une architecture modulaire séparant l'interface utilisateur, les services backend, les composants d'intelligence artificielle et la couche de persistance.

```mermaid
flowchart TB
    U["Utilisateur / Candidat"]

    subgraph Frontend["Frontend — React / Vite / Tailwind CSS"]
        UI["Interface utilisateur"]
        Dashboard["Dashboard & Historique"]
        Profile["Profil & Importation du CV"]
    end

    subgraph Backend["Backend — FastAPI"]
        API["API REST"]
        Auth["Authentification JWT"]
        CV["Analyse NLP du CV"]
        Jobs["Collecteur d'offres E5"]
        Match["Matching candidat-offre"]
        LLM["Génération de documents par LLM"]
        Tracking["Suivi des candidatures"]
    end

    DB[("PostgreSQL")]
    Sources["Sources d'offres d'emploi"]
    AI["Services LLM"]

    U --> UI
    UI --> Dashboard
    UI --> Profile
    UI --> API

    API --> Auth
    API --> CV
    API --> Jobs
    API --> Match
    API --> LLM
    API --> Tracking

    Sources --> Jobs
    CV --> Match
    Jobs --> Match
    Match --> LLM
    AI <--> LLM
    LLM --> Tracking

    Auth <--> DB
    CV <--> DB
    Jobs <--> DB
    Match <--> DB
    Tracking <--> DB
```

### Composants de l'architecture

| Couche | Technologie | Responsabilité |
|---|---|---|
| Présentation | React, Vite, Tailwind CSS | Interface utilisateur et navigation |
| API | FastAPI | Communication entre le frontend et les services |
| Sécurité | JWT, bcrypt | Authentification et protection des comptes |
| Intelligence artificielle | NLP, LLM, scikit-learn | Analyse de CV, matching et génération |
| Collecte de données | Requests, Camoufox | Ingestion des offres d'emploi |
| Persistance | PostgreSQL, SQLAlchemy | Stockage et gestion des données |
| Déploiement | Docker Compose | Exécution et isolation des services |

---

## 🔄 Pipeline de traitement

Le processus de traitement commence par l'importation du CV et se poursuit jusqu'au suivi des candidatures.

```mermaid
flowchart TD
    A["Importation du CV PDF / DOCX"]
    B["Extraction du contenu"]
    C["Analyse NLP & LLM"]
    D["Profil candidat structuré"]
    E["Collecte des offres d'emploi"]
    F["Nettoyage & Déduplication"]
    G["Matching candidat-offre"]
    H["Score de pertinence"]
    I["Sélection des offres"]
    J["Génération de lettre de motivation"]
    K["Gestion des candidatures"]
    L["Suivi des statuts"]
    M["Premier entretien"]

    A --> B --> C --> D
    E --> F
    D --> G
    F --> G
    G --> H --> I --> J --> K --> L --> M
```

### Étapes du pipeline

| Étape | Description |
|---|---|
| Extraction | Récupération du contenu des CV PDF et DOCX |
| Structuration | Transformation des informations en données exploitables |
| Collecte | Récupération des offres d'emploi multi-sources |
| Nettoyage | Normalisation et suppression des doublons |
| Matching | Comparaison du profil avec les exigences des offres |
| Génération | Création de lettres de motivation personnalisées |
| Suivi | Gestion de l'historique et des statuts des candidatures |

---

## 📂 Structure du projet

```text
Entretien-Garanti-AI-Job-Application-Agent/
│
├── .gitignore
├── .env.example
├── docker-compose.yml
├── README.md
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   │
│   ├── app/
│   │   ├── main.py
│   │   │
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── routers/
│   │   │
│   │   ├── services/
│   │   │   ├── collecteur_offres.py
│   │   │   └── camoufox_client.py
│   │   │
│   │   ├── nlp/
│   │   │   ├── parser/
│   │   │   └── schemas/
│   │   │
│   │   └── utils/
│   │
│   └── tests/
│       └── test_collecteur_offres.py
│
└── frontend/
    └── Interface utilisateur React
```

### Organisation du backend

| Dossier | Responsabilité |
|---|---|
| `core/` | Configuration globale, JWT et sécurité |
| `database/` | Connexion PostgreSQL, sessions et transactions |
| `models/` | Modèles ORM SQLAlchemy |
| `schemas/` | Validation des données avec Pydantic |
| `routers/` | Endpoints de l'API REST |
| `services/` | Logique métier, collecte, matching et LLM |
| `nlp/parser/` | Extraction et traitement du contenu des CV |
| `nlp/schemas/` | Schémas des profils extraits |
| `utils/` | Fonctions utilitaires transversales |
| `tests/` | Tests automatisés |

---

## 🧠 Fonctionnalités principales

### 1. Authentification et sécurité

Le système d'authentification permet de gérer les comptes utilisateurs et de sécuriser l'accès aux fonctionnalités de la plateforme.

- Inscription et connexion.
- Authentification par tokens JWT.
- Hachage des mots de passe avec bcrypt.
- Validation des données entrantes.
- Protection des routes privées.
- Gestion sécurisée des variables d'environnement.

### 2. Analyse intelligente des CV

Le module NLP transforme les documents non structurés en profils candidats exploitables.

Les informations traitées comprennent notamment :

- Informations personnelles et professionnelles.
- Compétences techniques.
- Compétences linguistiques.
- Expériences professionnelles.
- Formations et diplômes.

Le processus combine l'extraction documentaire, le nettoyage du texte, les modèles de langage et la validation structurée des résultats.

### 3. Collecteur d'offres multi-sources — Module E5

Le module E5 est chargé de centraliser les offres d'emploi provenant de différentes plateformes.

| Source | Méthode de collecte |
|---|---|
| Rekrute.com | Requêtes HTTP et gestion des erreurs |
| Emploi.ma | Collecte de pages web avec Camoufox |
| LinkedIn Jobs | Collecte de données d'emploi selon les accès autorisés |
| Données de démonstration | Fichier local `data/offres_demo.json` |

Le module comprend également :

- Normalisation des données collectées.
- Déduplication des offres par SHA-256.
- Gestion des erreurs et des tentatives de reconnexion.
- Vérification des directives robots.txt.
- Cache avec durée de validité (TTL).
- Données de démonstration en cas d'indisponibilité des sources.

Principaux composants :

- `collecteur_offres.py`
- `camoufox_client.py`
- Fonctions de vérification robots.txt.
- Mécanismes de cache.

### 4. Matching intelligent candidat-offre

Le moteur de matching compare les informations du profil candidat avec les caractéristiques des offres collectées.

Les critères de comparaison peuvent inclure :

- Compétences techniques.
- Niveau de formation.
- Expériences professionnelles.
- Domaine d'activité.
- Localisation.
- Exigences spécifiques de l'offre.

Un score de pertinence permet de classer les offres selon leur adéquation avec le profil du candidat.

### 5. Génération de lettres de motivation par LLM

Le module de génération exploite les informations du candidat et de l'offre sélectionnée pour produire une lettre de motivation contextualisée.

```mermaid
flowchart LR
    A["Profil candidat"] --> C["Construction du prompt"]
    B["Offre d'emploi"] --> C
    C --> D["Modèle LLM"]
    D --> E["Lettre personnalisée"]
    E --> F["Validation utilisateur"]
```

Objectifs :

- Adapter le contenu à chaque offre.
- Valoriser les compétences pertinentes.
- Réduire le temps consacré à la rédaction.
- Produire des documents personnalisés.
- Permettre la vérification du contenu avant utilisation.

### 6. Suivi des candidatures

Le système centralise les informations relatives aux candidatures afin de faciliter leur gestion.

- Historique des candidatures.
- Consultation des offres sélectionnées.
- Suivi des statuts.
- Gestion des documents générés.
- Tableau de bord utilisateur.
- Logique d'arrêt du processus automatisé.

---

## 🗄️ Base de données

La plateforme utilise PostgreSQL comme système de gestion de base de données relationnelle.

SQLAlchemy assure la communication entre les services backend et la base de données, tandis qu'Alembic permet de gérer l'évolution du schéma.

### Principales entités

| Entité | Description |
|---|---|
| `UTILISATEURS` | Comptes utilisateurs |
| `PROFILS` | Informations et profils des candidats |
| `OFFRES` | Offres d'emploi collectées |
| `MATCHING_RESULTATS` | Résultats du matching candidat-offre |
| `CANDIDATURES` | Historique et statuts des candidatures |
| `FORMULES` | Formules d'utilisation de la plateforme |
| `UTILISATION_FORMULES` | Suivi de l'utilisation des formules |

### Relations conceptuelles

```mermaid
erDiagram
    FORMULES ||--o{ UTILISATEURS : associe
    UTILISATEURS ||--o{ PROFILS : possede
    UTILISATEURS ||--o{ UTILISATION_FORMULES : utilise
    FORMULES ||--o{ UTILISATION_FORMULES : concerne
    PROFILS ||--o{ MATCHING_RESULTATS : genere
    OFFRES ||--o{ MATCHING_RESULTATS : compare
    UTILISATEURS ||--o{ CANDIDATURES : effectue
    OFFRES ||--o{ CANDIDATURES : concerne
```

---

## 💻 Interface utilisateur

Le frontend est développé avec React, Vite et Tailwind CSS afin de proposer une interface moderne, responsive et interactive.

### Principales interfaces

| Interface | Fonctionnalité |
|---|---|
| Home | Présentation de la plateforme |
| Sign Up | Création d'un compte utilisateur |
| Login | Authentification |
| Dashboard | Vue globale de l'activité |
| Profile | Gestion du profil candidat |
| Upload CV | Importation et analyse du CV |
| Offers | Consultation des offres d'emploi |
| History | Historique des candidatures |
| Documents | Consultation des documents générés |

L'interface prend également en charge l'internationalisation en français et en anglais.

---

## ⚙️ Prérequis

Avant de lancer le projet, assurez-vous de disposer des outils suivants :

- Python 3.11
- Node.js et npm
- Docker
- Docker Compose
- PostgreSQL
- Git
- Clé API d'un fournisseur LLM pour les fonctionnalités concernées

---

## 📥 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/aimane-acn/Entretien-Garanti-AI-Job-Application-Agent.git

cd Entretien-Garanti-AI-Job-Application-Agent
```

### 2. Configurer les variables d'environnement

Créer un fichier `.env` à partir du fichier `.env.example`.

Sous Linux ou macOS :

```bash
cp .env.example .env
```

Sous Windows PowerShell :

```powershell
Copy-Item .env.example .env
```

Configurer ensuite les identifiants PostgreSQL, la clé secrète de l'application et les éventuelles clés API des services LLM.

> Ne jamais publier le fichier `.env`, les mots de passe, les tokens d'authentification ou les clés API sur GitHub.

---

## 🚀 Démarrage rapide

### Option A — Avec Docker Compose (recommandé)

Le backend est conteneurisé afin de faciliter l'installation des dépendances Python et des composants nécessaires à la collecte des offres.

Lancer les services :

```bash
docker compose up --build -d
```

Vérifier leur état :

```bash
docker compose ps
```

Consulter les logs :

```bash
docker compose logs -f
```

Le Dockerfile du backend installe les dépendances Python et le navigateur Camoufox.

La configuration Docker Compose prévoit également une mémoire partagée adaptée aux processus navigateur.

Dans Docker, la variable `DATABASE_URL` doit utiliser le nom du service `db` et le port `5432`.

### Accès aux services

| Service | URL |
|---|---|
| Backend FastAPI | http://localhost:8000 |
| Vérification de l'API | http://localhost:8000/health |
| Documentation Swagger | http://localhost:8000/docs |
| Documentation ReDoc | http://localhost:8000/redoc |

La réponse attendue pour la vérification de l'API est :

```json
{
  "status": "ok"
}
```

---

### Option B — Exécution locale du backend

#### 1. Démarrer PostgreSQL

```bash
docker compose up -d db
```

#### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

Sous Windows PowerShell :

```powershell
.\.venv\Scripts\Activate.ps1
```

Sous Linux ou macOS :

```bash
source .venv/bin/activate
```

#### 3. Installer les dépendances

```bash
pip install -r backend/requirements.txt
```

Installer les composants navigateur nécessaires :

```bash
python -m camoufox fetch
```

#### 4. Configurer la connexion PostgreSQL

Pour une exécution locale sous Windows, utiliser le port PostgreSQL exposé par Docker.

```powershell
$env:DATABASE_URL = "postgresql+psycopg2://<user>:<password>@localhost:5433/entretien_garanti"
```

Remplacer `<user>` et `<password>` par les identifiants définis dans le fichier `.env`.

#### 5. Lancer le backend

```bash
cd backend

uvicorn app.main:app --reload
```

L'API est accessible à l'adresse :

```text
http://localhost:8000
```

---

### Option C — Lancer le frontend React

Depuis la racine du projet :

```bash
cd frontend

npm install

npm run dev
```

L'interface est généralement accessible à l'adresse :

```text
http://localhost:5173
```

Vérifier l'URL affichée par Vite dans le terminal.

---

## 🔌 API REST

L'API FastAPI fournit les endpoints nécessaires à la communication entre le frontend, les services métier et la base de données.

### Principales catégories

| Catégorie | Responsabilité |
|---|---|
| Authentification | Inscription, connexion et gestion du compte |
| CV | Importation et analyse des documents |
| Profil | Gestion des informations du candidat |
| Offres | Collecte et consultation des offres d'emploi |
| Matching | Calcul des scores de pertinence |
| Candidatures | Gestion et suivi des candidatures |
| Documents | Génération et consultation des documents |

La liste complète des endpoints disponibles est accessible depuis Swagger :

[http://localhost:8000/docs](http://localhost:8000/docs)

---

## 🔐 Vérification de l'authentification

### 1. Créer un compte

Endpoint :

```http
POST /api/v1/auth/register
```

Exemple de requête :

```json
{
  "email": "test@example.com",
  "password": "motdepasse123",
  "full_name": "Test"
}
```

Réponse attendue :

```text
201 Created
```

### 2. Se connecter

Endpoint :

```http
POST /api/v1/auth/login
```

Utiliser le formulaire OAuth2 avec :

- `username` : adresse e-mail.
- `password` : mot de passe.

La réponse contient un token d'accès JWT dans le champ `access_token`.

### 3. Accéder au profil authentifié

Dans Swagger, cliquer sur **Authorize**, puis renseigner les identifiants ou le token selon le mécanisme proposé.

Endpoint :

```http
GET /api/v1/auth/me
```

La réponse doit contenir les informations de l'utilisateur authentifié.

---

## 🔧 Configuration

Les paramètres sensibles sont centralisés dans les variables d'environnement.

| Variable | Description |
|---|---|
| `SECRET_KEY` | Clé secrète utilisée pour la sécurité de l'application |
| `DATABASE_URL` | URL de connexion PostgreSQL |
| `POSTGRES_USER` | Nom de l'utilisateur PostgreSQL |
| `POSTGRES_PASSWORD` | Mot de passe PostgreSQL |
| `POSTGRES_DB` | Nom de la base de données |
| Clés API LLM | Identifiants des services de modèles de langage |

Consulter le fichier `.env.example` pour connaître les variables effectivement prises en charge par le projet.

---

## 🧪 Tests et validation

Le projet utilise Pytest pour vérifier le fonctionnement des composants backend.

### Exécuter les tests du collecteur E5

Depuis la racine du projet :

```bash
python -m pytest backend/tests/test_collecteur_offres.py -v
```

### Exécuter les tests du backend

```bash
python -m pytest backend/tests/ -v
```

### Principaux points de validation

- Authentification des utilisateurs.
- Validation des données entrantes.
- Extraction et structuration des CV.
- Collecte des offres d'emploi.
- Normalisation et déduplication.
- Gestion des erreurs.
- Communication avec PostgreSQL.
- Intégration entre les composants backend.

---

## 🐛 Résolution des problèmes

| Problème | Solution recommandée |
|---|---|
| L'API ne démarre pas | Vérifier les logs du backend et les dépendances |
| PostgreSQL inaccessible | Vérifier les identifiants, le port et `DATABASE_URL` |
| Erreur d'authentification | Vérifier le token JWT et la configuration |
| Erreur lors de l'analyse du CV | Vérifier le format et le contenu du document |
| Collecteur indisponible | Vérifier les logs, les accès autorisés et les données de démonstration |
| Erreur liée au navigateur | Vérifier l'installation des composants Camoufox |
| Génération LLM indisponible | Vérifier les clés API et la configuration du fournisseur |
| Frontend inaccessible | Vérifier le serveur Vite et les dépendances npm |
| Erreur de communication frontend/backend | Vérifier l'URL de l'API et la configuration CORS |

Commandes Docker utiles :

```bash
docker compose ps

docker compose logs -f

docker compose restart

docker compose down
```

---

## 📸 Captures d'écran

Les captures d'écran de l'application peuvent être ajoutées dans le dossier `docs/screenshots/`.

Décommenter les tableaux suivants après avoir ajouté les images correspondantes.

<!--

| Page d'accueil | Dashboard |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Dashboard](docs/screenshots/dashboard.png) |

| Analyse de CV | Offres d'emploi |
|---|---|
| ![CV Analysis](docs/screenshots/cv-analysis.png) | ![Job Offers](docs/screenshots/offers.png) |

| Historique des candidatures | Documents générés |
|---|---|
| ![History](docs/screenshots/history.png) | ![Documents](docs/screenshots/documents.png) |

-->

---

## 🤝 Organisation de l'équipe

Le projet est organisé autour de plusieurs pôles de compétences complémentaires.

| Pôle | Dossiers concernés | Responsabilités |
|---|---|---|
| Authentification & Sécurité | `core/`, `routers/auth.py` | Inscription, connexion, JWT et sécurité |
| Base de données | `models/`, `database/` | Modèles ORM, relations et migrations |
| NLP & Analyse de CV | `nlp/parser/`, `nlp/schemas/` | Extraction et structuration des profils |
| Collecte des offres — E5 | `services/` | Ingestion multi-sources, cache et déduplication |
| IA, Matching & LLM | `services/` | Score de pertinence et génération de documents |
| API & Orchestration | `routers/`, `main.py` | Routes REST et coordination des services |
| Frontend | `frontend/` | Interface utilisateur et suivi des candidatures |

Cette organisation favorise le développement collaboratif, la séparation des responsabilités et l'intégration progressive des différentes fonctionnalités.

---

## 🔮 Perspectives d'amélioration

### Intelligence artificielle

- Amélioration du matching sémantique candidat-offre.
- Exploitation d'embeddings pour la comparaison des profils.
- Recommandations personnalisées de compétences.
- Génération de documents adaptés à différents secteurs.
- Assistance à la préparation des entretiens.

### Data Engineering

- Intégration de nouvelles sources d'offres autorisées.
- Automatisation des pipelines de collecte.
- Amélioration des mécanismes de cache.
- Enrichissement et classification des offres.
- Mise en place de traitements asynchrones.

### Architecture et déploiement

- Intégration de Redis pour la gestion des tâches asynchrones.
- Mise en place d'un pipeline CI/CD.
- Déploiement sur une infrastructure cloud.
- Monitoring et centralisation des logs.
- Amélioration de la scalabilité des services.

### Expérience utilisateur

- Notifications personnalisées.
- Statistiques avancées sur les candidatures.
- Recommandations d'offres en temps réel.
- Gestion avancée des documents professionnels.

---

## 👥 Contributeurs

Ce projet a été réalisé en collaboration dans le cadre du Master en Analytique des Données et Intelligence Artificielle (ADIA).

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/aimane-acn">
        <img src="https://github.com/aimane-acn.png" width="100" alt="Aimane Achibane"/>
        <br />
        <sub><b>Aimane Achibane</b></sub>
      </a>
      <br />
      <sub>@aimane-acn</sub>
    </td>
    <td align="center">
      <a href="https://github.com/aitsmainabderrahim">
        <img src="https://github.com/aitsmainabderrahim.png" width="100" alt="Abderrahim Ait Smain"/>
        <br />
        <sub><b>Abderrahim Ait Smain</b></sub>
      </a>
      <br />
      <sub>@aitsmainabderrahim</sub>
    </td>
    <td align="center">
      <a href="https://github.com/charaf226">
        <img src="https://github.com/charaf226.png" width="100" alt="Charaf Eddine Bathahi"/>
        <br />
        <sub><b>Charaf Eddine Bathahi</b></sub>
      </a>
      <br />
      <sub>@charaf226</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/AsmaeAalikane">
        <img src="https://github.com/AsmaeAalikane.png" width="100" alt="Asmae Aalikane"/>
        <br />
        <sub><b>Asmae Aalikane</b></sub>
      </a>
      <br />
      <sub>@AsmaeAalikane</sub>
    </td>
    <td align="center">
      <a href="https://github.com/AYAT8">
        <img src="https://github.com/AYAT8.png" width="100" alt="AYAT8"/>
        <br />
        <sub><b>AYAT8</b></sub>
      </a>
      <br />
      <sub>@AYAT8</sub>
    </td>
    <td align="center">
      <a href="https://github.com/Agbiaa">
        <img src="https://github.com/Agbiaa.png" width="100" alt="Agbiaa"/>
        <br />
        <sub><b>Agbiaa</b></sub>
      </a>
      <br />
      <sub>@Agbiaa</sub>
    </td>
  </tr>
</table>

[Voir l'ensemble des contributions](https://github.com/aimane-acn/Entretien-Garanti-AI-Job-Application-Agent/graphs/contributors)

---

## 🎓 Contexte académique

- **Université :** Université Ibn Zohr
- **Établissement :** Faculté des Sciences d'Agadir
- **Formation :** Master en Analytique des Données et Intelligence Artificielle (ADIA)
- **Niveau :** Master 2
- **Année universitaire :** 2026-2027
- **Type de projet :** Projet académique collaboratif

---

## ⚠️ Utilisation responsable

Entretien Garanti est un prototype développé à des fins académiques, éducatives et expérimentales.

L'utilisation de la plateforme doit respecter :

- La confidentialité des données personnelles.
- Les conditions d'utilisation des plateformes d'emploi.
- Les directives robots.txt et les limites de requêtes.
- La sécurité des informations et des identifiants.
- La validation humaine des documents et des candidatures.

Le projet vise à faciliter le processus de recherche d'emploi, sans garantir l'obtention effective d'un entretien ou d'un emploi.

---

## 🏷️ Topics

[python](https://github.com/topics/python) ·
[fastapi](https://github.com/topics/fastapi) ·
[react](https://github.com/topics/react) ·
[postgresql](https://github.com/topics/postgresql) ·
[artificial-intelligence](https://github.com/topics/artificial-intelligence) ·
[ai-agent](https://github.com/topics/ai-agent) ·
[nlp](https://github.com/topics/nlp) ·
[llm](https://github.com/topics/llm) ·
[generative-ai](https://github.com/topics/generative-ai) ·
[machine-learning](https://github.com/topics/machine-learning) ·
[web-scraping](https://github.com/topics/web-scraping) ·
[data-engineering](https://github.com/topics/data-engineering) ·
[docker](https://github.com/topics/docker) ·
[job-search](https://github.com/topics/job-search) ·
[automation](https://github.com/topics/automation)

---

<p align="center">
  Développé dans le cadre d'un projet académique en Intelligence Artificielle,
  Data Engineering et Développement Full Stack.
</p>

<p align="center">
  <b>Entretien Garanti — AI Job Application Agent</b>
</p>
