# L'architecture front basée sur les features

Notre architecture de projet est basée sur une conception qui priorise la feature. Ça s'appelle la Feature-Based Architecture (ou Feature-Sliced Design dans sa version plus formalisée).

Le principe : au lieu d'organiser le code par type technique (tous les composants ensemble, tous les hooks ensemble, tous les services ensemble), on organise par domaine métier (tout ce qui concerne les produits ensemble, tout ce qui concerne les utilisateurs ensemble).

Organisation par type technique :
```
src/
   components/   ← tous les composants
   hooks/        ← tous les hooks
   services/     ← tous les services
```

Organisation par feature :
```
src/
  features/
    products/   ← composants + hooks + services des produits
    users/      ← composants + hooks + services des utilisateurs
  shared/       ← ce qui est commun à toutes les features
```

L'avantage : quand tu travailles sur une feature, tout est au même endroit. Tu n'as pas à chercher dans 5 dossiers différents. On peut développer une feature sans toucher aux autres.

## Distinction entre les dossiers

| Dossier | Rôle |
| --- | --- |
| components | Petits morceaux réutilisables : ClothingCard |
| hooks | Logique métier extraite : useClothes. Un hook React Query par opération |
| views | Pages entières composées de components : ex. WardrobeView, ClothingDetail |

Une view est ce qui correspond à une route — elle orchestre plusieurs components sans contenir de logique métier propre. Tes routes appellent une view, la view assemble des components.

# Design Patterns présents

## Hooks par opération
Le pattern du projet (voir useClothes.js) est : un hook React Query par opération.