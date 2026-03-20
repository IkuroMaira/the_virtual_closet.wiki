Dans une app React, on sépare le code qui **affiche** les données du code qui **va chercher** les données. Les "services" sont des fichiers qui regroupent toutes les fonctions de communication avec un serveur externe. Le service API sait où aller, quoi demander et comment rapporter le résultat.

# Dans notre projet
- Connaît l'adresse du backend (l'URL de base)
- Contient des fonctions comme `getAllProducts()`, `createProduct()`, `deleteProduct()`
- Chaque fonction fait un appel HTTP et retourne les données
- Les composants React n'ont **aucune idée** de comment les données arrivent — ils appellent juste la fonction

# Séparation services / hooks / composants

C'est une chaîne de responsabilité où chaque couche a **un seul rôle**:

| Couche | Rôle | Analogie |
| --- | ––– | --- |
| **Service** | Communiquer avec le backend | Le téléphone qui appelle le fournisseur |
| **Hook** | Gérer l'état et la logique | Le gestionnaire de stock qui décide quoi faire des données |
| **Composant** | Afficher à l'écran | La vitrine du magasin |

Le composant ne sait pas d'où viennent les données. Le hook ne sait pas comment le backend fonctionne. Le service ne sait pas comment les données seront affichées. Chacun fait **une seule chose** et la fait bien.

Si demain tu changes de backend (nouvelle API, Firebase, etc.), tu modifies seulement le service. Les hooks et composants ne changent pas.

# Le Design pattern basé sur les features
Notre architecture de projet est basée sur une conception qui priorise la feature. Ça s'appelle la Feature-Based Architecture (ou Feature-Sliced Design dans sa version plus formalisée).

Le principe : au lieu d'organiser le code par type technique (tous les composants ensemble, tous les hooks ensemble, tous les services ensemble), on organise par domaine métier (tout ce qui concerne les produits ensemble, tout ce qui concerne les utilisateurs ensemble).

Organisation par type technique :
  src/
    components/   ← tous les composants
    hooks/        ← tous les hooks
    services/     ← tous les services

Organisation par feature :
  src/
    features/
      products/   ← composants + hooks + services des produits
      users/      ← composants + hooks + services des utilisateurs
    shared/       ← ce qui est commun à toutes les features

L'avantage : quand tu travailles sur une feature, tout est au même endroit. Tu n'as pas à chercher dans 5 dossiers différents.