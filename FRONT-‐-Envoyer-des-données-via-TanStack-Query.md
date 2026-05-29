# Comment envoyer des données venant du front vers le back ?

## `useMutation` avec TanStack Query

TanStack Query gère deux types d'opérations :

`useQuery` → lire des données (GET)
`useMutation` → modifier des données (POST, PUT, DELETE)

```
import { useMutation } from '@tanstack/react-query'

function MonComposant() {
  const mutation = useMutation({
    mutationFn: (nouvellesDonnees) => {
      return fetch('/api/items', {
        method: 'POST',
        body: JSON.stringify(nouvellesDonnees),
      })
    },
  })

  return (
    <button onClick={() => mutation.mutate({ nom: 'Nouveau item' })}>
      Ajouter
    </button>
  )
}
```