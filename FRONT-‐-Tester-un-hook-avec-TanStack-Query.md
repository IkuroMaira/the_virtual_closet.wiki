# Frontend : Tester un hook avec TanStack Query

## Table des matières
1. [Pourquoi tester les hooks](#1-pourquoi-tester-les-hooks)
2. [Stack de test utilisée](#2-stack-de-test-utilisée)
3. [Configurer QueryClient pour les tests](#3-configurer-queryclient-pour-les-tests)
4. [Mocker les dépendances avec vi.mock](#4-mocker-les-dépendances-avec-vimock)
5. [Tester un hook avec renderHook](#5-tester-un-hook-avec-renderhook)
6. [Gérer l'asynchrone avec waitFor](#6-gérer-lasynchrone-avec-waitfor)
7. [Les cas à tester](#7-les-cas-à-tester)
8. [Exemple complet : useClothing](#8-exemple-complet--useclothing)
9. [Récapitulatif](#9-récapitulatif)

---

## 1. Pourquoi tester les hooks

Un hook custom est une **unité isolée de logique** — c'est la cible idéale pour un test unitaire. Tester `useClothing` permet de vérifier :

- Que les données sont bien retournées quand l'API répond correctement
- Que `isError` est `true` quand l'API échoue
- Que les erreurs spécifiques (ex: 404) sont bien propagées

**Pourquoi pas tester directement le composant ?**
Un composant mélange logique et affichage. Tester le hook seul permet d'isoler la logique de fetch sans se préoccuper du JSX.

---

## 2. Stack de test utilisée

| Librairie | Rôle |
|---|---|
| **Vitest** | Framework de test — runner, assertions, mocks |
| **React Testing Library** | `renderHook` pour tester les hooks React |

### Installation

```bash
npm install -D vitest @testing-library/react
```

### Configuration Vitest (`vite.config.js`)

```js
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
  },
})
```

`jsdom` simule un environnement navigateur — nécessaire pour les hooks React.

---

## 3. Configurer QueryClient pour les tests

`useQuery` a besoin d'un `QueryClient` fourni via `QueryClientProvider`. Sans lui, le test plante avec :

```
No QueryClient set, use QueryClientProvider to set one
```

### Solution : créer un wrapper

```jsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

function createWrapper() {
    const queryClient = new QueryClient({
        defaultOptions: {
            queries: {
                retry: false,  // Désactive les retry — les tests échouent immédiatement
            }
        }
    })

    return ({ children }) => (
        <QueryClientProvider client={queryClient}>
            {children}
        </QueryClientProvider>
    );
}
```

**Pourquoi `createWrapper()` (fonction) et pas une constante ?**

Un nouveau `QueryClient` doit être créé pour **chaque test** — sinon le cache TanStack Query persiste et les données d'un test polluent le suivant. La fonction garantit l'isolation.

**Pourquoi `retry: false` ?**

Par défaut, TanStack Query relance les requêtes échouées 3 fois. Dans les tests, ça ralentirait les cas d'erreur inutilement. `retry: false` fait échouer immédiatement.

---

## 4. Mocker les dépendances avec vi.mock

Un test unitaire ne doit **pas** faire de vrais appels réseau. On remplace `getItem` par un faux qui retourne ce qu'on veut.

### Déclarer le mock

```js
vi.mock('@/shared/services/clothes_api.jsx', () => ({
    getItem: vi.fn()
}));
```

**Points importants :**
- `vi.mock` doit être au **niveau racine** du fichier (pas dans `describe`)
- Vitest le hisse automatiquement avant les imports (hoisting)
- `vi.fn()` crée une fonction mock sans comportement par défaut

### Contrôler ce que le mock retourne

Dans chaque test, on définit le comportement du mock :

```js
// Simuler une réponse réussie (async)
getItem.mockResolvedValue({ id: 1, name: "Chemise lin blanche", ... })

// Simuler une erreur
getItem.mockRejectedValue(new Error('Erreur serveur'))

// Simuler une erreur 404
getItem.mockRejectedValue(new Error('Erreur HTTP! Status: 404'))
```

**`mockResolvedValue` vs `mockReturnValue`**

`getItem` est une fonction `async` — elle retourne une Promise. Il faut donc `mockResolvedValue` (simule une Promise résolue) et non `mockReturnValue` (valeur synchrone).

---

## 5. Tester un hook avec renderHook

`renderHook` exécute un hook en dehors d'un composant et expose son résultat.

```js
import { renderHook, waitFor } from "@testing-library/react";

const { result } = renderHook(() => useClothing(1), { wrapper: createWrapper() });
```

- `() => useClothing(1)` : appelle le hook avec l'id 1
- `wrapper: createWrapper()` : fournit le `QueryClientProvider`
- `result.current` : contient ce que le hook retourne à l'instant T

---

## 6. Gérer l'asynchrone avec waitFor

`useQuery` est asynchrone — les données n'arrivent pas immédiatement. Il faut attendre que le state se mette à jour.

```js
import { waitFor } from "@testing-library/react";

await waitFor(() => {
    expect(result.current.data).toEqual(fakeGarment);
});
```

`waitFor` relance l'assertion jusqu'à ce qu'elle passe (ou timeout). Le test doit être `async` :

```js
test('should return garment details', async () => {
    // ...
})
```

---

## 7. Les cas à tester

Pour un hook qui fetch un vêtement, trois cas couvrent l'essentiel :

| Cas | Mock | Ce qu'on vérifie |
|---|---|---|
| **Succès** | `mockResolvedValue(fakeGarment)` | `result.current.data` contient les données |
| **Erreur générique** | `mockRejectedValue(new Error('Erreur serveur'))` | `result.current.isError` est `true` + message d'erreur |
| **Erreur 404** | `mockRejectedValue(new Error('Erreur HTTP! Status: 404'))` | `result.current.isError` est `true` + message 404 |

---

## 8. Exemple complet : useClothing

### Le hook testé (`useClothing.js`)

```js
import { getItem } from "@/shared/services/clothes_api";
import { useQuery } from "@tanstack/react-query";

export const useClothing = (id) => {
  const { isPending, isError, data, error } = useQuery({
    queryKey: ["clothing", id],
    queryFn: () => getItem(id),
  });

  return { isPending, isError, data, error };
};
```

### Le fichier de test (`useClothing.test.js`)

```js
import { describe, test, expect, vi } from "vitest";
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { getItem } from "@/shared/services/clothes_api.jsx";
import { useClothing } from "../useClothing";

vi.mock('@/shared/services/clothes_api.jsx', () => ({
    getItem: vi.fn()
}));

function createWrapper() {
    const queryClient = new QueryClient({
        defaultOptions: { queries: { retry: false } }
    })
    return ({ children }) => (
        <QueryClientProvider client={queryClient}>
            {children}
        </QueryClientProvider>
    );
}

describe('useClothing', () => {

    test('should return garment details', async () => {
        const fakeGarment = {
            id: 1, name: "Chemise lin blanche", category: "shirt",
            color: "white", size: "L", status: "clean"
        }

        getItem.mockResolvedValue(fakeGarment)

        const { result } = renderHook(() => useClothing(1), { wrapper: createWrapper() });

        await waitFor(() => {
            expect(result.current.data).toEqual(fakeGarment);
        });
    });

    test('should return an error when service fails', async () => {
        getItem.mockRejectedValue(new Error('Erreur serveur'))

        const { result } = renderHook(() => useClothing(1), { wrapper: createWrapper() });

        await waitFor(() => {
            expect(result.current.isError).toBe(true);
        });
        expect(result.current.error.message).toBe('Erreur serveur');
    });

    test('should handle not found (404)', async () => {
        getItem.mockRejectedValue(new Error('Erreur HTTP! Status: 404'));

        const { result } = renderHook(() => useClothing(1), { wrapper: createWrapper() });

        await waitFor(() => {
            expect(result.current.isError).toBe(true);
        });
        expect(result.current.error.message).toBe('Erreur HTTP! Status: 404');
    });

})
```

---

## 9. Récapitulatif

```
1. vi.mock remplace getItem par un mock au niveau racine
          ↓
2. createWrapper() crée un QueryClient neuf + QueryClientProvider
          ↓
3. mockResolvedValue / mockRejectedValue définit le comportement du mock
          ↓
4. renderHook exécute le hook avec le wrapper
          ↓
5. waitFor attend que useQuery mette à jour le state
          ↓
6. expect vérifie data, isError ou error.message
```

### Règles à retenir

| Règle | Pourquoi |
|---|---|
| `vi.mock` au niveau racine | Vitest le histe avant les imports |
| `createWrapper()` comme fonction | Un `QueryClient` neuf par test = isolation du cache |
| `retry: false` dans QueryClient | Les erreurs échouent immédiatement, tests plus rapides |
| `mockResolvedValue` pour les fonctions `async` | `mockReturnValue` retourne une valeur synchrone, pas une Promise |
| `async/await` + `waitFor` | `useQuery` est asynchrone, il faut attendre le state |
