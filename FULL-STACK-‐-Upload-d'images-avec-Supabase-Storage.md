# Full-stack : Upload d'images avec Supabase Storage

Ce guide couvre la mise en place complète d'un système d'upload et d'affichage d'images dans une application React + FastAPI, en utilisant Supabase Storage comme hébergeur de fichiers.

## Table des matières
1. [Pourquoi Supabase Storage ?](#1-pourquoi-supabase-storage-)
2. [Le flux complet](#2-le-flux-complet)
3. [Supabase Dashboard : créer le bucket et les policies](#3-supabase-dashboard--créer-le-bucket-et-les-policies)
4. [RGPD : bucket privé et URLs signées](#4-rgpd--bucket-privé-et-urls-signées)
5. [Front : uploader une image](#5-front--uploader-une-image)
6. [Front : câbler le formulaire](#6-front--câbler-le-formulaire)
7. [Front : afficher une image avec une URL signée](#7-front--afficher-une-image-avec-une-url-signée)
8. [Récapitulatif](#8-récapitulatif)

---

## 1. Pourquoi Supabase Storage ?

Stocker des images directement en base de données (en binaire ou en base64) est une mauvaise pratique : les fichiers alourdissent considérablement la base, ralentissent les requêtes et rendent les sauvegardes coûteuses.

La solution standard est d'héberger les fichiers dans un **object storage** (un service dédié au stockage de fichiers) et de ne stocker en base qu'une **référence** (chemin ou URL) vers le fichier.

Supabase Storage est l'object storage intégré à notre projet Supabase :
- Même projet, mêmes credentials, même dashboard
- Intégré au système d'authentification Supabase (Row Level Security sur les fichiers)
- SDK JavaScript disponible dans `@supabase/supabase-js` déjà installé

> **On n'a pas besoin de créer d'endpoint FastAPI pour l'upload.** Le client React peut uploader directement vers Supabase Storage en utilisant le token de session de l'utilisateur. FastAPI ne reçoit que l'URL ou le chemin du fichier, via le payload JSON habituel.

---

## 2. Le flux complet

```
[Utilisateur sélectionne une image]
         │
         ▼
[React] affiche une preview locale (URL.createObjectURL)
         │
         │ Au submit du formulaire :
         ▼
[React] ──── supabase.storage.from('clothes-pictures').upload(path, file) ────► [Supabase Storage]
                                                                                        │
                                                                              Stocke le fichier
                                                                              Retourne le chemin
                                                                                        │
[React] ◄──── chemin : "userId/timestamp.jpg" ──────────────────────────────────────────┘
         │
         │ Inclut le chemin dans le payload JSON
         ▼
[React] ──── POST /clothes/new_clothing { name, category, ..., picture: "userId/..." } ──► [FastAPI]
                                                                                                 │
                                                                                    Sauvegarde en base
                                                                                                 │
[React] ◄──── { id: 28, name: "Robe", picture: "userId/timestamp.jpg" } ────────────────────────┘
         │
         │ Pour afficher l'image :
         ▼
[React] ──── supabase.storage.from('clothes-pictures').createSignedUrl(path, 3600) ──► [Supabase Storage]
                                                                                               │
                                                                                  Génère une URL temporaire
                                                                                               │
[React] ◄──── URL signée valable 1h ──────────────────────────────────────────────────────────┘
         │
         ▼
[React] <img src={signedUrl} />
```

**Points clés de ce flux :**

| Étape | Ce qu'on stocke en base |
|---|---|
| Upload | Le **chemin** du fichier (`userId/timestamp.jpg`), pas l'URL complète |
| Affichage | Une URL signée générée à la volée, **non stockée** en base |

---

## 3. Supabase Dashboard : créer le bucket et les policies

### Créer le bucket

Dans le dashboard Supabase → **Storage** → **New bucket** :
- Nom : `clothes-pictures`
- **Public bucket : décoché** (bucket privé pour des raisons RGPD, voir section 4)
- Cliquer **Save**

### Créer les policies RLS

Les policies contrôlent qui peut lire ou écrire dans le bucket. Sans policy, personne ne peut rien faire.

Dans **Storage** → **clothes-pictures** → **Policies** → **New policy** :

**Policy 1 — Upload (INSERT) :**

| Champ | Valeur |
|---|---|
| Policy name | `Users can upload their own photos` |
| Allowed operation | `INSERT` |
| Target roles | `authenticated` |
| WITH CHECK expression | `bucket_id = 'clothes-pictures' AND (storage.foldername(name))[1] = auth.uid()::text` |

> **Ce que fait cette policy :** un utilisateur authentifié ne peut uploader que dans un dossier dont le nom correspond à son propre UUID (`userId/...`). Il ne peut pas écrire dans le dossier d'un autre utilisateur.

**Policy 2 — Lecture (SELECT) :**

| Champ | Valeur |
|---|---|
| Policy name | `Authenticated users can view photos` |
| Allowed operation | `SELECT` |
| Target roles | `authenticated` |
| USING expression | `bucket_id = 'clothes-pictures'` |

> **Ce que fait cette policy :** tout utilisateur connecté peut lire n'importe quelle image du bucket. Nécessaire pour que les URLs signées fonctionnent.

---

## 4. RGPD : bucket privé et URLs signées

### Le problème avec un bucket public

Un bucket public Supabase génère des URLs permanentes accessibles sans authentification :

```
https://<project>.supabase.co/storage/v1/object/public/clothes-pictures/userId/photo.jpg
```

N'importe qui possédant cette URL peut voir l'image, indéfiniment. Pour des photos de vêtements où l'utilisateur pourrait avoir pris un selfie, cela pose un problème RGPD : une photo de personne est une **donnée personnelle** au sens du RGPD.

### La solution : URLs signées (temporaires)

Avec un bucket privé, les fichiers ne sont jamais accessibles publiquement. Pour afficher une image, on génère à la volée une **URL signée** valable un temps limité (1 heure dans notre cas) :

```js
const { data } = await supabase.storage
  .from('clothes-pictures')
  .createSignedUrl(path, 3600) // 3600 secondes = 1 heure

// data.signedUrl : https://<project>.supabase.co/storage/v1/object/sign/...?token=eyJ...
```

Passé ce délai, l'URL ne fonctionne plus. Cela garantit que :
- Les photos ne sont visibles que par les utilisateurs authentifiés
- Un lien partagé par erreur devient inutile au bout d'une heure
- On respecte le **droit à la limitation d'accès** du RGPD

### Ce qu'on stocke en base

On ne stocke **jamais** l'URL complète en base — elle contient un token qui expire. On stocke uniquement le **chemin** du fichier :

```
# En base (champ `picture`) :
3ac0d3ba-bb17-42bc-a272-6954b0576c70/1750000000000.jpg

# L'URL signée est générée au moment de l'affichage, pas stockée
```

---

## 5. Front : uploader une image

La fonction d'upload se trouve dans `client/src/shared/services/clothes_api.jsx` :

```js
import { supabase } from "./supabaseClient.js";

const STORAGE_BUCKET = "clothes-pictures";

export async function uploadClothingPicture(file, userId) {
  // On génère un chemin unique : userId/timestamp.extension
  const extension = file.name.split(".").pop();
  const path = `${userId}/${Date.now()}.${extension}`;

  const { error } = await supabase.storage
    .from(STORAGE_BUCKET)
    .upload(path, file, { upsert: false });

  if (error) throw new Error(`Erreur upload : ${error.message}`);

  // On retourne le chemin, pas l'URL
  return path;
}
```

**Pourquoi `upsert: false` ?** Si un fichier existe déjà à ce chemin, l'upload échoue plutôt que d'écraser silencieusement. Comme on utilise `Date.now()` dans le nom, les collisions sont pratiquement impossibles — ce paramètre est une sécurité supplémentaire.

**Pourquoi `userId` dans le chemin ?** La policy RLS vérifie que le premier segment du chemin correspond à l'UUID de l'utilisateur connecté. Sans ça, l'upload serait rejeté par Supabase.

---

## 6. Front : câbler le formulaire

Le formulaire gère trois choses indépendantes :
1. **La sélection du fichier** → preview locale immédiate (sans upload)
2. **L'upload** → uniquement au moment du submit
3. **L'injection de l'URL** → dans les données envoyées à l'API

```jsx
// Dans ClothingForm.jsx
import { useState } from "react"
import { uploadClothingPicture } from "@/shared/services/clothes_api"
import { supabase } from "@/shared/services/supabaseClient"

export default function ClothingForm({ onSubmit, onCancel, clothingData }) {
  const [selectedFile, setSelectedFile] = useState(null)
  const [previewUrl, setPreviewUrl] = useState(clothingData?.picture ?? null)
  const [uploadError, setUploadError] = useState(null)
  const [isUploading, setIsUploading] = useState(false)

  // 1. Sélection : preview locale uniquement, pas d'upload
  const handleFileChange = (e) => {
    const file = e.target.files?.[0]
    if (!file) return
    setSelectedFile(file)
    setPreviewUrl(URL.createObjectURL(file)) // URL locale temporaire
    setUploadError(null)
  }

  // 2. Submit : upload puis envoi à l'API
  const handleFormSubmit = async (data) => {
    const cleaned = Object.fromEntries(
      Object.entries(data).filter(([, v]) => v !== '')
    )

    if (selectedFile) {
      setIsUploading(true)
      try {
        const { data: { user } } = await supabase.auth.getUser()
        const path = await uploadClothingPicture(selectedFile, user.id)
        cleaned.picture = path // chemin ajouté au payload JSON
      } catch {
        setUploadError("Impossible d'uploader la photo. Réessayez.")
        setIsUploading(false)
        return
      }
      setIsUploading(false)
    }

    onSubmit(cleaned)
  }

  return (
    <form onSubmit={handleSubmit(handleFormSubmit)}>
      {/* Champ fichier */}
      <Input
        type="file"
        accept="image/*"
        onChange={handleFileChange}
      />

      {/* Preview locale */}
      {previewUrl && (
        <img src={previewUrl} alt="Aperçu" className="h-32 w-32 rounded-md object-cover" />
      )}

      {uploadError && <p className="text-destructive text-xs">{uploadError}</p>}

      {/* Bouton désactivé pendant l'upload */}
      <Button type="submit" disabled={isUploading}>
        {isUploading ? "Upload en cours..." : "Enregistrer"}
      </Button>
    </form>
  )
}
```

> **Pourquoi la preview avant l'upload ?** `URL.createObjectURL(file)` crée une URL locale temporaire pointant vers le fichier dans la mémoire du navigateur. Aucun réseau n'est utilisé — la preview est instantanée. L'upload réel n'a lieu qu'au submit, ce qui évite d'uploader des fichiers pour des formulaires abandonnés.

> **Pourquoi `supabase.auth.getUser()` au moment du submit ?** Pour récupérer l'UUID de l'utilisateur afin de construire le chemin namespaced. On aurait pu le passer en prop, mais `getUser()` garantit qu'on a toujours l'identité correcte même si la session a changé.

---

## 7. Front : afficher une image avec une URL signée

### Le hook `useSignedUrl`

Ce hook prend en entrée la valeur du champ `picture` (un chemin ou une ancienne URL complète) et retourne une URL signée valide :

```js
// src/features/wardrobe/hooks/useSignedUrl.js
import { useEffect, useState } from 'react'
import { supabase } from '@/shared/services/supabaseClient'

const BUCKET = 'clothes-pictures'
const BUCKET_SEGMENT = '/clothes-pictures/'

// Extrait le chemin du fichier, que ce soit un chemin ou une URL complète
function extractPath(picture) {
  if (!picture) return null
  if (picture.startsWith('http')) {
    // Compatibilité avec d'éventuelles anciennes URLs complètes stockées en base
    const idx = picture.indexOf(BUCKET_SEGMENT)
    return idx !== -1 ? picture.slice(idx + BUCKET_SEGMENT.length) : null
  }
  return picture
}

export function useSignedUrl(picture) {
  const [signedUrl, setSignedUrl] = useState(null)

  useEffect(() => {
    const path = extractPath(picture)
    if (!path) {
      setSignedUrl(null)
      return
    }

    supabase.storage
      .from(BUCKET)
      .createSignedUrl(path, 3600) // valable 1 heure
      .then(({ data, error }) => {
        if (!error && data?.signedUrl) setSignedUrl(data.signedUrl)
      })
  }, [picture])

  return signedUrl
}
```

> **Pourquoi `extractPath` gère les deux formats ?** Si une URL complète avait été stockée en base par erreur (ou lors d'une migration), le hook la traite correctement en extrayant le chemin. Cela évite une migration de données coûteuse.

### Utilisation dans les composants

```jsx
// Dans une carte de catalogue
import { useSignedUrl } from "../hooks/useSignedUrl"

export default function ClothingCard({ clothing }) {
  const signedUrl = useSignedUrl(clothing.picture)

  return (
    <Card>
      {signedUrl && (
        <img src={signedUrl} alt={clothing.name} className="aspect-4/5 w-full object-cover" />
      )}
      {/* reste de la carte */}
    </Card>
  )
}
```

```jsx
// Dans une page de détail
export default function ClothingDetailView() {
  const { data } = useClothing(id)
  const signedUrl = useSignedUrl(data?.picture)

  return (
    <>
      {signedUrl ? (
        <img src={signedUrl} alt={data.name} />
      ) : (
        <div className="bg-muted">Aucune photo</div>
      )}
    </>
  )
}
```

> **Pourquoi `data?.picture` avec `?.` ?** `data` est `undefined` pendant le chargement. Le `?.` évite une erreur et passe `undefined` au hook, qui retourne `null` proprement.

---

## 8. Récapitulatif

| Étape | Fichier(s) | Ce qui se passe |
|---|---|---|
| Créer le bucket | Dashboard Supabase | Bucket privé `clothes-pictures` |
| Configurer les policies | Dashboard Supabase | INSERT pour l'utilisateur propriétaire, SELECT pour les utilisateurs authentifiés |
| Fonction d'upload | `shared/services/clothes_api.jsx` | `supabase.storage.upload()` → retourne le chemin |
| Câblage du formulaire | `features/wardrobe/components/ClothingForm.jsx` | Preview locale, upload au submit, chemin dans le payload |
| Hook URL signée | `features/wardrobe/hooks/useSignedUrl.js` | `createSignedUrl()` → URL valable 1h |
| Affichage | `ClothingCard.jsx`, `ClothingDetailView.jsx` | `useSignedUrl(clothing.picture)` |

### Ce qu'on ne fait PAS (et pourquoi)

| Approche évitée | Raison |
|---|---|
| Stocker l'image en base (binaire/base64) | Alourdit la base, ralentit les requêtes |
| Passer le fichier par FastAPI | Double transfert inutile, FastAPI n'a pas à gérer des fichiers binaires |
| Stocker l'URL publique en base | L'URL expire ou change — le chemin est stable |
| Bucket public | Photos potentiellement personnelles (selfies) → RGPD |
| Uploader au moment de la sélection | Uploads fantômes si le formulaire est abandonné |
