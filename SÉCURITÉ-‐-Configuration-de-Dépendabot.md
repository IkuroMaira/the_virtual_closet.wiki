# Mettre en place le Dependabot

Afin de mettre à jour notre packages de façon automatique, on utilise Dependabot.
Pour bien comprendre à la racine du projet on a créé un dossier .github, on a le fichier YML dédié à la configuration de Dependabot.

Dans le fichier `dependabot.yml`, on cible chaque sous-dossier du projet séparément (client et server) avec la clé `directory`.

```yml
version: 2
updates:
  # Dependencies front (client)
  - package-ecosystem: "npm"
    directory: "/client" # indique le dossier du front
    schedule:
      interval: "weekly"

  # Dependencies back (server) - adapt the ecosystem to your situation
  - package-ecosystem: "pip"
    directory: "/server" # indique le dossier du back
    schedule:
      interval: "weekly"
```