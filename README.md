# WebTV

Application de bureau de partage de vidéos, réalisée en équipe dans le cadre du cours **IFT2935 – Bases de données** à l'Université de Montréal (hiver 2024).

Le cœur du projet est la conception d'une base de données relationnelle complète (modèle, contraintes, déclencheurs et requêtes) sous **SQL Server**, exploitée par une interface graphique en **Python / Tkinter**.

![WebTV](src/images/WebTV.png)

## Fonctionnalités

- Inscription et connexion des membres
- Accueil avec catalogue de vidéos, recherche et filtres
- Page de visionnement des vidéos
- Profil membre et catégories favorites
- Espace administrateur : consultation des membres et des fichiers

## Base de données

Le schéma (`db/LDD_LMD.sql`) modélise les administrateurs, membres, thèmes, fichiers vidéo et mots-clés, ainsi que l'historique des recherches et des visionnements.

| Fichier | Contenu |
|---|---|
| `db/LDD_LMD.sql` | Création du schéma (LDD) et données de départ (LMD) |
| `db/T- SQL.sql` | Déclencheurs et logique T-SQL |
| `db/requete.sql` | Requêtes d'interrogation |

## Technologies

- Python 3.12, Tkinter, Pillow
- Microsoft SQL Server (T-SQL), pyodbc et ODBC Driver 18

## Lancer le projet

1. Démarrer une instance SQL Server et exécuter les scripts du dossier `db/` dans l'ordre ci-dessus.
2. Ajuster les paramètres de connexion dans `src/connectBDD.py`.
3. Installer les dépendances et lancer l'application :

```bash
git clone https://github.com/hugdesousa/IFT2935.git
cd IFT2935
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python src/main.py
```

## Équipe

- Hugo de Sousa ([@hugdesousa](https://github.com/hugdesousa))
- [@peterhadddad](https://github.com/peterhadddad)
