Welcome to the the_virtual_closet wiki!

# FRONT
Pour une meilleure passation des sujets et aussi comme aide mémoire.

## Créer une route
Dans une projet la création d'une route passe par notre "module" (changer le terme pour celui qui est exacte) TanTask Router.

### Les fichiers et dossier à connaître :
- `/routes` : notre dossier qui va regrouper tout ce qui concerne la gestion des routes de ne notre application. 
- `__root.jsx` : ce fichier gère toutes nos routes.
- ìndex.jsx`: ce fichier est notre page d'accueil. Il correspond à notre URL `/`.

### Comment ajouter sa première route
Dans cet exemple on va partir de l'idée que l'on souhaite ajouter la page qui va gérer les tags de l'utilisateur.
1. À la racine du dossier `/routes` on créé notre fichier JSX `tags.jsx`.
2. Dans le fichier `tags.jsx` on va implémenter sa route avec TanTask Router.