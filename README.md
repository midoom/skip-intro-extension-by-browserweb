<img width="397" height="623" alt="image" src="https://github.com/user-attachments/assets/e3f8e64f-548e-4f0b-9f09-3370f45734d1" />

# ⏭ Skip Intro — Extension Edge / Chrome

Extension navigateur qui détecte et passe automatiquement les intros de séries sur **n'importe quel site de streaming**, sans configuration manuelle.

---

## Fonctionnement

1. **Détecte** la série et l'épisode en cours depuis la page (titre, URL, JSON-LD, DOM…)
2. **Recherche** l'IMDB ID via [TVMaze](https://www.tvmaze.com/)
3. **Interroge** plusieurs bases de données de timestamps dans l'ordre
4. **Saute** automatiquement l'intro ou affiche un bouton flottant "Passer l'intro"

---

## Sources de timestamps (5 fallbacks)

| # | Source | Couverture |
|---|--------|------------|
| 1 | **IntroDB** (IMDB ID, épisode relatif) | Séries occidentales |
| 2 | **IntroDB** (IMDB ID, épisode absolu) | Séries à numérotation globale |
| 3 | **IntroDB** (TVDB ID, épisode relatif) | Séries indexées par TVDB |
| 4 | **IntroDB** (TVDB ID, épisode absolu) | Combinaison TVDB + absolu |
| 5 | **AniSkip** via Jikan/MAL | Animes |

---

## Détection de la série — 8 stratégies en cascade

- JSON-LD structuré (`TVEpisode`)
- Balises meta OpenGraph / Twitter
- Titre de la page (`SxxExx`, `1x02`, `Season X Episode Y`)
- **URLs françaises** : `serie-saison-1-streaming-vf.html`
- **Titres français** : `série For All Mankind saison 3`
- Texte de la page : `Vous regardez l'épisode 1 en VF`
- URL standard (`/season/1/episode/3`, `/s01e02`)
- Headings DOM (`h1`, `h2`, `[class*="title"]`…)

---

## Support des lecteurs embarqués (iframes)

Les sites de streaming français chargent souvent le lecteur vidéo dans une **iframe cross-origin** (Vidzy, Uqload, Voe, Netu…). L'extension gère ce cas via :

- Injection dans tous les frames (`all_frames: true`)
- **postMessage** de la page principale vers les iframes (immédiat)
- Relay via le service worker background (fallback)
- Parsing du `document.referrer` dans l'iframe (dernier recours)

---

## Fonctionnalités

- ✅ Saut automatique ou bouton flottant (configurable)
- ✅ Détection des changements d'épisode sans rechargement (SPA)
- ✅ Navigation SPA : hook sur `pushState` / `popstate`
- ✅ Popup avec série détectée, timestamps, source des données
- ✅ Re-détection manuelle depuis le popup
- ✅ Compatible **Edge** et **Chrome** (Manifest V3)

---

## Installation (mode développeur)

```
1. Télécharger et dézipper le fichier
2. Ouvrir edge://extensions/ (ou chrome://extensions/)
3. Activer "Mode développeur"
4. Cliquer "Charger l'extension décompressée"
5. Sélectionner le dossier skip_intro_extension/
```

---

## APIs utilisées

- [TVMaze API](https://www.tvmaze.com/api) — recherche de séries, IMDB/TVDB IDs
- [IntroDB](https://introdb.app) — timestamps d'intro
- [AniSkip](https://aniskip.com) — timestamps d'intro pour les animes
- [Jikan](https://jikan.moe) — API non-officielle MyAnimeList (MAL ID)

Toutes les APIs sont **gratuites et publiques**, aucune clé requise.
