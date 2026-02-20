# Créer un modèle et SQLModel

## Nota bene
- Pydantic lit les annotations de type et les valeurs par défaut pour déterminer si un champ est requis ou non dans le schéma.
- SQLAlchemy utilise nullable=True/False côté base de données, ce qui est un concept différent (contrainte SQL, pas validation Python).

SQLModel crée les tables exactement comme tes modèles les décrivent. Si ton modéle Users ne définit que "id", il ne créera que la colonne "id". Ce qui veut dire que dans ta base de données tu n'auras que le champs id (du moins à la création de la base de données à partir de nos modèles).