# Films classiques pour enfants

Petit site familial pour parcourir **150 films et dessins animés classiques**, avec une image, une courte description en français, le pays d’origine, la langue originale, l’âge conseillé, et un bouton **Regarder**. Quand un extrait YouTube officiel existe (Mosfilm, Soyuzmultfilm, etc.), il s’affiche dans une fenêtre avant d’ouvrir le lien.

Le site est fait de fichiers statiques uniquement : pas d’installation, pas de base de données, pas d’abonnement. Il s’ouvre dans n’importe quel navigateur (ordinateur, téléphone, téléviseur).

Adresse en ligne : [https://kino-maa.github.io/films/](https://kino-maa.github.io/films/)

## Fichiers

- `index.html` — la page (style sombre, rangées comme YouTube / Netflix)
- `films.json` — la liste des films, à modifier pour en ajouter
- `img/` — une image par film, nommée `1.jpg`, `2.jpg`, etc. (JPEG, environ 640 pixels de large)
- `fonts/` — la police Nunito, déjà incluse
- `.nojekyll` — permet à GitHub Pages de servir les fichiers tels quels

## Comment l’ouvrir

### Sur votre ordinateur, sans rien publier

Dans le dossier du site :

```bash
python3 -m http.server 8080
```

Puis ouvrez [http://localhost:8080](http://localhost:8080) dans le navigateur.  
(Si vous ouvrez `index.html` directement en double-cliquant, la liste peut ne pas se charger : un petit serveur local est nécessaire.)

### Sur le web (GitHub Pages)

Le site est déjà publié à partir du dépôt public [kino-maa/films](https://github.com/kino-maa/films), branche `main`, dossier `/` (racine). L’adresse est [https://kino-maa.github.io/films/](https://kino-maa.github.io/films/).

Si vous devez republier un jour, ou créer un autre dépôt :

1. Créez un compte GitHub si vous n’en avez pas, puis un nouveau dépôt public.
2. Envoyez tout le contenu de ce dossier à la racine (sauf le dossier `shots/`, inutile en ligne).
3. Dans le dépôt : **Settings → Pages → Build and deployment**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Après quelques minutes, le site aura une adresse du type `https://votre-nom.github.io/nom-du-depot/`.

Aucun paiement n’est demandé. Vous pourrez ouvrir cette adresse depuis n’importe quel ordinateur.

## Comment ajouter un film

Le plus simple : éditer `films.json` dans l’éditeur web de GitHub.

1. Ouvrez [le dépôt](https://github.com/kino-maa/films) sur github.com.
2. Cliquez sur le fichier `films.json`.
3. Cliquez sur le crayon (**Edit**).
4. Dans le tableau `"films": [ ... ]`, ajoutez un nouvel objet à la fin (n’oubliez pas une virgule après l’objet précédent). Respectez la forme ci-dessous.
5. Placez éventuellement une image `img/130.jpg` (JPEG, environ 640 pixels de large). Sans image, le site affiche une carte neutre avec le titre. Préférez un photogramme (une image tirée du film) à une simple affiche typographique, et seulement une image libre de droits ou officielle (vignette YouTube officielle, Wikimedia Commons, Elonet / Finna, Predanie, Kinopoisk…).
6. **Commit changes** (enregistrez). Sur GitHub Pages, le site se met à jour tout seul.

Vous pouvez aussi m’envoyer le titre, l’année, le pays, la langue, le lien et une phrase de description : je mettrai le fichier à jour pour vous.

### Forme d’une entrée dans `films.json`

```json
{
  "id": 130,
  "title": "The Navigator",
  "titleFr": "Le Navigateur",
  "titlesAlt": ["Ruorimies", "Навигатор"],
  "year": 1924,
  "country": "États-Unis",
  "countries": ["États-Unis"],
  "flags": "🇺🇸",
  "age": "S, 6+",
  "ageMin": 6,
  "ageWarning": "à voir ensemble ; vertige",
  "languages": ["muet"],
  "type": "film",
  "section": "Films",
  "description": "Buster Keaton à la dérive sur un paquebot vide ; des cascades sans méchanceté.",
  "image": "img/130.jpg",
  "imageSource": "Wikimedia Commons",
  "watchUrl": "https://www.justwatch.com/fi/elokuva/the-navigator",
  "watchLabel": "Gratuit, JustWatch TV",
  "youtubeId": null,
  "access": "gratuit",
  "trailerYoutubeId": null
}
```

Champs importants :

| Champ | Rôle |
| --- | --- |
| `id` | Numéro unique, le suivant après le plus grand déjà présent |
| `title` | Titre original (affiché en grand) |
| `titleFr` | Titre français, ou `null` s’il n’y en a pas |
| `titlesAlt` | Autres titres (finnois, russe, etc.) |
| `year` | Année, ou `null` si elle n’est pas connue |
| `country` / `countries` / `flags` | Pays d’origine (texte, liste, drapeau) |
| `ageMin` | Âge minimum conseillé, un nombre (4, 6, 8…) — sert aux filtres 4+, 6+, 8+ |
| `ageWarning` | Précautions (vertige, à voir ensemble…), ou `null` |
| `languages` | Langue(s) **parlée(s)** (ou piste audio) de la version liée, pas le pays de production. Valeurs : `"fr"`, `"ru"`, `"fi"`, `"en"`, `"sv"`, `"muet"`… Pour un film muet, on peut ajouter `intertitles` (langue des intertitres), qui s’affiche mais ne sert pas au filtre. |
| `type` | `"film"`, `"dessin-anime"` ou `"dessin-anime-sovietique"` |
| `image` | Chemin relatif, ex. `"img/130.jpg"` |
| `imageSource` | Provenance de l’image (`YouTube`, `Wikimedia Commons`, `Elonet / Finna`, `Predanie`, `Wikipedia`, `placeholder`…) |
| `watchUrl` | Lien pour regarder le film |
| `watchLabel` | Texte du bouton, ex. `"Gratuit, Elonet+"` |
| `youtubeId` | Identifiant YouTube de l’extrait officiel (`f0Sfwa9VqT8`), ou `null` |
| `trailerYoutubeId` | Bande-annonce officielle, si elle existe et qu’il n’y a pas d’extrait `youtubeId` |
| `access` | `"gratuit"`, `"payant"`, `"vpn"` ou `"mixte"` |

La case **Déjà vu ✓** est enregistrée dans le navigateur (`localStorage`). Elle n’est pas partagée entre les ordinateurs.

## Entretien

De temps en temps, vérifiez que les anciens liens s’ouvrent encore (surtout Yle Areena, qui a une date de fin). Les images restent dans le dossier `img/` : rien n’est chargé depuis un service payant.

## Images manquantes

Sur 150 titres, **126** ont une vraie image (photogramme, affiche ou vignette officielle). Les **24** titres ci-dessous ont une carte neutre avec le titre seulement : aucune image libre de droits ou officielle assez sûre n’a été trouvée, ou l’image trouvée n’était pas celle du film (portrait du réalisateur, photo d’un lieu de tournage, couverture d’un livre, etc.).

- 18. Mon oncle (1958)
- 44. Merlusse (1935)
- 46. L’Aigle et l’Enfant (2015)
- 48. Fanfan la Tulipe (1952)
- 50. La Petite Fille aux allumettes (2013)
- 52. Щенок (2009)
- 53. La Nouvelle Guerre des boutons (2011)
- 56. Радости и печали маленького лорда (Попов)
- 57. Le Jardin secret (1993)
- 59. Les Chroniques de Narnia (BBC, 1988)
- 60. Нос (Ролан Быков, 1977)
- 61. Телеграмма (Ролан Быков, 1971)
- 62. Duma (2005)
- 63. Мы с дедушкой (2014)
- 64. Eloïse au Plaza (2003)
- 65. Oliver Twist (1983)
- 80. La Gloire de mon père (1990)
- 81. La Guerre des boutons (1962)
- 87. Le Petit Prince (Hong Bunny, 2003)
- 90. Пересвет и Ослябя
- 114. Конёк-Горбунок (1975)
- 122. L’Étalon noir (1979)
- 125. Né libre (1966)
- 126. L’Incroyable Randonnée (1963)

Pour en ajouter une : placez un fichier JPEG `img/44.jpg` (environ 640 pixels de large) et, si besoin, gardez le champ `"image": "img/44.jpg"` déjà présent, puis mettez `"imageSource"` à jour (par exemple `"Wikimedia Commons"`).
