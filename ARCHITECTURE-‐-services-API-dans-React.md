Dans une app React, on sépare le code qui affiche les données du code qui va chercher les données. Les "services" sont des fichiers qui regroupent toutes les fonctions de communication avec un serveur externe. Le service API sait où aller, quoi demander et comment rapporter le résultat.

### Dans notre projet:
- Connaît l'adresse du backend (l'URL de base)
- Contient des fonctions comme getAllProducts(), createProduct(), deleteProduct()
- Chaque fonction fait un appel HTTP et retourne les données
- Les composants React n'ont aucune idée de comment les données arrivent — ils appellent juste la fonction