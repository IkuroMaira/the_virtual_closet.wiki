# Appliquer les migrations sur Supabase (production)

Quand une migration a été créée et testée en local, il faut l'appliquer sur la base de données de production hébergée sur Supabase. La variable `ENV` dans le fichier `.env` permet de basculer entre la base locale et Supabase.

> Voir aussi : [BACK — Alembic : Guide des migrations](BACK-‐-Alembic:-Guide-des-migrations)

---

## Comment ça fonctionne ?

Le fichier `server/.env` contient deux URLs de base de données :

```env
DATABASE_LOCAL='postgresql://...'       # ta base locale PostgreSQL
DATABASE_URL_PROD='postgresql://...'    # la base Supabase (production)
```

La variable `ENV` indique à l'application laquelle utiliser :

| Valeur de `ENV` | Base de données utilisée |
|-----------------|--------------------------|
| `dev`           | `DATABASE_LOCAL` (locale) |
| `prod`          | `DATABASE_URL_PROD` (Supabase) |

---

## Pré-requis

- Être dans le dossier `server/`
- Avoir le venv activé : `source .venv/bin/activate`
- Avoir les migrations générées et vérifiées en local **avant** de les pousser en production

---

## Étapes

### 1. Ouvrir `server/.env` et passer en mode production

```env
ENV='prod'
```

### 2. Appliquer les migrations sur Supabase

```bash
alembic upgrade head
```

Alembic se connecte alors à `DATABASE_URL_PROD` et applique toutes les migrations non encore exécutées sur Supabase.

### 3. Revenir en mode développement

```env
ENV='dev'
```

⚠️ **Ne pas oublier cette étape.** Rester en `prod` ferait pointer toutes les commandes suivantes (tests, lancement local, nouvelles migrations) sur la base de production.

---

## Vérifier que la migration s'est bien appliquée

```bash
alembic current
```

La commande affiche la révision actuellement appliquée. Tu peux comparer avec :

```bash
alembic history
```

---

## Workflow complet

```
1. Modifier le modèle en local
2. alembic revision --autogenerate -m "description"
3. Vérifier le fichier généré dans alembic/versions/
4. alembic upgrade head  →  tester en local (ENV='dev')
5. Committer le fichier de migration
6. Dans .env : ENV='prod'
7. alembic upgrade head  →  applique sur Supabase
8. Dans .env : ENV='dev'  ← remettre immédiatement
```

---

## Variables d'environnement sur Render

Le fichier `.env` local n'est pas déployé sur Render. Il faut configurer les variables manuellement dans **Render → ton service → Environment** :

| Variable | Valeur |
|---|---|
| `ENV` | `prod` |
| `SUPABASE_URL` | `https://<ton-projet>.supabase.co` |
| `SUPABASE_JWT_SECRET` | le secret JWT Supabase |
| `DATABASE_URL_PROD` | l'URL de connexion Supabase |
| `SUPABASE_KEY` | la clé anon Supabase |

> ⚠️ Si ces variables manquent, toutes les routes protégées renvoient **401 Unauthorized** car l'authentification ne peut pas valider les tokens JWT.

Render redémarre le service automatiquement après avoir sauvegardé les variables.

---

## Important

- Toujours tester la migration en local **avant** de l'appliquer sur Supabase
- Ne jamais modifier manuellement les tables via le dashboard Supabase, toujours passer par Alembic
- Le fichier `.env` ne doit jamais être commité (il est dans le `.gitignore`)
- Si une migration échoue sur Supabase, utiliser `alembic downgrade -1` (avec `ENV='prod'`) pour revenir en arrière
