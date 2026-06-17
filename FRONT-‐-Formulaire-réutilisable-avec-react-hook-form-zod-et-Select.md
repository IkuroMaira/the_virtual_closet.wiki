# Frontend : Formulaire réutilisable avec react-hook-form, zod et Select

Ce guide explique comment implémenter un formulaire React réutilisable (création et modification) qui combine `react-hook-form`, `zod`, et des composants `Select` custom. Il couvre notamment le piège de compatibilité entre les types Zod et les valeurs string des Select, et le pattern de séparation des responsabilités entre le formulaire et la vue.

## Table des matières
1. [Architecture : séparer le formulaire de la logique métier](#1-architecture--séparer-le-formulaire-de-la-logique-métier)
2. [Le piège : Zod et les Select retournent des types incompatibles](#2-le-piège--zod-et-les-select-retournent-des-types-incompatibles)
3. [La solution : toFormValues et handleFormSubmit](#3-la-solution--toformvalues-et-handleformsubmit)
4. [Schéma Zod pour un formulaire mixte](#4-schéma-zod-pour-un-formulaire-mixte)
5. [Connecter un Select custom avec Controller](#5-connecter-un-select-custom-avec-controller)
6. [Remplir les options depuis le back avec useEnums](#6-remplir-les-options-depuis-le-back-avec-useenums)
7. [La vue AddClothingView : logique métier et navigation](#7-la-vue-addclothingview--logique-métier-et-navigation)
8. [Récapitulatif](#8-récapitulatif)

---

## 1. Architecture : séparer le formulaire de la logique métier

Le formulaire (`ClothingForm`) est un composant **pur** — il ne sait pas si on crée ou modifie un vêtement. Il reçoit ses instructions via des props.

La vue (`AddClothingView`) porte la **logique métier** : appel API, toast, navigation.

```
AddClothingView
├── useCreateClothing (mutation API)
├── useNavigate (redirection)
├── toast (notification)
└── <ClothingForm onSubmit={...} clothingData={...} />
        ├── useEnums (chargement des options)
        ├── react-hook-form (état du formulaire)
        └── zod (validation)
```

**Pourquoi cette séparation ?**

`ClothingForm` devient réutilisable pour la modification d'un vêtement sans changer une ligne du formulaire. Seule la vue change (`UpdateClothingView` à la place de `AddClothingView`).

---

## 2. Le piège : Zod et les Select retournent des types incompatibles

### Le problème

Zod définit `note` comme un nombre :
```js
note: z.coerce.number().int().min(1).max(5).optional()
```

Mais un composant `<Select>` retourne **toujours une string** : `"4"`, pas `4`.

De plus, si on pré-remplit le formulaire avec des données existantes (modification), `note` vaut `4` (number). Le `Select` cherche une option avec `value={4}` — mais ses options ont `value="1"`, `"2"`, etc. (strings). **Aucune option ne se sélectionne**.

### Pourquoi `z.coerce` ne suffit pas ici

`z.coerce.number()` convertit la string en nombre **au moment de la validation finale**, mais le formulaire stocke et compare les valeurs en interne avant ça. Si `defaultValues` contient `note: 4` (number) et que le Select utilise `value={field.value}`, il compare `4 === "4"` → `false` → aucune sélection.

---

## 3. La solution : toFormValues et handleFormSubmit

Deux fonctions encadrent le cycle de vie des données du formulaire.

### `toFormValues` — convertir les données entrantes pour le formulaire

Appelée au moment de `defaultValues` pour convertir les données brutes (depuis l'API) en valeurs compatibles avec les composants du formulaire.

```js
const toFormValues = (data) => {
  if (!data) return { name: '', category: '', color: '' }
  return Object.fromEntries(
    Object.entries(data).map(([k, v]) => {
      if (k === 'note') return [k, v != null ? String(v) : '']
      return [k, v ?? undefined]
    })
  )
}
```

**Ce qu'elle fait :**
- Si pas de données (création) : retourne les valeurs vides par défaut.
- Pour `note` : convertit `4` → `"4"` pour que le Select trouve son option.
- Pour les autres champs : remplace `null` par `undefined` (Zod préfère `undefined` pour les champs optionnels).

### `handleFormSubmit` — nettoyer les données avant l'envoi à l'API

Appelée lors de la soumission, après que Zod a validé. Supprime les chaînes vides pour ne pas envoyer des champs optionnels vides.

```js
const handleFormSubmit = (data) => {
  const cleaned = Object.fromEntries(
    Object.entries(data).filter(([, v]) => v !== '')
  )
  onSubmit(cleaned)
}
```

**Pourquoi filtrer les chaînes vides ?**

Un Select optionnel non sélectionné retourne `undefined` ou `""`. L'API n'attend pas une string vide — elle attend soit une valeur valide, soit l'absence du champ.

---

## 4. Schéma Zod pour un formulaire mixte

```js
import { z } from "zod"

const schema = z.object({
  name: z.string()
    .min(2, "Le nom doit contenir au moins 2 caractères.")
    .max(50, "Le nom ne peut pas dépasser 50 caractères."),
  category: z.string().min(1, "La catégorie est obligatoire."),
  color: z.string().min(1, "La couleur est obligatoire."),
  size: z.string().optional(),
  status: z.string().optional(),
  style: z.string().optional(),
  season: z.string().optional(),
  materials: z.string().optional(),
  note: z.coerce
    .number({ invalid_type_error: "La note doit être un nombre." })
    .int("La note doit être un nombre entier.")
    .min(1, "La note minimum est 1.")
    .max(5, "La note maximum est 5.")
    .optional()
    .or(z.literal("")),  // ← accepte aussi "" (Select non sélectionné)
  comment: z.string().optional(),
})
```

**Point clé : `.or(z.literal(""))`**

Sans ça, si `note` est `""` (Select non sélectionné), Zod rejette la soumission avec une erreur de type. `.or(z.literal(""))` lui dit d'accepter la string vide — `handleFormSubmit` la filtrera avant l'envoi à l'API.

---

## 5. Connecter un Select custom avec Controller

Les composants UI custom (Shadcn, Radix) ne sont pas des inputs HTML natifs. `register` de react-hook-form ne fonctionne pas avec eux — il faut `Controller`.

```jsx
import { useForm, Controller } from "react-hook-form"

<Controller
  name="category"
  control={control}
  render={({ field }) => (
    <Select onValueChange={field.onChange} value={field.value}>
      <SelectTrigger>
        <SelectValue placeholder="Choisissez la catégorie" />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          {enums?.CategoryEnum?.map(item =>
            <SelectItem key={item} value={item}>{item}</SelectItem>
          )}
        </SelectGroup>
      </SelectContent>
    </Select>
  )}
/>
{errors.category && <p className="text-destructive">{errors.category.message}</p>}
```

**Les deux props cruciales sur `Select` :**
- `onValueChange={field.onChange}` : informe react-hook-form quand l'utilisateur sélectionne une option.
- `value={field.value}` : permet au Select de refléter la valeur courante du formulaire.

**Champs texte classiques avec `register` :**

```jsx
<Input id="name" {...register("name")} />
{errors.name && <p className="text-destructive">{errors.name.message}</p>}
```

| Composant | Méthode react-hook-form |
|---|---|
| Input, Textarea (HTML natif) | `register` |
| Select, Checkbox custom (Radix/Shadcn) | `Controller` |

---

## 6. Remplir les options depuis le back avec useEnums

Les options des Select viennent de l'API (source unique de vérité) via un hook dédié.

### Le hook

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

### L'endpoint FastAPI correspondant

```python
@router.get("/enums", response_model=dict)
def get_clothes_enums():
    return {
        "ColorEnum": [e.value for e in ColorEnum],
        "CategoryEnum": [e.value for e in CategoryEnum],
        # ...
    }
```

**Pourquoi `e.value` ?** FastAPI accepte la valeur string de l'Enum (`"Tops"`) et non la clé Python (`"tops"`). Le front doit envoyer cette même valeur à la soumission.

### Utilisation dans ClothingForm

```jsx
const { data: enums } = useEnums()

// Dans un Select :
{enums?.CategoryEnum?.slice().sort((a, b) => a.localeCompare(b, 'fr')).map(item =>
    <SelectItem key={item} value={item}>{item}</SelectItem>
)}
```

**`enums?.CategoryEnum?.map`** — le double `?.` est obligatoire : `enums` est `undefined` pendant le chargement, et `CategoryEnum` pourrait ne pas exister.

**`.slice().sort((a, b) => a.localeCompare(b, 'fr'))`** — les enums arrivent dans l'ordre de déclaration Python, pas alphabétique. `.slice()` crée une copie avant de trier (`.sort()` mute le tableau original). `localeCompare` avec la locale `'fr'` gère correctement les accents (Élasthanne avant Laine, Été avant Hiver).

> **Exception : `SizeEnum`** (XS, S, M, L, XL, XXL, 3XL, 4XL) a un ordre logique de taille, pas alphabétique — on ne le trie pas.

---

## 7. La vue AddClothingView : logique métier et navigation

`AddClothingView` porte tout ce qui dépend du contexte (création vs modification) : l'appel API, le toast, la redirection.

```jsx
// views/AddClothingView.jsx
import { useNavigate } from "@tanstack/react-router"
import { toast } from "sonner"
import { useCreateClothing } from "../hooks/useCreateClothing"
import ClothingForm from "../components/ClothingForm"

export default function AddClothingView() {
  const navigate = useNavigate()
  const { mutate } = useCreateClothing({
    onSuccess: () => {
      toast.success('Le vêtement a bien été ajouté au dressing !')
      navigate({ to: '/' })
    },
    onError: () => toast.error('Une erreur est survenue, veuillez réessayer.'),
  })

  return <ClothingForm onSubmit={(data) => mutate(data)} />
}
```

### Le hook useCreateClothing

`onSuccess` et `onError` sont délégués par la vue — le hook n'embarque pas de logique de navigation.

```js
// hooks/useCreateClothing.js
import { useMutation } from "@tanstack/react-query"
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

**Pourquoi déléguer `onSuccess`/`onError` ?**

Si on réutilise ce hook dans `UpdateClothingView`, la navigation après succès sera différente. Le hook reste générique, la vue décide du comportement post-mutation.

---

## 8. Récapitulatif

```
Cycle de vie des données dans ClothingForm

données API (clothingData)
      ↓
toFormValues() → convertit note: 4 en "4", null en undefined
      ↓
defaultValues du useForm → state interne du formulaire
      ↓
L'utilisateur interagit (Input, Select, Textarea)
      ↓
handleSubmit de react-hook-form → déclenche la validation Zod
      ↓
handleFormSubmit() → filtre les "" avant l'envoi
      ↓
onSubmit(cleaned) → appelle mutate() dans la vue
      ↓
API POST /clothes/new_clothing
```

### Checklist

- [ ] Définir le schéma Zod avec `.or(z.literal(""))` pour les champs Select optionnels
- [ ] Écrire `toFormValues()` pour convertir les valeurs API en valeurs formulaire (number → string pour les Select)
- [ ] Utiliser `Controller` pour tous les composants Select custom
- [ ] Utiliser `register` pour les inputs et textareas natifs
- [ ] Chaîner `?.` sur les données de `useEnums` (double optional chaining)
- [ ] Trier les options avec `.slice().sort((a, b) => a.localeCompare(b, 'fr'))` sauf si l'enum a un ordre logique (ex: tailles)
- [ ] Ajouter `key={item}` sur chaque `SelectItem` généré par `.map()`
- [ ] Écrire `handleFormSubmit()` pour filtrer les `""` avant l'appel API
- [ ] Passer `onSubmit` et `clothingData` en props pour rendre le formulaire réutilisable
- [ ] Garder la navigation et les toasts dans la vue, pas dans le formulaire
