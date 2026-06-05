# Backend : Tests unitaires et d'intégration avec Pytest

## Table des matières
1. [Pourquoi tester le backend](#1-pourquoi-tester-le-backend)
2. [Installation et configuration](#2-installation-et-configuration)
3. [Structure des tests](#3-structure-des-tests)
4. [Tests unitaires avec mocks](#4-tests-unitaires-avec-mocks)
5. [Tests d'intégration avec PostgreSQL](#5-tests-dintégration-avec-postgresql)
6. [Lancer les tests](#6-lancer-les-tests)
7. [Récapitulatif](#7-récapitulatif)

---

## 1. Pourquoi tester le backend

| Type | Ce qu'on teste | Dépendance BDD |
|---|---|---|
| **Unitaire** | La logique du router (codes HTTP, erreurs) | Non — on mocke la session |
| **Intégration** | Le comportement réel en base de données | Oui — base de test PostgreSQL |

Les tests unitaires sont rapides et isolés. Les tests d'intégration vérifient que tout fonctionne ensemble (validation, contraintes SQL, rollback...).

---

## 2. Installation et configuration

### Dépendances

Ajouter dans `server/requirements-dev.txt` :

```
pytest>=9.0.3
httpx>=0.27.0
```

Installer dans le venv :

```bash
cd server
source .venv/bin/activate
pip install -r requirements-dev.txt
```

> `httpx` est obligatoire — `TestClient` de FastAPI en dépend.

### conftest.py racine

Créer `server/conftest.py` pour que pytest trouve `main.py` :

```python
import sys
import os

sys.path.insert(0, os.path.dirname(__file__))
```

### Fichiers `__init__.py`

```bash
touch server/tests/__init__.py
touch server/tests/routers/__init__.py
touch server/tests/integration/__init__.py
touch server/tests/integration/routers/__init__.py
```

---

## 3. Structure des tests

```
server/
├── conftest.py                          # Ajoute server/ au path Python
├── tests/
│   ├── __init__.py
│   ├── routers/                         # Tests unitaires
│   │   ├── __init__.py
│   │   └── test_clothes_router.py
│   └── integration/
│       ├── __init__.py
│       ├── conftest.py                  # Config base de test
│       └── routers/                     # Tests d'intégration
│           ├── __init__.py
│           └── test_clothes_router_integration.py
```

---

## 4. Tests unitaires avec mocks

### Principe

Les endpoints FastAPI dépendent d'une session base de données via `Depends(get_session)`. On **remplace** cette dépendance par un faux objet (`MagicMock`) et on mocke les fonctions du repository.

### Les fixtures (dans le fichier de test)

```python
from fastapi.testclient import TestClient
from unittest.mock import MagicMock, patch
from main import app
from app.db.database import get_session
import pytest

client = TestClient(app)


@pytest.fixture(autouse=True)
def override_session():
    mock_session = MagicMock()
    app.dependency_overrides[get_session] = lambda: mock_session
    yield mock_session
    app.dependency_overrides.clear()  # Nettoyage après chaque test


@pytest.fixture
def fake_clothing():
    return {
        "id": 1,
        "created_at": datetime.now(),
        "updated_at": datetime.now(),
        "name": "t-shirt de mon père",
        "category": "Tops",
        "color": "Bleu",
        "size": "M",
        "status": "Actif",
        "style": "Casual",
        "season": "Été",
        "materials": "Coton",
        "note": 4,
        "comment": "Mon t-shirt préféré",
        "picture": "",
        "brand_id": 2,
        "user_id": None
    }
```

> `autouse=True` sur `override_session` : la fixture s'applique automatiquement à tous les tests du fichier.

### Écrire un test unitaire

#### GET — succès

```python
def test_get_all_clothes_returns_list(fake_clothing):
    with patch("app.routers.clothes_router.clothes_repository.get_all_items", return_value=[fake_clothing]):
        response = client.get("/clothes/")

        assert response.status_code == 200
        assert isinstance(response.json(), list)
```

#### GET — 404

```python
def test_get_clothing_by_id_not_found_returns_404():
    with patch("app.routers.clothes_router.clothes_repository.get_item", side_effect=ValueError("n'existe pas")):
        response = client.get("/clothes/item/99999")

        assert response.status_code == 404
```

#### POST — 409 (doublon)

```python
def test_create_clothing_duplicate_name_returns_409():
    payload = {"name": "t-shirt", "category": "Tops", "color": "Bleu"}
    with patch("app.routers.clothes_router.clothes_repository.add_item", side_effect=ValueError("existe déjà")):
        response = client.post("/clothes/new_clothing", json=payload)

        assert response.status_code == 409
```

### Les deux paramètres clés de `patch`

| Paramètre | Rôle |
|---|---|
| `return_value=...` | Ce que la fonction retourne quand elle est appelée |
| `side_effect=ValueError(...)` | Simule une exception levée par la fonction |

> Le chemin dans `patch` doit pointer vers l'endroit **où la fonction est utilisée**, pas où elle est définie. Ex : `"app.routers.clothes_router.clothes_repository.get_item"`.

---

## 5. Tests d'intégration avec PostgreSQL

### Prérequis

Créer une base de test dédiée sur la même instance PostgreSQL :

```bash
psql -U ton_user
CREATE DATABASE virtual_closet_test;
\q
```

Ajouter dans `.env` :

```
DATABASE_TEST=postgresql://user:password@localhost:5432/virtual_closet_test
```

> On utilise une base **séparée** pour éviter de polluer les données de développement.

### conftest.py d'intégration

Créer `server/tests/integration/conftest.py` :

```python
import pytest
import os
from dotenv import load_dotenv
from sqlmodel import SQLModel, create_engine, Session
from fastapi.testclient import TestClient
from main import app
from app.db.database import get_session

load_dotenv()

DATABASE_TEST = os.getenv("DATABASE_TEST")
if not DATABASE_TEST:
    raise RuntimeError("DATABASE_TEST is not defined in the .env")

test_engine = create_engine(DATABASE_TEST, echo=False)


@pytest.fixture(scope="session", autouse=True)
def setup_database():
    SQLModel.metadata.create_all(test_engine)   # Crée les tables au début
    yield
    SQLModel.metadata.drop_all(test_engine)     # Supprime les tables à la fin


@pytest.fixture()
def session():
    connection = test_engine.connect()
    transaction = connection.begin()
    s = Session(bind=connection, join_transaction_mode="create_savepoint")
    yield s
    s.close()
    transaction.rollback()   # Annule toutes les données après chaque test
    connection.close()


@pytest.fixture()
def client(session):
    app.dependency_overrides[get_session] = lambda: session
    yield TestClient(app)
    app.dependency_overrides.clear()
```

**Pourquoi `join_transaction_mode="create_savepoint"` ?**

Le repository appelle `session.commit()`. Sans savepoints, ce commit est permanent et les données persistent entre les tests. Avec cette option, `commit()` crée un savepoint au lieu d'un vrai commit — le `transaction.rollback()` final efface tout.

### Écrire un test d'intégration

```python
def test_create_clothing_returns_200(client):
    payload = {
        "name": "t-shirt de mon père",
        "category": "Tops",
        "color": "Bleu",
    }

    response = client.post("/clothes/new_clothing", json=payload)

    assert response.status_code == 200
    assert response.json()["name"] == payload["name"]
    assert response.json()["id"] is not None


def test_create_clothing_duplicate_name_returns_409(client):
    payload = {"name": "t-shirt unique", "category": "Tops", "color": "Bleu"}

    client.post("/clothes/new_clothing", json=payload)
    response = client.post("/clothes/new_clothing", json=payload)  # Doublon

    assert response.status_code == 409
```

> Chaque test reçoit un `client` frais, avec une base propre grâce au rollback.

### Ce que les tests d'intégration ajoutent

```python
def test_delete_clothing_removes_it_from_database(client):
    created = client.post("/clothes/new_clothing", json={"name": "t-shirt", "category": "Tops", "color": "Bleu"})
    item_id = created.json()["id"]

    client.delete(f"/clothes/item/{item_id}/delete")
    response = client.get(f"/clothes/item/{item_id}")

    assert response.status_code == 404  # Vérifie que la suppression est réelle en base
```

Un test unitaire ne peut pas vérifier ça — il ne touche pas la vraie base.

---

## 6. Lancer les tests

```bash
# Activer le venv
source .venv/bin/activate

# Tous les tests
pytest tests/ -v

# Tests unitaires seulement
pytest tests/routers/ -v

# Tests d'intégration seulement
pytest tests/integration/ -v
```

---

## 7. Récapitulatif

```
Tests unitaires
    vi.mock remplace la session BDD par un MagicMock
          ↓
    patch remplace la fonction du repository
          ↓
    return_value = succès / side_effect = erreur
          ↓
    client.get/post/patch/delete appelle l'endpoint
          ↓
    assert vérifie le status_code et le body

Tests d'intégration
    setup_database crée les tables (une fois pour toute la session)
          ↓
    session ouvre une connexion + transaction avec savepoints
          ↓
    client injecte la vraie session dans FastAPI
          ↓
    le test écrit de vraies données en base
          ↓
    transaction.rollback() remet la base à zéro après chaque test
```

### Règles à retenir

| Règle | Pourquoi |
|---|---|
| `autouse=True` sur `override_session` | S'applique à tous les tests sans les modifier |
| `app.dependency_overrides.clear()` après chaque test | Évite les fuites entre tests |
| Le chemin `patch` pointe vers l'endroit d'utilisation | Pas vers le module de définition |
| `join_transaction_mode="create_savepoint"` | Permet le rollback même après `session.commit()` |
| Base de test séparée | Protège les données de développement |
