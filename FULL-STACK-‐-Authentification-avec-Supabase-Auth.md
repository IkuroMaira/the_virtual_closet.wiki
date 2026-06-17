# Full-stack : Authentification avec Supabase Auth

Ce guide couvre la mise en place complète d'un système d'inscription et de connexion avec Supabase Auth dans une application React + FastAPI.

## Table des matières
1. [Pourquoi déléguer l'auth à Supabase ?](#1-pourquoi-déléguer-lauth-à-supabase-)
2. [Le flux complet](#2-le-flux-complet)
3. [Base de données : migrer user_id vers UUID](#3-base-de-données--migrer-user_id-vers-uuid)
4. [Back : vérifier le JWT dans FastAPI](#4-back--vérifier-le-jwt-dans-fastapi)
5. [Back : protéger les routes et scoper les données](#5-back--protéger-les-routes-et-scoper-les-données)
6. [Front : le client Supabase et l'AuthContext](#6-front--le-client-supabase-et-lauthcontext)
7. [Front : les formulaires inscription et connexion](#7-front--les-formulaires-inscription-et-connexion)
8. [Front : routes protégées avec TanStack Router](#8-front--routes-protégées-avec-tanstack-router)
9. [Front : envoyer le JWT dans les requêtes API](#9-front--envoyer-le-jwt-dans-les-requêtes-api)
10. [Récapitulatif](#10-récapitulatif)

---

## 1. Pourquoi déléguer l'auth à Supabase ?

Gérer l'authentification soi-même est complexe et risqué : hashage des mots de passe, gestion des sessions, sécurité des tokens, confirmation par email, reset de mot de passe... Chaque détail raté est une faille de sécurité.

Supabase Auth gère tout ça à notre place :
- Stockage sécurisé des mots de passe (hashés, jamais accessibles)
- Envoi automatique des emails de confirmation
- Génération de JWT signés cryptographiquement
- Gestion des sessions et du refresh de token

Notre application se contente de **déléguer** l'identité à Supabase, et de **vérifier** les preuves d'identité (les JWT) que Supabase émet.

---

## 2. Le flux complet

```
[Utilisateur]
     │
     ▼
[React] ──── supabase.auth.signUp() ────► [Supabase Auth]
                                                  │
                                          Crée le compte
                                          Envoie l'email de confirmation
                                                  │
[Utilisateur] ◄──── Email avec lien ─────────────┘
     │
     │ Clique sur le lien
     ▼
[Supabase Auth] valide l'email
     │
     ▼
[React] ──── supabase.auth.signInWithPassword() ──► [Supabase Auth]
                                                           │
                                                    Vérifie les credentials
                                                    Retourne un JWT signé
                                                           │
[React] ◄──── session { access_token: "eyJ..." } ─────────┘
     │
     │ Stocke la session (automatique via le SDK)
     │
     ▼
[React] ──── GET /clothes/ ──► [FastAPI]
             Authorization:          │
             Bearer eyJ...           │ Vérifie la signature du JWT
                                     │ Extrait user_id (champ "sub")
                                     │ Filtre les données par user_id
                                     │
[React] ◄──── [{ id: 1, name: "Jean" }] ─────────────────┘
```

**Ce que chaque acteur fait :**

| Acteur | Responsabilité |
|---|---|
| Supabase Auth | Créer les comptes, vérifier les mots de passe, émettre les JWT |
| React (front) | Appeler Supabase, stocker la session, envoyer le JWT dans chaque requête |
| FastAPI (back) | Vérifier la validité du JWT, en extraire l'identité de l'utilisateur |

---

## 3. Base de données : migrer user_id vers UUID

### Le problème

Supabase Auth identifie chaque utilisateur par un **UUID** (ex: `3ac0d3ba-f12e-...`), pas par un entier. Notre ancienne table `users` utilisait des IDs entiers auto-incrémentés — incompatible.

### La solution choisie

On supprime la table `users` locale (Supabase Auth la remplace) et on migre les colonnes `user_id` de `clothes`, `tags` et `tags_clothes` d'`INTEGER` vers `UUID`.

**Dans les modèles SQLModel :**

```python
# Avant
user_id: int | None = Field(default=None, foreign_key="users.id")

# Après
import uuid
from sqlalchemy import Column
from sqlalchemy.dialects.postgresql import UUID as PG_UUID

user_id: uuid.UUID | None = Field(
    default=None,
    sa_column=Column(PG_UUID(as_uuid=True), nullable=True)
)
```

> **Pourquoi `sa_column` ?** SQLModel ne supporte pas nativement le type `UUID` de PostgreSQL pour les champs non-PK. On passe par une colonne SQLAlchemy explicite pour forcer le bon type en base.

**La migration Alembic correspondante (manuelle) :**

```python
def upgrade() -> None:
    op.drop_constraint('clothes_user_id_fkey', 'clothes', type_='foreignkey')
    op.drop_constraint('tags_user_id_fkey', 'tags', type_='foreignkey')
    op.drop_constraint('tags_clothes_user_id_fkey', 'tags_clothes', type_='foreignkey')

    op.drop_table('users')

    op.drop_column('clothes', 'user_id')
    op.add_column('clothes', sa.Column('user_id', postgresql.UUID(as_uuid=True), nullable=True))

    # idem pour tags et tags_clothes
```

> **Pourquoi manuel et pas `--autogenerate` ?** Alembic ne détecte pas toujours bien les suppressions de table avec contraintes. On écrit la migration à la main pour contrôler l'ordre des opérations (supprimer les FK avant la table).

### Contrainte d'unicité par utilisateur

Un vêtement ne peut pas avoir deux fois le même nom **pour le même utilisateur**. Deux utilisateurs différents peuvent en revanche utiliser le même nom. On remplace la contrainte `unique=True` sur `name` seul par une contrainte composite :

```python
class Clothes(SQLModel, table=True):
    __table_args__ = (UniqueConstraint("name", "user_id"),)
    name: str = Field(max_length=50, nullable=False)
    # ...
```

Et dans le repository, la vérification devient :

```python
existing = session.exec(
    select(Clothes)
    .where(Clothes.name == item.name)
    .where(Clothes.user_id == user_id)   # ← scoper par utilisateur
).first()
```

---

## 4. Back : vérifier le JWT dans FastAPI

### Comment fonctionne un JWT ?

Un JWT (JSON Web Token) est une chaîne en trois parties séparées par des points :

```
eyJhbGciOiJFUzI1NiJ9   ← header (algorithme)
.eyJzdWIiOiIzYWMwZDNi  ← payload (données : sub, email, exp...)
.signature              ← signature cryptographique
```

Le **payload** contient notamment :
- `sub` : l'UUID de l'utilisateur (champ standard "subject")
- `aud` : l'audience (`"authenticated"` pour les utilisateurs connectés)
- `exp` : la date d'expiration

La **signature** garantit que le token n'a pas été falsifié. Supabase la génère avec sa clé privée — seul Supabase peut créer des tokens valides, mais n'importe qui possédant la clé publique peut les vérifier.

### Vérification via JWKS

Supabase expose ses clés publiques via un endpoint standard appelé **JWKS** (JSON Web Key Set) :

```
https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
```

PyJWT peut interroger automatiquement cet endpoint et vérifier les tokens :

```python
# server/app/dependencies/auth.py
import os
import jwt
from jwt import PyJWKClient
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

_supabase_url = os.getenv("SUPABASE_URL", "").rstrip("/")
_jwks_client = PyJWKClient(f"{_supabase_url}/auth/v1/.well-known/jwks.json")


def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)) -> dict:
    token = credentials.credentials

    try:
        signing_key = _jwks_client.get_signing_key_from_jwt(token)
        payload = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256", "ES256"],
            audience="authenticated",
        )
        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expiré")
    except jwt.InvalidTokenError as e:
        raise HTTPException(status_code=401, detail=f"Token invalide: {e}")
```

> **Pourquoi JWKS et pas un secret partagé ?** Supabase a migré vers des clés asymétriques (P-256 / ES256). La clé privée reste chez Supabase (signe les tokens), la clé publique est accessible à tous (vérifie les tokens). On n'a jamais accès à la clé privée — bien plus sûr qu'un secret partagé.

> **`PyJWKClient` met en cache les clés.** Il ne refait pas une requête HTTP à chaque appel — les clés sont téléchargées une seule fois au démarrage et mises en cache.

**Dépendances à installer :**

```bash
pip install PyJWT cryptography
```

---

## 5. Back : protéger les routes et scoper les données

### Injecter `get_current_user` dans une route

```python
# Avant
@router.get("/", response_model=list[ClothePublic])
def get_all_items(session: Session = Depends(get_session)):
    items = clothes_repository.get_all_items(session)
    return items

# Après
@router.get("/", response_model=list[ClothePublic])
def get_all_items(
    session: Session = Depends(get_session),
    current_user: dict = Depends(get_current_user)
):
    user_id = uuid.UUID(current_user["sub"])
    items = clothes_repository.get_all_items(user_id, session)
    return items
```

`current_user["sub"]` contient l'UUID de l'utilisateur tel que Supabase l'a mis dans le token. On le convertit en `uuid.UUID` pour l'utiliser en base.

### Scoper les données par utilisateur

Sans scoping, tous les utilisateurs verraient les vêtements de tout le monde. On filtre au niveau du repository :

```python
# Avant : retourne tout
def get_all_items(session: Session) -> list[ClothePublic]:
    statement = select(Clothes)

# Après : retourne uniquement les vêtements de cet utilisateur
def get_all_items(user_id: uuid.UUID, session: Session) -> list[ClothePublic]:
    statement = select(Clothes).where(Clothes.user_id == user_id)
```

Et à la création, on attribue le vêtement à l'utilisateur :

```python
def add_item(item: ClotheCreate, user_id: uuid.UUID, session: Session) -> ClothePublic:
    item_db = Clothes.model_validate(item.model_dump())
    item_db.user_id = user_id   # ← attribuer l'ownership
    session.add(item_db)
    session.commit()
```

> **La route `/enums` n'a pas besoin d'auth** car elle retourne les valeurs d'enum statiques, pas des données utilisateur.

---

## 6. Front : le client Supabase et l'AuthContext

### Le client Supabase

```js
// src/shared/services/supabaseClient.js
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
    import.meta.env.VITE_SUPABASE_URL,
    import.meta.env.VITE_SUPABASE_ANON_KEY
)
```

Les variables sont dans `.env.local` :

```
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...
```

> **La clé `anon` est publique** — elle est conçue pour être exposée dans le front. Elle donne accès à l'API Supabase avec les permissions Row Level Security. Ne jamais mettre la clé `service_role` côté front.

### L'AuthContext

On centralise l'état de session dans un Context React pour le rendre accessible partout dans l'application :

```jsx
// src/shared/context/AuthContext.jsx
import { createContext, useContext, useEffect, useState } from 'react'
import { supabase } from '@/shared/services/supabaseClient'

const AuthContext = createContext(null)

export function AuthProvider({ children }) {
    const [session, setSession] = useState(null)
    const [loading, setLoading] = useState(true)

    useEffect(() => {
        // Récupère la session existante au montage (refresh de page)
        supabase.auth.getSession().then(({ data: { session } }) => {
            setSession(session)
            setLoading(false)
        })

        // Écoute les changements : connexion, déconnexion, confirmation email
        const { data: { subscription } } = supabase.auth.onAuthStateChange(
            (_event, session) => { setSession(session) }
        )

        return () => subscription.unsubscribe()
    }, [])

    async function signOut() {
        await supabase.auth.signOut()
    }

    return (
        <AuthContext.Provider value={{ session, user: session?.user ?? null, loading, signOut }}>
            {children}
        </AuthContext.Provider>
    )
}

export function useAuth() {
    return useContext(AuthContext)
}
```

> **Pourquoi `onAuthStateChange` plutôt que stocker manuellement ?** Le SDK Supabase gère lui-même le stockage de la session dans le localStorage et le refresh automatique du token. `onAuthStateChange` réagit à ces événements — y compris la confirmation d'email via le lien reçu par mail.

---

## 7. Front : les formulaires inscription et connexion

Les formulaires suivent le même pattern que dans le reste du projet : Zod + React Hook Form.

### Inscription — validation du mot de passe

La validation du mot de passe utilise `superRefine` pour vérifier plusieurs règles indépendantes. Pour afficher les règles au fur et à mesure de la frappe, on combine `watch` (valeur en temps réel) et un tableau de règles :

```jsx
const PASSWORD_RULES = [
    { label: '8 caractères minimum', test: (v) => v.length >= 8 },
    { label: 'Au moins 1 majuscule', test: (v) => /[A-Z]/.test(v) },
    { label: 'Au moins 1 chiffre', test: (v) => /[0-9]/.test(v) },
    { label: 'Au moins 1 caractère spécial', test: (v) => /[^A-Za-z0-9]/.test(v) },
]

const registerSchema = z.object({
    email: z.string().email('Email invalide'),
    password: z.string().superRefine((val, ctx) => {
        PASSWORD_RULES.forEach(({ label, test }) => {
            if (!test(val)) ctx.addIssue({ code: z.ZodIssueCode.custom, message: label })
        })
    }),
    confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
    message: 'Les mots de passe ne correspondent pas',
    path: ['confirmPassword'],
})
```

Dans le composant, `watch('password')` permet de lire la valeur en cours de saisie et d'afficher une checklist visuelle :

```jsx
const { register, handleSubmit, watch, formState: { errors, isSubmitting } } = useForm({
    resolver: zodResolver(registerSchema),
    mode: 'onChange',
})

const passwordValue = watch('password', '')

// Dans le JSX :
<Input type="password" {...register('password')} />
{passwordValue && (
    <ul className="mt-1 space-y-0.5">
        {PASSWORD_RULES.map(({ label, test }) => (
            <li key={label} className={`text-xs ${test(passwordValue) ? 'text-green-600' : 'text-destructive'}`}>
                {test(passwordValue) ? '✓' : '✗'} {label}
            </li>
        ))}
    </ul>
)}
```

> **Pourquoi une checklist plutôt que des messages d'erreur ?** Zod et react-hook-form ne gèrent pas facilement plusieurs erreurs simultanées sur un même champ. La checklist avec `watch` est plus fiable et meilleure UX : l'utilisateur voit ce qui manque encore avant même de soumettre.

### Inscription — email de confirmation et redirection

Par défaut, Supabase utilise le `Site URL` configuré dans son dashboard pour les liens de confirmation. En multi-environnement (dev / prod), on passe `emailRedirectTo` pour cibler le bon domaine :

```jsx
async function onSubmit({ email, password }) {
    const { error } = await supabase.auth.signUp({
        email,
        password,
        options: { emailRedirectTo: import.meta.env.VITE_APP_URL },
    })

    if (error) {
        toast.error(error.message)
        return
    }

    toast.success('Confirme ton email avant de te connecter.')
    navigate({ to: '/login' })
}
```

Les variables d'environnement à définir :

```bash
# .env (valeurs de prod)
VITE_APP_URL=https://ton-domaine.com

# .env.local (valeurs locales, non committées)
VITE_APP_URL=http://localhost:5173
```

> **Supabase dashboard (obligatoire)** : le `emailRedirectTo` doit pointer vers une URL déclarée dans la liste blanche Supabase, sinon la redirection sera bloquée. Dans le dashboard → Authentication → URL Configuration : ajouter l'URL de prod en `Site URL` et `http://localhost:5173` dans `Redirect URLs`.

### Connexion

Le formulaire de connexion se contente de l'appel Supabase et de l'affichage d'erreur. La navigation vers `/` est gérée de façon **réactive** dans la page parente (voir section 8) — pas ici. Cela évite une redirection prématurée avant que React ait traité la mise à jour de la session.

```jsx
async function onSubmit({ email, password }) {
    const { error } = await supabase.auth.signInWithPassword({ email, password })

    if (error) {
        toast.error(error.message)
        return
    }
    // Pas de navigate ici — LoginPage écoute la session et redirige automatiquement
}
```

### Déconnexion (dans le Header)

```jsx
const { session, signOut } = useAuth()

async function handleSignOut() {
    await signOut()
    navigate({ to: '/login' })
}
```

---

## 8. Front : routes protégées avec TanStack Router

### Le principe

TanStack Router v1 permet de passer un **contexte** au routeur, accessible dans chaque route via `beforeLoad`. On s'en sert pour rediriger les utilisateurs non connectés.

### Configuration du routeur

Le router doit être créé **une seule fois** avec `useMemo`. Sans ça, il serait recrée à chaque re-render de `AppRouter` (par exemple quand la session change), ce qui détruit et recrée toute l'arborescence de routes — perte des données de formulaire, rechargements inutiles.

Le contexte auth est passé dynamiquement via la prop `context` de `RouterProvider`, qui appelle `router.update({ context })` à chaque changement.

```jsx
// src/AppRouter.jsx
import { RouterProvider, createRouter } from '@tanstack/react-router'
import { useMemo } from 'react'
import { useAuth } from '@/shared/context/useAuth'
import { routeTree } from './routeTree.gen'

export function AppRouter() {
    const auth = useAuth()
    const router = useMemo(() => createRouter({ routeTree, context: { auth } }), [])
    return <RouterProvider router={router} context={{ auth }} />
}
```

```jsx
// src/routes/__root.jsx
export const Route = createRootRouteWithContext()({
    component: RootComponent,
})
```

### Le layout route `_authenticated`

On crée un fichier `_authenticated.jsx` : toutes les routes placées dans le dossier `_authenticated/` hériteront de ce layout et seront protégées.

```jsx
// src/routes/_authenticated.jsx
export const Route = createFileRoute('/_authenticated')({
    beforeLoad: ({ context }) => {
        if (!context.auth.loading && !context.auth.session) {
            throw redirect({ to: '/login' })
        }
    },
    component: () => <Outlet />,
})
```

### La page de login : redirection réactive

`beforeLoad` ne s'exécute qu'au moment de la navigation, pas en réponse aux changements d'état React. Si on appelle `navigate({ to: '/' })` dans `LoginForm` juste après `signInWithPassword`, le router peut voir la session encore à `null` (la mise à jour React n'est pas encore appliquée) et rediriger à tort vers `/login`.

La solution : laisser `LoginForm` sans `navigate`, et écouter la session dans `LoginPage` via `useEffect`. Quand `onAuthStateChange` met à jour la session dans `AuthContext`, le composant re-render et la navigation se déclenche automatiquement.

```jsx
// src/routes/login.jsx
import { createFileRoute, useNavigate } from '@tanstack/react-router'
import { useEffect } from 'react'
import { useAuth } from '@/shared/context/useAuth'
import LoginForm from '@/features/auth/components/LoginForm'

export const Route = createFileRoute('/login')({
    component: LoginPage,
})

function LoginPage() {
    const { session } = useAuth()
    const navigate = useNavigate()

    useEffect(() => {
        if (session) navigate({ to: '/' })
    }, [session])

    return (
        <div className="mx-auto max-w-sm pt-16">
            <h1 className="text-2xl font-bold mb-6 text-center">Connexion</h1>
            <LoginForm />
        </div>
    )
}
```

> **Pourquoi ce pattern et pas `navigate` dans `LoginForm` ?** `signInWithPassword` est async. Supabase met à jour sa session interne, puis `onAuthStateChange` appelle `setSession` — mais React n'applique pas les mises à jour d'état de façon synchrone. Si on navigue immédiatement après le `await`, `beforeLoad` lit encore `session: null` et redirige vers `/login`. L'`useEffect` réagit **après** que React a traité la mise à jour, garantissant que la session est bien établie.

**Structure des fichiers :**

```
src/routes/
├── __root.jsx          ← layout global
├── login.jsx           ← public (redirection réactive si session)
├── register.jsx        ← public
├── _authenticated.jsx  ← guard (pas de segment dans l'URL)
└── _authenticated/
    ├── index.jsx       → /
    ├── tags.jsx        → /tags
    └── clothes/
        ├── new_clothing.jsx  → /clothes/new_clothing
        └── $id/
            ├── index.jsx     → /clothes/$id/
            └── update.jsx    → /clothes/$id/update
```

> **Le `_` devant `authenticated` est important** — TanStack Router reconnaît ce préfixe pour créer un layout route *pathless* : il s'applique à ses enfants mais n'ajoute rien à l'URL.

> **`!context.auth.loading` est essentiel.** Sans ce check, la redirection vers `/login` se déclenche avant que Supabase ait eu le temps de vérifier si une session existe déjà (par exemple après un refresh de page). L'utilisateur serait redirigé à tort.

---

## 9. Front : envoyer le JWT dans les requêtes API

FastAPI attend le token dans le header `Authorization: Bearer <token>`. On crée un helper qui récupère le token de la session courante :

```js
// src/shared/services/api.jsx
export async function getAuthHeaders() {
    const { data: { session } } = await supabase.auth.getSession()
    return session?.access_token
        ? { Authorization: `Bearer ${session.access_token}` }
        : {}
}
```

Et on l'ajoute à chaque requête authentifiée :

```js
// src/shared/services/clothes_api.jsx
export async function getAllClothes() {
    const response = await fetch(`${API_CLOTHES_URL}/`, {
        headers: await getAuthHeaders(),
    })
    // ...
}

export async function createClothing(clothing) {
    const response = await fetch(`${API_CLOTHES_URL}/new_clothing`, {
        method: "POST",
        headers: { "Content-Type": "application/json", ...await getAuthHeaders() },
        body: JSON.stringify(clothing),
    })
    // ...
}
```

> **`getAuthHeaders` est async** car `supabase.auth.getSession()` est une promesse. Le SDK gère le refresh automatique du token — si le token a expiré, il en demande un nouveau avant de renvoyer la session.

---

## 10. Récapitulatif

| Étape | Fichier(s) | Ce qui change |
|---|---|---|
| Migrer `user_id` en UUID | `models/clothes.py`, `tags.py`, `tags_clothes.py`, migration Alembic | `int` → `uuid.UUID`, suppression table `users` |
| Vérifier le JWT | `app/dependencies/auth.py` | `PyJWKClient` + `jwt.decode()` |
| Protéger les routes back | `routers/clothes_router.py`, `tags_router.py`, `tags_clothes_router.py` | `Depends(get_current_user)` sur chaque route |
| Scoper les données | `repository/clothes_repository.py`, `tags_repository.py` | `.where(Clothes.user_id == user_id)` |
| Client Supabase | `shared/services/supabaseClient.js` | `createClient()` |
| État de session | `shared/context/AuthContext.jsx` | `getSession()` + `onAuthStateChange` |
| Formulaires | `features/auth/components/RegisterForm.jsx`, `LoginForm.jsx` | `signUp()` avec `emailRedirectTo`, validation mot de passe avec `superRefine` + checklist `watch` ; `LoginForm` sans `navigate` |
| Routes protégées | `AppRouter.jsx`, `routes/_authenticated.jsx`, `routes/login.jsx` | `useMemo` pour le router, `beforeLoad` avec `redirect`, `useEffect` réactif dans `LoginPage` |
| JWT dans les requêtes | `shared/services/api.jsx`, `clothes_api.jsx`, `tags_api.jsx` | `getAuthHeaders()` dans chaque `fetch` |
