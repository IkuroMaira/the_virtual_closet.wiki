# TanStack Router — comment ça marche ?

TanStack Router est un routeur pour React (et Solid), créé par la même équipe que TanStack Query. Sa particularité : **type-safety de bout en bout** et une approche très intégrée à la gestion de données.

## Ce qui le différencie de React Router

- **100% typé**: les paths, params, search params et loaders sont inférés. Si tu fais une typo dans un lien ou un paramètre, TypeScript te le dit.
- **File-based routing** (optionnel mais recommandé): la structure de tes fichiers définit tes routes, comme dans Next.js.
- **Search params first-class*: les query strings (?filter=red&sort=date) sont validées, typées, et traitées comme un vrai état applicatif.
- **Loaders intégrés*: chaque route peut charger ses données avant de s'afficher, et c'est pensé pour bien s'imbriquer avec TanStack Query.

## File-based routing dans notre projet

Dans notre projet on `client/src/routes/clothes/$id.jsx`. C'est exactement la convention TanStack Router

```
src/routes/
  ├── __root.jsx          → layout racine (toujours rendu)
  ├── index.jsx           → route "/"
  ├── clothes/
  │   ├── index.jsx       → route "/clothes"
  │   └── $id.jsx         → route "/clothes/:id"  (param dynamique)
```

## Conventions de nommage:

- `$id.jsx` → paramètre dynamique (équivalent [id] dans Next, :id dans React Router)
- `layout.jsx` → layout pour un groupe de route
- `__root.jsx` → la racine de l'arbre
- `index.jsx` → la route exacte du dossier
- un fichier `routeTree.gen.ts` est généré automatiquement par la plugin Vite. On n'y touche pas à al main.

## L'anatomie d'une route

```
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/clothes/$id')({
    loader: ({ params }) => fetchClothing(params.id),
    component: ClothingDetailView,
})

function ClothingDetailView() {
    const { id } = Route.useParams()        // typé !
    const data = Route.useLoaderData()      // typé !
    return <div>...</div>
}
```

Les méthodes clés :
- Route.useParams() → params dynamiques de l'URL (ex: id)
- Route.useSearch() → search params (?key=value)
- Route.useLoaderData() → ce que loader a retourné
- Route.useNavigate() → pour naviguer programmatiquement

## Les loaders

Un loader est appelé **avant** le rendu de la route. Il peut:
- Faire des appels API
- Précharger des données dans TanStack Query
- Bloquer la navigation si la donnée n'est pas prête (ou la laisser passer dans fallback)

```
loader: ({ params, context }) => {
   return context.queryClient.ensureQueryData({
     queryKey: ['clothing', params.id],
     queryFn: () => fetchClothing(params.id),
   })
}
```

`ensureQueryData` est l'intégration magique avec TanStack Query : si la donnée est déjà un cache, le loader retourne instantanément ; sinon, il fetch.

## Navigation typée

```
import { Link } from '@tanstack/react-router'

<Link to="/clothes/$id" params={{ id: '42' }}>Voir</Link>
```

Si on écrit to="/cloths/$id" (typo), TypeScript râle. Si tu oublies params, idem. Pareil pour useNavigate():

```
const navigate = Route.useNavigate()
navigate({ to: '/clothes/$id', params: { id: '42' } })
```

## Search params en tant qu'état

C'est un des concepts les plus puissants. Au lieu de mettre des filtres dans useState, on les met dans L'URL:

```
export const Route = createFileRoute('/clothes/')({
  validateSearch: (search) => ({
    color: search.color as string | undefined,
    sort: (search.sort as 'date' | 'name') ?? 'date',
  }),
  component: ClothesList,
})

function ClothesList() {
  const { color, sort } = Route.useSearch()
  // ...
}
```

Avantages : URL partageable, retour arrière qui marche, état persisté au refresh.

## Outlet et nested routes

Comme React Router, les routes parentes ont un `<Outlet />` où les enfants s'affichent :

```
// __root.jsx
function RootLayout() {
  return (
    <>
       <Header />
       <Outlet />   {/* La route active s'affiche ici */}
    </>
  )
}
```

### Mental model

Compare à React Router :
- React Router → tu déclares des routes, tu charges les données dans les composants avec useEffect ou TanStack Query.
- TanStack Router → la route est une unité de chargement de données + UI, typée, où l'URL (params + search) est le vrai état de la page.

C'est très proche philosophiquement de Remix / Next App Router, mais en librairie pure côté client.

# Créer une route avec TanStack Router
Dans un projet la création d'une route passe par notre router TanStack Router (router React).

## Les fichiers et dossier à connaître:
- `/routes`: notre dossier qui va regrouper tout ce qui concerne la gestion des routes de ne notre application. 
- `__root.jsx`: ce fichier gère toutes nos routes.
- `index.jsx`: ce fichier est notre page d'accueil. Il correspond à notre URL `/`.

## Notions à comprendre:
- Le file-based routing crée automatiquement les routes à partir des fichiers dans routes/
- createFileRoute définit la configuration de la route
- __root.jsx est le layout parent, son `<Outlet />` affiche le contenu des pages enfants

## Comment ajouter sa première route: 
Dans cet exemple on va partir de l'idée que l'on souhaite ajouter la page qui va gérer les tags de l'utilisateur.
1. À la racine du dossier `/routes` on créé notre fichier JSX `tags.jsx`.
2. Dans le fichier `tags.jsx` on va implémenter sa route avec TanStack Router.
   ```javascript
   import { createFileRoute } from "@tanstack/react-router";

   // Ici on va aussi indiquer le nom de l'URL
   export const Route = createFileRoute('/tags') ({
       component: TagsPage,
   })

   function TagsPage() {
     return (
         <>
             <h1>Gestion des tags</h1>
         </>
    )
   }
   ```
3. On peut aller voir si l'URL `http://localhost:5173/tags` fonctionne.

## Créer une route dynamique

Créer une route avec un paramètre qui peut changer (exemple un id).


Créé le fichier avec `$` au début du nom du fichier. Ici `$id`. On mettant le fichier dans le dossier `routes/clothes/` TanStack détecte que l'url sera `clothes/$id`:
```javascript
// src/routes/clothes/$id.jsx est créé autmatique par Vite et TanStack Router
// Le nom du fichier va déterminer ce qu'on mettra dans 'createFileRoute()'

import { createFileRoute } from '@tanstack/react-router'
import ClothingDetailView from "@/features/wardrobe/views/ClothingDetailView.jsx";

export const Route = createFileRoute('/clothes/$id')({ # Vérifier que c'est le même nom que le nom du fichier
  component: ClothingDetail,
})

function ClothingDetail() {
    const { id } = Route.useParams() // La constante doit avoir le même nom que les paramètres
  return (
      <>
          <h2>TEST: { id }</h2> {/* On peut appeler la constante pour la faire afficher */}
          <ClothingDetailView />
      </>
  )
}
```

## Créer un lien vers une page

Pour naviguer vers une page avec TanStack Router, on utilise le composant `<Link>` ou le hook `useNavigate`.

Avec `<Link>`: 

```
import { Link } from '@tanstack/react-router'

<Link to="clothes/new_clothing">
   <Button className="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 shadow-lg" variant="defaultBis">
      <Plus />
      <span className="hidden md:inline">Ajouter un vêtement</span>
   </Button>
</Link>
```

Version où on stylise `<Link>` directement:

```
import { Link } from '@tanstack/react-router'
import { Button } from '@/components/ui/button'

function MonComposant() {
  return (
    <Button asChild>
      <Link to="/ma-page">Aller vers ma page</Link>
    </Button>
  )
}
```
> `asChild` permet au Button de shadcn d'adopter le comportement du `<Link>` sans ajouter un élément HTML en trop.

Avec useNavigate (quand la navigation est déclenchée par une logique). On utilise ce hook quand on veut naviguer après une action (ex: après avoir soumis un formulaire, ou selon une condition):

```
import { useNavigate } from '@tanstack/react-router'

function MonComposant() {
  const navigate = useNavigate()

  function handleClick() {
    // Tu peux mettre de la logique ici avant de naviguer
    console.log("Action effectuée !")
    navigate({ to: '/ma-page' })
  }

  return (
    <button onClick={handleClick}>Aller vers ma page</button>
  )
}
```

Avec un id (avec une route dynamique):

```
// Avec <Link>
<Link to="/vetements/$id" params={{ id: "42" }}>Voir le vêtement</Link>

// Avec useNavigate
navigate({ to: '/vetements/$id', params: { id: "42" } })
```

**En résumé:** on utilise `<Link>` par défaut, et `useNavigate` seulement quand tu as besoin de logique avant de rediriger.