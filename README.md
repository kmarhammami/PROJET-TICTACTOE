#  Tic-Tac-Toe (XO) – Jeu en C (Console & SDL)

##  Présentation du projet

Ce projet consiste en la réalisation du jeu **Tic-Tac-Toe (XO)** en langage **C**, développé sur **Code::Blocks**.  
Le jeu propose **deux modes** :
-  **Mode console**
-  **Mode graphique (SDL)**

L’objectif du projet est de consolider les bases du langage C tout en introduisant la programmation graphique avec **SDL**, la gestion des événements et une logique de jeu complète.

![Aperçu du projet](images/1.png)

---

##  Qu’est-ce que le Tic-Tac-Toe ?

Le **Tic-Tac-Toe** est un jeu de réflexion pour **deux joueurs**.

-  **Plateau** : grille 3×3 (9 cases)
-  **Joueurs** : X et O
-  **Objectif** : aligner 3 symboles (ligne, colonne ou diagonale)
-  **Match nul** : si toutes les cases sont remplies sans gagnant

---

##  Partie Console

Le mode console permet de jouer au Tic-Tac-Toe directement dans le terminal.

### Fonctionnalités :
- Choix du symbole (X ou O)
- Affichage dynamique de la grille
- Vérification des coups valides
- Détection de victoire ou match nul
- Possibilité de jouer contre un **bot simple**

![Mode Console](images/2.png)

---

##  Fonctions principales (Console)

Quelques fonctions clés utilisées dans la version console :

- `char menu()` : affichage du menu et choix du symbole
- `void draw_board(char grille[])` : affichage de la grille
- `void put_X_O(char grille[], char symbole)` : placement du symbole
- `int verifier_victoire(char grille[])` : détection du gagnant
- `int check_draw(char grille[])` : détection du match nul

![Fonctions Console](images/3.png)

---

##  Gestion de la grille et des joueurs

La grille est représentée par un tableau de **9 entiers** :

- `0` → case vide  
- `1` → X  
- `2` → O  

Le joueur courant est suivi par une variable globale afin de simplifier la logique du jeu.

![Grille et Joueurs](images/4.png)

---

##  Partie SDL (Mode Graphique)

La version SDL propose une interface graphique interactive :

- Écran d’accueil avec bouton **Game Start**
- Choix du mode de jeu :
  - Jouer contre un bot
  - Jouer avec un ami
- Grille graphique cliquable
- Affichage visuel des X et O
- Écran de victoire ou de fin de partie

![Interface SDL](images/6.png)

---

##  Gestion des événements SDL

Le jeu utilise :
- `SDL_Event` pour capter les clics souris
- `SDL_Rect` pour définir des boutons invisibles
- `SDL_Renderer` pour dessiner textures et formes

Les boutons sont **invisibles** mais positionnés exactement sur les zones cliquables de l’image.

![Gestion des clics](images/7.png)

---

##  Détection de victoire (SDL)

La victoire est dessinée graphiquement :
- ❌ pour le joueur X (lignes diagonales rouges)
- ⭕ pour le joueur O (cercles bleus)

Les dessins sont réalisés avec les fonctions SDL (`SDL_RenderDrawLine`, `SDL_RenderDrawPoint`).

![Victoire SDL](images/8.png)

---

## 🛠️ Technologies utilisées

- **Langage** : C
- **IDE** : Code::Blocks
- **Bibliothèques** :
  - SDL2
  - SDL2_image
  - SDL2_mixer
- **Plateforme** : Windows

---

##  Objectifs pédagogiques

Ce projet permet de :
- Maîtriser les bases du langage C
- Comprendre les tableaux, fonctions et conditions
- Implémenter une logique de jeu complète
- Découvrir la programmation graphique avec SDL
- Gérer les événements clavier et souris
- Structurer un projet proprement

---

## Organisation des fichiers

