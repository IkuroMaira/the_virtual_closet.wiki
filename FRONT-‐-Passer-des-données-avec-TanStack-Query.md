# TanStack Query — comment ça marche ?

TanStack Query (anciennement React Query) est une librairie de gestion de l'état serveur dans une app React. Elle s'occupe de récupérer, mettre en cache, synchroniser et mettre à jour les données qui viennent d'une API.

## Le problème qu'elle résout

Sans TanStack Query, tu te retrouves à gérer toi-même :
- les états loading, error, data avec des useState
- le re-fetch quand l'utilisateur revient sur la page
- la déduplication (deux composants demandent la même donnée → deux appels réseau)
- l'invalidation du cache quand tu modifies une donnée
- la synchronisation entre composants

## Les deux concepts centraux

1. useQuery — pour lire des données

```
const { data, isLoading, error } = useQuery({
   queryKey: ['clothes'],           // identifiant unique de la requête
   queryFn: () => fetchClothes(),   // fonction qui retourne une Promise
})
```

- queryKey : c'est la clé du cache. Si deux composants utilisent ['clothes'], ils partagent la même donnée et un seul appel réseau est fait.
- queryFn : appelée automatiquement au montage si la donnée n'est pas en cache (ou si elle est "stale").

2. useMutation — pour modifier des données (POST, PUT, DELETE)

```
const mutation = useMutation({
   mutationFn: (newClothing) => createClothing(newClothing),
   onSuccess: () => {
     queryClient.invalidateQueries({ queryKey: ['clothes'] })
   },
})
```

L'invalidateQueries dit : « la liste des vêtements n'est plus à jour, refetche-la ». Le composant qui affiche la liste se met à jour automatiquement.

## Le cycle de vie d'une donnée

Chaque entrée du cache a deux durées de vie :

1. staleTime (par défaut : 0) → combien de temps la donnée est considérée « fraîche ». Tant qu'elle est fraîche, pas de refetch même si tu remontes le composant.
2. gcTime (par défaut : 5 min) → combien de temps la donnée reste en cache après que plus aucun composant ne l'utilise.

États possibles d'une query :
- fresh → utilisée telle quelle
- stale → réutilisée immédiatement, MAIS un refetch en arrière-plan se déclenche selon les triggers (focus de la fenêtre, reconnexion réseau, remontage du composant)
- inactive → plus utilisée, en attente du gcTime avant suppression

## Le QueryClient

C'est le « cerveau » qui gère tout. Tu l'instancies une fois et tu l'enrobes autour de ton app :

```
<QueryClientProvider client={queryClient}>
   <App />
</QueryClientProvider>
```

 On peut aussi y accéder n'importe où avec useQueryClient() pour invalider, préfetcher, ou lire le cache manuellement.

###  Mental model

Pense-le comme un cache intelligent entre ton app et ton API :
- React s'occupe de l'état du client (formulaires, UI ouverte/fermée…)
- TanStack Query s'occupe de l'état du serveur (les données distantes)