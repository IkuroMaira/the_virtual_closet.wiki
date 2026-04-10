 # Architecture Backend : Layered Architecture (Architecture en couches)

 Le backend est organisé en 4 couches distinctes et séparées :

| Couche | Rôle | Commentaires
| --- | --- | --- |
| Router (clothes_router.py) | ← couche HTTP : reçoit, valide, répond | - |
| Repository (clothes_repo.py) | ← couche données : logique métier + SQL | Actuellement ce n'est pas gênant de gérer les logique métier dans cette couche. Mais il va falloir la déplacer quand ça va se complexifier | - |
| Models (clothes.py) | ← couche domaine : structure des données | - |
| Database (database.py) | ← couche infrastructure : connexion DB | - |

Chaque couche a **une seule responsabilité** et ne connaît que la couche en dessous.

# Design patterns

## 1. Repository Pattern

`clothes_repository.py`, `tags_repository.py`, `tags_clothes_repository.py`:

```python

# Le router ne touche jamais la base de données directement
  def get_all_items(session: Session = Depends(get_session)):
      items = clothes_repository.get_all_items(session)  # ← délégation
      return items
```

Toute la logique SQL est centralisée dans le repository. Le router ne sait pas comment les données sont récupérées.

## 2. Enum Pattern

`enums/clothes.py`

```python
class CategoryEnum(str, Enum):
      tops = "Tops"
      shirts = "Shirts"
      ...
```

Toutes les valeurs métier contrôlées (catégorie, couleur, taille…) sont des enums. Impossible de rentrer une valeur invalide — c'est validé automatiquement par Pydantic.

## 3. Principe Single Responsibility (SOLID)
Chaque fichier a un rôle unique :
  - Le router gère le HTTP
  - Le repository gère la base de données
  - Le model définit la structure
  - La database gère la connexion