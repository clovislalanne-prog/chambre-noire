# 📷 Chambre Noire

**Un jeu pour apprendre à écrire des prompts d'images.**
*A game to learn how to write image prompts.* (English below)

---

## L'idée

La plupart des outils d'IA image fonctionnent dans un seul sens : on écrit un prompt, on obtient une image. Chambre Noire inverse le principe.

**Le jeu montre une image. Le joueur écrit le prompt qui permettrait de la produire.**

En se mettant dans la peau du « photographe » qui doit décrire précisément ce qu'il voit, on mémorise naturellement les notions qui font un bon prompt : le contexte, le sujet, la lumière, la composition, le cadrage, l'ambiance.

Le projet est né d'un constat simple : savoir prompter est devenu une vraie compétence, et elle s'apprend mieux en jouant qu'en lisant une liste de conseils.

## Comment ça marche

- **Une image à décrypter** à chaque niveau.
- **Le joueur rédige son prompt**, librement.
- **Une correction en deux temps** :
  - un moteur intégré vérifie que les notions clés sont présentes (sujet, lumière, composition...) ;
  - un coach IA commente le prompt et propose des améliorations.
- **Des points, des bonus et des séries**, pour donner envie de revenir chaque jour, à la manière de Duolingo.

## La progression

- **4 mondes, 24 niveaux**, de difficulté croissante.
- Une **carte de progression** à parcourir, inspirée des cartes de niveaux des jeux de plateforme classiques.
- Les premiers niveaux travaillent une notion à la fois ; les derniers demandent de tout combiner.

## Bilingue, du français vers l'anglais

Les générateurs d'images donnent généralement de meilleurs résultats avec des prompts en anglais. Chambre Noire accompagne donc le joueur francophone :

- au début, **l'aide et les consignes sont en français** ;
- au fil des mondes, **l'anglais prend progressivement le relais**, jusqu'à écrire des prompts entièrement en anglais.

## Les images

Les 24 images du jeu ont été générées par l'auteur avec ChatGPT et Nano Banana, puis intégrées au jeu. L'interface utilise des illustrations vectorielles.

## État du projet

| | |
|---|---|
| Phase | Prototype |
| Plateforme | Web (fichier HTML autonome) |
| Contenu | 24 niveaux avec leurs images |
| Statut | En pause, publication du code source à venir dans ce dépôt |

## Feuille de route

- [ ] Publier le prototype HTML dans ce dépôt
- [ ] Tester chaque niveau et ajuster la difficulté
- [ ] Mettre en ligne une version jouable (GitHub Pages)
- [ ] Choisir une licence open source
- [ ] Ajouter de nouveaux mondes (portrait, produit, mode, architecture...)

## L'auteur

Chambre Noire est imaginé par **Clovis**, photographe et vidéaste professionnel depuis 2007 (Waraden Productions), spécialisé beauté, portrait et formation. Le jeu fait partie d'une série de simulateurs pédagogiques qu'il développe avec l'aide de Claude.

---

## English

**Chambre Noire** ("darkroom" in French) is a reverse prompting game. Instead of writing a prompt to get an image, **the game shows you an image and you write the prompt that would produce it.**

By describing what you see as precisely as a photographer would, you learn the building blocks of a good image prompt: context, subject, lighting, composition, framing and mood.

**Key features**

- Built-in scoring engine that checks the key notions, plus an AI coach that gives feedback on your prompt.
- 4 worlds and 24 levels of increasing difficulty, on a level map inspired by classic platform games.
- Points, bonuses and streaks to make daily practice addictive.
- Bilingual by design: guidance starts in French and gradually switches to English, since image generators usually respond best to English prompts.

**Status:** working prototype (standalone HTML file with 24 levels). Source code will be published in this repository.
