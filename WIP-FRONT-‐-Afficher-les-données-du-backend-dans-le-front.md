# Frontend : Connexion au Backend via l'API

## Table des matières
1. [Architecture : le chemin des données](#1-architecture--le-chemin-des-données)
2. [Le service API : créer la connexion avec le backend](#2-le-service-api--créer-la-connexion-avec-le-backend)
3. [Comprendre la route pour récupérer les données](#3-comprendre-la-route-pour-récupérer-les-données)
4. [Fetch, async et await](#4-fetch-async-et-await)
5. [Le hook : gérer l'état des données](#5-le-hook--gérer-létat-des-données)
6. [La valeur initiale du state](#6-la-valeur-initiale-du-state)
7. [Le composant : afficher les données avec .map()](#7-le-composant--afficher-les-données-avec-map)
8. [Comment savoir le type de données retourné par le backend](#8-comment-savoir-le-type-de-données-retourné-par-le-backend)
9. [Récapitulatif du flux complet](#9-récapitulatif-du-flux-complet)

---

## 1. Architecture : le chemin des données

Les données suivent un chemin précis dans notre application. Chaque couche a une responsabilité unique :

```
Service API  →  Backend  →  Réponse  →  Service API  →  Hook  →  Composant
(fetch)         (traite)    (JSON)      (retourne)      (state)   (affiche)
```

| Couche | Fichier | Rôle |
|---|---|---|
| **Service API** | `shared/services/clothes_api.jsx` | Envoyer les requêtes HTTP au backend |
| **Backend** | `server/app/routers/clothes_router.py` | Traiter la requête et interroger la BDD |
| **Hook** | `features/wardrobe/hooks/useClothes.js` | Appeler le service et gérer le state React |
| **Composant** | `features/wardrobe/components/ClothingCard.jsx` | Afficher les données à l'écran |

**Pourquoi cette séparation ?**
- Si on change de backend, on modifie **seulement** le service API
- Si on change l'affichage, on modifie **seulement** le composant
- Le hook fait le pont entre les deux sans connaître les détails de chaque côté

---

## 2. Le service API : créer la connexion avec le backend

Le service API regroupe les fonctions qui communiquent avec le backend. Il se trouve dans `shared/services/` car c'est une couche **transversale** (utilisable par n'importe quelle feature).

### Organisation des fichiers

```
shared/services/
├── api.jsx            ← Configuration commune (API_BASE_URL)
└── clothes_api.jsx    ← Fonctions API spécifiques aux vêtements
```

- `api.jsx` exporte `API_BASE_URL = '/api'` — c'est l'URL de base commune à tous les appels
- Chaque domaine (clothes, tags...) a son propre fichier de service

### Exemple : `clothes_api.jsx`

```jsx
import { API_BASE_URL } from "./api.jsx"

export async function getAllClothes() {
    const response = await fetch(API_BASE_URL + '/clothes/')

    if (!response.ok) {
        throw new Error(`Erreur HTTP! Status: ${response.status}`)
    }

    const data = await response.json()
    return data
}
```

**Points importants :**
- On importe `API_BASE_URL` pour ne pas répéter l'URL de base partout
- La fonction est `async` car `fetch` est asynchrone
- On vérifie `response.ok` pour détecter les erreurs HTTP
- On appelle `response.json()` pour convertir la réponse en objet JavaScript
- On `throw` l'erreur pour que l'appelant (le hook) puisse la gérer

---

## 3. Comprendre la route pour récupérer les données

### Comment se construit l'URL finale ?

L'URL d'un endpoint est la combinaison de plusieurs parties :

```
Frontend (Vite proxy)     Backend (FastAPI)
       ↓                        ↓
  /api          +    /clothes    +    /
  (proxy)           (préfixe          (route dans
                     du router)        le router)
```

**Côté backend (`main.py`) :**
```python
app.include_router(clothes_router.router, prefix="/clothes", tags=["Clothes"])
```
→ Le router `clothes` est monté avec le préfixe `/clothes`

**Côté backend (`clothes_router.py`) :**
```python
@router.get("/")
def get_all_items(...):
```
→ La route dans le router est `/`

**Résultat :** préfixe `/clothes` + route `/` = endpoint `/clothes/`

**Côté frontend (`vite.config.js`) :**
Le proxy redirige `/api/*` vers `http://localhost:8000`

→ `fetch('/api/clothes/')` est redirigé vers `http://localhost:8000/clothes/`

### Attention au slash final
FastAPI peut être strict sur le `/` final. Si la route backend est définie avec `/`, il faut appeler `/clothes/` (avec le slash) côté frontend.

---

## 4. Fetch, async et await

### Le problème : les opérations prennent du temps

Appeler un serveur n'est pas instantané. Si JavaScript bloquait tout en attendant, la page serait gelée. C'est pour ça qu'on utilise le code **asynchrone**.

### Les Promises

`fetch()` retourne une **Promise** — une promesse que le résultat arrivera plus tard.

Analogie : commander un café au comptoir. On te donne un ticket (la Promise), tu continues ta vie, et quand le café est prêt (la Promise est résolue), tu le récupères.

### `async` / `await`

- **`async`** devant une fonction → "cette fonction contient du code asynchrone"
- **`await`** devant un appel → "attends que cette Promise soit résolue avant de continuer la ligne suivante"
- `await` ne peut s'utiliser que dans une fonction `async`

```jsx
// SANS async/await — difficile à lire
function getData() {
    fetch('/api/clothes/')
        .then(response => response.json())
        .then(data => console.log(data))
        .catch(error => console.error(error))
}

// AVEC async/await — lisible comme du code normal
async function getData() {
    try {
        const response = await fetch('/api/clothes/')
        const data = await response.json()
        console.log(data)
    } catch (error) {
        console.error(error)
    }
}
```

### Pourquoi deux `await` avec `fetch` ?

```jsx
const response = await fetch(url)    // 1. Attend que le serveur réponde (en-têtes)
const data = await response.json()   // 2. Attend que le corps de la réponse soit lu
```

C'est comme recevoir un colis : d'abord le livreur arrive (response), puis tu ouvres le carton (response.json()).

### Appeler une fonction async depuis une autre

Quand une fonction `async` retourne quelque chose, l'appelant reçoit une Promise. Il faut donc aussi utiliser `await` :

```jsx
// Dans le service
async function getAllClothes() {
    const response = await fetch(url)
    const data = await response.json()
    return data
}

// Dans le hook — il faut await car getAllClothes est async
const data = await getAllClothes()
setClothes(data)
```

---

## 5. Le hook : gérer l'état des données

Le hook fait le pont entre le service API et les composants. Il gère le **state** React.

Pour respecter le pattern du projet qui est: un hook React Query par opération (exemple: une opération = récupérer un item, ou une opération = créer un item).

### Exemple : `useClothes.js`

```jsx
import { useState } from "react";
import { getAllClothes } from "@/shared/services/clothes_api.jsx"

export const useClothes = () => {
    const [clothes, setClothes] = useState([]);

    return {
        clothes,
        fetchClothes: async function loadAllClothes() {
            const data = await getAllClothes();
            setClothes(data)
        },
    }
}
```

**Ce qui se passe :**
1. `useState([])` crée un state `clothes` initialisé à un tableau vide
2. `fetchClothes` appelle `getAllClothes()` du service
3. Quand les données arrivent, `setClothes(data)` met à jour le state
4. React re-rend automatiquement les composants qui utilisent `clothes`

---

## 6. La valeur initiale du state

### Pourquoi `useState([])` et pas `useState(getAllClothes)` ?

`useState` prend une **valeur initiale immédiate**. Or `getAllClothes()` est asynchrone — elle retourne une Promise, pas des données.

| Correct | Incorrect |
|---|---|
| `useState([])` | `useState(getAllClothes)` |
| Tableau vide, prêt à recevoir les données | Une Promise, pas des données |

Le chargement des données se fait **après** le rendu initial, via `useEffect` + `fetchClothes`.

### Pourquoi un tableau vide `[]` ?

Parce que le backend retourne un tableau (`list[ClothePublic]`). On initialise avec le même type pour éviter les erreurs : `clothes.length` et `clothes.map()` fonctionnent sur un tableau vide sans planter.

---

## 7. Le composant : afficher les données avec `.map()`

### Qu'est-ce que `.map()` ?

`.map()` est une méthode JavaScript qui transforme chaque élément d'un tableau en autre chose. En React, on l'utilise pour transformer un tableau de données en tableau de composants.

```jsx
// Données
const fruits = ["pomme", "banane", "cerise"]

// .map() crée un composant pour chaque élément
fruits.map(fruit => <p>{fruit}</p>)

// Résultat : 3 paragraphes affichés
```

### Dans notre projet

```jsx
clothes.map(clothe =>
    <ClothingCard key={clothe.id} clothe={clothe} />
)
```

Pour chaque vêtement du tableau `clothes`, on crée un composant `ClothingCard` en lui passant les données via la prop `clothe`.

### La prop `key`

React exige une `key` unique sur chaque élément d'une liste pour savoir lequel a changé, été ajouté ou supprimé. On utilise l'`id` du vêtement car il est unique.

```jsx
// Correct : key unique
<ClothingCard key={clothe.id} clothe={clothe} />

// Incorrect : pas de key → warning React dans la console
<ClothingCard clothe={clothe} />
```

### Les props

Les props permettent de passer des données d'un composant parent à un composant enfant :

```jsx
// Parent (WardrobeView) — passe la donnée
<ClothingCard clothe={clothe} />

// Enfant (ClothingCard) — reçoit la donnée
export default function ClothingCard({ clothe }) {
    return <CardTitle>{clothe.name}</CardTitle>
}
```

---

## 8. Comment savoir le type de données retourné par le backend

### Regarder le `response_model` dans le router backend

```python
@router.get("/", response_model=list[ClothePublic])
```

- `list[...]` → le backend retourne un **tableau**
- `ClothePublic` → chaque élément est un objet avec les champs définis dans ce modèle

### Conséquence côté frontend

Si le backend retourne `list[ClothePublic]` (un tableau direct) :
```jsx
// Correct
clothes.map(clothe => ...)
clothes.length
```

Si le backend retournait `{ table_clothes: [...] }` (un objet avec un tableau dedans) :
```jsx
// Il faudrait accéder au tableau d'abord
clothes.table_clothes.map(clothe => ...)
clothes.table_clothes.length
```

C'est important de vérifier pour ne pas avoir des erreurs comme `clothes.map is not a function` (si on essaie de `.map()` sur un objet au lieu d'un tableau).

### Astuce : vérifier dans la console

Ajoute un `console.log` temporaire pour voir la structure réelle des données reçues :
```jsx
const data = await getAllClothes()
console.log(data)  // Vérifier dans l'onglet Console du navigateur
```

---

## 9. Récapitulatif du flux complet

```
1. Le composant WardrobeView se monte
          ↓
2. useEffect appelle fetchClothes()
          ↓
3. fetchClothes() (dans le hook) appelle getAllClothes()
          ↓
4. getAllClothes() (dans le service) fait fetch('/api/clothes/')
          ↓
5. Vite proxy redirige vers http://localhost:8000/clothes/
          ↓
6. FastAPI reçoit la requête GET /clothes/
          ↓
7. Le router appelle le repository qui interroge la BDD
          ↓
8. La BDD retourne les données → FastAPI les sérialise en JSON
          ↓
9. La réponse revient au frontend → response.json() parse le JSON
          ↓
10. getAllClothes() retourne le tableau de vêtements
          ↓
11. setClothes(data) met à jour le state React
          ↓
12. React re-rend WardrobeView avec les nouvelles données
          ↓
13. .map() crée un ClothingCard pour chaque vêtement
```

### Fichiers impliqués (dans l'ordre d'appel)

```
client/src/features/wardrobe/views/WardrobeView.jsx  ← monte le composant
client/src/features/wardrobe/hooks/useClothes.js            ← gère le state
client/src/shared/services/clothes_api.jsx                  ← appelle le backend
server/app/routers/clothes_router.py                        ← reçoit la requête
server/app/repository/clothes_repository.py                 ← interroge la BDD
```
