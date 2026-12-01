# TaskLab TWIN2 — Projet fil rouge

![Django CI](https://github.com/thetika434/Tp-filRouge/actions/workflows/tests.yml/badge.svg)

Application Django de gestion de tâches (liste, création, filtre par statut),
réalisée dans le cadre du TP fil rouge de Génie Logiciel (TWIN2).

**Membres du groupe :** KOBENAN YAWA RACHELLE, TOHOURI DJAJI YOHAN RUBEN ROCK, THETIKA JOSUE, KOUADIO CHRIST DAVID, KOBENAN VICTOIRE, KOFFI N'DA ETRAN YAN EMMANUEL

## Fonctionnalités

- Liste des tâches
- Création et modification d'une tâche (titre, description, statut, priorité)
- Filtre des tâches par statut
- Validation de la priorité (valeur comprise entre 1 et 3)
- Interface d'administration Django

## Installation

```bash
git clone https://github.com/thetika434/Tp-filRouge.git
cd Tp-filRouge
python -m venv .venv
# Windows PowerShell : .venv\Scripts\Activate.ps1
# Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
# Windows : copy .env.example .env  |  Linux/macOS : cp .env.example .env
python manage.py migrate
python manage.py runserver
```

Accès : http://127.0.0.1:8000/ ; administration : http://127.0.0.1:8000/admin/
(créer un compte avec `python manage.py createsuperuser` si besoin).

## Configuration

La configuration est lue à partir de variables d'environnement, stockées dans un
fichier `.env` à la racine du projet. Ce fichier n'est pas versionné : il contient
des valeurs propres à chaque machine et des secrets.

1. Copier le modèle :
   - Windows : `copy .env.example .env`
   - Linux/macOS : `cp .env.example .env`
2. Modifier les valeurs dans `.env` si nécessaire.

| Variable | Rôle | Valeur par défaut (dev) |
|---|---|---|
| `DEBUG` | Active le mode debug de Django (pages d'erreur détaillées). À mettre sur `False` en production. | `True` |
| `SECRET_KEY` | Clé secrète de Django, utilisée pour signer les sessions et les jetons. Doit être longue, aléatoire et gardée secrète. | `replace-me-with-a-long-random-secret` |
| `ALLOWED_HOSTS` | Liste des noms d'hôte autorisés à accéder à l'application, séparés par des virgules. | `127.0.0.1,localhost` |

Pour générer une vraie clé secrète :

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Ne jamais publier une clé `SECRET_KEY` de production, et toujours utiliser
`DEBUG=False` en production.

## Fichiers non versionnés

- `.env` : contient des secrets. Sur un dépôt public, ils seraient visibles de tous.
  On versionne seulement `.env.example`, qui liste les variables sans leurs vraies valeurs.
- `.venv` : environnement virtuel, lourd et propre à chaque machine. Il se recrée avec
  `pip install -r requirements.txt`.
- `db.sqlite3` : base de données locale avec des données propres à chaque développeur.
  Elle se recrée avec `python manage.py migrate`.

## Tests

```bash
python manage.py test
```

## Intégration continue

Les tests sont lancés automatiquement par GitHub Actions (workflow `Django CI`,
fichier `.github/workflows/tests.yml`) à chaque push et à chaque pull request.
Le badge en haut de ce fichier indique l'état de la dernière exécution.

Historique des exécutions :
https://github.com/thetika434/Tp-filRouge/actions/workflows/tests.yml

## Workflow Git

- La branche `main` contient la version stable du projet.
- Chaque fonctionnalité est développée dans une branche `feature/...`, puis fusionnée
  dans `main` via une pull request.
- La CI doit être verte avant la fusion.

## Versions

Dernière version : **v1.1.0** (voir l'onglet *Releases* du dépôt).