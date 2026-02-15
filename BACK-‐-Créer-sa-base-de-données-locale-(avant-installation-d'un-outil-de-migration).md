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

Les tables vont se créer automatiquement sur la base de [SQLModel](https://github.com/IkuroMaira/the_virtual_closet.wiki.git).

## Gestion des tables (en dev)

Au premier lancement en mode `dev`, les tables sont créées automatiquement à partir des modèles SQLModel.

Si vous modifiez les modèles (ajout/suppression de colonnes), les tables existantes ne sont pas mises à jour automatiquement. En attendant la mise en place d'un outil de migration, il faut :

1. Supprimer les tables existantes
```bash
psql -d virtual_closet -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```

2. Relancer l'application pour recréer les tables
```bash
fastapi dev main.py
```

## Architecture de connexion

```
database.py
├── ENV == 'dev'  → engine connecté à PostgreSQL local
│   └── create_db_and_tables() : crée les tables au démarrage
└── ENV == 'prod' → engine connecté à PostgreSQL Supabase
```

## Fonctionnement dev / prod

Le projet utilise la variable d'environnement `ENV` pour déterminer l'environnement :

| Variable | Valeur | Comportement |
|----------|--------|--------------|
| `ENV`    | `dev`  | Connexion à PostgreSQL local, création automatique des tables au démarrage |
| `ENV`    | `prod` | Connexion à PostgreSQL Supabase, les tables existent déjà |

> Le SDK Supabase n'est pas utilisé. La connexion à Supabase se fait directement via l'URL PostgreSQL, comme pour la base locale.
