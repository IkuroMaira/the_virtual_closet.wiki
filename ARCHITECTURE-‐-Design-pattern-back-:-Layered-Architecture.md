 # Architecture Backend : Layered Architecture (Architecture en couches)

 Le backend est organisé en 4 couches distinctes et séparées :

| Couche | Rôle | Commentaires
| --- | --- | --- |
| Router (clothes_router.py) | ← couche HTTP : reçoit, valide, répond | - |
| Repository (clothes_repo.py) | ← couche données : logique métier + SQL | Actuellement ce n'est pas gênant de gérer les logique métier dans cette couche. Mais il va falloir la déplacer quand ça va se complexifier (voir les détails en bas de page) | - |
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

---

Pour le repository qui gère actuellement aussi des logiques métier, voici des explications pour être plus claire.

Exemple concret : `add_tag_to_item`

```python
# ✅ Accès données : je vérifie que l'objet existe en BDD
item = session.get(Clothes, item_id)
if not item:
   raise ValueError(...)

# ✅ Accès données : je vérifie que le tag existe en BDD
tag = session.get(Tags, tag_id)
if not tag:
   raise ValueError(...)

# ⚠️  RÈGLE MÉTIER : "un tag ne peut être assigné qu'une fois"
existing_relation = session.exec(select(Tags_Clothes)...).first()
if existing_relation:
   raise ValueError("Le tag est déjà assigné à ce vêtement")

# ⚠️  RÈGLE MÉTIER : "maximum 10 tags par vêtement"
current_tags_count = session.exec(select(func.count(...))...).one()
if current_tags_count >= 10:
    raise ValueError("Le vêtement a déjà 10 tags (maximum atteint)")

# ✅ Accès données : j'insère en BDD
new_relation = Tags_Clothes(...)
session.add(new_relation)
session.commit()
```

Les deux règles marquées ⚠️ sont des règles métier :
- "max 10 tags" → c'est une décision fonctionnelle, pas une contrainte SQL
- "pas de doublon" → c'est une règle de l'application

Elles se retrouvent mélangées avec les requêtes SQL dans le même fichier.

Comment ça devrait être organisé avec un Service Layer

```bash
Router          → reçoit la requête HTTP
   │
Service         → applique les règles métier
   │
Repository      → fait les requêtes SQL
   │
Base de données
```

Ce que ça donnerait concrètement

```python
tags_clothes_repository.py — ne fait QUE du SQL :
def find_relation(item_id, tag_id, session):
   return session.exec(select(Tags_Clothes)
      .where(Tags_Clothes.clothe_id == item_id)
      .where(Tags_Clothes.tag_id == tag_id)).first()

def count_tags_for_item(item_id, session):
   return session.exec(select(func.count(Tags_Clothes.id))
      .where(Tags_Clothes.clothe_id == item_id)).one()

def create_relation(item_id, tag_id, user_id, session):
   new_relation = Tags_Clothes(clothe_id=item_id, tag_id=tag_id, user_id=user_id)
   session.add(new_relation)
   session.commit()
   return new_relation

tags_clothes_service.py — applique les règles métier :
def add_tag_to_item(item_id, tag_id, user_id, session):

# Règle 1 : le vêtement et le tag doivent exister
item = clothes_repository.get_item(item_id, session)
tag  = tags_repository.get_tag(tag_id, session)

# Règle 2 : pas de doublon
existing = tags_clothes_repository.find_relation(item_id, tag_id, session)
if existing:
   raise ValueError("Le tag est déjà assigné à ce vêtement")

# Règle 3 : max 10 tags
count = tags_clothes_repository.count_tags_for_item(item_id, session)
if count >= 10:
   raise ValueError("Maximum 10 tags atteint")

return tags_clothes_repository.create_relation(item_id, tag_id, user_id, session)

tags_clothes_router.py — ne fait que du HTTP :
@router.post("/{item_id}/tags/{tag_id}")
def assign_tag(item_id: int, tag_id: int, session = Depends(get_session)):
   return tags_clothes_service.add_tag_to_item(item_id, tag_id, 2, session)
```

Résumé visuel

| Responsabilité | Fichier | Questions à se poser |
| --- | --- | --- |
| HTTP | router.py | → Quel code HTTP retourner ? |
| Règles métier | service.py | → La règle est-elle respectée ? |
| Accès données | repository.py | → Comment lire/écrire en BDD ? |
| Structure | models.py | → À quoi ressemble la donnée ? |