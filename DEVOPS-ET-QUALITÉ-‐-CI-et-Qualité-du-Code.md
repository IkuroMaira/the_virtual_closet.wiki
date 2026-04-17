# CI et Qualité du Code

Ce wiki explique comment fonctionne notre intégration continue (CI), pourquoi elle a été mise en place, et comment la faire évoluer.

---

## Pourquoi une CI ?

Sans CI, les Pull Requests (y compris celles de Dependabot) pouvaient être mergées sans aucune vérification automatique. Cela a causé un conflit de dépendances silencieux : `eslint` a été mis à jour vers la version 10, incompatible avec `eslint-plugin-react-hooks`, ce qui a cassé `npm install` en local sans que personne ne s'en aperçoive au moment du merge.

**Règle générale :** une PR ne devrait jamais pouvoir être mergée si les dépendances ne s'installent pas ou si les tests échouent.

---

## Le fichier `.github/workflows/ci.yml`

Le workflow se déclenche automatiquement sur :
- chaque **Pull Request** ciblant `main` ou `release-1.0.1`
- chaque **push** sur ces mêmes branches

Il contient deux jobs indépendants qui tournent en parallèle.

### Job `client` — Frontend React

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
    cache-dependency-path: client/package-lock.json

- name: Install dependencies
  run: npm install

- name: Lint
  run: npm run lint

- name: Test
  run: npm test -- --run
```

**Ce que chaque étape vérifie :**

| Étape | Ce qu'elle détecte |
|---|---|
| `npm install` | Conflits de dépendances (peer deps incompatibles) |
| `npm run lint` | Erreurs ESLint (variables inutilisées, règles React, etc.) |
| `npm test -- --run` | Tests unitaires qui échouent |

> `--run` est important : sans lui, Vitest tourne en mode watch interactif et la CI ne se termine jamais.

### Job `server` — Backend FastAPI

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: server/requirements.txt

- name: Install dependencies
  run: pip install -r requirements.txt
```

Pour l'instant, seule l'installation des dépendances est vérifiée. Quand des tests Python seront ajoutés (avec `pytest`), il suffira d'ajouter une étape :

```yaml
- name: Test
  run: pytest
```

---

## Protection de branche

Pour que la CI soit réellement bloquante, la branche doit être protégée sur GitHub.

**Étapes :**
1. Aller sur le dépôt GitHub → **Settings** → **Branches**
2. Cliquer sur **Add branch ruleset**
3. Remplir :
   - **Ruleset name** : `Protect release-1.0.1`
   - **Target branches** : `release-1.0.1`
   - Cocher **Require status checks to pass**
   - Ajouter les checks : `Client — install, lint, test` et `Server — install dependencies`
   - Cocher **Require branches to be up to date before merging**
4. **Save changes**

> Les status checks n'apparaissent dans la liste qu'après que le workflow ait tourné au moins une fois sur une PR.

---

## Faire évoluer la CI

### Ajouter une vérification

Ajouter une étape dans le job concerné dans `.github/workflows/ci.yml` :

```yaml
- name: Type check
  run: npx tsc --noEmit
```

### Ajouter un job (ex : build de production)

```yaml
  build:
    name: Client — build
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: client
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: client/package-lock.json
      - run: npm install
      - run: npm run build
```

### Changer la version de Node

Modifier `node-version: 22` dans le job `client`. Vérifier la compatibilité avec les dépendances avant de monter de version.

---

## Erreurs fréquentes et solutions

### `ERESOLVE could not resolve`

**Symptôme :** `npm install` échoue avec un conflit de peer dependencies.

**Cause fréquente :** Dependabot a mis à jour un package sans tenir compte de ses dépendances liées (ex : `eslint` mis à jour vers une version incompatible avec un plugin).

**Solution :**
1. Lire le message d'erreur — il indique quel package pose problème et quelle version est attendue
2. Downgrader le package incriminé dans `package.json` vers une version compatible
3. Relancer `npm install`

### Tests qui ne se terminent pas en CI

**Symptôme :** Le job `Test` tourne indéfiniment.

**Cause :** Vitest est lancé sans `--run`, il attend une interaction clavier.

**Solution :** Toujours utiliser `npm test -- --run` en CI.

### `ESM top-level await` dans Vitest

**Symptôme :** `Error: require() cannot be used on an ESM graph with top-level await`

**Cause :** jsdom 29+ dépend d'un module ESM avec `top-level await`, incompatible avec Vitest.

**Solution :** Utiliser `environment: 'happy-dom'` à la place de `'jsdom'` dans `vite.config.js`.
