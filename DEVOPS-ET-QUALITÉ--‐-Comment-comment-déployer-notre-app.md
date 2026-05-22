# Comment déployer ?

> **À noter :** Notre projet comprend un front et un back qui sont des frameworks séparés et différents. Le front est sur React avec JavaScript et le back est FastAPI avec Python. On doit donc déployer deux repos. Et malheureusement Netlify ne prend pas en charge Python.

## L'architecture

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│   React + Vite  │       │    FastAPI      │       │   PostgreSQL    │
│     (Front)     │──────▶│    (Back)       │──────▶│    (BDD)        │
│    Netlify      │ HTTP  │    Render       │  SQL  │   Supabase      │
└─────────────────┘       └─────────────────┘       └─────────────────┘
```

- Netlify héberge le frontend (fichiers statiques)
- Render héberge le backend (serveur Python)
- Supabase héberge la base de données PostgreSQL

## 1. Déployer le frontend React sur Netlify

1. Cliquer sur Add new site -> Import an existin project
2. Connecter le repo Github du projet
3. Configurer le build : 
  - Build command : `npm run build`
  - Publish Directory : `/client/dist` (**Imporant** pour le fonctionnement)
  - Base directory : `/client`
  - Build command : `npm run build`
4. Ajouter la variable d'environnement `VITE_API_URL` avec l'URL du backend Render
5. Déployer

Netlify détecte automatiquement que c'est un projet Vite/React et à chaque push sur Github, il redéploie automatiquement. Lotre site sera accessible sur l'URL : `https://thevirtualcloset.netlify.app/`

## 2. Déployer le backend FastAPI sur Render

### Pré-requis :
Un fichier `requirements.txt` à la racine du projet backend listant toutes les dépendances:

```
# The Virtual Closet - Dependencies
# Python 3.12 required

# FastAPI framework and server
fastapi>=0.136.1,<1.0
uvicorn[standard]>=0.47.0,<1.0
fastapi-cli==0.0.24
```

1. Sur Render.com créer un Web Service
2. Connecter le repo Github contenant le backend
3. Configurer le service
  - Runtime : Python
  - Branch : `main
  - Root directory : `server/`
  - Build Command : `pip install -r requirements.txt`
  - Pre-Deploy Command : `server/
  - Start Command : `uvicorn main:app --0.0.0.0 --port $PORT` (On met `$PORT` car Render sait l'interpréter et mettre la bonne valeur attendue)
  - Auto-Deploy : On commit
  - Instance Type : Free

> **Note :** Adapter `main:app` selon votre projet. `main`correspond au nom du fichier Python (sans `.py`) et `app` au nom de la variable FastAPI.

> **Tier gratuit :** Le serveur se met en veille après 15 min d'inacivité. La première requête après une veille prend environ 30 s.

Une fois déployé, Render fournit une URL du type `https://votre-api.onrender.com`. Accéder à `https://votre-api.onrender.com/docs` pour vérifier que l'API répond (page Swagger automatique de FastAPI).

## 3. Configurer le CORS côté FastAPI
Le CORS (Cross-Origin Resource Sharing) est nécessaire car le front (Netlify) et le back (Render) sont sur des domaines différents. Sans cette configuration, la navigateur bloquera les requêtes. 

La configuration se fait dans le code Python :

```
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://votre-site.netlify.app"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 4. Connecter le frontend React avec le backend FastAPI

En développement local, un proxy Vite redirige les appels `/api` vers `localhost:8000`. En production sur Netlify,ce proxy n'existe plus: il faut pointer directement vers l'URL Render.

La solution : variable d'environnement
Dans `vite.config.js`, le proxy reste en place pour le développement local:

```
server: {
  proxy: {
    '/api': {
      target: 'http://127.0.0.1:8000',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    }
  }
}
```

Dans le fichier d'appels API (ex: `api.js`), utiliser la variable d'environnement avec un fallback :

 ```
 const API_BASE_URL = import.meta.env.VITE_API_URL || '/api'
 
 export async function testConnection() {
   const response = await fetch(API_BASE_URL + '/')
 
   if (!response.ok) {
     throw new Error(`Erreur HTTP! Status: ${response.status}`)
   }
 
   const data = await response.json()
   return data
 }
 ```

 Le `||` permet de basculer automatiquement.

### Configurer la variable sur Netlify

1. Dans les settings -> Environment variables
2. Ajouter.: 
  - Key : `VITE_API_URL`
  - Value : `https://votre-api.onrender.com`
  3. Redéployer pour la variable spot prise en compte

> **Important :** Le préfixe `VITE_` est obligatoire pour que Vite expose la variable côté client.

## 5. Utiliser la base de données Supabase

### Récupérer les infos de connexion Supabase

Dans le dashboard Supabase : Project Settings → Database → Connection string (URI)
L'URI ressemble à :

```
postgresql://postgres.[ref]:motdepasse@aws-0-eu-west-2.pooler.supabase.com:5432/postgres
```

### Configurer la variable d'environnement sur Render

Dans Render, aller dans Environment → Environment Variables
1.  Ajouter :
  - Key : `DATABASE_URL
  - Value : l'URI de connexion Supabase

Dans le code FastAPI, utiliser cette variable :

```
import os

DATABASE_URL = os.getenv("DATABASE_URL")
```

## 6. Checklist finale
- [ ] Backend déployé sur Render et accessible via `/docs`
- [ ] CORS configuré dans le code FastAPI avec le domaine Netlify
- [ ] Variable `VITE_API_URL` ajoutée sur Netlify
- [ ] `API_BASE_URL` utilise `import.meta.env.VITE_API_URL || '/api'` dans le code front
- [ ] Variable DATABASE_URL ajoutée sur Render
- [ ] Test complet : Netlify → Render → Supabase
