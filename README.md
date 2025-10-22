![airflow_logo](img/airflowlogo-68f745fa29d15211578153.webp)

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-3.1-red.svg)](https://airflow.apache.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange.svg)](https://scikit-learn.org/stable/)
[![Flask](https://img.shields.io/badge/Flask-latest-lightgrey.svg)](https://flask.palletsprojects.com/)
![MailCatcher](https://img.shields.io/badge/MailCatcher-latest-yellow.svg)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)


# Déploiement d’un environnement Apache Airflow et automatisation ETL


Projet pédagogique montrant une pipeline ML orchestrée avec Apache Airflow.  
Le pipeline charge un CSV, pré-traite les données, entraîne un modèle de régression logistique, sauvegarde le modèle et expose une API Flask pour l'utiliser. Interception des mails via MailCatcher.

## Structure importante du projet
- `airflow/` : répertoire utilisé comme AIRFLOW_HOME par le projet.
  - `dags/` : contiendra les DAGs (ici `main.py`, `Flask_API.py`) et les données (`data/advertising.csv`).
  - `working_data/` : fichiers intermédiaires (pickles).
  - `model/` : modèle entraîné (`model.sav` ou pickle).
  - `logs/` : logs Airflow.
- `airflow/dags/src/model_development.py` : code des tâches (fonctions) utilisées par le DAG :
  - load_data()
  - data_preprocessing()
  - separate_data_outputs()
  - build_model()
  - load_model()
- `requirements.txt` : dépendances Python.

## Objectif et fonctionnement (focus Airflow)
Le projet illustre un DAG Airflow composé de tâches Python qui s'enchaînent pour :
1. Charger les données CSV (`load_data`) et les sauvegarder en pickle dans `airflow/working_data`.
2. Prétraiter (split / scaling) et sauvegarder jeux train/test (`data_preprocessing`).
3. Optionnellement séparer les sorties pour la composition du DAG (`separate_data_outputs`).
4. Entraîner un modèle de régression logistique et le persister dans `airflow/model` (`build_model`).
5. Charger le modèle et exécuter une prédiction de test (`load_model`).

Airflow orchestre ces étapes : chaque tâche du DAG appelle les fonctions ci‑dessus. Vous utilisez l'UI Airflow (Webserver) pour visualiser le DAG, déclencher des runs, consulter l'ordre d'exécution et les logs détaillés dans `airflow/logs`.

Les mails envoyés lors de l'exécution des tâches seront interceptés par MailCatcher et visibles grâce à son UI.

## Pré-requis
- Linux (projet réalisé sous WSL *Ubuntu-24.04*)
- Python 3.10+
- pip

## Installation et exécution
1. Cloner / placer le projet et se placer à la racine (`/home/user/tuto_airflow/tuto_airflow`).
2. Créer et activer un environnement virtuel :
   - python3 -m venv .venv
   - source .venv/bin/activate
3. Installer les dépendances :
   - pip install --upgrade pip
   - pip install -r requirements.txt
4. Définir AIRFLOW_HOME sur le dossier `airflow` du projet (important pour que le projet utilise ses répertoires internes) :
   - export AIRFLOW_HOME="$(pwd)/airflow"
5. Initialiser la base Airflow et créer un utilisateur (une fois) :
   - airflow db init
   - airflow users create --username admin --firstname Admin --lastname User --role Admin --email admin@example.com
6. Installer MailCatcher (console Bash):
    - `sudo apt update`
    - `sudo apt install -y ruby ruby-dev build-essential libsqlite3-dev`
    - `sudo gem install mailcatcher`
    - Démarrer avec `mailcatcher`
    - Accéder à l'UI http://127.0.0.1:1080/#
7. Démarrer Airflow : `airflow standalone` (ouvre webserver & scheduler)
   - Accéder à l'UI : http://localhost:8080
8. Dans l'UI :

   - Créer une connexion **smtp_default** :
       - ID de connexion : smtp_default
       - Type de connexion : SMTP
       - Hôte : localhost
       - Port : 1025
       - Champs JSON : {"disable_tls": true, "disable_ssl": true, "from_email": "airflow@example.com"}

![connexion_smtp_default_1](img/connexion_smtp_default_1.PNG)
![connexion_smtp_default_2](img/connexion_smtp_default_2.PNG)

   - Activer et déclencher le DAG correspondant (regarder les `dag_id` définis dans `airflow/dags/main.py`).
   - Consulter les logs dans l'UI ou dans `airflow/logs/`.

Commande CLI utile pour tester / déclencher :
- Lister les DAGs : `airflow dags list`
- Déclencher un DAG : `airflow dags trigger <dag_id>`
- Lister les tâches d'un DAG : `airflow tasks list <dag_id>`
- Tester une tâche localement : `airflow tasks test <dag_id> <task_id> <execution_date>`


## Fichiers générations et emplacements
- Données source : `airflow/dags/data/advertising.csv`
- Pickles intermédiaires : `airflow/working_data/*.pkl`
- Modèle entraîné : `airflow/model/<nom_du_modele>` (ex : `model.sav`)

## Conseils et bonnes pratiques
- Toujours activer l'environnement virtuel avant d'utiliser/installer des paquets.
- Garder `AIRFLOW_HOME` pointant vers le répertoire `airflow/` du projet pour éviter d'utiliser une instance Airflow globale.
- Surveiller les logs dans l'UI pour diagnostiquer les erreurs de tâches.

## Dépannage rapide
- Si Airflow ne démarre pas : vérifier la variable `AIRFLOW_HOME` et que la DB a été init (`airflow db init`). Si nécessaire, essayer `airflow db reset`.
- Erreurs de dépendances : réinstaller `pip install -r requirements.txt` dans l'environnement activé.
- Logs des tâches : `airflow/logs/<dag_id>/...` ou via l'UI Airflow.

## Licence
Voir `LICENSE`.