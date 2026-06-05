# Frontend : Tests d'intégration des vues avec Vitest

## Table des matières
1. [Unitaire vs Intégration au frontend](#1-unitaire-vs-intégration-au-frontend)
2. [Structure des tests](#2-structure-des-tests)
3. [Les outils utilisés](#3-les-outils-utilisés)
4. [Tester une vue qui affiche des données](#4-tester-une-vue-qui-affiche-des-données)
5. [Tester un formulaire](#5-tester-un-formulaire)
6. [La limite des Select Radix UI](#6-la-limite-des-select-radix-ui)
7. [Lancer les tests](#7-lancer-les-tests)
8. [Récapitulatif](#8-récapitulatif)

---

## 1. Unitaire vs Intégration au frontend

| Type | Ce qu'on teste | Ce qu'on mocke |
|---|---|---|
| **Unitaire (hook)** | La logique du hook seule | L'appel API (`vi.mock`) |
| **Intégration (vue)** | Le composant + ses hooks ensemble | L'appel API uniquement |

Un test d'intégration frontend rend le **vrai composant** avec ses vraies dépendances (hooks, validation Zod, état React). Seul l'appel réseau est mocké.

---

## 2. Structure des tests

Les tests d'intégration suivent la même architecture que le code source :

```
features/wardrobe/
├── hooks/
│   └── __tests__/
│       ├── useClothing.test.jsx       # Tests unitaires des hooks
│       └── useCreateClothing.test.jsx
└── views/
    └── __tests__/
        ├── WardrobeView.test.jsx      # Tests d'intégration des vues
        └── AddClothingView.test.jsx
```

---

## 3. Les outils utilisés

| Outil | Rôle |
|---|---|
| **Vitest** | Runner de tests, assertions, mocks (`vi.mock`, `vi.fn`) |
| **React Testing Library** | `render`, `screen`, `waitFor` pour tester les composants |
| **@testing-library/user-event** | Simule les interactions utilisateur (clic, frappe) |
| **QueryClientProvider** | Fournit le contexte TanStack Query aux composants |

### Le wrapper QueryClient

Toujours créer un `QueryClient` neuf par test pour éviter que le cache persiste :

```jsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

function createWrapper() {
    const queryClient = new QueryClient({
        defaultOptions: { queries: { retry: false } },
    });
    return ({ children }) => (
        <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    );
}
```

---

## 4. Tester une vue qui affiche des données

### Exemple : `WardrobeView`

`WardrobeView` utilise `useClothes` → `getAllClothes` (API). On mocke `getAllClothes` directement.

```jsx
import { describe, test, expect, vi } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import WardrobeView from "../WardrobeView";
import { getAllClothes } from "@/shared/services/clothes_api";

vi.mock("@/shared/services/clothes_api", () => ({
    getAllClothes: vi.fn(),
}));

// Mocker Link de TanStack Router (pas de vrai routeur dans les tests)
vi.mock("@tanstack/react-router", () => ({
    Link: ({ children }) => <a>{children}</a>,
}));

function createWrapper() { /* ... voir section 3 */ }

describe("WardrobeView", () => {
    test("affiche les vêtements retournés par l'API", async () => {
        getAllClothes.mockResolvedValue([
            { id: 1, name: "T-shirt", category: "Tops", color: "Bleu", status: "Actif", size: "M", style: null, season: null, note: null, picture: null },
            { id: 2, name: "Jean", category: "Pantalons", color: "Noir", status: "Actif", size: "L", style: null, season: null, note: null, picture: null },
        ]);

        render(<WardrobeView />, { wrapper: createWrapper() });

        await waitFor(() => {
            expect(screen.getByText("T-shirt")).toBeInTheDocument();
            expect(screen.getByText("Jean")).toBeInTheDocument();
        });
    });

    test("affiche un message quand la garde-robe est vide", async () => {
        getAllClothes.mockResolvedValue([]);

        render(<WardrobeView />, { wrapper: createWrapper() });

        await waitFor(() => {
            expect(screen.getByText("Aucun vêtement dans votre garde-robe pour le moment.")).toBeInTheDocument();
        });
    });

    test("affiche le message de chargement", () => {
        getAllClothes.mockImplementation(() => new Promise(() => {})); // Promesse qui ne résout jamais

        render(<WardrobeView />, { wrapper: createWrapper() });

        expect(screen.getByText("Loading...")).toBeInTheDocument();
    });

    test("affiche un message d'erreur si l'API échoue", async () => {
        getAllClothes.mockRejectedValue(new Error("Erreur serveur"));

        render(<WardrobeView />, { wrapper: createWrapper() });

        await waitFor(() => {
            expect(screen.getByText("Error: Erreur serveur")).toBeInTheDocument();
        });
    });
});
```

### Les cas à tester pour une vue de liste

| Cas | Mock | Ce qu'on vérifie |
|---|---|---|
| **Données présentes** | `mockResolvedValue([item1, item2])` | Les noms apparaissent dans le DOM |
| **Liste vide** | `mockResolvedValue([])` | Le message "aucun élément" s'affiche |
| **Chargement** | `mockImplementation(() => new Promise(() => {}))` | "Loading..." s'affiche |
| **Erreur API** | `mockRejectedValue(new Error(...))` | Le message d'erreur s'affiche |

---

## 5. Tester un formulaire

### Exemple : `AddClothingView`

Le formulaire utilise `useCreateClothing` → `createClothing` (API) et `react-hook-form` + Zod pour la validation.

**Stratégie :** on mocke `useCreateClothing` directement (pas `createClothing`) pour capturer l'appel à `mutate`. Cela permet de tester la validation du formulaire et le câblage hook→formulaire sans dépendre des composants Select Radix UI.

```jsx
import { describe, test, expect, vi } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import AddClothingView from "../AddClothingView";
import { getAllEnums } from "@/shared/services/clothes_api";

const mockMutate = vi.fn();

vi.mock("@/shared/services/clothes_api", () => ({
    getAllEnums: vi.fn(),
}));

// On mocke le hook entier pour capturer l'appel à mutate
vi.mock("../../hooks/useCreateClothing", () => ({
    useCreateClothing: vi.fn(() => ({
        mutate: mockMutate,
        isPending: false,
        isError: false,
    })),
}));

vi.mock("@tanstack/react-router", () => ({
    useNavigate: () => vi.fn(),
}));

vi.mock("sonner", () => ({
    toast: { success: vi.fn(), error: vi.fn() },
}));

function createWrapper() { /* ... voir section 3 */ }

describe("AddClothingView", () => {
    test("affiche le formulaire de création", () => {
        getAllEnums.mockResolvedValue({});

        render(<AddClothingView />, { wrapper: createWrapper() });

        expect(screen.getByText("Ajouter un vêtement à votre dressing")).toBeInTheDocument();
        expect(screen.getByPlaceholderText("Quel petit nom ?")).toBeInTheDocument();
    });

    test("affiche une erreur de validation si le nom est vide", async () => {
        getAllEnums.mockResolvedValue({});
        const user = userEvent.setup();

        render(<AddClothingView />, { wrapper: createWrapper() });

        await user.click(screen.getByRole("button", { name: /submit/i }));

        await waitFor(() => {
            expect(screen.getByText("Le nom doit contenir au moins 2 caractères.")).toBeInTheDocument();
        });
    });

    test("affiche les erreurs de validation pour category et color", async () => {
        getAllEnums.mockResolvedValue({});
        const user = userEvent.setup();

        render(<AddClothingView />, { wrapper: createWrapper() });

        await user.type(screen.getByPlaceholderText("Quel petit nom ?"), "Mon t-shirt");
        await user.click(screen.getByRole("button", { name: /submit/i }));

        await waitFor(() => {
            expect(screen.getByText("La catégorie est obligatoire.")).toBeInTheDocument();
            expect(screen.getByText("La couleur est obligatoire.")).toBeInTheDocument();
        });
    });
});
```

### Les mocks nécessaires pour un formulaire

| Dépendance | Pourquoi la mocker |
|---|---|
| `getAllEnums` | Évite un appel réseau pour remplir les Select |
| `useCreateClothing` | Capture `mutate` sans appel API réel |
| `useNavigate` | Évite une erreur "no router context" |
| `sonner` | Évite que le toast tente de s'afficher en jsdom |

---

## 6. La limite des Select Radix UI

Les composants `Select` de Radix UI utilisent des **portails DOM** — ils rendent leur contenu en dehors de l'arbre React principal. Dans un environnement jsdom/happy-dom, les interactions avec ces composants (ouvrir, sélectionner une option) ne fonctionnent pas de manière fiable.

**Ce qu'on peut tester en Vitest :**
- Le rendu du formulaire
- Les messages d'erreur de validation Zod
- Que `mutate` est appelé avec les bonnes données (si les champs requis sont des `<input>`)

**Ce qui nécessite des tests E2E (Playwright / Cypress) :**
- Sélectionner une option dans un Select Radix UI
- Tester le happy path complet (remplir tous les champs + soumettre)
- Vérifier la redirection après création

---

## 7. Lancer les tests

```bash
cd client

# Tous les tests (mode watch)
npm test

# Tous les tests (une seule fois)
npm test -- --run

# Un fichier spécifique
npm test -- --run src/features/wardrobe/views/__tests__/WardrobeView.test.jsx
```

---

## 8. Récapitulatif

```
Tests d'intégration d'une vue
    vi.mock remplace les appels API par des fns mockées
          ↓
    vi.mock remplace useNavigate et les libs externes (sonner, router)
          ↓
    createWrapper() fournit un QueryClientProvider neuf
          ↓
    render(<MaVue />, { wrapper: createWrapper() }) rend le vrai composant
          ↓
    mockResolvedValue / mockRejectedValue contrôle la réponse API
          ↓
    waitFor attend que React re-rende avec les nouvelles données
          ↓
    screen.getByText / getByPlaceholderText vérifie ce qui est affiché
          ↓
    userEvent.type / userEvent.click simule les interactions
```

### Règles à retenir

| Règle | Pourquoi |
|---|---|
| `createWrapper()` comme fonction | Un `QueryClient` neuf par test = pas de cache partagé |
| Mocker `useNavigate` | TanStack Router lève une erreur sans contexte routeur |
| Mocker `sonner` | Le toast ne peut pas s'afficher en jsdom |
| `mockMutate` déclaré en dehors des tests | Accessible dans tous les tests + `mockClear()` entre les tests |
| `await waitFor(...)` pour les assertions asynchrones | `useQuery` met à jour le state après un tick |
| Tester les Select Radix UI → Playwright | Les portails DOM ne fonctionnent pas dans jsdom |
