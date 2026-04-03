# Créer un modèle et SQLModel

## Nota bene
- Pydantic lit les annotations de type et les valeurs par défaut pour déterminer si un champ est requis ou non dans le schéma.
- SQLAlchemy utilise nullable=True/False côté base de données, ce qui est un concept différent (contrainte SQL, pas validation Python).

SQLModel crée les tables exactement comme tes modèles les décrivent. Si ton modèle Users ne définit que "id", il ne créera que la colonne "id". Ce qui veut dire que dans ta base de données tu n'auras que le champs id (du moins à la création de la base de données à partir de nos modèles).

⚠️ Lorsqu'on ajoute ou modifie un modèle, on doit faire appelle à Alembic (voir la dernière section: [Migrations avec Alembic](#migrations-avec-alembic)) !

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

> Élément: `created_at: datetime = Field(default_factory=datetime.now)` <br>
> Explication: `default_factory` appelle la fonction `datetime.now` à chaque création d'instance. Important: on passe `datetime.now` (sans parenthèses), c'est la référence à la fonction, pas son résultat. Si on écrivait `default=datetime.now()`, la date serait figée au moment du chargement du module (= la même date pour tous les enregistrements).

**Règles à retenir:**

- Le nom de la classe devient le nom de la table (ex: Brands → brands).
- Chaque attribut de la classe = une colonne dans la table.
- `str → VARCHAR`, `int → INTEGER`, `bool → BOOLEAN`, `datetime → TIMESTAMP`.
- Un champ sans valeur par défaut est obligatoire (`NOT NULL` en SQL).
- Un champs avec `| None` accepte `NULL`.

## Crée les schémas associés (Create / Public / Update)

*Pourquoi des schémas séparés ?*

Si le modèle `table=True` représente la table en BDD avec tous ces champs, les opérations Create, Update, Read et Delete ne demandent pas tous les champs. Selon les opérations, on ne veut pas exposer ou exiger les mêmes champs.

> Schéma: XxxCreate <br>
> Rôle: données attendues en entrée pour créer <br>
> Exemple d'usage: Route POST <br>

> Schéma: XxxPublic <br>
> Rôle: Données renvoyées en sortie <br>
> Exemple d'usage: Route GET <br>

> Schéma: XxxUpdate <br>
> Rôle: Données attendues pour modifier (tout optionnel) <br>
> Exemple d'usage: Route PUT / PATCH <br>

Ce sont des schémas Pydantic purs, ils ne créent pas de table. Ici, on fait des validations.

Exemple supplémentaire:
```
# Schéma de CRÉATION (POST /tags/new_tag)
class TagCreate(SQLModel):
   name: str                  # obligatoire
   color: str                 # obligatoire
   created_at: datetime = Field(default_factory=datetime.now)
   by_default: bool = True    # optionnel avec valeur par défaut
   user_id: int | None = None # optionnel

# Schéma de SORTIE (GET /tags/)
class TagPublic(SQLModel):
   id: int                    # on renvoie l'id au client
   name: str
   color: str
   created_at: datetime
   by_default: bool
   user_id: int | None

# Schéma de MISE À JOUR (PUT /tags/{id}/update)
class TagUpdate(SQLModel):
   name: str | None = None    # tout est optionnel car on ne modifie peut-être qu'un seul champ
   color: str | None = None   # optionnel
   by_default: bool | None = None # optionnel
   user_id: int | None = None

# Schéma de MISE À JOUR (PATCH /tags/{id}/update)
class TagUpdate(SQLModel):
   name: str | None = None    # tout est optionnel car on ne modifie peut-être qu'un seul champ
   color: str | None = None   # optionnel
   by_default: bool | None = None # optionnel
   user_id: int | None = None
```

### Quelle est la différence entre PUT et PATCH ?

**PUT — Remplacement complet**
PUT remplace toute la ressource. Si tu n'envoies pas un champ, il sera écrasé (souvent par null ou une valeur par défaut).

**PATCH — Modification partielle**
PATCH ne modifie que les champs explicitement envoyés. Les autres restent intacts.

Dans SQLModel, la différence se traduit dans le schéma Pydantic utilisé:
- PUT → tous les champs sont requis (pas de Optional)
- PATCH → tous les champs sont optionnels (Optional[str] = None)

**Pattern important : la séparation entrée / sortie**

Client -[TagCreate]-> API -[table Tags]-> BDD
Client <-[TagPublic]- API <-[table Tags]- BDD
Client -[TagUpdate]-> API <-[table Tags]- BDD

- TagCreate: le client ne fournit pas l'id (c'est la BDD qui le génère).
- TagPublic: le client reçoit l'id dans la réponse.
- TagUpdate: tout est optionnel (`| None = None`) pour ne modifier que ce qu'on veut.

## Comment ça s'utilise dans le router ?

```
# Extrait de tags_router.py
@router.post("/new_tag", response_model=TagPublic)
def add_tag(tag: TagCreate, session: Session = Depends(get_session)):
    """ 
    Add a new tag
    """
    new_tag = tags_repository.add_tag(tag, session)
    return new_tag

@router.patch("/{tag_id}/update", response_model=TagPublic)
def update_tag(tag_id: int, tag_updated: TagUpdate, session: Session = Depends(get_session)):
    """  
    Update a tag
    """
    updated_tag = tags_repository.update_tag(tag_id, tag_updated, session)
    return updated_tag
```

FastAPI utilise TagCreate pour valider la requête et TagPublic (via response_model) pour formater la réponse.

## Utiliser les Enums

### Qu'est ce qu'un Enum ?

Les Enums donne à un champs une liste de valeurs autorisées. Au lieu d'accepter n'importe quel string, on définit les valeurs valides (ici des catégories valides).

Exemple d'Enums:
```
# Enum texte : la valeur stockée en BDD est un string
class CategoryEnum(str, Enum):
   tops = "tops"
   shirts = "shirts"
   dress = "dress"
   # ...

# Enum numérique : la valeur stockée en BDD est un entier
class NoteEnum(int, Enum):
   one = 1
   two = 2
   three = 3
   # ... jusqu'à five = 5
```

**Décryptage:**

| Élement | Explication |
| --- | --- |
| `(str, Enum)` | L'enum hérite à la fois de `str` et `Enum`. Ça veut dire que chaque valeur se comporte comme un string. C'est nécessaire pour que SQLModel/Pydantic puisse sérialiser en JSON. |
| `(int, Enum)` | Même principe mais les valeurs sont des entiers. |
| `tops = "tops"` | Le nom (tops) est ce qu'on utilise dans le code Python. La valeur ("tops") est ce qui est stocké en BDD et envoyé/reçu en JSON. |

### Utilisation dans un modèle

```
from app.enums import CategoryEnum, SizeEnum, StatusEnum

class Clothes(SQLModel, table=True):
category: CategoryEnum # Seules valeurs de l'enum sont acceptées
size: SizeEnum
status: StatusEnum
# ...
```

Quand un client envoie {"category": "chaussettes"}, Pydantic rejette la requête automatiquement car "chaussettes" n'est pas dans CategoryEnum. Seuls les termes définis dans l'enum sont acceptés.

Pour retrouver, modifier ou ajouter des Enums, il faut aller dans le dossier `app/enums`. Les Enums qui ne touchent que les vêtements sont dans `app/enums/clothes.py` (allez voir la documentation sur les Enums). ⚠️ Et il faut les exporter via `app/enums/__init__.py` et l'importer dans le modèle voulu.

## Définir les relations entre les modèles

Les fameuses Foreign key, une foreign key crée un lien entre deux table.
```
class Clothes(SQLModel, table=True):
   # ...
      brand_id: int | None = Field(default=None, foreign_key="brands.id")
      user_id: int | None = Field(default=None, foreign_key="users.id")
```

| Élément | Explication |
| --- | --- |
| `foreign_key="brands.id"` | Cette colonne référence la colonne id de la table brands. On utilise le nom de la table (minuscules), pas le nom de la classe.|
| `int OR None = None` | Le lien est optionnel : un vêtement peut ne pas avoir de marque. |

### Relations existantes dans le projet

Users (1) ──── (N) Clothes    → un user a plusieurs vêtements
Users (1) ──── (N) Tags       → un user a plusieurs tags
Brands (1) ──── (N) Clothes   → une marque a plusieurs vêtements

Les Relationships (pas encore dans le projet, mais utile à connaître)

Les foreign keys suffisent pour les requêtes SQL, mais Relationship() permet de naviguer entre les objets Python directement.

Exemple: relation One-to-Many (Users → Clothes)
```
from sqlmodel import SQLModel, Field, Relationship

class Users(SQLModel, table=True):
   id: int | None = Field(default=None, primary_key=True)
   pseudo: str
   # ...

   # Relationship : accéder aux vêtements depuis un user
   clothes: list["Clothes"] = Relationship(back_populates="user")

class Clothes(SQLModel, table=True):
   id: int | None = Field(default=None, primary_key=True)
   user_id: int | None = Field(default=None, foreign_key="users.id")
   # ...

   # Relationship inverse : accéder au user depuis un vêtement
   user: Users | None = Relationship(back_populates="clothes")
```

Ce que ça permet :
```
# Sans Relationship : il faut faire une requête séparée
user = session.get(Users, 1)
clothes = session.exec(select(Clothes).where(Clothes.user_id == user.id)).all()

# Avec Relationship : accès direct via l'attribut
user = session.get(Users, 1)
clothes = user.clothes  # SQLModel fait la requête automatiquement
```

### back_populates expliqué

back_populates connecte les deux côtés de la relation:
  - Sur Users: clothes: list["Clothes"] = Relationship(back_populates="user") → "mon attribut clothes est lié à l'attribut user de la classe Clothes"
  - Sur Clothes: user: Users | None = Relationship(back_populates="clothes") → "mon attribut user est lié à l'attribut clothes de la classe Users"

Les deux back_populates doivent se référencer mutuellement.

**Exemple : relation Many-to-Many (Clothes ↔ Tags)**

Pour une relation Many-to-Many, il faut une table de liaison (aussi appelée table d'association):

```
# Table de liaison (pas de logique métier, juste les deux FK)
class ClothesTagsLink(SQLModel, table=True):
   clothe_id: int | None = Field(default=None, foreign_key="clothes.id", primary_key=True)
   tag_id: int | None = Field(default=None, foreign_key="tags.id", primary_key=True)

class Clothes(SQLModel, table=True):
   id: int | None = Field(default=None, primary_key=True)
   # ...
   tags: list["Tags"] = Relationship(back_populates="clothes", link_model=ClothesTagsLink)

class Tags(SQLModel, table=True):
   id: int | None = Field(default=None, primary_key=True)
   # ...
   clothes: list["Clothes"] = Relationship(back_populates="tags", link_model=ClothesTagsLink)
```

Le link_model=ClothesTagsLink dit à SQLModel d'utiliser la table de liaison pour résoudre la relation.

## Opérations CRUD avec Session (Repository)

La Session est le lien entre Python et la base de données. Toutes les opérations passent par elle.

### Créer (Create)

```
# Extrait de clothes_repository.py
def create_item(clothe_data: ClotheCreate, session: Session):
   clothe = Clothes.model_validate(clothe_data)  # Convertit le schéma → modèle table
   session.add(clothe)       # Ajoute l'objet à la session (pas encore en BDD)
   session.commit()          # Écrit en BDD (INSERT INTO...)
   session.refresh(clothe)   # Recharge l'objet depuis la BDD (pour récupérer l'id généré)
   return clothe
```

| Méthode | Ce qu'elle fait |
| --- | --- |
| `Clothes.model_validate(clothe_data)`| Crée une instance de Clothes à partir des données du schéma ClotheCreate. Valide les types au passage. |
| `session.add(clothe)` | Met l'objet dans la file d'attente de la session. Rien n'est envoyé à la BDD encore. |
| `session.commit()` | Envoie toutes les modifications en attente à la BDD. C'est là que le INSERT SQL est exécuté. |
| `session.refresh(clothe)`| Recharge l'objet depuis la BDD. Après le commit, l'id a été généré par la BDD, refresh le récupère. |

### Lire (Read)

```
# Lire tous les éléments
def get_all_clothes(session: Session):
   clothes = session.exec(select(Clothes)).all()
   return clothes

# Lire un élément par ID (méthode 1 : avec select)
def get_item(session: Session, item_id: int):
   clothe = session.exec(
          select(Clothes).where(Clothes.id == item_id)
      ).first()
   return clothe

# Lire un élément par ID (méthode 2 : avec get — utilisé dans update)
clothe = session.get(Clothes, item_id)
```

| Méthode | Ce qu'elle fait |
| --- | --- |
| `select(Clothes)` | Construit une requête `SELECT * FROM clothes`. |
| `.where(Clothes.id == item_id)` | Ajoute un filtre `WHERE id = ?`. |
| `session.exec(...)`| Exécute la requête SQL. |
| `.all()` | Retourne tous les résultats sous forme de liste. |
| `.first()`| Retourne le premier résultat ou None si aucun. |
| `.one()` | Retourne exactement un résultat. Lève une erreur s'il y en a 0 ou plus de 1. |
| `session.get(Clothes, id)` | Raccourci pour récupérer par clé primaire. Plus simple que select + where. |

### Mettre à jour (Update)

```
def update_item(clothe_updated: ClotheUpdate, session: Session, item_id: int):
      clothe_db = session.get(Clothes, item_id)        # Récupère l'objet existant
      if clothe_db:
          clothe_db.sqlmodel_update(                   # Met à jour seulement les champs fournis
              clothe_updated.model_dump(exclude_unset=True)
          )
          session.add(clothe_db)                       # Marque comme modifié
          session.commit()                             # Écrit en BDD (UPDATE...)
          session.refresh(clothe_db)                   # Recharge les données fraîches
      return clothe_db
```

| Méthode | Ce qu'elle fait |
| --- | --- |
| `clothe_updated.model_dump(exclude_unset=True)` | Convertit le schéma en dictionnaire, en **excluant les champs non fournis**. Si le client n'a envoyé que `{"name": "nouveau nom"}`, seul `name` sera dans le dict. |
| `.sqlmodel_update(dict)` | Met à jour les attributs de l'objet avec les valeurs du dictionnaire. Les champs absents du dict ne sont pas modifiés. |

### Supprimer (Delete)

```
def delete_item(session: Session, item_id: int):
      clothe = session.exec(
          select(Clothes).where(Clothes.id == item_id)
      ).one()                   # .one() lève une erreur si l'élément n'existe pas
      session.delete(clothe)    # Marque l'objet pour suppression
      session.commit()          # Exécute le DELETE en BDD
      return {"deleted": clothe.name}

La Session comme dépendance FastAPI

# Dans database.py
def get_session():
    with Session(engine) as session:
        yield session

# Dans un router
@router.get("/clothes/")
async def get_all_clothes(session: Session = Depends(get_session)):
    # session est automatiquement créée et fermée par FastAPI
    return get_all_clothes_from_db(session)
```

Depends(get_session) dit à FastAPI : "avant d'appeler cette route, crée une session. Après la réponse, ferme-la automatiquement."

⚠️ **Lorsqu'on ajoute ou modifie un modèle, on doit faire appel à Alembic !**

### Migrations avec Alembic

#### Pourquoi Alembic ?

`SQLModel.metadata.create_all(engine)` crée les tables **si elles n'existent pas**, mais ne gère pas les **modifications** (ajouter une colonne, changer un type, etc.). Alembic suit les changements de schéma au fil du temps, comme Git suit les changements de code.

#### Commandes essentielles

```
# Depuis le dossier server/

# 1. Générer une migration après avoir modifié un modèle
alembic revision --autogenerate -m "Description du changement"

# 2. Appliquer les migrations en attente
alembic upgrade head

# 3. Revenir en arrière d'une migration
alembic downgrade -1

# 4. Voir l'état actuel
alembic current

# 5. Voir l'historique des migrations
alembic history
```

#### Point critique: importer les modèles dans `env.py`

Pour que `--autogenerate` détecte les changements dans les modèles, Alembic doit connaître ces modèles. C'est fait dans `server/alembic/env.py`:
```
from sqlmodel import SQLModel
from app.models import *    # ← Importe TOUS les modèles

target_metadata = SQLModel.metadata  # ← Alembic compare cette metadata avec la BDD
```

**Si on oublie d'importer un modèle**, Alembic ne le verra pas et ne générera pas de migration pour lui.

#### Workflow typique

1. Modifier un modèle Python (ex: ajouter un champ à Clothes)
2. `alembic revision --autogenerate -m "Add color field to clothes"`
3. Vérifier le fichier généré dans alembic/versions/
4. `alembic upgrade head`

**Exemple concret du projet**

Le projet a deux migrations :
- f0575bcd67ca — Migration initiale
- ebb637ee0b6c — Ajout de la colonne category à la table brands