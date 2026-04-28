# Base de données locale

Le projet utilise **PostgreSQL** en local pour le développement et **Supabase** (qui est aussi PostgreSQL) en production. La connexion se fait via **SQLModel/SQLAlchemy** dans les deux cas.

## Créer la base de données

```bash
createdb virtual_closet
```

## Vérifier la création

```bash
psql -l
```

Vous devriez voir `virtual_closet` dans la liste des bases de données.

## Puis lancer le serveur
```bash
 fastapi dev main.py
```

Précédemment: ~~Les tables vont se créer automatiquement sur la base de [SQLModel](https://github.com/IkuroMaira/the_virtual_closet.wiki.git).~~

Pour créer les tables dans la base de données locale, utiliser [Alembic](https://github.com/IkuroMaira/the_virtual_closet/wiki/BACK-%E2%80%90-Alembic:-Guide-des-migrations):
```
alembic upgrade head
```

Les tables vont se créer automatiquement grâce au fichier de migration: `f59dc9a46ba2_create_all_tables.py`. 

## Gestion des tables (en dev)

Au premier lancement en mode `dev`, les tables sont créées automatiquement à partir des modèles SQLModel.

En cas de problème avec la base de données locale, voici quelques commandes utiles.

Supprimer les tables existantes
```bash
psql -d virtual_closet -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```

## Ajouter des données dans la base de données

Pour ajouter des données développement dans la base de donnée. Après avoir lancer les commandes Alembic nécessaires, on va peupler la base de données avec des les fausses données d'un seed :
```
# dans le dossier server
python seed.py
```

## Architecture de connexion

```
database.py
├── ENV == 'dev'  → engine connecté à PostgreSQL local
│ 
└── ENV == 'prod' → engine connecté à PostgreSQL Supabase
```

## Fonctionnement dev / prod

Le projet utilise la variable d'environnement `ENV` pour déterminer l'environnement:

| Variable | Valeur | Comportement |
|----------|--------|--------------|
| `ENV`    | `dev`  | Connexion à PostgreSQL local (pour créer les tables où les mettre à jour utiliser Alembic) |
| `ENV`    | `prod` | Connexion à PostgreSQL Supabase, les tables existent déjà |

> Le SDK Supabase n'est pas utilisé. La connexion à Supabase se fait directement via l'URL PostgreSQL, comme pour la base locale.
