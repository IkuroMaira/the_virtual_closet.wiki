# Installer Alembic : Guide des migrations

Nous souhaitons rendre le changement des modèles plus simple. Alembic va aider à gérer toutes les modifications apportées aux classes des modèles sans avoir à supprimer la base de donnée. Alembic va générer un fichier de migration qui modifiera la base de données.

## Pré-requis

  - Avoir le venv activé : source .venv/bin/activate
  - Avoir PostgreSQL lancé
  - vérifier dans son .env que DATABASE_LOCAL pointe vers la base de données (locale dans un premier temps)
  - Être dans le dossier server/

## Commandes essentielles

### Appliquer les migrations (mettre la BDD à jour)

```bash
alembic upgrade head
```
C'est la commande que tu utiliseras le plus souvent, notamment après un git pull si de nouvelles migrations ont été ajoutées.

### Créer une nouvelle migration

Après avoir modifié un modèle (ajout/suppression de champ, nouvelle table, etc.) :
```
alembic revision --autogenerate -m "description du changement"
```
Un fichier est généré automatiquement dans alembic/versions/. Et les révisions proviennent des modèles. Vérifie toujours son contenu avant de l'appliquer, le flag `--autogenerate` n'est pas infaillible.
Le flag `-m`permet comme les commits d'ajouter un message.

Puis applique-la :
```
alembic upgrade head
```

### Voir l'état actuel

```
alembic current
```

### Voir l'historique des migrations

```
alembic history
```

### Annuler la dernière migration

```
alembic downgrade -1
```

## Exemple d'application

Nous souhaitons ajouter un nouveau champs (colonne) dans une table.
Faîtes votre modification dans le modèle: 

```
class Brands(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name : str
    created_at: datetime = Field(default_factory=datetime.now)
    updated_at: datetime = Field(default_factory=datetime.now) # Champs ajouté
```



## Workflow au quotidien

1. git pull -> alembic upgrade head (appliquer les migrations des autres)
2. Tu modifies un modèle -> alembic revision --autogenerate -m "..." -> vérifier le fichier -> alembic upgrade head
3. Committer le fichier de migration avec ton code

## Important

- Ne jamais modifier manuellement la BDD (ALTER TABLE, etc.), toujours passer par une migration
- Ne jamais modifier un fichier de migration déjà pushé, en créer une nouvelle à la place
- Si tu ajoutes un nouveau modèle (nouvelle table), pense à l'importer dans app/models/__init__.py

## Sources
- https://www.youtube.com/watch?v=zTSmvUVbk8M&t=51s
- https://alembic.sqlalchemy.org/en/latest/tutorial.html