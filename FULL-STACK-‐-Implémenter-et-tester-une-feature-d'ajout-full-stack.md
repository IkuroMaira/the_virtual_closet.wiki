# Full-stack : Implémenter et tester une feature d'ajout

Ce guide couvre le cycle complet d'une feature d'ajout : endpoint back, formulaire front, stratégie de tests, et écriture des tests unitaires + intégration des deux côtés.

## Table des matières
1. [Stratégie de tests : comment choisir](#1-stratégie-de-tests--comment-choisir)
2. [Back : exposer les valeurs d'Enum via une route FastAPI](#2-back--exposer-les-valeurs-denum-via-une-route-fastapi)
3. [Back : le piège de l'ordre des routes FastAPI](#3-back--le-piège-de-lordre-des-routes-fastapi)
4. [Front : formulaire avec react-hook-form + zod](#4-front--formulaire-avec-react-hook-form--zod)
5. [Front : hook useMutation pour créer une ressource](#5-front--hook-usemutation-pour-créer-une-ressource)
6. [Front : tests unitaires et d'intégration](#6-front--tests-unitaires-et-dintégration)
7. [Récapitulatif](#7-récapitulatif)

---

## 1. Stratégie de tests : comment choisir

Avant d'écrire un seul test, on définit ce qu'on teste, où, et pourquoi. Ce choix doit être **justifiable**.

### La distinction fondamentale

| Type | Ce qu'on isole | Ce qu'on mocke | Ce qu'on vérifie |
|---|---|---|---|
| **Unitaire** | Une seule couche | Toutes les dépendances | Logique interne de la couche |
| **Intégration** | Plusieurs couches ensemble | Seulement les bordures externes (BDD ou API) | Que les couches fonctionnent bien ensemble |

### Mapping par couche

**Côté back (FastAPI)**

| Test | Couche testée | Ce qu'on mocke | Cas à couvrir |
|---|---|---|---|
| Unitaire | Router | Service/repository | Cas nominal + données invalides (422) + erreurs métier (404, 409) |
| Intégration | Service + BDD | Rien (vraie BDD de test) | Cas nominal + erreurs réelles (doublon, inexistant) |

**Côté front (React)**

| Test | Ce qu'on teste | Ce qu'on mocke | Cas à couvrir |
|---|---|---|---|
| Unitaire | Hook TanStack Query | Appel API | Succès + erreur + isPending |
| Intégration | Composant + Hook ensemble | Seulement l'appel API | Rendu + validation + soumission |

### Pourquoi ce découpage ?

- Les **tests unitaires** localisent les bugs — si le router plante, on sait que c'est le router, pas la BDD.
- Les **tests d'intégration** détectent les régressions — ils vérifient que les pièces fonctionnent ensemble en conditions réelles.
- Mocker le hook dans un test de composant = test unitaire du composant, **pas** un test d'intégration.

---

## 2. Back : exposer les valeurs d'Enum via une route FastAPI

Quand un formulaire front utilise des `<Select>`, les options doivent venir du back — c'est le principe de **source unique de vérité** : si on change un Enum, le front se met à jour automatiquement.

### Créer l'endpoint

Dans `clothes_router.py`, ajouter une route `GET /enums` qui retourne un dictionnaire :

```python
from app.enums import ColorEnum, StatusEnum, CategoryEnum, SizeEnum, StyleEnum, SeasonEnum, MaterialsEnum

@router.get("/enums", response_model=dict)
def get_clothes_enums():
    return {
        "ColorEnum": [e.value for e in ColorEnum],
        "StatusEnum": [e.value for e in StatusEnum],
        "CategoryEnum": [e.value for e in CategoryEnum],
        "SizeEnum": [e.value for e in SizeEnum],
        "StyleEnum": [e.value for e in StyleEnum],
        "SeasonEnum": [e.value for e in SeasonEnum],
        "MaterialsEnum": [e.value for e in MaterialsEnum],
    }
```

**Pourquoi `e.value` et pas `e.name` ?**

Les Enum héritent de `str` — FastAPI accepte la **valeur** comme `"Tops"`, pas la clé Python `"tops"`. Le front doit envoyer cette valeur lors de la soumission.

### Côté front : hook pour récupérer les enums

```js
// hooks/useEnums.js
import { getAllEnums } from "../../../shared/services/clothes_api";
import { useQuery } from "@tanstack/react-query";

export const useEnums = () => {
    const { isPending, isError, data, error } = useQuery({
        queryKey: ["enums"],
        queryFn: () => getAllEnums()
    });
    return { isPending, isError, data, error };
};
```

### Utilisation dans un Select

```jsx
const { data: enums } = useEnums();

<SelectContent>
    <SelectGroup>
        <SelectLabel>Catégories</SelectLabel>
        {enums?.CategoryEnum?.map(item =>
            <SelectItem key={item} value={item}>{item}</SelectItem>
        )}
    </SelectGroup>
</SelectContent>
```

**Points importants :**
- `enums?.CategoryEnum?.map(...)` — le double `?.` protège contre `undefined` pendant le chargement.
- `key={item}` — obligatoire sur chaque élément généré par `.map()`, sinon React ne sait pas quel élément mettre à jour.

---

## 3. Back : le piège de l'ordre des routes FastAPI

### Le problème

FastAPI matche les routes **dans l'ordre de définition**. Si `GET /{item_id}` est défini avant `GET /enums`, FastAPI interprète `/enums` comme une valeur de `{item_id}` et retourne un **422 Unprocessable Entity** :

```json
{
  "detail": [{
    "type": "int_parsing",
    "loc": ["path", "item_id"],
    "msg": "Input should be a valid integer, unable to parse string as an integer",
    "input": "enums"
  }]
}
```

Le typage `item_id: int` ne suffit pas — FastAPI tente le match structurel d'abord, puis valide le type. S'il échoue, il retourne 422 sans essayer la route suivante.

### Solution 1 : ordre des routes (rapide mais fragile)

Placer toutes les routes statiques **avant** les routes dynamiques dans le fichier.

### Solution 2 : préfixer les routes dynamiques (robuste)

Renommer `/{item_id}` en `/item/{item_id}` — les routes statiques et dynamiques ne peuvent plus jamais se confondre, peu importe l'ordre :

```python
# Avant (ambigu)
@router.get("/{item_id}", ...)
@router.get("/enums", ...)   # ← conflit possible

# Après (non-ambigu)
@router.get("/item/{item_id}", ...)
@router.get("/enums", ...)   # ← aucun conflit possible
```

**Conséquence :** mettre à jour tous les appels côté front qui utilisaient `/{item_id}`.

---

## 4. Front : formulaire avec react-hook-form + zod

### Pourquoi cette combinaison ?

- `react-hook-form` gère l'état du formulaire et la soumission.
- `zod` définit le schéma de validation (types, contraintes, messages d'erreur).
- `zodResolver` connecte les deux.

### Schéma de validation

```js
import { z } from "zod";

const schema = z.object({
    name: z.string().min(2, "Le nom doit contenir au moins 2 caractères.").max(50, "Le nom ne peut pas dépasser 50 caractères."),
    category: z.string().min(1, "La catégorie est obligatoire."),
    color: z.string().min(1, "La couleur est obligatoire."),
    note: z.coerce.number().int().min(1).max(5).optional().or(z.literal("")),
    comment: z.string().optional(),
});
```

**`z.coerce.number()`** : convertit automatiquement une string `"4"` en nombre `4` — utile pour les `<Select>` qui retournent toujours des strings.

### Initialisation du formulaire

```jsx
import { useForm, Controller } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

const { register, handleSubmit, control, formState: { errors } } = useForm({
    resolver: zodResolver(schema),
    defaultValues: { name: '', category: '', color: '' },
});
```

### Champs texte avec `register`

```jsx
<Input id="name" {...register("name")} />
{errors.name && <p className="text-destructive">{errors.name.message}</p>}
```

### Champs Select avec `Controller`

Les composants UI custom (Shadcn, Radix) ne sont pas des inputs HTML natifs — `register` ne fonctionne pas. Il faut `Controller` :

```jsx
<Controller
    name="category"
    control={control}
    render={({ field }) => (
        <Select onValueChange={field.onChange} value={field.value}>
            <SelectTrigger>
                <SelectValue placeholder="Choisissez la catégorie" />
            </SelectTrigger>
            <SelectContent>
                {enums?.CategoryEnum?.map(item =>
                    <SelectItem key={item} value={item}>{item}</SelectItem>
                )}
            </SelectContent>
        </Select>
    )}
/>
{errors.category && <p className="text-destructive">{errors.category.message}</p>}
```

### Soumission

```jsx
const onSubmit = (data) => mutate(data);

<form onSubmit={handleSubmit(onSubmit)}>
    {/* champs */}
    <Button type="submit">Envoyer</Button>
</form>
```

`handleSubmit` intercepte la soumission, valide les données avec zod, et n'appelle `onSubmit` que si la validation passe.

---

## 5. Front : hook useMutation pour créer une ressource

### Pourquoi `useMutation` et pas `useQuery` ?

| Hook | Usage |
|---|---|
| `useQuery` | Lire des données (GET) |
| `useMutation` | Créer, modifier, supprimer (POST, PATCH, DELETE) |

### Déléguer onSuccess/onError au composant

```js
// hooks/useCreateClothing.js
import { useMutation } from "@tanstack/react-query";
import { createClothing } from "../../../shared/services/clothes_api";

export const useCreateClothing = ({ onSuccess, onError } = {}) => {
    const { isPending, isError, mutate, error } = useMutation({
        mutationFn: createClothing,
        onSuccess,
        onError,
    });
    return { mutate, isPending, isError, error };
};
```

**Pourquoi passer `onSuccess`/`onError` en paramètre ?**

La navigation et les toasts dépendent du contexte d'utilisation. En les externalisant, le hook reste **réutilisable** sans embarquer de logique de navigation.

### Utilisation dans le composant

```jsx
const navigate = useNavigate();

const { mutate } = useCreateClothing({
    onSuccess: () => {
        toast.success('Le vêtement a bien été ajouté !');
        navigate({ to: '/' });
    },
    onError: () => toast.error('Une erreur est survenue, veuillez réessayer.'),
});
```

---

## 6. Front : tests unitaires et d'intégration

### Test unitaire du hook `useCreateClothing`

```jsx
import { describe, test, expect, vi } from "vitest";
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { createClothing } from "@/shared/services/clothes_api";
import { useCreateClothing } from "../useCreateClothing";

vi.mock('@/shared/services/clothes_api', () => ({
    createClothing: vi.fn()
}));

function createWrapper() {
    const queryClient = new QueryClient({
        defaultOptions: { mutations: { retry: false } }
    });
    return ({ children }) => (
        <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    );
}

describe('useCreateClothing', () => {
    test('should call onSuccess with the response', async () => {
        const fakeClothing = { id: 1, name: "t-shirt", category: "Tops", color: "Bleu" };
        createClothing.mockResolvedValue(fakeClothing);

        const onSuccess = vi.fn();
        const { result } = renderHook(() => useCreateClothing({ onSuccess }), {
            wrapper: createWrapper()
        });

        result.current.mutate(fakeClothing);

        await waitFor(() => {
            expect(onSuccess).toHaveBeenCalled();
            expect(onSuccess.mock.calls[0][0]).toEqual(fakeClothing);
        });
    });

    test('should call onError when createClothing fails', async () => {
        createClothing.mockRejectedValue(new Error('Erreur serveur'));

        const onError = vi.fn();
        const { result } = renderHook(() => useCreateClothing({ onError }), {
            wrapper: createWrapper()
        });

        result.current.mutate({ name: "t-shirt", category: "Tops", color: "Bleu" });

        await waitFor(() => {
            expect(onError).toHaveBeenCalled();
            expect(result.current.isError).toBe(true);
        });
    });

    test('should set isPending to true while mutating', async () => {
        createClothing.mockImplementation(() => new Promise(() => {})); // Promise qui ne se résout jamais

        const { result } = renderHook(() => useCreateClothing(), {
            wrapper: createWrapper()
        });

        result.current.mutate({ name: "t-shirt", category: "Tops", color: "Bleu" });

        await waitFor(() => {
            expect(result.current.isPending).toBe(true);
        });
    });
});
```

### Test d'intégration du formulaire

Le test d'intégration teste **composant + hook ensemble** — seul l'appel API est mocké.

```jsx
import { describe, test, expect, vi } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import AddClothingView from "../AddClothingView";
import { createClothing, getAllEnums } from "@/shared/services/clothes_api";

const mockNavigate = vi.fn();

vi.mock("@/shared/services/clothes_api", () => ({
    getAllEnums: vi.fn(),
    createClothing: vi.fn(),
}));

vi.mock("@tanstack/react-router", () => ({
    useNavigate: () => mockNavigate,
}));

vi.mock("sonner", () => ({
    toast: { success: vi.fn(), error: vi.fn() },
}));

function createWrapper() {
    const queryClient = new QueryClient({
        defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
    });
    return ({ children }) => (
        <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    );
}

describe("AddClothingView — intégration", () => {
    test("affiche le formulaire", () => {
        getAllEnums.mockResolvedValue({});
        render(<AddClothingView />, { wrapper: createWrapper() });

        expect(screen.getByText("Ajouter un vêtement à votre dressing")).toBeInTheDocument();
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

    test("affiche les erreurs de validation si category et color sont vides", async () => {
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

**Différence clé entre test unitaire et intégration front :**

| | Test unitaire | Test d'intégration |
|---|---|---|
| `useCreateClothing` mocké ? | Oui | **Non** |
| API (`createClothing`) mockée ? | Oui | Oui |
| Ce qu'on vérifie | Logique du composant seul | Composant + hook ensemble |

---

## 7. Récapitulatif

```
Feature d'ajout full-stack

BACK
├── Endpoint GET /enums → retourne les valeurs des Enums pour le front
├── Endpoint POST /new_clothing avec status_code=201
├── Routes dynamiques préfixées /item/{item_id} → évite les conflits de routing
├── Tests unitaires → router avec service mocké (MagicMock + patch)
└── Tests d'intégration → service + vraie BDD de test (rollback après chaque test)

FRONT
├── useEnums (useQuery) → récupère les options des Select depuis le back
├── useCreateClothing (useMutation) → crée un vêtement, délègue onSuccess/onError
├── ClothingForm → react-hook-form + zod + Controller pour les Select
├── Tests unitaires → hook avec API mockée (vi.mock + mockResolvedValue)
└── Tests d'intégration → composant + hook ensemble, seule l'API mockée
```

### Checklist pour implémenter une feature d'ajout

- [ ] Lire le modèle back (`ClotheCreate`) pour connaître le payload attendu
- [ ] Définir la stratégie de tests avant de coder (unitaire/intégration, ce qu'on mocke)
- [ ] Créer l'endpoint back avec le bon `status_code` (201 pour une création)
- [ ] Préfixer les routes dynamiques `/item/{id}` pour éviter les conflits de routing
- [ ] Créer le hook `useMutation` en déléguant `onSuccess`/`onError` au composant
- [ ] Utiliser `Controller` pour les composants Select custom (pas `register`)
- [ ] Chaîner les `?.` sur les données potentiellement `undefined`
- [ ] Ajouter une `key` sur chaque élément généré par `.map()`
- [ ] Écrire les tests unitaires (router mocké côté back, hook mocké côté front)
- [ ] Écrire les tests d'intégration (vraie BDD côté back, vraie API mockée côté front)
