# Créer un modèle et SQLModel

## Nota bene
- Pydantic lit les annotations de type et les valeurs par défaut pour déterminer si un champ est requis ou non dans le schéma.
- SQLAlchemy utilise nullable=True/False côté base de données, ce qui est un concept différent (contrainte SQL, pas validation Python).

SQLModel crée les tables exactement comme tes modèles les décrivent. Si ton modèle Users ne définit que "id", il ne créera que la colonne "id". Ce qui veut dire que dans ta base de données tu n'auras que le champs id (du moins à la création de la base de données à partir de nos modèles).

## Créer un modèle (table de base)

Un modèle table représente une table dans la base de données. Il hérite de SQLModel avec le paramètre `table=True`.

Structure de base: 

```
from sqlmodel import SQLModel, Field
from datetime import datetime

class Brands(SQLModel, table=True):
   id: int | None = Field(default=None, primary_key=True)
   name: str
   category: str | None
   created_at: datetime = Field(default_factory=datetime.now)
   updated_at: datetime = Field(default_factory=datetime.now)
```

**Décryptage ligne par ligne:**

> Élément: `class Brands(SQLModel, table=True):` <br>
> Explication: `table=True` dit à SQLModel de créer une vraie table SQL. Sans ça, c'est juste un schéma Pydantic (validation de données, pas de table).

> Élément: `id: int | None = Field(default=None, primary_key=True)` <br>
> Explication: La clé primaire. On met None par défaut parce que c'est la BDD qui génère l'id automatiquement à l'insertion. Avant l'insertion, l'objet Python n'a pas encore d'id.

> Élément: `name: str` <br>
> Explication: Champ obligatoire. En SQL, ça donne une colonne VARCHAR NOT NULL.

> Élément: `category: str | None` <br>
> Explication: Champ optionnel. Le | None permet d'avoir NULL en base.

