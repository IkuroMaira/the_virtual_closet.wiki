Welcome to the the_virtual_closet wiki!

# FRONT
Pour une meilleure passation des sujets et aussi comme aide mémoire.

## Créer une route
Dans un projet la création d'une route passe par notre "module" (changer le terme pour celui qui est exacte) TanTask Router.

### Les fichiers et dossier à connaître :
- `/routes` : notre dossier qui va regrouper tout ce qui concerne la gestion des routes de ne notre application. 
- `__root.jsx` : ce fichier gère toutes nos routes.
- `index.jsx`: ce fichier est notre page d'accueil. Il correspond à notre URL `/`.

### Notions à comprendre :
- Le file-based routing crée automatiquement les routes à partir des fichiers dans routes/
- createFileRoute définit la configuration de la route
- __root.jsx est le layout parent, son `<Outlet />` affiche le contenu des pages enfants

### Comment ajouter sa première route : 
Dans cet exemple on va partir de l'idée que l'on souhaite ajouter la page qui va gérer les tags de l'utilisateur.
1. À la racine du dossier `/routes` on créé notre fichier JSX `tags.jsx`.
2. Dans le fichier `tags.jsx` on va implémenter sa route avec TanTask Router.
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

# BACK
## Créer un modèle et SQLModel
SQLModel crée les tables exactement comme tes modèles les décrivent. Si ton modéle Users ne définit que "id", il ne créera que la colonne "id".