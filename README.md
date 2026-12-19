# Pokémorpion

> Un **morpion de morpions** (ultimate tic-tac-toe) en Python, où l'on peut remplacer les ronds et les croix par des **Pokémon** et les faire **combattre** pour conquérir les cases. Une IA redoutable est intégrée.

<!-- Ajouter ici une capture d'écran ou un GIF du jeu : ![Aperçu](docs/apercu.png) -->

---

## Sommaire

- [Le concept](#le-concept)
- [Règles du jeu](#règles-du-jeu)
- [Modes de jeu](#modes-de-jeu)
- [Le mode Pokémon](#le-mode-pokémon)
- [L'intelligence artificielle](#lintelligence-artificielle)
- [Installation et lancement](#installation-et-lancement)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)
- [Genèse du projet](#genèse-du-projet)

---

## Le concept

Le plateau est un morpion de 3×3 cases, et **chaque case contient elle-même un petit morpion de 3×3**. Pour poser sa croix ou son rond sur une case du grand plateau, il faut d'abord **gagner le petit morpion** qu'elle contient. Le premier joueur qui aligne trois cases gagnées sur le grand plateau remporte la partie.

Le jeu propose deux familles de modes :

- le **mode classique** : ronds et croix ;
- le **mode Pokémon** : chaque joueur dispose d'un deck de 60 Pokémon, les place sur le plateau et peut **combattre** l'adversaire en posant son Pokémon sur le sien.

Tout est codé en Python avec `tkinter` (via la petite bibliothèque graphique `tkiteasy`), `pygame` pour la musique, `numpy` pour les matrices de jeu et `pandas` pour les données Pokémon.

---

## Règles du jeu

1. Le joueur 1 joue les **ronds**, le joueur 2 les **croix**. Le joueur 1 commence et peut jouer dans n'importe quel petit morpion.
2. **La case où vous jouez dans un petit morpion détermine le petit morpion où votre adversaire doit jouer ensuite.** Exemple : si vous jouez dans la case en haut à droite d'un petit morpion, l'adversaire doit jouer dans le petit morpion en haut à droite du grand plateau. Le petit morpion à jouer est mis en surbrillance verte.
3. Si le petit morpion imposé est déjà gagné ou complet, le joueur peut **jouer où il veut**.
4. Aligner trois symboles dans un petit morpion le fait gagner : il est alors remplacé par un grand rond ou une grande croix.
5. Aligner trois petits morpions gagnés (ligne, colonne ou diagonale) fait gagner la partie.
6. Si plus aucun petit morpion n'est jouable sans vainqueur, c'est un **match nul**.

---

## Modes de jeu

Au lancement, un menu permet de choisir :

| Catégorie | Mode | Description |
|---|---|---|
| **Classique** | **PVP** | Deux joueurs sur le même écran, à la souris |
| | **PVE** | Un joueur contre l'IA |
| | **EVE** | L'IA affronte l'IA |
| **Pokémode** | **PVP Pokémon** | Deux joueurs avec leurs decks de Pokémon |
| | **PVE Pokémon** | Un joueur contre l'IA, avec Pokémon |
| | **EVE Pokémon** | L'IA contre l'IA, avec Pokémon |
| **Decks** | **Random deck** | Distribue deux decks aléatoires mais équilibrés |
| | **Draft** | Les joueurs construisent leurs decks à tour de rôle |
| **Combat** | **Fight** | Duel simple entre deux Pokémon dont vous saisissez les noms |
| | **Quit** | Quitte le jeu |

Deux boutons du menu permettent de choisir si les combats Pokémon sont **affichés** (animés, au clic) ou **simulés instantanément** (*Fight with display* / *Fight without display*).

> ⚠️ Les modes Pokémon nécessitent qu'un deck ait été distribué au préalable (**Random deck** ou **Draft**).

---

## Le mode Pokémon

### Les decks

Chaque joueur possède **60 Pokémon**, issus du fichier `pokemon_modified.csv` (800 Pokémon avec type, statistiques, niveau et statut légendaire). Deux façons de constituer les decks :

- **Random deck** : tirage aléatoire par tranches de puissance (stat `Total`) afin que les deux équipes soient équitables. Chaque joueur reçoit 25 Pokémon de puissance moyenne-haute (450 à 550), 15 faibles (270 à 360), 10 moyens (360 à 450) et 10 très puissants (plus de 550).
- **Draft** : à chaque tour, deux Pokémon sont proposés. Le joueur actif en choisit un, **l'autre revient à son adversaire**. Les 10 premiers tours portent sur des Pokémon légendaires, les 50 suivants sur des Pokémon normaux. Sans choix au bout de quelques secondes, l'attribution est aléatoire.

### Poser un Pokémon

1. Cliquez sur un Pokémon de votre deck (affiché sur le côté de l'écran) : ses statistiques (Attaque, Défense, PV, Vitesse) s'affichent.
2. Cliquez sur une case du plateau :
   - **case vide** : le Pokémon y est posé, avec un cadre rouge (joueur 1) ou bleu (joueur 2) ;
   - **case occupée par un Pokémon adverse** : un **combat** est déclenché. Le vainqueur prend la case et le perdant retourne dans son deck.
3. Les cases occupées par vos propres Pokémon ne sont pas jouables. Les règles du morpion de morpions restent les mêmes.

### Le combat

Le combat est au tour par tour, jusqu'à ce que l'un des deux Pokémon tombe à 0 PV :

- **Qui commence ?** Le Pokémon le plus rapide (stat `Speed`), tirage au sort en cas d'égalité.
- **Avantage de type** : un Pokémon dont le type est avantageux face à celui de l'adversaire gagne **+20 % d'Attaque** (table d'avantages dans `combat.py`).
- **Esquive** : la probabilité d'esquiver dépend de la vitesse relative des deux Pokémon.
- **Dégâts** : calculés à partir du niveau de l'attaquant, de son Attaque et Attaque Spé., de la Défense et Défense Spé. du défenseur, avec un facteur de coup critique aléatoire.
- **Progression** : le Pokémon perdant retrouve ses statistiques d'origine et **gagne des niveaux** proportionnellement à la durée du combat, ce qui le rendra plus dangereux la fois suivante.
- **Mode affiché** : barres de vie colorées selon le type, sphères d'énergie propres à chaque type, animations d'attaque et d'esquive, musique dédiée. Un clic fait avancer le combat.

---

## L'intelligence artificielle

L'IA joue avec un algorithme **minimax avec élagage alpha-bêta**, sur une profondeur pouvant aller jusqu'à 4 coups.

Les positions sont évaluées par une fonction heuristique à deux niveaux :

- **Petits morpions** : valeur de chaque case (centre > coins > arêtes), alignements de deux symboles, alignements bloqués, petit morpion gagné.
- **Grand plateau** : valeur de chaque petit morpion selon sa position, bonus pour le petit morpion actif, évaluation du grand plateau avec un poids très supérieur, et récompense maximale en cas de victoire globale.

En **mode Pokémon**, l'IA explore aussi les cases occupées par les Pokémon adverses, car elle peut engager un combat. Elle choisit alors son Pokémon avec une logique dédiée :

- elle privilégie les Pokémon ayant un **avantage de type** sur l'adversaire ;
- parmi ceux-ci, elle choisit **le plus faible capable de battre l'adversaire** (statistiques et vitesse suffisantes), pour économiser ses meilleurs Pokémon ;
- si aucun ne peut gagner, elle envoie le plus fort : il gagnera peut-être, sinon il montera de niveau ;
- sur une case vide, elle pose un Pokémon de puissance moyenne.

---

## Installation et lancement

### Prérequis

- **Python 3.12 ou plus récent** (le code utilise des f-strings imbriquées)
- `tkinter` (inclus avec Python ; sous Linux : `sudo apt install python3-tk`)

### Installation

```bash
git clone https://github.com/<votre-compte>/<votre-depot>.git
cd <votre-depot>
pip install pandas numpy pygame pillow
```

### Lancement

Lancez le jeu **depuis la racine du dépôt** (les images, musiques et le fichier CSV sont chargés avec des chemins relatifs) :

```bash
python Menu.py
```

Cliquez sur **Jouer**, choisissez un mode dans le menu et amusez-vous. Tout se joue à la souris.

---

## Structure du projet

```
.
├── Menu.py                # Point d'entrée : menu principal, écrans de transition et de fin
├── Morpion.py             # Plateau, règles, modes de jeu (PVP, PVE, EVE, Pokémon) et IA minimax
├── combat.py              # Combats Pokémon (avec affichage animé ou simulés)
├── distribute.py          # Distribution des decks : aléatoire équilibrée et draft
├── tkiteasy.py            # Petite bibliothèque graphique au-dessus de tkinter
├── pokemon_modified.csv   # Base de données des Pokémon (types, stats, niveau, légendaire)
├── boutons/               # Images des boutons du menu
├── fonds/                 # Arrière-plans
├── titres/                # Titres et écrans (victoire, défaite, match nul…)
├── pokemon_images/        # Une image par Pokémon (nommée comme dans le CSV)
├── rond_croix/            # Sprites des ronds et croix (petits et grands)
├── sphere_atk/            # Sphères d'énergie d'attaque, une par type
└── musiques/              # Musiques du menu, des parties et des combats
```

Le fichier `Combat.py` (avec un « C » majuscule) est une ancienne version de `combat.py` : le jeu utilise la version en minuscules.

---

## Limites connues

- Le mode **EVE Pokémon** (IA contre IA avec Pokémon) peut occasionnellement planter dans de rares situations.
- Les deux IA utilisant le même raisonnement, le mode **EVE classique** produit toujours la même partie.
- Les combats sont plus longs à regarder qu'à simuler : le mode *Fight without display* est conseillé pour les parties rapides.

---

## Genèse du projet

Le projet est parti d'un cahier des charges simple :

1. **Étape 1 : le double morpion.** Une matrice numpy de matrices numpy (`0` = vide, `1` = croix, `2` = rond) pour représenter le plateau.
2. **Jeu à deux joueurs.**
3. **Version Pokémon** : affichage des Pokémon selon leur type, fonction de combat, données lues depuis un fichier tableur (devenu `pokemon_modified.csv`).
4. **Decks aléatoires** de Pokémon, avec une sélection assez équilibrée pour que les équipes soient équitables.
5. **Bonus** : jouer contre un robot.

Tous les points du cahier des charges ont été réalisés, avec en plus le mode draft, les combats animés, le mode IA contre IA et un duel libre entre deux Pokémon.

---

## Auteurs

<!-- À compléter : noms / pseudos GitHub de l'équipe -->
