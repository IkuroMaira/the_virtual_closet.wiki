# Installer Alembic : Guide des migrations

## Prérequis

  - Avoir le venv activé : source .venv/bin/activate
  - Avoir PostgreSQL lancé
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
Un fichier est généré dans alembic/versions/. Vérifie toujours son contenu avant de l'appliquer, l'autogenerate n'est pas infaillible.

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

## Workflow au quotidien

1. git pull -> alembic upgrade head (appliquer les migrations des autres)
2. Tu modifies un modèle -> alembic revision --autogenerate -m "..." -> vérifier le fichier -> alembic upgrade head
3. Committer le fichier de migration avec ton code

## Important

- Ne jamais modifier manuellement la BDD (ALTER TABLE, etc.), toujours passer par une migration
- Ne jamais modifier un fichier de migration déjà pushé, en créer une nouvelle à la place
- Si tu ajoutes un nouveau modèle (nouvelle table), pense à l'importer dans app/models/__init__.py