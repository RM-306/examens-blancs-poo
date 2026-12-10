# Révision de l'oral – Track Kart 2D (version détaillée)

> Cette fiche explique **tout le code** du dépôt final `Edoardo-Maffia03/Track_Kart`, branche `main`, commit `4af8066` (« Update README », 4/12). Les numéros de ligne correspondent à cette version.
> Tous les nombres (positions, vitesses, nombre d'images) ont été obtenus **en exécutant le vrai code**.
> Les exercices de la partie 8 ont été testés un par un sur une copie du projet.

## Sommaire

1. [Ce qui t'attend à l'oral, et comment répondre](#1-ce-qui-tattend-à-loral-et-comment-répondre)
2. [Les 6 idées à comprendre avant de lire le code](#2-les-6-idées-à-comprendre-avant-de-lire-le-code)
3. [Visite guidée, fichier par fichier](#3-visite-guidée-fichier-par-fichier)
4. [Une image du jeu suivie pas à pas, avec de vrais nombres](#4-une-image-du-jeu-suivie-pas-à-pas-avec-de-vrais-nombres)
5. [La physique de la voiture expliquée simplement](#5-la-physique-de-la-voiture-expliquée-simplement)
6. [Où est stockée chaque information ?](#6-où-est-stockée-chaque-information-)
7. [Quand chaque méthode est-elle appelée ?](#7-quand-chaque-méthode-est-elle-appelée-)
8. [Exercices de code en direct, pas à pas](#8-exercices-de-code-en-direct-pas-à-pas)
9. [Fonctionnalités plus complexes : quoi répondre](#9-fonctionnalités-plus-complexes--quoi-répondre)
10. [60 questions d'entraînement avec leurs réponses](#10-60-questions-dentraînement-avec-leurs-réponses)
11. [Lexique : Python et pygame utilisés dans le code](#11-lexique--python-et-pygame-utilisés-dans-le-code)
12. [Plan de travail et checklist du jour J](#12-plan-de-travail-et-checklist-du-jour-j)

---

## 1. Ce qui t'attend à l'oral, et comment répondre

Il n'y a **rien à présenter**. On te pose des questions préparées à l'avance en lisant votre dépôt GitHub, et tu réponds **en ouvrant le code**. Il y a 5 types de questions :

| Type | Exemple | Où trouver la réponse dans cette fiche |
|---|---|---|
| Où est une information | « À quel endroit est stockée la vitesse du véhicule ? » | Partie 6 |
| Quand une méthode est appelée | « À quel moment cette méthode est-elle appelée quand on exécute le programme ? » | Parties 4 et 7 |
| Instancier un terrain différent | « Comment créer un terrain avec d'autres propriétés ? » | Parties 3.6, 8.3 et 8.4 |
| Coder en direct | une petite fonctionnalité de quelques minutes | Partie 8 |
| Expliquer une fonctionnalité complexe | « Comment feriez-vous… ? » | Partie 9 |

L'énoncé dit aussi qu'on te demandera d'**expliquer des parties du code**, et que le README contient votre déclaration d'utilisation de l'IA. Relis-la avant l'oral (`README.md`, lignes 70-81) : tu dois pouvoir expliquer **tout** le code, y compris les parties écrites avec de l'aide.

### La méthode pour répondre à n'importe quelle question

1. **Reformule** la question à voix haute : « Vous me demandez où est stockée la vitesse. »
2. **Ouvre le fichier** et **montre la ligne**. Ne réponds jamais de mémoire. C'est exactement ce que le professeur veut voir : que tu sais te repérer dans le code.
3. **Explique avec tes mots** : quoi, où, quand. Par exemple : « C'est l'attribut `speed` de la classe `Car`, créé dans le constructeur ligne 40. Il augmente dans `accelerate` et baisse dans `update_position` à cause des frottements. »
4. Si tu ne sais pas : **cherche à voix haute**. Par exemple : « Je cherche le mot `traction` dans le projet avec Ctrl+Maj+F… je vois qu'il est utilisé dans `car.py`… » Chercher méthodiquement vaut beaucoup mieux qu'un silence.

### Les raccourcis de VS Code qui te sauvent

| Raccourci | Effet | Exemple d'usage à l'oral |
|---|---|---|
| `Ctrl+Maj+F` | Chercher un mot dans **tout le projet** | « Où est utilisé `drift_threshold` ? » |
| `Ctrl+F` | Chercher dans le fichier ouvert | Trouver `def update` |
| `F12` ou `Ctrl+clic` | Aller à la **définition** d'une méthode ou d'une classe | Cliquer sur `update_position` dans `game_model.py` |
| `Maj+F12` | Voir **tous les appels** d'une méthode | « Quand est appelée `respawn` ? » |
| `Ctrl+P` | Ouvrir un fichier par son nom | Taper `car` puis Entrée |
| `Ctrl+G` | Aller à une ligne précise | Aller à la ligne 150 |
| `Ctrl+Z` | Annuler une modification | Après un essai raté |

Pour revenir **entièrement** à la version d'origine après une modification en direct, dans le terminal du projet :

```powershell
git restore .
```

Si tu as **créé** un fichier pendant l'exercice (par exemple `model/mud_tile.py`), supprime-le aussi : `git restore` ne touche pas aux nouveaux fichiers.

---

## 2. Les 6 idées à comprendre avant de lire le code

### Idée 1 : un jeu est une boucle qui tourne 60 fois par seconde

Un jeu n'est pas un programme qui s'exécute une fois. C'est une **boucle infinie**. À chaque tour de boucle, on fait trois choses :

1. **lire** ce que fait le joueur (clavier, souris) ;
2. **calculer** le nouvel état du jeu (déplacer les voitures, compter les tours) ;
3. **dessiner** l'écran.

Un tour de boucle s'appelle une **image** ou une **frame**. Le jeu en fait **60 par seconde** (`FPS = 60`, `constants.py` ligne 7). Toutes les vitesses du jeu sont donc en **pixels par image**.

Dans votre code, cette boucle est la méthode `run` de `GameController` (`controller/game_controller.py`, lignes 23 à 29) :

```python
while self.running:
    self.handle_events()   # 1. lire
    self.update()          # 2. calculer
    self.render()          # 3. dessiner
    self.clock.tick(FPS)   # attendre pour ne pas dépasser 60 images par seconde
```

### Idée 2 : le MVC, ou séparer les rôles en trois

Le projet est découpé en trois dossiers, comme le demandait l'énoncé :

| Partie | Dossier | Rôle | Analogie |
|---|---|---|---|
| **Modèle** | `model/` | Les **données** et les **règles** : où est la voiture, sa vitesse, les cases, les tours, qui a gagné. | Le moteur et le compteur d'une voiture. |
| **Vue** | `view/` | **Dessiner** le modèle à l'écran. Elle lit les données, elle ne les modifie jamais. | Le tableau de bord, qui affiche. |
| **Contrôleur** | `controller/` | Faire le **lien** : lire le clavier et la souris, dire au modèle quoi faire, demander à la vue de dessiner. | Le conducteur, qui appuie sur les pédales. |

La règle à savoir dire : **le modèle ne dessine rien, la vue ne modifie rien, le contrôleur relie les deux.**

Exemple : le texte « 3 », « 2 », « 1 », « GO ! » est **choisi** dans le modèle (`get_countdown_text`), mais **dessiné** dans la vue (`_draw_countdown`). Le modèle ne sait pas quelle police ni quelle couleur on utilise.

### Idée 3 : deux unités de position, les pixels et les cases

- **Pixels** : la fenêtre fait 1024 × 768 pixels. La voiture a une position en pixels (`car.x`, `car.y`). **Attention : `y` augmente vers le BAS** de l'écran.
- **Cases** : le circuit est une grille de **16 colonnes × 12 lignes**. Une case fait **64 × 64 pixels** (`TILE_SIZE = 64`). Une case a une position en numéros de case (`tile.col`, `tile.row`).

Pour passer de l'un à l'autre :

| Conversion | Calcul | Exemple | Dans le code |
|---|---|---|---|
| case → pixel (coin) | `col * TILE_SIZE` | colonne 4 → x = 256 | `_draw_racing`, `game_view.py:174` |
| case → pixel (centre) | `col * TILE_SIZE + TILE_SIZE // 2` | colonne 4 → x = 288 | `Car.__init__`, `car.py:38-39`, et `respawn`, lignes 60-61 |
| pixel → case | `int(px // TILE_SIZE)` (division entière) | x = 150 → colonne 2 | `get_tile_at_pixel`, `circuit.py:29-30` |

**L'angle** suit la convention des maths : `angle = 0` → la voiture regarde vers la **droite**, 90 → vers le **haut**. Comme `y` augmente vers le bas, le déplacement s'écrit `y -= speed × sin(angle)` (`car.py:113`), avec un **moins**.

### Idée 4 : les cases n'héritent de rien, les blocs héritent de `Block`

Il y a **deux familles** d'objets dans un circuit, et elles ne sont pas construites pareil :

- **Les 5 classes de cases (terrains)** : `RoadTile`, `GrassTile`, `DirtTile`, `IceTile` et `VoidTile`. Elles **n'héritent de rien**. Mais elles ont **les mêmes noms d'attributs** : `col`, `row`, `block`, `traction`, `drift_threshold`, `drift_friction`, `drift_align` (sauf `VoidTile`, qui n'a que `col`, `row` et `block`). C'est pour ça que la voiture peut écrire `tile.traction` sans savoir de quel terrain il s'agit.
- **Les 4 classes de blocs** : `StartBlock`, `BoostBlock`, `CheckpointBlock` et `FinishLineBlock`. Elles **héritent** toutes de la classe abstraite `Block` (`model/block.py`), qui impose une méthode `on_car_enter(car)`. Chaque bloc la **redéfinit** à sa façon. Le modèle écrit simplement `tile.block.on_car_enter(car)` (`game_model.py:161`), et c'est **le bon** `on_car_enter` qui s'exécute : c'est le **polymorphisme**.

Un bloc est **posé sur** une case : `tile.block` vaut `None` ou un objet bloc. Une case de route peut donc porter un checkpoint, un boost, un départ ou l'arrivée.

### Idée 5 : chaque voiture porte sa propre progression

Il n'y a pas de dictionnaire « par joueur » pour les tours. Chaque objet `Car` garde **tout ce qui le concerne** :

```python
model.cars                 # [<Car joueur 1>, <Car joueur 2>]   une LISTE
car.player_id              # 1 ou 2
car.laps                   # tours terminés
car.checkpoints_passed     # {1, 3}  un ENSEMBLE (set) des checkpoints du tour
car.last_checkpoint        # (13, 3) case de retour après une chute, ou None
```

Le menu garde les choix des joueurs dans le modèle :

```python
model.player1_name, model.player2_name   # noms tapés dans le menu
model.car_choices                        # [0, 1] : indice dans CAR_MODELS, case 0 = joueur 1
```

On parcourt les voitures avec `for car in model.cars:`. Le contrôleur, le modèle et la vue font tous cette boucle : ajouter une voiture dans la liste suffit presque pour qu'elle roule (partie 9.3).

### Idée 6 : deux plans en texte deviennent une grille d'objets

Un circuit est décrit par **deux plans en texte** de 12 chaînes de 16 lettres (`model/circuit.py`) :

**Le plan des terrains** (`CIRCUIT_1`, lignes 53-66), lu par `GameModel.load_circuit` (`game_model.py:35-49`) :

| Lettre | Objet créé |
|---|---|
| `R` | `RoadTile(col, row)` (route) |
| `G` | `GrassTile(col, row)` (herbe) |
| `D` | `DirtTile(col, row)` (terre) |
| `I` | `IceTile(col, row)` (glace) |
| `V` | `VoidTile(col, row)` (vide) |

**Le plan des blocs** (`CIRCUIT_1_BLOCKS`, lignes 71-84), lu par `GameModel.place_blocks` (`game_model.py:80-98`) :

| Lettre | Bloc posé sur la case |
|---|---|
| `.` | rien |
| `1`, `2` | `StartBlock(col, row, player_id=1 ou 2)` (départ) |
| `L` | `FinishLineBlock(col, row, checkpoint_count=...)` (arrivée) |
| `B` | `BoostBlock(col, row)` (boost) |
| `a`, `b`, `c`… | `CheckpointBlock(col, row, index=1, 2, 3…)` |

Le numéro du checkpoint vient de `ord(letter) - ord("a") + 1` : `a` → 1, `b` → 2, `c` → 3.

Le résultat est une **liste de listes** : `circuit.grid[row][col]`. **On donne d'abord la ligne, ensuite la colonne.**

**Piège à connaître** : dans `load_circuit`, une lettre de terrain **inconnue** est simplement ignorée (pas de `else`). La ligne de la grille devient alors plus courte que 16, et les cases suivantes sont décalées. Il faut donc toujours ajouter un `elif` quand on invente une nouvelle lettre (partie 8.4).

---

## 3. Visite guidée, fichier par fichier

Lis cette partie **avec le code ouvert à côté**.

### 3.1 `main.py` (17 lignes) : le point de départ

| Lignes | Ce qui se passe |
|---|---|
| 7 | `pygame.init()` prépare pygame (affichage, polices). |
| 8 | Donne un titre à la fenêtre. |
| 10 | `controller = GameController()` : crée le contrôleur, qui crée lui-même la fenêtre, le modèle et la vue. |
| 11 | `controller.run()` : lance la boucle du jeu. **On ne sort de cette ligne qu'à la fin du jeu.** |
| 13 | `pygame.quit()`. En pratique, cette ligne n'est presque jamais atteinte, car `quit()` du contrôleur appelle `sys.exit()`, qui arrête tout le programme. |
| 16-17 | `if __name__ == "__main__":` lance `main()` seulement si on exécute ce fichier (`python main.py`), pas si on l'importe. |

### 3.2 `constants.py` (84 lignes) : les réglages

Toutes les valeurs communes, pour ne pas les recopier dans plusieurs fichiers.

| Ligne | Constante | Valeur | Signification |
|---|---|---|---|
| 3 | `ASSETS_DIR` | dossier `assets/` | chemin des images, calculé à partir de l'emplacement de `constants.py` |
| 5-6 | `WINDOW_WIDTH`, `WINDOW_HEIGHT` | 1024, 768 | taille de la fenêtre en pixels |
| 7 | `FPS` | 60 | images par seconde |
| 9 | `TILE_SIZE` | 64 | côté d'une case en pixels |
| 10-11 | `GRID_COLS`, `GRID_ROWS` | 16, 12 | taille de la grille (16 × 64 = 1024, 12 × 64 = 768 : la grille remplit l'écran) |
| 18 | `CAR_BRAKE_DECELERATION` | 0.12 | vitesse retirée par image quand on freine |
| 19 | `CAR_REVERSE_ACCELERATION` | 0.04 | accélération en marche arrière |
| 20 | `CAR_MAX_REVERSE_SPEED` | 2.5 | vitesse maximale en marche arrière |
| 21 | `CAR_TURN_SPEED` | 3.0 | degrés de rotation par image quand on tourne |
| 24 | `AIR_FRICTION` | 0.0018 | frottement de l'air (multiplie la vitesse **au carré**) |
| 25 | `ROLLING_FRICTION` | 0.004 | frottement de roulement (multiplie la vitesse) |
| 26 | `CAR_STOP_SPEED` | 0.003 | en dessous, la voiture s'arrête net |
| 27-30 | `DEFAULT_...` | 32, 0.25, 0.06, 0.025 | valeurs utilisées si la voiture n'a pas de case (`current_tile = None`) |
| 28 | `DEFAULT_GRIP_ALIGN` | 0.25 | vitesse de réalignement **quand on ne dérape pas** (utilisée tout le temps) |
| 33-51 | `ROAD_...`, `GRASS_...`, `DIRT_...`, `ICE_...` | voir 3.6 | physique de chaque terrain |
| 54 | `BOOST_SPEED` | 3.0 | vitesse ajoutée par un boost |
| 55 | `DEFAULT_LAPS` | 3 | nombre de tours pour gagner |
| 56 | `COUNTDOWN_FRAMES` | `4 * FPS` = 240 | durée du compte à rebours (3, 2, 1, GO) en images |
| 59 | `MAX_NAME_LENGTH` | 12 | nombre maximal de lettres d'un nom |
| 62-66 | `class GameState` | `"menu"`, `"racing"` | les 2 écrans possibles (une classe utilisée juste pour ranger 2 noms) |
| 70-84 | `COLOR_...` | triplets RVB | couleurs de l'interface et des joueurs |

**À savoir si on te le demande** : quelques constantes ne sont **plus utilisées** nulle part (`CAR_ACCELERATION`, `CAR_WIDTH`, `CAR_HEIGHT`, `GRID_COLS`, `GRID_ROWS`, `COLOR_BLOCK_...`, `COLOR_HUD_MISSING`). Ce sont des restes d'anciennes versions : l'accélération et la taille de la voiture viennent maintenant de `CAR_MODELS` (`car_models.py`). Tu peux le dire honnêtement : « on aurait pu les supprimer ».

### 3.3 `controller/game_controller.py` (150 lignes) : le chef d'orchestre

**`__init__` (lignes 15-21)** : crée la fenêtre (`self.screen`), l'horloge (`self.clock`), le **modèle** (`self.model = GameModel()`), la **vue** (`self.view = GameView(self.screen)`), le lecteur de touches (`self.input_handler`) et `self.running = True`.

**`run` (lignes 23-29)** : la boucle du jeu (voir l'idée 1).

**`handle_events` (lignes 31-41)** : traite les **événements ponctuels** de pygame :
- `pygame.QUIT` (la croix de la fenêtre) → `self.quit()` ;
- `pygame.KEYDOWN` (une touche **vient d'être enfoncée**) → `self.handle_keydown(event)` ;
- `pygame.MOUSEBUTTONDOWN` **seulement au menu** → `self.handle_menu_click(event.pos)`. N'importe quel bouton de la souris compte, il n'y a pas de test du clic gauche.

**`handle_keydown` (lignes 43-53)** : regarde **l'écran actuel** (`self.model.state`) et envoie la touche à la bonne méthode :

| Écran | Méthode | Touches gérées |
|---|---|---|
| `MENU`, en train d'écrire un nom (`model.input != 0`) | `handle_name_typing` (55-70) | lettres → ajoutées au nom (12 max) ; Retour arrière → efface ; Entrée ou Échap → fin de la saisie |
| `MENU`, sinon | `handle_menu_key` (98-107) | Entrée → `start_race()` ; Échap → quitter ; ← et → → changer de circuit |
| `RACING` | `handle_racing_key` (114-119) | Échap → retour au menu ; Entrée → rejouer (seulement s'il y a un vainqueur) |

**`handle_menu_click` (lignes 72-96)** : demande à la vue quel bouton est sous la souris (`self.view.get_menu_button_at(pos)`), puis un grand `if / elif` :
- `"name_1"` / `"name_2"` → `model.input = 1` ou `2` (on commence à écrire le nom) ;
- `"circuit_prev"` / `"circuit_next"` → `change_circuit(-1)` ou `(1)` ;
- `"car_1_prev"`, `"car_1_next"`, `"car_2_prev"`, `"car_2_next"` → `change_car(joueur, ±1)` ;
- `"start"` → `start_race()` ; `"quit"` → `quit()`.

Ligne 75 : **tout clic** arrête d'abord la saisie du nom (`model.input = 0`).

**`start_race` (lignes 109-112)** : `self.model.load_circuit()` puis `self.model.state = GameState.RACING`.

**`update` (lignes 121-129)** : à chaque image, **seulement pendant une course sans vainqueur** :

```python
if not self.model.is_countdown():                          # pas pendant 3, 2, 1
    for car in self.model.cars:
        player_input = self.input_handler.get_inputs(car.player_id)   # touches maintenues
        self.apply_input(car, player_input)                            # → commandes
self.model.update()                                                    # le modèle calcule tout
```

**`apply_input` (lignes 131-140)** : 4 `if` séparés (pas de `elif`), pour pouvoir accélérer **et** tourner en même temps. Par exemple, `if player_input["accelerate"]: car.accelerate()`.

**`render` (142-144)** : `self.view.draw(self.model)`.

**`quit` (146-150)** : `running = False`, `pygame.quit()` puis `sys.exit()`.

### 3.4 `controller/input_handler.py` (38 lignes) : les touches

- `MAPPING_P1` (lignes 5-12) : Z ou W → accélérer, S → freiner, Q ou A → gauche, D → droite. Il y a deux touches pour accélérer et pour tourner à gauche, pour marcher en AZERTY **et** en QWERTY.
- `MAPPING_P2` (lignes 14-19) : flèches → `"accelerate"`, `"brake"`, `"left"`, `"right"`.
- `InputHandler.__init__` (25-26) : `self.mappings = {1: MAPPING_P1, 2: MAPPING_P2}`.
- `get_inputs(player_id)` (28-38) :
  1. `keys = pygame.key.get_pressed()` donne l'état de **toutes les touches maintenues** ;
  2. `mapping = self.mappings.get(player_id, MAPPING_P1)` : les touches de ce joueur ;
  3. `p = {action: False for action in mapping.values()}` crée `{"accelerate": False, "brake": False, "left": False, "right": False}` ;
  4. pour chaque touche du joueur, si elle est enfoncée, l'action passe à `True` ;
  5. on renvoie ce dictionnaire, par exemple `{"accelerate": True, "brake": False, "left": True, "right": False}`.

**Pourquoi `get_pressed` et pas `KEYDOWN` pour conduire ?** `KEYDOWN` n'arrive **qu'une fois**, au moment où on appuie. `get_pressed` dit si la touche est **encore maintenue**, à chaque image. Pour accélérer en continu, il faut `get_pressed`. À l'inverse, Échap et Entrée (actions **ponctuelles**) passent par `KEYDOWN`.

### 3.5 `model/game_model.py` (161 lignes) : l'état du jeu

**`__init__` (lignes 20-30)** : tous les attributs du jeu :

| Ligne | Attribut | Valeur au départ | Rôle |
|---|---|---|---|
| 21 | `state` | `GameState.MENU` | écran actuel |
| 22 | `circuit` | `None` | objet `Circuit`, créé seulement au lancement d'une course |
| 23 | `cars` | `[]` | liste des voitures |
| 24 | `winner` | `None` | la **voiture** gagnante (un objet `Car`, pas un numéro) |
| 25 | `circuit_index` | `0` | numéro du circuit choisi dans `CIRCUITS` |
| 26-27 | `player1_name`, `player2_name` | `""` | noms tapés dans le menu |
| 28 | `input` | `0` | nom en cours de saisie : 0 aucun, 1 ou 2 |
| 29 | `car_choices` | `[0, 1]` | voiture de chaque joueur : indice dans `CAR_MODELS` (Clio pour J1, BMW pour J2) |
| 30 | `countdown_timer` | `0` | images restantes du compte à rebours |

**`load_circuit` (lignes 32-55)**, méthode très importante, qui prépare une course neuve :
1. `data = CIRCUITS[self.circuit_index]` : le dictionnaire du circuit choisi ;
2. lignes 35-49 : deux boucles `for` avec `enumerate`, et un `if / elif` qui crée la bonne case pour chaque lettre du plan des terrains ;
3. ligne 50 : `self.place_blocks(grid, data["blocks"])` pose les blocs ;
4. ligne 52 : `self.circuit = Circuit(grid=grid)` ;
5. ligne 53 : `self.winner = None` ;
6. ligne 54 : `self.countdown_timer = COUNTDOWN_FRAMES` (240) ;
7. ligne 55 : `self.spawn_cars()` crée **de nouvelles voitures**, à l'arrêt.

**Méthodes du menu :**
- `change_circuit(step)` (57-59) : `circuit_index = (circuit_index + step) % len(CIRCUITS)`. Le `%` fait revenir au premier circuit après le dernier.
- `change_car(player_id, step)` (61-64) : même principe dans `car_choices[player_id - 1]`, avec `len(CAR_MODELS)`.
- `get_car_model(player_id)` (66-69) : renvoie le dictionnaire de la voiture choisie.
- `get_circuit_name()` (71-73) et `get_player_name(player_id)` (75-78). Si le joueur n'a rien écrit, on renvoie `"Joueur 1"` ou `"Joueur 2"`.

**`place_blocks(grid, block_map)` (lignes 80-98)** :
- ligne 83 : compte les lettres **minuscules différentes** du plan, avec un ensemble : `{"a", "b", "c"}` → `checkpoint_count = 3`. Il faut le faire **avant**, car la ligne d'arrivée a besoin de ce nombre ;
- lignes 86-98 : pour chaque lettre, crée le bon bloc et le range dans `grid[row][col].block`. Le `continue` ligne 97 saute les `.`.

**`spawn_cars` (lignes 100-111)** : pour les joueurs 1 et 2 :
1. cherche le bloc de départ (`circuit.get_start_block(player_id)`) ;
2. crée `Car(start.col, start.row, player_id, color, car_model=self.get_car_model(player_id))` ;
3. ligne 110 : `car.current_tile = ...` la case de départ (sinon `accelerate` ne connaîtrait pas la traction) ;
4. ajoute la voiture à `self.cars`.

**Le compte à rebours :**
- `is_countdown()` (113-115) : `True` tant que `countdown_timer > 60`, donc pendant « 3 », « 2 » et « 1 » ;
- `get_countdown_text()` (118-133) : `"3"` si le timer est > 180, `"2"` si > 120, `"1"` si > 60, `"GO !"` si > 0, sinon `None`.

**`update` (lignes 135-148)**, le cœur des règles, appelé à chaque image par le contrôleur :

| Lignes | Ce qui se passe |
|---|---|
| 137-138 | Si on n'est pas en course : on ne fait rien. |
| 139-140 | On diminue `countdown_timer` de 1 (tant qu'il est positif). |
| 141-142 | Tant que `is_countdown()` (3, 2, 1) : on s'arrête là, les voitures attendent. |
| 144 | Boucle sur chaque voiture. |
| 145 | `car.update_position()` : **la voiture bouge**, avec la physique du terrain où elle est. |
| 146 | `self.check_tile(car)` : regarde la case où elle arrive (vide, bloc…). |
| 147-148 | Si personne n'a encore gagné et que la voiture a fait assez de tours : `self.winner = car`. |

**`check_tile(car)` (lignes 150-161)** :

| Lignes | Ce qui se passe |
|---|---|
| 152 | `tile = circuit.get_tile_at_pixel(car.x, car.y)` : la case **sous le centre** de la voiture. |
| 153-156 | Si c'est `None` (hors de la carte) ou un `VoidTile` : `car.respawn()`, puis on met à jour `current_tile`, et `return`. |
| 157-158 | Si c'est **la même case** qu'à l'image d'avant : on ne fait rien. |
| 159 | Sinon, la voiture vient d'**entrer** sur une nouvelle case : `car.current_tile = tile`. |
| 160-161 | Si cette case porte un bloc : `tile.block.on_car_enter(car)` (polymorphisme, idée 4). |

**Conséquence importante des lignes 157-158** : un bloc n'agit **qu'une fois**, au moment où la voiture **entre** sur la case. Un boost ne donne donc +3 qu'une fois, même si la voiture reste plusieurs images sur la case.

### 3.6 Les 5 classes de cases (`model/*_tile.py`)

Elles ont toutes la même forme. Exemple de `GrassTile` (`model/grass_tile.py`, lignes 10-21) :

```python
class GrassTile:
    """Case d'herbe."""

    def __init__(self, col: int, row: int):
        self.col = col                                   # numéro de colonne (pas des pixels)
        self.row = row                                   # numéro de ligne
        self.block = None                                # bloc posé sur la case, ou None
        self.traction = GRASS_TRACTION                   # efficacité du moteur et des freins
        self.drift_threshold = GRASS_DRIFT_THRESHOLD     # seuil de déclenchement du dérapage
        self.drift_friction = GRASS_DRIFT_FRICTION       # frottement en plus pendant le dérapage
        self.drift_align = GRASS_DRIFT_ALIGN             # vitesse de réalignement en dérapage
```

**Les valeurs ne sont pas écrites dans les fichiers des cases**, mais dans `constants.py` (lignes 33-51). C'est là qu'il faut aller pour les changer.

**Valeurs de chaque terrain** (à connaître) :

| Terrain | Classe | traction | drift_threshold | drift_friction | drift_align |
|---|---|---|---|---|---|
| Route | `RoadTile` | 1.0 | 32 | 0.030 | 0.06 |
| Herbe | `GrassTile` | 0.65 | 18 | 0.024 | 0.055 |
| Terre | `DirtTile` | 0.60 | 11 | 0.014 | 0.045 |
| Glace | `IceTile` | 0.35 | 3 | 0.001 | 0.018 |
| Vide | `VoidTile` | — | — | — | — |

Comment lire ce tableau :
- **traction** petite → on accélère et on freine moins bien ;
- **drift_threshold** petit → on dérape plus facilement (32 sur la route, 3 sur la glace) ;
- **drift_friction** grande → la voiture ralentit beaucoup quand elle dérape (route) ; presque 0 sur la glace, où elle glisse longtemps ;
- **drift_align** petit → en dérapage, la direction du déplacement met longtemps à rejoindre l'avant de la voiture.

Ces choix suivent l'énoncé : route = traction élevée, difficile de déraper, frottements très importants ; glace = faible traction, difficile de ne pas déraper, presque aucun frottement.

**`VoidTile`** n'a aucune propriété physique : on n'y roule jamais, la voiture est replacée dès qu'elle y entre.

**`RoadTile`** a un argument facultatif `block=None` dans son constructeur (`road_tile.py:14`). Dans les faits, les blocs sont posés après coup par `place_blocks`.

**Les images des cases** ne sont pas dans ces classes. La vue choisit l'image d'après le **nom de la classe** : `TILE_IMAGES[type(tile).__name__]` (`game_view.py:175`), avec le dictionnaire `TILE_IMAGES` des lignes 16-22. Une nouvelle classe de case doit donc avoir sa ligne dans `TILE_IMAGES`, sinon `KeyError` (partie 8.4).

### 3.7 `model/block.py` (79 lignes) : les blocs

- **`Block` (lignes 8-19)**, la classe abstraite (elle hérite de `ABC`) :
  - `image_name = ""` (ligne 11) est un **attribut de classe** : chaque sous-classe le redéfinit (`"start.png"`, `"boost.png"`…) ;
  - `__init__(col, row)` range la position ;
  - `@abstractmethod on_car_enter(car)` : chaque sous-classe **doit** l'écrire. On ne peut pas créer un objet `Block()` directement.
- **`StartBlock` (22-32)** : ajoute `player_id`, appelle `super().__init__(col, row)` pour ranger la position. Son `on_car_enter` ne fait rien.
- **`BoostBlock` (35-42)** : `car.speed += BOOST_SPEED` (+3.0).
- **`CheckpointBlock` (45-61)** : ajoute `index`. Son `on_car_enter` :
  1. `car.checkpoints_passed.add(self.index)` : ajoute le numéro à l'**ensemble** des checkpoints de la voiture. Comme c'est un `set`, le même numéro n'est jamais compté deux fois (un checkpoint fait 2 cases de large) ;
  2. `car.last_checkpoint = (self.col, self.row)` : la case de retour après une chute ;
  3. `car.last_checkpoint_angle = car.angle` : l'orientation au moment du passage.
- **`FinishLineBlock` (64-79)** : ajoute `checkpoint_count`. Son `on_car_enter` : si `len(car.checkpoints_passed) == checkpoint_count` :
  - `car.laps += 1` ;
  - `car.checkpoints_passed.clear()` : on **vide** l'ensemble, pour imposer de refaire les checkpoints au tour suivant ;
  - l'arrivée devient le point de retour.

**Point à connaître** : l'**ordre** des checkpoints n'est **pas** vérifié. Passer par 3, puis 1, puis 2 valide aussi le tour (testé). On vérifie seulement que les 3 ont été passés. L'exercice 8.14 montre comment imposer l'ordre.

### 3.8 `model/circuit.py` (124 lignes) : la grille et les plans

- **Ligne 9** : `Tile = RoadTile | GrassTile | ...` ne crée **pas** de classe. C'est juste un nom qui veut dire « une case est l'un de ces types », utilisé dans les indications de type (`-> Tile | None`).
- **`Circuit.__init__(grid, laps_required=DEFAULT_LAPS)` (15-19)** : range `grid`, `laps_required` (3), `rows = 12` et `cols = 16`.
- **`get_tile(col, row)` (21-25)** : renvoie `self.grid[row][col]`, ou `None` si c'est en dehors de la grille. **Attention à l'ordre : la méthode prend `(col, row)`, mais la liste s'indexe `[row][col]`.**
- **`get_tile_at_pixel(px, py)` (27-31)** : convertit des pixels en case avec `//`, puis appelle `get_tile`. Par exemple, `(150, 100)` donne la case colonne 2, ligne 1. `(-50, 100)` donne `None` (hors carte).
- **`get_start_block(player_id)` (33-39)** : parcourt toute la grille pour trouver le `StartBlock` du joueur.
- **`get_checkpoint_indexes()` (41-48)** : la liste triée des numéros de checkpoints, `[1, 2, 3]`. Utilisée par le HUD pour afficher « CP 2/3 ».
- **`CIRCUIT_1` et `CIRCUIT_1_BLOCKS` (53-84)**, **`CIRCUIT_2` et `CIRCUIT_2_BLOCKS` (90-118)** : les plans.
- **`CIRCUITS` (121-124)** : une liste de dictionnaires `{"name": ..., "terrain": ..., "blocks": ...}`.

**Le circuit « Classique », relevé par le code** (en `(col, row)`) :
- départs : J1 en `(4, 1)`, J2 en `(4, 2)`, orientés vers la droite (`angle = 0`) ;
- arrivée `L` : `(3, 1)` et `(3, 2)`, juste à gauche des départs ;
- boost `B` : `(9, 1)` et `(9, 2)`, sur la ligne droite du haut ;
- C1 (`a`) : `(13, 3)` et `(14, 3)`, à droite, sur la glace ;
- C2 (`b`) : `(8, 7)` et `(9, 7)`, au milieu en bas ;
- C3 (`c`) : `(1, 6)` et `(2, 6)`, à gauche.

Le tour se fait dans le sens des aiguilles d'une montre : vers la droite en haut, on descend à droite par la glace, on traverse en bas par la terre, puis on remonte à gauche jusqu'à l'arrivée.

**« Le Gouffre »** : départs `(5, 1)` et `(5, 2)`, arrivée en colonne 4, C1 en `(8, 1)` / `(8, 2)`, C2 en `(13, 3)` / `(14, 3)`, C3 en `(1, 3)` / `(2, 3)`, boost en `(7, 9)`. Au milieu, deux chemins : un pont de glace au-dessus du vide (court mais risqué), ou la terre en bas avec le boost (long mais sûr).

### 3.9 `model/car_models.py` (36 lignes) : les 5 voitures

- **`CAR_MODELS` (lignes 7-18)** : une liste de dictionnaires. Chaque voiture a un nom, une **accélération**, une image, une couleur (`None` = image d'origine) et une taille.

| Voiture | Accélération | Image | Couleur | Taille |
|---|---|---|---|---|
| Renault Clio | 0.050 | `car_1.png` (rouge) | d'origine | 30 × 50 |
| BMW M3 | 0.045 | `car_2.png` (bleue) | d'origine | 30 × 50 |
| Ferrari F40 | 0.070 | `car_1.png` | jaune | 26 × 46 |
| Mercedes G-Class | 0.032 | `car_1.png` | verte | 36 × 56 |
| Porsche 911 | 0.055 | `car_1.png` | rose | 30 × 48 |

- **`make_car_sprite(car_model)` (lignes 21-36)** : charge l'image ; si une couleur est donnée, passe l'image en niveaux de gris (`grayscale`), l'éclaircit (ajout de 90, `BLEND_RGB_ADD`), puis la multiplie par la couleur (`BLEND_RGBA_MULT`) ; enfin la redimensionne à la taille du modèle.

Seuls l'**accélération** et le **design** changent d'une voiture à l'autre. La maniabilité et l'aérodynamisme de l'énoncé ne sont pas faits : voir les exercices 8.12 et 8.13.

### 3.10 `model/car.py` (147 lignes) : la voiture

La physique est expliquée en détail dans la partie 5. Les attributs (`__init__`, lignes 24-50) :

| Ligne | Attribut | Valeur au départ | Signification |
|---|---|---|---|
| 34 | `car_model` | dictionnaire de `CAR_MODELS` | la voiture choisie au menu (Clio par défaut, lignes 32-33) |
| 35 | `acceleration` | 0.050 pour la Clio | puissance du moteur (fixe, ce n'est **pas** une commande) |
| 36 | `player_id` | 1 ou 2 | numéro du joueur |
| 37 | `color` | rouge ou bleu | couleur du joueur (bordure du HUD, du panneau de victoire) |
| 38-39 | `x`, `y` | centre de la case de départ | position en pixels |
| 40 | `speed` | 0.0 | vitesse en pixels par image (négative en marche arrière) |
| 41 | `angle` | 0.0 | **orientation** de la voiture en degrés (0 = vers la droite) |
| 42 | `velocity_angle` | 0.0 | **direction réelle du déplacement** (différente de `angle` quand on dérape) |
| 43 | `is_drifting` | False | la voiture dérape-t-elle ? |
| 44 | `current_tile` | None | case où se trouve la voiture |
| 45 | `laps` | 0 | tours terminés |
| 46 | `checkpoints_passed` | `set()` | checkpoints passés pendant ce tour |
| 47 | `start_pos` | `(col, row)` | case de départ |
| 48 | `last_checkpoint` | None | case du dernier checkpoint (ou de l'arrivée) |
| 49 | `last_checkpoint_angle` | 0.0 | orientation au moment de ce checkpoint |
| 50 | `sprite` | image de `build_sprite()` | |

Les méthodes :
- `accelerate()` (52-55) : `speed += acceleration × traction`, avec la traction de la case actuelle ;
- `respawn()` (57-65) : replace la voiture au centre de `last_checkpoint` (ou de `start_pos` s'il n'y en a pas), vitesse 0, orientation `last_checkpoint_angle` ;
- `update_position()` (67-113) : dérapage, frottements, déplacement (partie 5) ;
- `build_sprite()` (115-117) : `make_car_sprite(self.car_model)` ;
- `get_rotated_sprite()` (119-124) : tourne l'image de `angle - 90` degrés (l'image de base pointe vers le haut, donc vers 90°), et renvoie l'image et son rectangle centré sur `(x, y)` ;
- `brake_or_reverse()` (126-133) : si on avance, `speed -= 0.12 × traction` sans descendre sous 0 ; sinon marche arrière, `speed -= 0.04 × traction` sans dépasser −2.5 ;
- `turn_left()` (135-140) : `angle += 3` si on avance, `angle -= 3` si on recule, **rien à l'arrêt** ;
- `turn_right()` (142-147) : l'inverse.

**Contrairement à une commande stockée**, `accelerate`, `brake_or_reverse`, `turn_left` et `turn_right` **modifient directement** `speed` ou `angle`. Le déplacement réel, lui, se fait dans `update_position`.

### 3.11 `view/game_view.py` (271 lignes) : l'affichage

**En haut du fichier (lignes 16-44)** :
- `TILE_IMAGES` (16-22) : nom de la classe de case → fichier image ;
- `PREVIEW_TERRAIN`, `PREVIEW_BLOCKS`, `PREVIEW_TILE = 10` (25-29) : pour le petit aperçu du circuit dans le menu ;
- `MENU_BUTTONS` (33-44) : les **rectangles cliquables** du menu. Ils servent à la vue (pour dessiner les boutons) **et** au contrôleur (via `get_menu_button_at`, pour les clics) : les deux sont donc toujours alignés.

**`GameView.__init__` (50-57)** : garde l'écran, crée 4 polices (dont `countdown_font`, taille 130), et deux dictionnaires vides `images` et `preview_images` qui serviront de **cache** d'images.

**`draw(model)` (59-66)** : remplit l'écran de la couleur de fond, appelle `_draw_menu` ou `_draw_racing` selon `model.state`, puis `pygame.display.flip()` affiche tout d'un coup.

**Le menu** :
- `_draw_menu` (68-92) : fond coupé en deux (rouge à gauche, bleu à droite), titre, aperçu du circuit, nom du circuit avec ses flèches, panneaux des 2 joueurs, boutons « LANCER » et « QUITTER » ;
- `_draw_player_panel` (94-123) : titre « JOUEUR N », champ du nom (avec un `|` pendant la saisie), flèches et nom de la voiture, image de la voiture agrandie à 45 × 70 ;
- `_draw_button` (125-131), `get_menu_button_at` (133-138) : `rect.collidepoint(pos)` teste si le clic est dans le rectangle ;
- `_draw_circuit_preview` (140-157) et `_get_preview_image` (159-165) : le circuit dessiné en cases de 10 pixels.

**`_draw_racing(model)` (167-189)**, dans cet ordre (ce qui est dessiné en dernier passe par-dessus) :
1. toutes les cases : position `(col × 64, row × 64)`, image choisie par `TILE_IMAGES[type(tile).__name__]`, puis l'image du bloc s'il y en a un (`_draw_block`) ;
2. les voitures (`car.get_rotated_sprite()` puis `blit`) ;
3. le HUD (`_draw_hud`) ;
4. le compte à rebours, si `model.get_countdown_text()` n'est pas `None` ;
5. le panneau du vainqueur (`_draw_winner`).

**`_get_image(filename)` (193-201)** : charge une image de `assets/` **une seule fois**, la met à la taille d'une case et la range dans `self.images`. Aux appels suivants, on la reprend dans le dictionnaire. On évite ainsi de relire 192 fichiers 60 fois par seconde.

**`_draw_hud(model)` (207-234)** : pour chaque voiture, un panneau en haut (à gauche pour J1, à droite pour J2) avec `"Nom  |  Tour 1/3  |  CP 0/3"`, et un badge jaune `"DRIFT"` si `car.is_drifting`. Le tour affiché est `min(car.laps + 1, laps_req)`.

**`_draw_winner(model)` (236-259)** : un voile noir transparent (`SRCALPHA`, alpha 130), un panneau bordé de la couleur du gagnant, `"Victoire de ... !"` et `"Entrée : Rejouer | Échap : Menu"`.

**`_draw_countdown(text)` (263-271)** : le texte en très gros au centre, vert pour `"GO !"`, jaune sinon, avec une ombre noire décalée de 5 pixels.

**Point faible à connaître** : dans `_draw_player_panel` (ligne 120), `make_car_sprite` **recharge l'image depuis le disque à chaque image** du menu (2 fois, 60 fois par seconde). Ça marche, mais on aurait pu la garder en cache comme `_get_image`.

---

## 4. Une image du jeu suivie pas à pas, avec de vrais nombres

**Situation** : circuit « Classique », le joueur 1 a la Renault Clio, il maintient Z juste après le « GO ! ».

**Au départ** (`load_circuit` → `spawn_cars` → `Car(4, 1, ...)`) :
- `x = 4 × 64 + 32 = 288`, `y = 1 × 64 + 32 = 96` ;
- `speed = 0`, `angle = 0` (vers la droite), `current_tile` = la route de départ `(4, 1)`.

**Une image** :

1. **`GameController.run`** appelle `handle_events()`. Aucun événement (Z est maintenue, mais pas « nouvellement enfoncée »).
2. **`GameController.update`** : état `RACING`, pas de vainqueur, `is_countdown()` est faux. Pour le joueur 1 :
   - `get_inputs(1)` renvoie `{"accelerate": True, "brake": False, "left": False, "right": False}` ;
   - `apply_input` appelle `car.accelerate()` : traction de la route = 1.0, donc `speed = 0 + 0.05 × 1.0 = 0.05`.
3. **`GameModel.update`** : `countdown_timer` est déjà à 0. Pour chaque voiture :
   - `car.update_position()` :
     - la case actuelle est une route : seuil 32, réalignement 0.06, frottement 0.030 ;
     - `angle_diff = 0` (la voiture va droit) ; `speed < 0.5`, donc pas de dérapage et `velocity_angle = angle = 0` ;
     - frottements : `drag = 0.0018 × 0.05² + 0.004 × 0.05 = 0.0002045`, donc `speed = 0.0498` ;
     - déplacement : `x = 288 + 0.0498 × cos(0) = 288.0498`, `y = 96 − 0.0498 × sin(0) = 96`.
   - `self.check_tile(car)` : `get_tile_at_pixel(288.05, 96)` → `288 // 64 = 4`, `96 // 64 = 1` → la case `(4, 1)`. C'est **la même** que `current_tile` → rien.
   - pas de vainqueur.
4. **`GameController.render`** → `view.draw(model)` → `_draw_racing` : cases, voitures, HUD, « GO ! » → `flip()`.
5. **`clock.tick(60)`** attend la fin du 60e de seconde.

**Les 5 premières images**, mesurées avec le vrai code :

| Image | `x` | `speed` (px/image) |
|---|---|---|
| 1 | 288.0498 | 0.04980 |
| 2 | 288.1492 | 0.09938 |
| 3 | 288.2979 | 0.14874 |
| 4 | 288.4958 | 0.19787 |
| 5 | 288.7426 | 0.24677 |

**Le compte à rebours**, mesuré (image n = n-ième appel de `update` après le lancement) :
- `load_circuit` met `countdown_timer = 240` ;
- `"3"` est affiché pendant les images 1 à 59, `"2"` à partir de l'image 60, `"1"` à partir de 120, `"GO !"` à partir de 180, puis plus rien à partir de 240 ;
- à l'image 180, le timer vaut 60 : `is_countdown()` devient faux et `update_position` tourne pour la première fois ;
- **les touches sont prises en compte à partir de l'image 181**, car le contrôleur teste `is_countdown()` **avant** d'appeler `model.update()`. En pratique : dès que « GO ! » s'affiche.

---

## 5. La physique de la voiture expliquée simplement

Tout le mouvement se passe dans `update_position` (`car.py`, lignes 67-113), une fois par image. La voiture a **deux angles** :
- `angle` : **où regarde** la voiture (modifié par `turn_left` / `turn_right`) ;
- `velocity_angle` : **où elle va vraiment**.

Quand on tourne, `angle` change tout de suite, mais `velocity_angle` le rejoint **petit à petit**. L'écart entre les deux, c'est le **dérapage** de la figure 2 de l'énoncé.

**Les 6 étapes de `update_position` :**

| Étape | Lignes | Ce qui se passe | En mots simples |
|---|---|---|---|
| 0 | 69-72 | On lit `drift_threshold`, `drift_align` et `drift_friction` sur `current_tile` (ou les valeurs `DEFAULT_...` s'il n'y a pas de case). | La physique dépend du terrain sous la voiture. |
| 1 | 75-76 | `angle_diff = (angle − velocity_angle + 180) % 360 − 180`, puis `drift_metric = |angle_diff| × |speed|` | L'écart entre « où je regarde » et « où je vais », ramené entre −180° et +180°. La mesure du dérapage grandit avec l'écart **et** avec la vitesse. |
| 2 | 79-87 | Sous 0,5 px/image : jamais de dérapage, et `velocity_angle = angle`. Sinon, on **commence** à déraper si `drift_metric > drift_threshold`, et on **arrête** si l'écart est < 5° et que `drift_metric < 0,7 × seuil`. | Le dérapage se déclenche et s'arrête **tout seul**, comme dans Trackmania. Le 0,7 évite de clignoter entre dérape / dérape pas. |
| 3 | 90-91 | `velocity_angle += angle_diff × align_rate`, avec `align_rate = 0.25` sans dérapage, ou `drift_align` (0.06 sur la route, 0.018 sur la glace) en dérapage | Sans dérapage, la direction rattrape 25 % de l'écart par image : la voiture « colle ». En dérapage, beaucoup moins : elle glisse. |
| 4 | 94-104 | `drag = 0.0018 × speed² + 0.004 × speed`, plus `drift_friction × speed × |angle_diff| / 45` en dérapage ; on retire `drag` à la vitesse sans changer son signe (deux cas : avant et arrière) | Frottement de l'air (au carré, il compte surtout à grande vitesse), frottement de roulement, et frottement du dérapage, d'autant plus fort que la voiture est en travers. |
| 5 | 107-113 | Sous 0,003 : `speed = 0`. Puis `x += speed × cos(velocity_angle)`, `y −= speed × sin(velocity_angle)` | La voiture avance dans la direction **où elle va**, pas forcément là où elle regarde. |

**Accélérer, freiner, tourner** se fait **avant**, dans le contrôleur (`apply_input`) :
- `accelerate` : `speed += acceleration × traction`. La traction réduit l'effet : 100 % sur la route, 65 % sur l'herbe, 60 % sur la terre, 35 % sur la glace ;
- `brake_or_reverse` : freine de `0.12 × traction` par image, puis recule de `0.04 × traction` par image, jusqu'à −2,5 ;
- `turn_left` / `turn_right` : ±3° par image, **quelle que soit la vitesse**, mais rien à l'arrêt. Un tour complet sur soi-même prend 360 / 3 = **120 images (2 s)**. En marche arrière, le sens est inversé, comme une vraie voiture.

**Pourquoi il y a une vitesse maximale** : le moteur ajoute toujours la même chose (0,05 pour la Clio sur la route), mais les frottements grandissent avec la vitesse. Quand ils enlèvent autant que le moteur ajoute, la vitesse ne monte plus.

**Vitesses maximales**, mesurées avec le vrai code (en px/image, puis le nombre d'images pour atteindre 90 % de cette vitesse) :

| Voiture | Accél. | Route | Herbe | Terre | Glace |
|---|---|---|---|---|---|
| Ferrari F40 | 0.070 | 5.15 (122 im.) | 3.99 (148) | 3.80 (154) | 2.72 (194) |
| Porsche 911 | 0.055 | 4.47 (136) | 3.45 (165) | 3.28 (171) | 2.32 (215) |
| Renault Clio | 0.050 | **4.23** (142) | 3.25 (172) | 3.09 (178) | 2.18 (223) |
| BMW M3 | 0.045 | 3.97 (149) | 3.04 (180) | 2.89 (186) | 2.03 (233) |
| Mercedes G-Class | 0.032 | 3.22 (173) | 2.44 (208) | 2.32 (215) | 1.61 (266) |

Calcul pour la Clio sur la route : à l'équilibre, `0,0018 × s² + 0,004 × s = 0,05`, ce qui donne `s ≈ 4,28` avant frottements, et `4,28 − 0,05 ≈ 4,23` après.

**Autres mesures (Clio, route)** :
- freiner depuis la vitesse max : arrêt en **31 images** (0,5 s), sur 59 pixels ;
- lâcher tout depuis la vitesse max : la voiture roule encore **1543 images** (26 s) et 586 pixels avant de s'arrêter, car le frottement de roulement est très faible ;
- marche arrière maximale : 2,48 px/image (le plafond 2,5 moins les frottements).

**Quand dérape-t-on en virage ?** Si on tourne en continu sans déraper, l'écart se stabilise à 12° (la voiture tourne de 3° par image, et la direction en rattrape 25 % : 0,25 × 12 = 3). Le dérapage commence donc si `12 × speed > seuil` :

| Terrain | Seuil | Vitesse minimale pour déraper en virage |
|---|---|---|
| Route | 32 | 2,67 px/image |
| Herbe | 18 | 1,5 |
| Terre | 11 | 0,92 |
| Glace | 3 | 0,25, mais jamais sous 0,5 : en pratique dès qu'on roule |

Mesuré : la Clio lancée à fond sur la route et qui tourne en continu **dérape dès la 4e image**. Le frottement du dérapage la ralentit ensuite fortement (1,2 px/image après 4 s), alors que sur la glace l'écart monte à 160° : elle glisse presque en travers.

**Le boost** : `BoostBlock.on_car_enter` ajoute **+3,0 d'un coup**, à l'entrée sur la case. Les frottements, qui croissent avec le carré de la vitesse, le font ensuite redescendre vers la vitesse maximale.

**Après une chute**, `respawn` remet la voiture au centre de la case du dernier checkpoint, à l'arrêt, avec `angle = last_checkpoint_angle`. Cet angle est celui de la voiture **au moment exact** du passage, sans arrondi : si elle dérapait en travers à ce moment-là, elle repart en travers.

---

## 6. Où est stockée chaque information ?

Format : **classe.attribut** — fichier : ligne de création — qui le modifie.

### La voiture (`model/car.py`)

| Information | Où | Modifié par |
|---|---|---|
| Position | `Car.x`, `Car.y` — `car.py:38-39` | `update_position` (lignes 112-113), `respawn` (60-61) |
| Vitesse | `Car.speed` — `car.py:40` | `accelerate`, `brake_or_reverse`, `update_position` (frottements), `BoostBlock.on_car_enter`, `respawn` |
| Orientation | `Car.angle` — `car.py:41` | `turn_left`, `turn_right`, `respawn` |
| Direction réelle du déplacement | `Car.velocity_angle` — `car.py:42` | `update_position` (lignes 81 et 91), `respawn` |
| Dérapage | `Car.is_drifting` — `car.py:43` | `update_position` (lignes 80-87), `respawn` |
| Puissance du moteur | `Car.acceleration` — `car.py:35` | fixée à la création, d'après `car_model["acceleration"]` |
| Modèle de voiture | `Car.car_model` — `car.py:34` | fixé à la création, d'après `GameModel.get_car_model` |
| Case sous la voiture | `Car.current_tile` — `car.py:44` | `spawn_cars` (game_model.py:110), `check_tile` (155 et 159) |
| Tours terminés | `Car.laps` — `car.py:45` | `FinishLineBlock.on_car_enter` |
| Checkpoints du tour | `Car.checkpoints_passed` — `car.py:46` | `CheckpointBlock.on_car_enter` (ajout), `FinishLineBlock` (vidé) |
| Case de départ | `Car.start_pos` — `car.py:47` | jamais |
| Dernier checkpoint | `Car.last_checkpoint`, `last_checkpoint_angle` — `car.py:48-49` | `CheckpointBlock` et `FinishLineBlock` |
| Couleur du joueur | `Car.color` — `car.py:37` | fixée à la création (`spawn_cars`, ligne 102) |
| Image | `Car.sprite` — `car.py:50` | créée une fois par `build_sprite` |
| Vitesse en km/h | **n'existe pas** : le jeu n'affiche pas de compteur de vitesse | — |

### Le circuit, les cases et les blocs

| Information | Où |
|---|---|
| Position d'une case | `tile.col`, `tile.row` — dans le `__init__` de chaque classe de case (`grass_tile.py:14-15`) |
| Position d'une case en pixels | pas stockée : `col × TILE_SIZE`, calculée dans `_draw_racing` (`game_view.py:174`) |
| Toutes les cases | `Circuit.grid` — `circuit.py:16`, accès `grid[row][col]` |
| Propriétés d'un terrain | `tile.traction`, `drift_threshold`, `drift_friction`, `drift_align` — par exemple `grass_tile.py:18-21`, valeurs dans `constants.py:33-51` |
| Bloc posé sur une case | `tile.block` — par exemple `grass_tile.py:16`, rempli par `place_blocks` |
| Position d'un bloc | `block.col`, `block.row` — `block.py:14-15` |
| Joueur d'un départ | `StartBlock.player_id` — `block.py:29` |
| Numéro d'un checkpoint | `CheckpointBlock.index` — `block.py:55` |
| Nombre de checkpoints à passer | `FinishLineBlock.checkpoint_count` — `block.py:71` |
| Force du boost | `BOOST_SPEED = 3.0` — `constants.py:54` |
| Nombre de tours | `Circuit.laps_required` — `circuit.py:17`, valeur `DEFAULT_LAPS` (`constants.py:55`) |
| Plans en texte | `CIRCUIT_1`, `CIRCUIT_1_BLOCKS`, `CIRCUIT_2`, `CIRCUIT_2_BLOCKS` — `circuit.py:53`, `71`, `90`, `105` |
| Liste des circuits | `CIRCUITS` — `circuit.py:121` |
| Liste des voitures du menu | `CAR_MODELS` — `car_models.py:7` |

### Le jeu (`model/game_model.py`)

| Information | Où |
|---|---|
| Écran actuel | `GameModel.state` — ligne 21 |
| Circuit chargé | `GameModel.circuit` — ligne 22 |
| Voitures | `GameModel.cars` — ligne 23 |
| Vainqueur | `GameModel.winner` — ligne 24 (une `Car`, ou `None`) |
| Circuit choisi au menu | `GameModel.circuit_index` — ligne 25 |
| Noms des joueurs | `player1_name`, `player2_name` — lignes 26-27 |
| Saisie du nom en cours | `GameModel.input` — ligne 28 |
| Voitures choisies | `GameModel.car_choices` — ligne 29 |
| Compte à rebours | `GameModel.countdown_timer` — ligne 30 |
| Chronomètre | **n'existe pas** (voir l'exercice 8.9) |

### Le contrôle et l'affichage

| Information | Où |
|---|---|
| Touches des joueurs | `MAPPING_P1`, `MAPPING_P2` — `input_handler.py:5` et `14` |
| Fenêtre | `GameController.screen` — `game_controller.py:16` |
| Le jeu tourne-t-il ? | `GameController.running` — ligne 21 |
| Boutons du menu | `MENU_BUTTONS` — `game_view.py:33` |
| Images déjà chargées | `GameView.images`, `preview_images` — `game_view.py:55-56` |
| Polices | attributs de `GameView` — `game_view.py:52-57` |

---

## 7. Quand chaque méthode est-elle appelée ?

### Ordre d'appel complet, du lancement à la course

```
python main.py
└── main()
    ├── pygame.init()
    ├── GameController()                          ← une seule fois
    │   ├── pygame.display.set_mode(...)
    │   ├── GameModel()        → state = MENU
    │   ├── GameView(screen)   → polices, caches d'images vides
    │   └── InputHandler()
    └── controller.run()                          ← boucle, 60 fois par seconde :
        ├── handle_events()
        │   ├── QUIT              → quit()
        │   ├── KEYDOWN           → handle_keydown(event)
        │   │                        → handle_name_typing / handle_menu_key / handle_racing_key
        │   │                        → (Entrée au menu) start_race() → load_circuit()
        │   └── MOUSEBUTTONDOWN   → handle_menu_click(pos)   (seulement au menu)
        │                            → view.get_menu_button_at(pos)
        │                            → change_circuit / change_car / start_race / quit
        ├── update()                              ← ne fait rien hors course ou après la victoire
        │   ├── si pas pendant 3-2-1 : pour chaque voiture :
        │   │       get_inputs(player_id) → apply_input(voiture, touches)
        │   │       → accelerate / brake_or_reverse / turn_left / turn_right
        │   └── model.update()
        │       ├── countdown_timer -= 1  (et on s'arrête là pendant 3-2-1)
        │       └── pour chaque voiture :
        │           ├── car.update_position()
        │           └── check_tile(car)
        │               ├── circuit.get_tile_at_pixel(x, y) → get_tile(col, row)
        │               ├── si vide ou hors carte : car.respawn()
        │               └── si nouvelle case avec un bloc : tile.block.on_car_enter(car)
        ├── render() → view.draw(model)
        │   ├── _draw_menu → _draw_circuit_preview, _draw_player_panel → make_car_sprite
        │   ├── ou _draw_racing → _get_image, _draw_block, car.get_rotated_sprite(),
        │   │                     _draw_hud, get_countdown_text → _draw_countdown, _draw_winner
        │   └── pygame.display.flip()
        └── clock.tick(60)
```

`load_circuit()` déclenche à son tour : `place_blocks()` → les constructeurs des blocs ; `Circuit(...)` ; `spawn_cars()` → `get_start_block()`, `get_car_model()`, `Car(...)` → `build_sprite()` → `make_car_sprite()`.

### Méthode par méthode

| Méthode | Appelée par | Quand | Combien de fois |
|---|---|---|---|
| `GameController.__init__` | `main` | au lancement | 1 fois |
| `GameModel.__init__`, `GameView.__init__`, `InputHandler.__init__` | `GameController.__init__` | au lancement | 1 fois |
| `run` | `main` | au lancement | 1 fois (elle contient la boucle) |
| `handle_events`, `update`, `render` | `run` | à chaque image | 60 fois par seconde |
| `handle_keydown` | `handle_events` | quand une touche **vient d'être** enfoncée | 1 fois par appui |
| `handle_menu_click` | `handle_events` | clic de souris, **au menu seulement** | 1 fois par clic |
| `get_inputs`, `apply_input` | `GameController.update` | à chaque image de course, **après 3-2-1**, pour chaque voiture | 2 × 60 par seconde |
| `accelerate`, `brake_or_reverse`, `turn_left`, `turn_right` | `apply_input` | à chaque image où la touche est **maintenue** | |
| `GameModel.update` | `GameController.update` | à chaque image de course sans vainqueur, **y compris pendant 3-2-1** (pour faire baisser le timer) | |
| `update_position`, `check_tile` | `GameModel.update` | à chaque image, pour chaque voiture, à partir du « GO ! » | |
| `on_car_enter` d'un bloc | `check_tile` | quand une voiture **entre** sur la case du bloc | 1 fois par entrée |
| `respawn` | `check_tile` | quand la voiture est sur du vide ou hors de la carte | 1 fois par chute |
| `start_race` | `handle_menu_key` (Entrée), `handle_menu_click` (bouton) | au lancement d'une course depuis le menu | |
| `load_circuit` | `start_race`, `handle_racing_key` (Entrée après la victoire) | au début de chaque course | 1 fois par course |
| `place_blocks`, `Circuit.__init__`, `spawn_cars` | `load_circuit` | au début de chaque course | |
| `Car.__init__` → `build_sprite` | `spawn_cars` | au début de chaque course (pas après une chute : on garde la même voiture) | 2 fois par course |
| `is_countdown` | `GameController.update`, `GameModel.update` | à chaque image de course | |
| `get_countdown_text` | `_draw_racing` | à chaque image de course | |
| `get_rotated_sprite` | `_draw_racing` | à chaque image, pour chaque voiture | |
| `_get_image` | `_draw_racing`, `_draw_block`, `_get_preview_image` | à chaque image, mais le fichier n'est **chargé qu'au premier appel** | |
| `make_car_sprite` | `build_sprite`, et `_draw_player_panel` | à la création d'une voiture, **et à chaque image du menu** | |
| `change_circuit` | `handle_menu_key` (← →), `handle_menu_click` | menu | |
| `change_car` | `handle_menu_click` | clic sur les flèches de voiture | |
| `quit` | `handle_events`, `handle_menu_key`, `handle_menu_click` | croix, Échap au menu, bouton QUITTER | |

---

## 8. Exercices de code en direct, pas à pas

**Comment t'entraîner** : lis seulement « Ce qu'on te demande » et essaie **seul**, chronomètre en main. Puis compare avec la solution. Après chaque exercice, tape `git restore .` pour revenir au code d'origine. Pour un nouveau fichier créé, supprime-le aussi.

**La démarche à suivre pour TOUTE modification :**
1. **Quelle donnée ?** Faut-il un nouvel attribut, ou changer une valeur existante ?
2. **Dans quelle classe ?** Données et règles dans le **modèle**, dessin dans la **vue**, touches dans le **contrôleur**.
3. **Où l'initialiser ?** En général dans un `__init__`, ou dans `load_circuit` si ça doit repartir à zéro à chaque course.
4. **Où la modifier ?** En général dans `GameModel.update`, `check_tile`, un `on_car_enter`, ou une méthode du contrôleur pour une touche.
5. **Où l'afficher ?** Dans `_draw_hud`, `_draw_winner`…
6. **Tester** : `python main.py`.

Les exercices 8.1 à 8.14 ont tous été appliqués et testés sur une copie du dépôt final.

---

### 8.1 Changer le nombre de tours (1 min)

**Ce qu'on te demande** : la course se joue en 5 tours au lieu de 3.

**Solution** : `constants.py`, ligne 55 :

```python
DEFAULT_LAPS = 5   # nombre de tours pour gagner
```

**Pourquoi ça suffit** : `Circuit.__init__` utilise `DEFAULT_LAPS` comme valeur par défaut de `laps_required`. `GameModel.update` compare `car.laps >= self.circuit.laps_required`, et le HUD affiche `laps_required`.

**Variante, 5 tours pour « Le Gouffre » seulement** :
1. `circuit.py`, ligne 123, ajouter une clé au dictionnaire :
   ```python
   {"name": "Le Gouffre", "terrain": CIRCUIT_2, "blocks": CIRCUIT_2_BLOCKS, "laps": 5},
   ```
2. `game_model.py`, ligne 4, ajouter `DEFAULT_LAPS` à l'import ;
3. ligne 52, remplacer par :
   ```python
   self.circuit = Circuit(grid=grid, laps_required=data.get("laps", DEFAULT_LAPS))
   ```
   `data.get("laps", DEFAULT_LAPS)` prend la valeur de la clé si elle existe, sinon 3.

---

### 8.2 Changer les propriétés d'un terrain existant (1 min)

**Ce qu'on te demande** : rendre la glace encore plus glissante, ou l'herbe plus lente.

**Solution** : dans `constants.py`, lignes 48-51, par exemple `ICE_TRACTION = 0.2` (moteur moins efficace) ou `ICE_DRIFT_THRESHOLD = 1.0` (dérape encore plus facilement). Pour l'herbe : ligne 38, `GRASS_TRACTION = 0.3`.

**Pourquoi c'est là et pas dans `ice_tile.py`** : les classes de cases lisent ces constantes dans leur `__init__`. `Car.accelerate` et `Car.update_position` lisent ensuite `current_tile.traction`, `drift_threshold`…

---

### 8.3 Instancier un terrain avec d'autres propriétés, sans nouvelle classe (3 min)

**Ce qu'on te demande** : « Comment créer un terrain avec des propriétés différentes des terrains actuels ? »

**Idée** : `traction`, `drift_threshold`… sont des **attributs d'instance**. On peut créer une case normale, changer ses attributs, puis la mettre dans la grille.

**Solution** : dans `GameModel.load_circuit` (`game_model.py`), juste **avant** la ligne 50 `self.place_blocks(grid, data["blocks"])` :

```python
        # Une case d'herbe tres collante a la place de la route en colonne 7, ligne 1
        if self.circuit_index == 0:
            herbe_collante = GrassTile(7, 1)
            herbe_collante.traction = 0.2
            herbe_collante.drift_threshold = 5.0
            grid[1][7] = herbe_collante  # grid[ligne][colonne]
```

`GrassTile` est déjà importée en haut du fichier (ligne 10). Testé : la case `(7, 1)` du Classique devient une herbe de traction 0.2, sa voisine `(6, 1)` reste une route de traction 1.0.

**Attention aux deux pièges** :
- les numéros passés à `GrassTile(7, 1)` doivent être **les mêmes** que la place dans la grille ;
- la grille s'indexe `[ligne][colonne]`, donc `grid[1][7]`.

**Encore plus simple** : `grid[1][7].traction = 0.2` change une seule route sans changer son image.

**À dire à l'oral** : « Comme les propriétés sont des attributs d'instance, deux cases d'herbe peuvent avoir des valeurs différentes. La voiture lit simplement `current_tile.traction` et ne regarde pas le type de la case. »

---

### 8.4 Créer un nouveau type de terrain : la boue (5 min)

**Ce qu'on te demande** : ajouter un terrain « boue », très lent, qu'on peut placer dans un circuit.

**Étape 1** : `constants.py`, après la ligne 51 :

```python
MUD_TRACTION = 0.30
MUD_DRIFT_THRESHOLD = 20.0
MUD_DRIFT_FRICTION = 0.040
MUD_DRIFT_ALIGN = 0.05
```

**Étape 2** : créer `model/mud_tile.py` en **copiant** `model/grass_tile.py`, puis remplacer `GRASS` par `MUD` et `GrassTile` par `MudTile` :

```python
from constants import (
    MUD_DRIFT_ALIGN,
    MUD_DRIFT_FRICTION,
    MUD_DRIFT_THRESHOLD,
    MUD_TRACTION,
)


class MudTile:
    """Case de boue."""

    def __init__(self, col: int, row: int):
        self.col = col
        self.row = row
        self.block = None  # bloc posé sur la case, ou None
        # Boue : tres faible traction, gros frottements en derapage
        self.traction = MUD_TRACTION
        self.drift_threshold = MUD_DRIFT_THRESHOLD
        self.drift_friction = MUD_DRIFT_FRICTION
        self.drift_align = MUD_DRIFT_ALIGN
```

**Étape 3** : `model/game_model.py`, ajouter l'import en haut (`from model.mud_tile import MudTile`), puis dans `load_circuit`, après les lignes 47-48 (`V`) :

```python
                elif letter == "M":
                    grid_row.append(MudTile(col, row))
```

**Étape 4** : `model/circuit.py`, ajouter le même import, puis ligne 9 :

```python
Tile = RoadTile | GrassTile | DirtTile | VoidTile | IceTile | MudTile
```

**Étape 5** : `view/game_view.py`, donner une image (sinon `KeyError` dans `_draw_racing`). Il n'y a pas d'image de boue, on reprend celle de la terre :
- dans `TILE_IMAGES` (ligne 21) : `"MudTile": "dirt.png",`
- dans `PREVIEW_TERRAIN` (ligne 26) : `"M": "dirt.png",`

**Étape 6** : placer des `M` dans un plan, par exemple `CIRCUIT_1`, ligne 56 :

```python
    "GRRRRRRMMRRRRRRG",
```

**Pourquoi rien d'autre n'est à changer** : `Car` lit `current_tile.traction` et les 3 autres attributs ; la nouvelle classe a ces mêmes attributs. Testé : la case `(7, 2)` est bien une `MudTile` de traction 0.3, et la ligne fait toujours 16 cases.

---

### 8.5 Limiter la vitesse maximale (3 min)

**Ce qu'on te demande** : la voiture ne doit jamais dépasser une vitesse donnée, même avec un boost.

**Étape 1** : `constants.py`, après la ligne 21 :

```python
CAR_MAX_SPEED = 3.0
```

**Étape 2** : `model/car.py`, ajouter `CAR_MAX_SPEED` dans l'import en haut (lignes 4-18).

**Étape 3** : dans `update_position`, juste après les lignes 107-108 (arrêt complet), avant le déplacement :

```python
        # Vitesse plafonnee
        self.speed = min(self.speed, CAR_MAX_SPEED)
```

**Explication** : `min(3.0, speed)` empêche de dépasser 3,0. La marche arrière est déjà plafonnée à −2,5 dans `brake_or_reverse`. Comme le plafond est appliqué juste avant le déplacement, même le +3 du boost est coupé avant que la voiture ne bouge.

---

### 8.6 Compter et afficher les chutes de chaque joueur (5 min)

**Ce qu'on te demande** : afficher dans le HUD combien de fois chaque joueur est tombé dans le vide.

**Étape 1, la donnée** : dans `Car.__init__` (`car.py`), après la ligne 49 :

```python
        self.falls: int = 0  # nombre de chutes dans le vide
```

**Étape 2, compter** : à la fin de `respawn` (après la ligne 65) :

```python
        self.falls += 1
```

**Étape 3, afficher** : dans `view/game_view.py`, `_draw_hud` :
- ligne 216, élargir le panneau : `panel_w, panel_h = 400, 42` ;
- ligne 225, compléter le texte :
  ```python
                f"CP {len(car.checkpoints_passed)}/{total_cp}  |  Chutes {car.falls}"
  ```

**Pourquoi pas de remise à zéro ?** `load_circuit` crée de **nouvelles** voitures à chaque course (`spawn_cars`), donc `falls` repart à 0 tout seul.

**À dire à l'oral** : « La donnée va dans la voiture, l'affichage dans la vue. `respawn` n'est appelée que par `check_tile` quand on tombe, c'est le bon endroit pour compter. »

---

### 8.7 Ajouter un circuit (5 min)

**Ce qu'on te demande** : ajouter un 3e circuit dans le menu.

**Étape 1** : dans `model/circuit.py`, avant `CIRCUITS` (ligne 120), écrire **deux plans de 12 lignes de 16 lettres** :
- terrain : uniquement `R`, `G`, `D`, `I`, `V` ;
- blocs : un départ `1` et un départ `2` (sur de la route), une arrivée `L`, des checkpoints `a`, `b`, `c`.

Le plus rapide : copier `CIRCUIT_1` et `CIRCUIT_1_BLOCKS`, puis changer quelques lettres :

```python
# Le Labyrinthe : comme le Classique, mais sans glace et avec plus de trous
CIRCUIT_3 = [
    "GGGGGGGGGGGGGGGG",
    "GGRRRRRRRRRRRRGG",
    "GRRRRRRRRRRRRRRG",
    "GRRGGGGVVGGGGRRG",
    "GRRGVVGVVGGGGRRG",
    "GRRGVVGGDDDDDRRG",
    "GRRGGGGGDDDDDDGG",
    "GRRGGGGGRRGGGGGG",
    "GRRGGVVGRRGGVVGG",
    "GRRDDDDDDDGGGGGG",
    "GGRDDDDDDDGGVVGG",
    "GGGGGGGGGGGGGGGG",
]

CIRCUIT_3_BLOCKS = [
    "................",
    "...L1...........",
    "...L2...........",
    ".............aa.",
    "................",
    "..........B.....",
    ".cc.............",
    "........bb......",
    "................",
    "................",
    "................",
    "................",
]
```

**Étape 2** : l'ajouter dans `CIRCUITS` (lignes 121-124) :

```python
    {"name": "Le Labyrinthe", "terrain": CIRCUIT_3, "blocks": CIRCUIT_3_BLOCKS},
```

**Pourquoi il apparaît tout seul dans le menu** : `change_circuit` utilise `len(CIRCUITS)` ; `get_circuit_name` et `_draw_circuit_preview` lisent `CIRCUITS[circuit_index]` ; `place_blocks` compte les checkpoints lui-même. Testé : 12 lignes de 16 cases, départs en `(4, 1)` et `(4, 2)`, checkpoints `[1, 2, 3]`.

---

### 8.8 Ajouter une touche pour revenir au dernier checkpoint (3 min)

**Ce qu'on te demande** : la touche R remet le joueur 1 à son dernier checkpoint. C'est une fonctionnalité listée dans l'énoncé (« revenir au dernier point de passage »).

**Solution** : dans `GameController.handle_racing_key` (`game_controller.py`), à la fin, après les lignes 118-119 :

```python
        elif key == pygame.K_r and self.model.winner is None:
            # R : le joueur 1 revient a son dernier checkpoint
            for car in self.model.cars:
                if car.player_id == 1:
                    car.respawn()
                    car.current_tile = self.model.circuit.get_tile_at_pixel(car.x, car.y)
```

**Pourquoi dans `handle_racing_key`** : c'est une action **ponctuelle** (un appui = un retour), donc un événement `KEYDOWN`, comme Échap. Pour une action **continue** (accélérer), on passerait par `InputHandler`.

**Pourquoi mettre à jour `current_tile`** : sinon, à l'image suivante, `check_tile` verrait une « nouvelle » case et déclencherait le bloc du checkpoint une deuxième fois. C'est exactement ce que fait déjà `check_tile` ligne 155.

**Pour le joueur 2**, même chose avec une touche libre, par exemple `pygame.K_RCTRL` et `car.player_id == 2`. R n'est utilisée par aucun joueur, en AZERTY comme en QWERTY.

---

### 8.9 Afficher le temps du vainqueur (4 min)

**Ce qu'on te demande** : le panneau de victoire affiche aussi le temps de course.

**Étape 1, la donnée** : `game_model.py`, dans `__init__` (après la ligne 30) :

```python
        self.race_frames: int = 0  # chrono de la course, en images
```

**Étape 2, remise à zéro** : dans `load_circuit`, après la ligne 54 : `self.race_frames = 0`.

**Étape 3, compter** : dans `update`, juste après la ligne 142 (`return  # pas de physique avant le GO`) :

```python
        self.race_frames += 1
```

**Étape 4, afficher** : `view/game_view.py`, ajouter `FPS` dans l'import (ligne 8 : `GameState, FPS`), puis dans `_draw_winner`, après la ligne 254 :

```python
        temps = model.race_frames / FPS
        time_surf = self.hud_font.render(f"Temps : {temps:.2f} s", True, COLOR_TEXT)
        self.screen.blit(time_surf, time_surf.get_rect(center=(cx, cy + 12)))
```

et descendre le texte du dessous : ligne 259, `center=(cx, cy + 45)`.

`:.2f` affiche 2 chiffres après la virgule.

**Pourquoi le temps ne bouge plus après la victoire** : `GameController.update` s'arrête dès qu'il y a un vainqueur (ligne 123), donc `model.update` n'est plus appelé et `race_frames` ne change plus. Testé.

---

### 8.10 Ajouter une voiture au menu (2 min)

**Ce qu'on te demande** : proposer une 6e voiture.

**Solution** : `car_models.py`, ajouter une ligne à la fin de `CAR_MODELS` (avant le `]` de la ligne 18) :

```python
    {"name": "Fiat Panda", "acceleration": 0.040, "image": "car_2.png",
     "color": (255, 255, 255), "size": (28, 44)},
```

**Pourquoi le menu suit tout seul** : `change_car` utilise `% len(CAR_MODELS)`, et `_draw_player_panel` affiche le nom et l'image du modèle choisi.

---

### 8.11 Changer la durée du compte à rebours (2 min)

**Ce qu'on te demande** : un compte à rebours 5, 4, 3, 2, 1, GO.

**Étape 1** : `constants.py`, ligne 56 : `COUNTDOWN_FRAMES = 6 * FPS`.

**Étape 2** : changer seulement la constante ne suffit **pas** : `get_countdown_text` a les chiffres « 3 », « 2 », « 1 » écrits en dur, donc « 3 » resterait affiché 3 secondes. Dans `game_model.py`, remplacer les lignes 121-128 (les trois premiers cas) par un calcul :

```python
        if self.countdown_timer > FPS:
            return str((self.countdown_timer - 1) // FPS)
```

Le `elif self.countdown_timer > 0: return "GO !"` et le `return None` restent. Testé : la suite affichée est `5, 4, 3, 2, 1, GO !`. Avec `4 * FPS`, cette formule redonne exactement l'ancien comportement.

---

### 8.12 Maniabilité : chaque voiture tourne à sa vitesse (4 min)

**Ce qu'on te demande** : la personnalisation de l'énoncé prévoit une **maniabilité** différente par voiture.

**Étape 1** : `car_models.py`, ajouter une clé `"turn_speed"` à chaque voiture, par exemple `3.0` pour la Clio, `3.5` pour la BMW, `2.5` pour la Ferrari, `2.2` pour la Mercedes, `3.2` pour la Porsche :

```python
    {"name": "Renault Clio", "acceleration": 0.050, "image": "car_1.png",
     "color": None, "size": (30, 50), "turn_speed": 3.0},
```

**Étape 2** : `car.py`, dans `__init__` après la ligne 35 :

```python
        self.turn_speed = car_model.get("turn_speed", CAR_TURN_SPEED)  # maniabilite
```

**Étape 3** : dans `turn_left` et `turn_right` (lignes 135-147), remplacer les 4 `CAR_TURN_SPEED` par `self.turn_speed`.

`car_model.get("turn_speed", CAR_TURN_SPEED)` garde 3.0 si une voiture n'a pas la clé.

---

### 8.13 Aérodynamisme : chaque voiture a son frottement de l'air (4 min)

**Ce qu'on te demande** : la même chose pour l'aérodynamisme (sensibilité aux frottements de l'air).

**Étape 1** : `car_models.py`, ajouter `"air_friction"` aux voitures qui doivent être différentes, par exemple `0.0012` pour la Ferrari (très aérodynamique) et `0.0028` pour la Mercedes (une brique).

**Étape 2** : `car.py`, dans `__init__` après la ligne 35 :

```python
        self.air_friction = car_model.get("air_friction", AIR_FRICTION)  # aerodynamisme
```

**Étape 3** : lignes 95 et 101, remplacer `AIR_FRICTION` par `self.air_friction`.

**Effet** : le frottement de l'air est le terme en vitesse² : il change surtout la **vitesse maximale**, alors que `acceleration` change surtout la vitesse à laquelle on l'atteint.

---

### 8.14 Imposer l'ordre des checkpoints (3 min)

**Ce qu'on te demande** : aujourd'hui, on peut passer les checkpoints dans n'importe quel ordre. Il faut passer 1, puis 2, puis 3.

**Solution** : `model/block.py`, dans `CheckpointBlock.on_car_enter`, au début (après la docstring, ligne 58) :

```python
        # On n'accepte que le checkpoint suivant : 1, puis 2, puis 3
        if self.index != len(car.checkpoints_passed) + 1:
            return
```

**Pourquoi ça marche** : avec `{}` on attend 1, avec `{1}` on attend 2, avec `{1, 2}` on attend 3. Repasser sur le 1 alors qu'on l'a déjà ne fait rien. Testé : passer d'abord par le 2 ne valide rien, et 1-2-3 puis l'arrivée compte bien un tour.

---

### 8.15 Autres petites demandes possibles (à savoir où aller)

| Demande | Où modifier |
|---|---|
| Boost plus fort | `constants.py:54`, `BOOST_SPEED = 5.0` |
| Changer les touches d'un joueur | `input_handler.py`, `MAPPING_P1` ou `MAPPING_P2` |
| Voiture plus grande | `car_models.py`, la clé `"size"` de la voiture |
| Toutes les voitures tournent plus serré | `constants.py:21`, `CAR_TURN_SPEED = 4.0` |
| Freins plus forts | `constants.py:18`, `CAR_BRAKE_DECELERATION` |
| Marche arrière plus rapide | `constants.py:19-20` |
| Image d'un terrain | remplacer le fichier dans `assets/`, ou changer `TILE_IMAGES` (`game_view.py:16`) |
| Couleur d'un joueur | `constants.py:76-77`, `COLOR_PLAYER_1` / `COLOR_PLAYER_2` |
| Changer la position de départ | déplacer `1` et `2` dans le plan des **blocs** du circuit |
| Plus de lettres dans un nom | `constants.py:59`, `MAX_NAME_LENGTH` |
| Titre de la fenêtre | `main.py:8` |
| Mettre le jeu en 30 images par seconde | `constants.py:7`, `FPS = 30` (attention : tout ira 2 fois moins vite, car les vitesses sont en pixels **par image** ; le compte à rebours, lui, reste à 4 s car il est écrit `4 * FPS`) |

---

## 9. Fonctionnalités plus complexes : quoi répondre

Pour chaque idée, réponds en 4 temps : **les données** à ajouter, **la classe** où les mettre, **l'endroit de la boucle** où les utiliser, et **l'affichage**.

### 9.1 Des murs qui bloquent la voiture

- **Données** : une classe `WallTile` (lettre `W` dans `load_circuit`, image dans `TILE_IMAGES`).
- **Règle** : dans `check_tile`, si la case est un `WallTile`, on annule le dernier déplacement (`car.x -= car.speed × cos(velocity_angle)`, pareil pour `y`) et on met `car.speed = 0`, ou on la fait rebondir (`car.speed = -car.speed * 0.5`).
- **Difficulté** : le déplacement se fait **dans** `update_position`. On peut aussi séparer en deux méthodes : calculer la position suivante, la vérifier, puis l'appliquer.

### 9.2 Un adversaire contrôlé par l'ordinateur

- **Données** : une 3e voiture dans `model.cars` (`player_id = 3`), un départ `3` dans le plan des blocs (`letter in ("1", "2", "3")` dans `place_blocks`), et une couleur dans le dictionnaire de `spawn_cars`.
- **Règle** : au lieu de lire le clavier, une méthode `commandes_ordinateur(car)` décide à chaque image :
  1. le prochain checkpoint : le plus petit numéro qui n'est pas dans `car.checkpoints_passed` (ou l'arrivée si tout est fait) ;
  2. on prend le centre de sa case en pixels ;
  3. on calcule l'angle vers ce point avec `math.degrees(math.atan2(-dy, dx))` (moins, car `y` va vers le bas) ;
  4. on compare avec `car.angle` : s'il faut tourner à gauche, `car.turn_left()`, sinon `car.turn_right()` ;
  5. `car.accelerate()`.
- **Où** : dans `GameController.update`, dans la boucle : `if car.player_id == 3:` → ordinateur, `else:` → clavier.
- **Ce qui marche déjà** : la progression est rangée dans chaque `Car`, et la vue dessine toutes les voitures de la liste.

### 9.3 Un 3e ou un 4e joueur humain

- `MAPPING_P3` dans `input_handler.py` (par exemple I, J, K, L), et `3: MAPPING_P3` dans `self.mappings`.
- Un départ `3` dans les plans des blocs, et `"3"` dans le test de `place_blocks` (ligne 88).
- Une couleur `3:` dans le dictionnaire `colors` de `spawn_cars` (ligne 102).
- `car_choices = [0, 1, 2]`, un nom `player3_name`, et un 3e panneau dans le menu.
- Dans `_draw_hud`, une 3e position de panneau (aujourd'hui `x = 12 if car.player_id == 1 else ...`).
- Le contrôleur et le modèle font déjà des boucles sur `cars` : rien à changer pour la course elle-même.

### 9.4 Le temps de chaque tour et le meilleur tour

- **Données** : un chronomètre `race_frames` dans `GameModel` (exercice 8.9), et dans `Car` : `lap_times = []` et `lap_start = 0`.
- **Règle** : `FinishLineBlock.on_car_enter` ne connaît pas le temps. On peut le noter dans `check_tile` : si `car.laps` vient d'augmenter, `car.lap_times.append(race_frames - car.lap_start)`, puis `car.lap_start = race_frames`. Le meilleur tour est `min(car.lap_times)`.
- **Affichage** : dans `_draw_hud`, convertir en secondes (`/ FPS`).

### 9.5 Des collisions entre les voitures

- **Règle** : dans `GameModel.update`, après avoir déplacé les deux voitures, calculer `distance = math.hypot(c1.x - c2.x, c1.y - c2.y)`. Si `distance < 30` (environ la largeur d'une voiture) : les écarter un peu dans la direction qui les sépare, et réduire leurs vitesses.

### 9.6 Les objets de l'énoncé (champignon, banane, bombe…)

- **Données** : une classe `ItemBlock(Block)` (lettre `?` dans `place_blocks`) dont `on_car_enter` donne un objet si `car.item is None`. Le tirage avec des probabilités différentes : `random.choices(["champignon", "banane", "bombe", "etoile", "carapace"], weights=[40, 30, 15, 10, 5])[0]`.
- **Utiliser l'objet** : une touche ponctuelle (Espace pour J1, Entrée pour J2 d'après l'énoncé) dans `handle_racing_key`. Attention : Entrée sert déjà à rejouer, mais seulement après la victoire.
- **Effets** : champignon → `car.speed += BOOST_SPEED` ; banane → une liste `model.bananas` de positions, testée à chaque image dans `update` ; étoile → un compteur `car.star_frames = 600` (10 s) diminué à chaque image.
- **Affichage** : l'objet de chaque joueur dans `_draw_hud`, les bananes et bombes dans `_draw_racing`, entre les cases et les voitures.

### 9.7 Les blocs à effet spécial de l'énoncé

- **Données** : dans `Car`, des booléens `steering_locked`, `brakes_locked`, `engine_off`.
- **Blocs** : 3 nouvelles sous-classes de `Block` dont `on_car_enter` met le booléen à `True`, et un `ResetBlock` qui les remet tous à `False`. `CheckpointBlock.on_car_enter` les remet aussi à `False`.
- **Effet** : au début de `turn_left` / `turn_right`, `if self.steering_locked: return` ; pareil dans `brake_or_reverse` et `accelerate`.
- **C'est un bon exemple du polymorphisme** : `check_tile` n'a pas besoin de changer, il appelle déjà `tile.block.on_car_enter(car)`.

### 9.8 Un circuit plus grand que l'écran (caméra)

- Le modèle **ne change pas** : les positions restent en pixels du circuit.
- La vue dessine tout avec un décalage : `(x - camera_x, y - camera_y)`, où la caméra suit la voiture. C'est un bon exemple de l'intérêt du MVC.

### 9.9 Un mode contre-la-montre à un joueur

- Dans `spawn_cars`, ne créer que la voiture 1. Tout le reste fait des boucles sur `cars`, donc ça marche.
- Pour garder le meilleur temps entre deux parties : l'écrire dans un fichier texte à la victoire, et le relire au lancement.

**Phrase à placer** : « Grâce au MVC, on ajoute la règle dans le modèle, l'affichage dans la vue et la touche dans le contrôleur, sans tout mélanger. »

---

## 10. 60 questions d'entraînement avec leurs réponses

Cache la colonne de droite et réponds en **ouvrant le code**.

### Où est…

| # | Question | Réponse |
|---|---|---|
| 1 | Où est stockée la vitesse de la voiture ? | `Car.speed`, créé dans `Car.__init__` (`car.py:40`), en pixels par image. Sa direction est `velocity_angle`. |
| 2 | Où est la position de la voiture ? | `Car.x`, `Car.y` (`car.py:38-39`), centre de la voiture, en pixels. |
| 3 | Où est la position d'une case ? | `tile.col`, `tile.row`, dans le `__init__` de chaque classe de case. |
| 4 | Comment obtenir la case sous la voiture ? | `model.circuit.get_tile_at_pixel(car.x, car.y)`, ou `car.current_tile`. |
| 5 | Où est l'accélération de la voiture ? | `Car.acceleration` (`car.py:35`), copiée depuis `CAR_MODELS` (`car_models.py`). |
| 6 | Où est le nombre de tours de chaque joueur ? | `Car.laps`, un attribut de chaque voiture (`car.py:45`). |
| 7 | Où est le vainqueur ? | `GameModel.winner` (`game_model.py:24`) : la `Car` gagnante, ou `None`. |
| 8 | Où sont les touches du joueur 1 ? | `MAPPING_P1`, dans `input_handler.py`. |
| 9 | Où est l'écran actuel ? | `GameModel.state` (`"menu"` ou `"racing"`). |
| 10 | Où sont les propriétés de la glace ? | Les valeurs dans `constants.py:48-51`, copiées dans `IceTile.__init__`. |
| 11 | Où est la force du boost ? | `BOOST_SPEED = 3.0` (`constants.py:54`), utilisée par `BoostBlock.on_car_enter`. |
| 12 | Où est le compte à rebours ? | `GameModel.countdown_timer`, en images. |
| 13 | Où est la voiture choisie par chaque joueur ? | `GameModel.car_choices` (indices dans `CAR_MODELS`), puis `Car.car_model`. |
| 14 | Où est enregistré le dernier checkpoint ? | `Car.last_checkpoint`, une case `(col, row)`, et `last_checkpoint_angle`. |
| 15 | Où est la liste des circuits ? | `CIRCUITS`, dans `circuit.py`. |
| 16 | Où est l'orientation de la voiture ? | `Car.angle`, en degrés, 0 = vers la droite. |
| 17 | Où sait-on si une voiture dérape ? | `Car.is_drifting`, mis à jour dans `update_position`. |
| 18 | Où est le bloc posé sur une case ? | `tile.block`, rempli par `place_blocks`. |
| 19 | Où est la taille d'une case ? | `TILE_SIZE = 64`, dans `constants.py`. |
| 20 | Où sont les noms des joueurs ? | `GameModel.player1_name`, `player2_name`. |

### Quand…

| # | Question | Réponse |
|---|---|---|
| 21 | Quand `load_circuit` est-elle appelée ? | Au lancement d'une course (Entrée ou bouton au menu, via `start_race`), et quand on appuie sur Entrée après une victoire. |
| 22 | Quand `update_position` est-elle appelée ? | À chaque image de course, pour chaque voiture, par `GameModel.update`, à partir du « GO ! ». |
| 23 | Quand une voiture est-elle créée ? | Au début de chaque course, dans `spawn_cars`. Après une chute, on garde la même voiture (`respawn`). |
| 24 | Quand `_get_image` charge-t-elle vraiment le fichier ? | Au premier appel pour ce nom de fichier ; ensuite, elle le reprend dans `self.images`. |
| 25 | Quand le compte à rebours démarre-t-il ? | Dans `load_circuit`, ligne 54 (`countdown_timer = 240`). |
| 26 | À partir de quand la voiture peut-elle bouger ? | Quand « GO ! » s'affiche : la physique à l'image 180, les touches à partir de l'image 181. |
| 27 | Quand `on_car_enter` est-elle appelée ? | Par `check_tile`, quand une voiture **entre** sur une case qui porte un bloc. |
| 28 | Quand `handle_keydown` est-elle appelée ? | Quand une touche vient d'être enfoncée (événement `KEYDOWN`). |
| 29 | Quand `get_inputs` est-elle appelée ? | À chaque image de course après 3-2-1, une fois par joueur, par `GameController.update`. |
| 30 | Quand `respawn` est-elle appelée ? | Par `check_tile`, quand la voiture est sur une `VoidTile` ou hors de la carte. |
| 31 | Quand le jeu s'arrête-t-il de calculer ? | Quand il y a un vainqueur : `GameController.update` fait `return` ligne 123. |
| 32 | Quand `quit` est-elle appelée ? | Croix de la fenêtre, Échap au menu, ou bouton QUITTER. |

### Pourquoi / comment…

| # | Question | Réponse |
|---|---|---|
| 33 | Pourquoi faut-il maintenir la touche pour accélérer ? | `accelerate` n'ajoute qu'un peu de vitesse par image, et les frottements en retirent à chaque image. |
| 34 | Pourquoi `get_pressed` pour conduire et `KEYDOWN` pour Échap ? | `get_pressed` donne les touches maintenues (action continue) ; `KEYDOWN` arrive une seule fois par appui (action ponctuelle). |
| 35 | Pourquoi y a-t-il une vitesse maximale ? | Les frottements (air au carré + roulement) grandissent avec la vitesse : quand ils enlèvent autant que le moteur ajoute, la vitesse ne monte plus. |
| 36 | Quelle est la vitesse maximale de la Clio sur la route ? | Environ 4,23 px/image, atteinte à 90 % en 142 images. |
| 37 | Pourquoi roule-t-on moins vite sur l'herbe ? | `traction = 0.65` : `accelerate` n'ajoute que 65 % de l'accélération. |
| 38 | Pourquoi glisse-t-on sur la glace ? | Seuil de dérapage 3 (très bas), réalignement 0.018 (très lent) et presque aucun frottement en dérapage (0.001). |
| 39 | Que se passe-t-il si la voiture sort de la carte ? | `get_tile_at_pixel` renvoie `None`, traité comme du vide : `respawn` au dernier checkpoint. |
| 40 | Pourquoi la vitesse revient-elle à 0 après une chute ? | `respawn` fait `self.speed = 0.0` (ligne 62). |
| 41 | Faut-il passer les checkpoints dans l'ordre ? | Non : `checkpoints_passed` est un ensemble, l'arrivée vérifie seulement qu'il en contient 3. L'exercice 8.14 l'impose. |
| 42 | Pourquoi ne compte-t-on pas un tour à chaque image passée sur la ligne ? | `check_tile` n'appelle `on_car_enter` qu'à l'entrée sur une **nouvelle** case, et l'ensemble des checkpoints est vidé après un tour. |
| 43 | Pourquoi un checkpoint de 2 cases ne compte-t-il qu'une fois ? | Les 2 cases ont le même `index`, et un `set` ne garde pas de doublon. |
| 44 | Pourquoi `grid[row][col]` ? | La grille est une liste de lignes ; chaque ligne est une liste de cases. On choisit donc d'abord la ligne. |
| 45 | Comment convertit-on des pixels en case ? | Division entière : `col = int(px // 64)`. |
| 46 | Comment le jeu passe-t-il du menu à la course ? | `start_race` appelle `load_circuit` puis change `model.state` ; `update` et `draw` regardent cet état. |
| 47 | Pourquoi la voiture ne tourne-t-elle pas à l'arrêt ? | `turn_left` / `turn_right` ne font rien si `speed == 0`. |
| 48 | Pourquoi la direction s'inverse-t-elle en marche arrière ? | `turn_left` fait `angle -= 3` quand `speed < 0`, comme une vraie voiture. |
| 49 | Quelle est la différence entre `angle` et `velocity_angle` ? | `angle` = où regarde la voiture ; `velocity_angle` = où elle va. L'écart entre les deux, c'est le dérapage. |
| 50 | Comment le dérapage se déclenche-t-il ? | Quand `|angle_diff| × |speed|` dépasse le `drift_threshold` de la case. |
| 51 | Qu'est-ce qu'une classe abstraite ? | `Block` hérite de `ABC` et a une `@abstractmethod` : on ne peut pas l'instancier, et chaque sous-classe doit écrire `on_car_enter`. |
| 52 | Où voit-on le polymorphisme ? | `tile.block.on_car_enter(car)` dans `check_tile` : selon la classe du bloc, c'est un `on_car_enter` différent qui s'exécute. |
| 53 | À quoi sert `super().__init__(col, row)` ? | À appeler le constructeur de `Block` pour ranger `col` et `row`, puis la sous-classe ajoute ses attributs. |
| 54 | Pourquoi les cases n'héritent-elles pas d'une classe commune ? | Ce n'était pas nécessaire : elles ont les mêmes noms d'attributs, et la voiture lit `tile.traction` sans regarder le type. On pourrait ajouter une classe `Tile` mère. |
| 55 | Que fait `Tile = RoadTile | GrassTile | ...` ? | Il donne un nom au groupe de types de cases, pour les indications de type. Ça ne crée pas de classe. |
| 56 | Pourquoi `MENU_BUTTONS` est-il hors de la classe ? | Il sert à la vue (dessiner) et au contrôleur (clics, via `get_menu_button_at`) : les rectangles sont définis une seule fois. |
| 57 | Que fait `clock.tick(60)` ? | Elle attend pour que la boucle ne dépasse pas 60 tours par seconde. |
| 58 | Que fait `pygame.display.flip()` ? | Elle affiche d'un coup tout ce qui a été dessiné en mémoire pendant l'image. |
| 59 | Comment créer un terrain avec d'autres propriétés ? | Créer une case puis changer ses attributs (`tile.traction = 0.2`), ou créer une nouvelle classe et une nouvelle lettre (parties 8.3 et 8.4). |
| 60 | Pourquoi l'image de la voiture est-elle tournée de `angle - 90` ? | L'image de base pointe vers le haut (90°), alors que `angle = 0` veut dire « vers la droite ». |

---

## 11. Lexique : Python et pygame utilisés dans le code

### Python

| Élément | Exemple dans le code | Signification |
|---|---|---|
| `//` | `px // TILE_SIZE` | division entière (150 // 64 = 2) |
| `%` | `(self.circuit_index + step) % len(CIRCUITS)` | reste de la division : sert à « boucler » sur une liste, et à ramener un angle entre 0 et 360 |
| `enumerate` | `for col, letter in enumerate(line)` | donne la position **et** l'élément |
| `.items()` | `for player_id, color in colors.items()` | parcourt un dictionnaire, avec la clé **et** la valeur |
| `zip` | `zip(data["terrain"], data["blocks"])` | parcourt deux listes en même temps |
| `set()`, `.add()`, `.clear()` | `car.checkpoints_passed` | ensemble : pas de doublon, pas d'ordre |
| ensemble en compréhension | `{letter for line in block_map for letter in line if letter.islower()}` | construit un ensemble en une ligne |
| dictionnaire en compréhension | `{action: False for action in mapping.values()}` | construit un dictionnaire en une ligne |
| `dict.get(clé, défaut)` | `self.mappings.get(player_id, MAPPING_P1)` | la valeur, ou un défaut si la clé n'existe pas |
| `ord(lettre)` | `ord(letter) - ord("a") + 1` | code numérique d'une lettre : `a` → 1, `b` → 2 |
| `str.islower()` | `letter.islower()` | vrai si c'est une minuscule (checkpoint) |
| `str.isprintable()` | `event.unicode.isprintable()` | vrai si c'est un caractère affichable |
| `name[:-1]` | effacer une lettre | tout sauf le dernier caractère |
| `isinstance(x, C)` | `isinstance(tile, VoidTile)` | vrai si `x` est un objet de la classe `C` |
| `type(x).__name__` | `TILE_IMAGES[type(tile).__name__]` | le nom de la classe d'un objet, en texte |
| `None`, `is not None` | `if tile.block is not None` | « pas de valeur », et le test qu'il y en a une |
| `continue` | `place_blocks`, ligne 97 | passe directement au tour de boucle suivant |
| `return` sans valeur | `check_tile`, ligne 156 | sort de la méthode tout de suite |
| `x if cond else y` | `12 if car.player_id == 1 else ...` | choisit une valeur selon une condition |
| déballage | `col, row = self.last_checkpoint` | range les 2 valeurs d'un tuple dans 2 variables |
| `min`, `max`, `abs` | `max(0.0, self.speed - drag)` | plus petit, plus grand, valeur absolue |
| f-string | `f"Tour {current_lap}/{laps_req}"` | insère des valeurs dans un texte |
| `class X(ABC)`, `@abstractmethod` | `Block` | classe abstraite et méthode à redéfinir obligatoirement |
| héritage, `super()` | `class StartBlock(Block)`, `super().__init__(col, row)` | une classe fille reprend la classe mère, et appelle son constructeur |
| attribut de classe | `image_name = "boost.png"` | valeur partagée par tous les objets de la classe |
| indications de type | `speed: float`, `-> Tile | None` | précisent les types attendus ; Python ne les vérifie pas |
| `math.cos`, `math.sin`, `math.radians` | `car.py:111-113` | trigonométrie (les fonctions attendent des radians) |
| `os.path.join` | `ASSETS_DIR`, chemins des images | assemble un chemin de fichier |
| `sys.exit()` | `quit()` | arrête le programme |

### pygame

| Élément | Signification |
|---|---|
| `pygame.init()` | prépare pygame |
| `pygame.display.set_mode((1024, 768))` | ouvre la fenêtre et renvoie l'écran sur lequel on dessine |
| `pygame.display.set_caption(...)` | titre de la fenêtre |
| `pygame.time.Clock()`, `clock.tick(60)` | limite à 60 images par seconde |
| `pygame.event.get()` | les événements en attente : `QUIT`, `KEYDOWN`, `MOUSEBUTTONDOWN` |
| `event.key`, `event.unicode`, `event.pos` | la touche, le caractère tapé, la position du clic |
| `pygame.key.get_pressed()` | l'état de toutes les touches maintenues |
| `pygame.K_z`, `pygame.K_RETURN`… | les codes des touches |
| `pygame.image.load(chemin)`, `.convert_alpha()` | charge une image, la prépare pour un affichage rapide avec transparence |
| `pygame.transform.smoothscale`, `scale` | redimensionne une image |
| `pygame.transform.rotate(image, angle)` | tourne une image |
| `pygame.transform.grayscale(image)` | passe une image en niveaux de gris |
| `surface.fill(couleur, special_flags=BLEND_...)` | remplit, ou mélange une couleur avec l'image (ajout, multiplication) |
| `pygame.Surface((l, h), pygame.SRCALPHA)` | une image en mémoire avec transparence (le voile de victoire) |
| `pygame.draw.rect(écran, couleur, rect, épaisseur, border_radius=8)` | dessine un rectangle, plein ou en contour, aux coins arrondis |
| `screen.blit(image, position)` | colle une image sur l'écran |
| `pygame.display.flip()` | affiche l'image calculée |
| `pygame.Rect(x, y, l, h)` | un rectangle (position et taille), pas une image |
| `rect.collidepoint(pos)` | vrai si le point est dans le rectangle (clic) |
| `image.get_rect(center=(x, y))` | rectangle de l'image, centré sur un point |
| `pygame.font.SysFont("Arial", 24, bold=True)`, `font.render(texte, True, couleur)` | crée une police, puis une image de texte |

---

## 12. Plan de travail et checklist du jour J

### Ce soir

| Durée | Quoi |
|---|---|
| 20 min | Lire la partie 2 (les 6 idées). Si une idée n'est pas claire, relire le code correspondant. |
| 45 min | Lire la partie 3 **avec le code ouvert**, fichier par fichier. Pour chaque méthode, dire à voix haute : qui l'appelle, et ce qu'elle fait. |
| 15 min | Refaire la partie 4 en mettant un `print(round(self.x, 2), round(self.speed, 3), self.is_drifting)` à la fin de `update_position`, et regarder les nombres défiler en lançant le jeu. Enlève-le après (`git restore .`). |
| 1 h | Faire **seul** les exercices 8.1, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8 et 8.14, chronométrés. `git restore .` entre chaque. |
| 30 min | Questions 1 à 60 : cacher la réponse, répondre en ouvrant le code. Refaire celles ratées. |
| 15 min | Partie 9 : pour 3 ou 4 idées, s'entraîner à répondre à voix haute en 1 minute. Les objets (9.6) et les blocs spéciaux (9.7) sont dans l'énoncé : ce sont les plus probables. |

**Idéal** : faire les questions **avec un camarade du groupe**, chacun interrogeant l'autre sur les fichiers qu'il n'a pas écrits.

### Checklist du jour J

- [ ] PC chargé, chargeur, adaptateur **HDMI** (et VGA au cas où).
- [ ] Le code à la version finale. Dans le dossier du projet (le `restore` annule les modifications locales, sinon le `pull` peut refuser) :
  ```powershell
  git restore .
  ```
  ```powershell
  git pull
  ```
  ```powershell
  git log --oneline -1
  ```
  doit afficher `4af8066 Update README`, et :
  ```powershell
  git status
  ```
  ne doit montrer **aucune modification**. Sinon, `git restore .`.
- [ ] Le jeu se lance avec l'environnement `.venv` (`python main.py`).
- [ ] VS Code ouvert sur le dossier du projet, avec ces onglets déjà ouverts : `main.py`, `constants.py`, `game_controller.py`, `input_handler.py`, `game_model.py`, `car.py`, `car_models.py`, `block.py`, `circuit.py`, `game_view.py`.
- [ ] Le terminal de VS Code ouvert dans le dossier du projet, pour `python main.py` et `git restore .`.
- [ ] Après une modification en direct, lancer le jeu pour **montrer que ça marche**.

Bonne chance !
