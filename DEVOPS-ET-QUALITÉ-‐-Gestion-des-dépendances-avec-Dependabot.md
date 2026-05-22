# Gestion des Dépendances

Ce wiki explique comment sont gérées les mises à jour de dépendances, les risques associés, et comment résoudre les conflits.

---

## Dependabot

Dependabot est configuré dans `.github/dependabot.yml`. Il crée automatiquement des Pull Requests chaque semaine pour mettre à jour les dépendances.

**Configuration actuelle :**

```yaml
updates:
  - package-ecosystem: "npm"
    directory: "/client"
    schedule:
      interval: "weekly"
    target-branch: "release-1.0.1"

  - package-ecosystem: "pip"
    directory: "/server"
    schedule:
      interval: "weekly"
    target-branch: "release-1.0.1"
```

### Risque : mises à jour partielles

Dependabot met à jour les packages **un par un**. Quand plusieurs packages sont liés (ex : `eslint` et ses plugins), des mises à jour séparées peuvent créer des incompatibilités.

**Exemple concret :** `eslint` a été monté en v10, mais `eslint-plugin-react-hooks` ne supporte que jusqu'à eslint v9. Résultat : `npm install` cassé.

### Solution : grouper les packages liés

Ajouter un `groups` dans `dependabot.yml` pour que les packages eslint soient toujours mis à jour ensemble :

```yaml
  - package-ecosystem: "npm"
    directory: "/client"
    schedule:
      interval: "weekly"
    target-branch: "release-1.0.1"
    groups:
      eslint:
        patterns:
          - "eslint*"
          - "@eslint/*"
```

Avec ce groupage, Dependabot crée **une seule PR** pour toutes les mises à jour eslint, et la CI vérifie leur compatibilité ensemble.

---

## Comprendre les peer dependencies

Une **peer dependency** est une dépendance qu'un package attend de trouver dans le projet, sans l'installer elle-même.

**Exemple :**
- `eslint-plugin-react-hooks@7.0.1` a pour peer dep : `eslint@^3 || ^4 || ... || ^9`
- Cela signifie : "j'ai besoin d'eslint, mais en version 3 à 9 maximum"
- Si le projet installe eslint v10, npm signale un conflit

**Lire un message ERESOLVE :**

```
npm error Found: eslint@10.2.0          ← version installée dans le projet
npm error peer eslint@"^9.0.0"          ← version attendue par le plugin
npm error from eslint-plugin-react-hooks@7.0.1
```

→ Il faut soit downgrader `eslint`, soit trouver une version du plugin compatible avec eslint 10.

---

## Décider quoi faire face à une mise à jour majeure

Quand Dependabot propose une mise à jour de version majeure (ex : v9 → v10) :

1. **Chercher le changelog** du package sur GitHub/npm pour voir ce qui a changé
2. **Vérifier la compatibilité** des plugins/dépendances associés
3. **Laisser la CI décider** : si la PR Dependabot passe la CI, c'est safe à merger
4. **Ne pas merger** si la CI échoue, même avec l'option `--force` de npm

---

## Référence des versions actuelles

| Package | Version | Contrainte | Raison |
|---|---|---|---|
| `eslint` | `^9.39.4` | Max v9 | `eslint-plugin-react-hooks@7` ne supporte pas eslint 10 encore |
| `jsdom` | `^29.0.2` | — | Présent mais non utilisé pour les tests (remplacé par happy-dom) |

> Mettre à jour ce tableau à chaque fois qu'une contrainte de version est ajoutée intentionnellement.
