# Mettre en place un composant avec Shadcn

## Qu'est ce que Shadcn ?

C'est une collection de composants personnalisable basé sur Tailwind et qui fonctionne aussi sur des framework basé sur React.
Ce qui fait son intérêt c'est qu'on importe que les composants dont on a besoin. On ne télécharge pas toute la bibliothèque.

Le principe est d'importer les composants dans son projet. Du coup pour utiliser Shadcn soit on copie-colle, soit on utilise le CLI mis à disposition par l'outil.

## Comment mettre en place son premier composant ?

Pour plus de simplicité on va utiliser le CLI. La commande clé est la suivante:
```
npx shadcn@latest add [component]
```

_Si vous ne connaissez pas le nom exact du composant que vous voulez importer, laissez le dernier argument vide et on vous proposera l'ensemble des choix possibles._

À la création du composant, ce dernier va se placer dans le dossier `src/components`. Le composants de base vont se placer dans le sous-dossier `ui`.

Après sa création, il faut chercher sur le composant sur [shadcn](https://ui.shadcn.com/docs/components). Et utiliser le composant là où on le souhaite.

Exemple sur une bouton: 

On lance la commande.
```
npx shadcn@latest add button
```

On copie-colle.
```
import { Button } from "@/components/ui/button"

export function ButtonDemo() {
  return (
    <div className="flex flex-wrap items-center gap-2 md:flex-row">
      <Button variant="outline">Button</Button>
    </div>
  )
}
```

## Comment customiser son composant ?

Il y a différentes variantes qui sont proposées lorsqu'on est sur la page dédiée au composant.
Mais si on souhaite changer ou ajouter un style au composant, on aura différente façon de faire.

Comme c'est basé sur Tailwind, on peut passer pas les `className`.

Si on veut toucher au CSS, il faut toucher aux variables CSS définies dans l'`index.css` du projet qui ont été créées lors de l'initialisation de Shadcn. Chacune des variables est expliquée dans [Theming - shadcn/ui](https://ui.shadcn.com/docs/theming?ref=sfeir.dev). **Mais on va éviter d'y toucher dans un premier temps.**

On peut aussi ajouter des variants. 

Exemple: 
```
const buttonVariants = cva(
  "inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        //...
        success: "bg-green-500 text-primary-foreground shadow hover:bg-green-500/90",
      },
      size: {
        //...
      },
    },
    defaultVariants: {
      //...
    },
  }
);
```

# Mentions utiles

Si on souhaite changer le comportement de Shadcn, comme par exemple le dossier où il enregistre les composant, il faut aller dans le fichier `components.json`.