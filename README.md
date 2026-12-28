# 🎬 Clap !

*Devine le film à partir d'un extrait.*

Regarde un extrait (ou, à défaut, une bande-annonce) et retrouve le titre **en français**.
En tapant, un **sélecteur de titres** te propose les films (recherche TMDB en direct) → tu choisis,
donc **aucune faute d'orthographe possible**. Catalogue mondial via TMDB → jamais les mêmes films.

## 1. Mettre ta clé API TMDB dans `.env`

La clé reste **côté serveur**, elle n'est jamais dans le jeu ni dans le navigateur.

1. Crée un compte (gratuit) : https://www.themoviedb.org/signup
2. Va dans **Paramètres → API** : https://www.themoviedb.org/settings/api
3. Demande une clé de type **Developer** (usage perso, instantané).
4. Copie la **« API Key (v3 auth) »**.
5. Ouvre le fichier **`.env`** de ce dossier et colle la clé :

   ```
   TMDB_API_KEY=ta_cle_ici
   ```

   (pas de guillemets, pas d'espace autour du `=`)

> `.env` est ignoré par git (`.gitignore`) : la clé ne sera jamais partagée/commitée.

## 2. Jouer sur PC

```bash
cd ~/devine-le-film
python server.py
```

Puis ouvre **http://localhost:8000** dans Firefox.
(Le terminal affiche « Clé TMDB : chargée ✓ » si le `.env` est bon.)

Pour changer de port : `PORT=8080 python server.py`

## 3. Jouer sur téléphone (même Wi‑Fi)

Avec `server.py` lancé, trouve l'adresse locale du PC :

```bash
ip addr | grep "inet " | grep -v 127.0.0.1
```

Sur le téléphone (même Wi‑Fi), ouvre `http://<IP_DU_PC>:8000`
(par ex. `http://192.168.1.188:8000`). Interface tactile, plein écran.

## 4. Déployer sur Netlify (clé sécurisée)

⚠️ Ne mets **pas** ta clé dans le code ni dans un `.env` déposé sur Netlify : tout ce qui part
dans le navigateur est public. La clé doit rester **côté serveur**. C'est le rôle de la
**Netlify Function** fournie (`netlify/functions/tmdb.js`), qui joue le même proxy que `server.py`.

1. Mets le dossier sur un dépôt Git (le `.gitignore` exclut déjà `.env`), puis dans Netlify :
   **Add new site → Import from Git**. Rien à configurer, `netlify.toml` fait le reste.
2. Dans **Site settings → Environment variables**, ajoute :

   | Clé | Valeur |
   |-----|--------|
   | `TMDB_API_KEY` | ta clé API TMDB (v3 auth) |

   (ou en CLI : `netlify env:set TMDB_API_KEY ta_cle`)
3. **Deploy**. Le jeu appelle `/api/...` → redirigé vers la fonction → TMDB. La clé n'apparaît
   jamais côté navigateur.

> Pourquoi pas de l'hébergement 100 % statique ? Parce qu'il faut un bout de code côté serveur
> (ici la Netlify Function) pour garder la clé secrète. Le front, lui, ne change pas.

Pour jouer **hors réseau** sans Netlify, tu peux aussi relancer `server.py` sur une machine
accessible — c'est le même proxy.

## Règles & score

- **100 points** par film trouvé du premier coup, sans indice.
- Chaque **indice** (année+genre, initiale, affiche floutée, casting) coûte **−20**.
- Petite pénalité par mauvaise réponse. Minimum 20 points si trouvé.
- **Manche de 30** films, ou mode **illimité**.
- Difficulté : Facile → Expert, ou **🎲 Aléatoire** (chaque manche panache tous les niveaux).
- La réponse attendue est le **titre français** (le titre original est aussi accepté).

## À savoir

- Le jeu **privilégie les vrais extraits de scènes** (vidéos de type `Clip` sur TMDB, souvent la
  chaîne officielle *Movieclips*). Coche **« vrais extraits uniquement »** pour exclure totalement
  les bandes-annonces — le choix de films est alors plus restreint.
- Certaines vidéos YouTube interdisent l'intégration ou sont supprimées : le jeu le détecte et
  propose de **passer** le film.
- Données & vidéos : The Movie Database (TMDB) + YouTube. Produit non affilié à TMDB.

## Fichiers

- `index.html` — tout le jeu (interface + logique).
- `server.py` — serveur local + proxy TMDB (lit `.env`). Python 3, zéro dépendance.
- `.env` — ta clé API (à remplir, non partagé).
