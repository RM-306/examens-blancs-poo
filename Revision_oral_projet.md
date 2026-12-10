# Révision de l'oral – projet de jeu de course 2D (version détaillée)

> Cette fiche explique **tout le code** du projet, version soumise le 4/12 (commit `56dc0db`). Les numéros de ligne correspondent à cette version.
> Tous les nombres (positions, vitesses, nombre d'images) ont été obtenus **en exécutant le vrai code**.
> Les exercices de la partie 8 ont été testés sur une copie du projet.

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

D'après le mail du professeur, il n'y a **rien à présenter**. On te pose des questions préparées à l'avance en lisant votre dépôt GitHub, et tu réponds **en ouvrant le code**. Il y a 5 types de questions :

| Type | Exemple du mail | Où trouver la réponse dans cette fiche |
|---|---|---|
| Où est une information | « À quel endroit est stockée la vitesse du véhicule ? » | Partie 6 |
| Quand une méthode est appelée | « À quel moment cette méthode est-elle appelée quand on exécute le programme ? » | Parties 4 et 7 |
| Instancier un terrain différent | « Comment créer un terrain avec d'autres propriétés ? » | Parties 3.6 et 8.3 / 8.4 |
| Coder en direct | une petite fonctionnalité de quelques minutes | Partie 8 |
| Expliquer une fonctionnalité complexe | « Comment feriez-vous… ? » | Partie 9 |

### La méthode pour répondre à n'importe quelle question

1. **Reformule** la question à voix haute : « Vous me demandez où est stockée la vitesse. »
2. **Ouvre le fichier** et **montre la ligne**. Ne réponds jamais de mémoire. C'est exactement ce que le professeur veut voir : que tu sais te repérer dans le code.
3. **Explique avec tes mots** : quoi, où, quand. Par exemple : « C'est l'attribut `vx` de la classe `Car`, créé dans le constructeur ligne 25. Il est modifié à chaque image dans `update_position`. »
4. Si tu ne sais pas : **cherche à voix haute**. Par exemple : « Je cherche le mot `traction` dans le projet avec Ctrl+Maj+F… je vois qu'il est utilisé dans `game_model.py`… » Chercher méthodiquement vaut beaucoup mieux qu'un silence.

### Les raccourcis de VS Code qui te sauvent

| Raccourci | Effet | Exemple d'usage à l'oral |
|---|---|---|
| `Ctrl+Maj+F` | Chercher un mot dans **tout le projet** | « Où est utilisé `grip` ? » |
| `Ctrl+F` | Chercher dans le fichier ouvert | Trouver `def update` |
| `F12` ou `Ctrl+clic` | Aller à la **définition** d'une méthode ou d'une classe | Cliquer sur `update_position` dans `game_model.py` |
| `Maj+F12` | Voir **tous les appels** d'une méthode | « Quand est appelée `spawn_car` ? » |
| `Ctrl+P` | Ouvrir un fichier par son nom | Taper `car` puis Entrée |
| `Ctrl+G` | Aller à une ligne précise | Aller à la ligne 150 |
| `Ctrl+Z` | Annuler une modification | Après un essai raté |

Pour revenir **entièrement** à la version d'origine après une modification en direct, dans le terminal du projet :

```powershell
git restore .
```

---

## 2. Les 6 idées à comprendre avant de lire le code

### Idée 1 : un jeu est une boucle qui tourne 60 fois par seconde

Un jeu n'est pas un programme qui s'exécute une fois. C'est une **boucle infinie**. À chaque tour de boucle, on fait trois choses :

1. **lire** ce que fait le joueur (clavier, souris) ;
2. **calculer** le nouvel état du jeu (déplacer les voitures, compter les tours) ;
3. **dessiner** l'écran.

Un tour de boucle s'appelle une **image** ou une **frame**. Le jeu en fait **60 par seconde** (`FPS = 60` dans `constants.py`). Toutes les vitesses du jeu sont donc en **pixels par image**.

Dans votre code, cette boucle est la méthode `run` de `GameController` (`controller/game_controller.py`, lignes 29 à 37) :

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
| **Contrôleur** | `controller/` | Faire le **lien** : lire le clavier, dire au modèle quoi faire, demander à la vue de dessiner. | Le conducteur, qui appuie sur les pédales. |

La règle à savoir dire : **le modèle ne dessine rien, la vue ne modifie rien, le contrôleur relie les deux.**

Exemple : la vitesse en km/h est calculée **dans la vue** (`_draw_hud`), uniquement pour l'afficher. Le modèle, lui, ne connaît que des pixels par image.

### Idée 3 : deux unités de position, les pixels et les cases

- **Pixels** : la fenêtre fait 1024 × 768 pixels. La voiture a une position en pixels (`car.x`, `car.y`). **Attention : `y` augmente vers le BAS** de l'écran.
- **Cases** : le circuit est une grille de **16 colonnes × 12 lignes**. Une case fait **64 × 64 pixels** (`TILE_SIZE = 64`). Une case a une position en numéros de case (`tile.col`, `tile.row`).

Pour passer de l'un à l'autre :

| Conversion | Calcul | Exemple | Dans le code |
|---|---|---|---|
| case → pixel (coin) | `col * TILE_SIZE` | colonne 4 → x = 256 | `_draw_tile`, ligne 333 |
| case → pixel (centre) | `col * TILE_SIZE + TILE_SIZE // 2` | colonne 4 → x = 288 | `Car.__init__`, lignes 21-22 |
| pixel → case | `px // TILE_SIZE` (division entière) | x = 150 → colonne 2 | `get_tile_at_pixel`, lignes 55-56 |

### Idée 4 : une classe par type de terrain, avec les mêmes attributs

Il y a 6 classes de cases : `RoadTile`, `GrassTile`, `DirtTile`, `IceTile`, `BoostTile` et `VoidTile`. Elles n'héritent de rien (l'héritage n'est pas au programme). Mais elles ont **les mêmes noms d'attributs** : `col`, `row`, `traction`, `grip`, `drift_friction`, `sprite`, et la même méthode `get_sprite`. C'est pour ça que le modèle peut écrire `tile.traction` sans savoir de quel terrain il s'agit.

### Idée 5 : un dictionnaire par information, avec le numéro du joueur comme clé

Pour gérer deux joueurs sans dupliquer le code, presque tout est rangé dans des **dictionnaires** dont la clé est le numéro du joueur (1 ou 2) :

```python
model.cars                    # {1: <Car du joueur 1>, 2: <Car du joueur 2>}
model.race.laps               # {1: 0, 2: 0}         tours terminés
model.race.passed_checkpoints # {1: [], 2: []}       checkpoints validés dans le tour
model.race.last_checkpoint    # {1: (4, 2), 2: (4, 3)} case de retour après une chute
model.car_colors              # {1: (255, 60, 170), 2: (0, 200, 255)}
```

Et on parcourt les joueurs avec `for player, car in model.cars.items():`. Ajouter un 3e joueur consisterait donc surtout à ajouter une clé 3.

### Idée 6 : un plan en texte devient une grille d'objets

Un circuit est d'abord **un plan en texte** : une liste de 12 chaînes de 16 lettres (`CIRCUIT_1` dans `model/circuit.py`). La fonction `create_circuit` lit ce plan lettre par lettre et crée **un objet case** pour chaque lettre :

| Lettre | Objet créé |
|---|---|
| `R` | `RoadTile(col, row)` |
| `1`, `2` | `RoadTile(col, row, start_player=1 ou 2)` (départ) |
| `F` | `RoadTile(col, row, is_finish=True)` (arrivée) |
| `A`, `B`, `C` | `RoadTile(col, row, checkpoint_id=1, 2 ou 3)` |
| `G` | `GrassTile` (herbe) |
| `D` | `DirtTile` (terre) |
| `I` | `IceTile` (glace) |
| `V` | `VoidTile` (vide) |
| `P` | `BoostTile` (boost) |

Le résultat est une **liste de listes** : `circuit.grid[row][col]`. **On donne d'abord la ligne, ensuite la colonne.**

---

## 3. Visite guidée, fichier par fichier

Lis cette partie **avec le code ouvert à côté**.

### 3.1 `main.py` (21 lignes) : le point de départ

| Lignes | Ce qui se passe |
|---|---|
| 8 | `pygame.init()` prépare pygame (affichage, polices). |
| 9 | Donne un titre à la fenêtre. |
| 12 | `controller = GameController()` : crée le contrôleur, qui crée lui-même le modèle, la vue et la fenêtre. |
| 13 | `controller.run()` : lance la boucle du jeu. **On ne sort de cette ligne qu'à la fin du jeu.** |
| 16 | `pygame.quit()`. En pratique, cette ligne est presque jamais atteinte, car `quit()` du contrôleur appelle `sys.exit()`, qui arrête tout le programme. |
| 19-21 | `if __name__ == "__main__":` lance `main()` seulement si on exécute ce fichier (`python main.py`), pas si on l'importe. |

### 3.2 `constants.py` (47 lignes) : les réglages

Toutes les valeurs communes, pour ne pas les recopier dans plusieurs fichiers.

| Ligne | Constante | Valeur | Signification |
|---|---|---|---|
| 3-4 | `WINDOW_WIDTH`, `WINDOW_HEIGHT` | 1024, 768 | taille de la fenêtre en pixels |
| 6 | `FPS` | 60 | images par seconde |
| 9 | `TILE_SIZE` | 64 | côté d'une case en pixels |
| 10-11 | `GRID_COLS`, `GRID_ROWS` | 16, 12 | taille de la grille (16 × 64 = 1024, 12 × 64 = 768 : la grille remplit l'écran) |
| 14 | `CAR_ACCELERATION` | 0.07 | accélération ajoutée par image quand on accélère (en 100cc) |
| 15-16 | `CAR_WIDTH`, `CAR_HEIGHT` | 30, 50 | taille de la voiture |
| 18 | `CAR_AIR_FRICTION` | 0.015 | fraction de la vitesse perdue à chaque image (1,5 %) |
| 19 | `CAR_STOP_SPEED` | 0.04 | en dessous de cette vitesse, sans accélérer, la voiture s'arrête net |
| 21 | `CAR_MAX_STEERING_ANGLE` | 30 | braquage maximal des roues, en degrés |
| 22 | `CAR_STEERING_SPEED` | 2.5 | degrés de braquage ajoutés par image |
| 23 | `CAR_STEERING_RETURN` | 4 | degrés de retour au centre par image, quand on lâche |
| 24 | `CAR_WHEELBASE` | 40 | empattement : plus il est grand, plus la voiture tourne large |
| 28 | `RACE_LAPS` | 3 | nombre de tours pour gagner |
| 29 | `COUNTDOWN_SECONDS` | 3 | durée du compte à rebours |
| 32-36 | `class GameState` | `"menu"`, `"circuit_selection"`, `"racing"` | les 3 écrans possibles (une classe utilisée juste pour ranger 3 noms) |
| 40-44 | `COLOR_...` | triplets RVB | couleurs de l'interface |
| 47 | `PLAYER_COLORS` | `{1: rose, 2: cyan}` | couleur par défaut de chaque joueur |

### 3.3 `controller/game_controller.py` (178 lignes) : le chef d'orchestre

**`__init__` (lignes 17-27)** : crée la fenêtre (`self.screen`), l'horloge (`self.clock`), le **modèle** (`self.model = GameModel()`), la **vue** (`self.view = GameView(self.screen)`), le lecteur de touches (`self.input_handler`) et `self.running = True`.

**`run` (lignes 29-37)** : la boucle du jeu (voir l'idée 1).

**`handle_events` (lignes 39-51)** : traite les **événements ponctuels** de pygame :
- `pygame.QUIT` (la croix de la fenêtre) → `self.quit()` ;
- `pygame.KEYDOWN` (une touche **vient d'être enfoncée**) → `self.handle_keydown(event.key)` ;
- `pygame.MOUSEBUTTONDOWN` avec `event.button == 1` (clic gauche) → `self.handle_mouse_click(event.pos)`.

**`handle_keydown` (lignes 87-97)** : regarde **l'écran actuel** (`self.model.state`) et envoie la touche à la bonne méthode :

| Écran | Méthode | Touches gérées |
|---|---|---|
| `MENU` | `handle_menu_key` (99-117) | Entrée → sélection du circuit ; Échap → quitter ; Q/A et D → couleur J1 ; ← et → → couleur J2 ; ↑/Z/W et ↓/S → cylindrée |
| `CIRCUIT_SELECTION` | `handle_circuit_key` (119-130) | ↑/← et ↓/→ → changer de circuit ; Entrée → `load_circuit()` puis état `RACING` ; Échap → menu |
| `RACING` | `handle_racing_key` (132-142) | Échap → menu ; P → pause (sauf après la victoire) ; Entrée → rejouer (seulement après la victoire) |

**`handle_mouse_click` (53-59)**, **`handle_menu_click` (61-76)**, **`handle_circuit_click` (78-85)** : même principe pour la souris. On parcourt les rectangles cliquables (fournis par les fonctions `color_rects`, `cc_rects`, `menu_button_rects` et `circuit_rects` de la vue) et on teste `rect.collidepoint(pos)`, c'est-à-dire « le clic est-il dans ce rectangle ? ».

**`update` (lignes 144-156)** : à chaque image, **seulement pendant une course non terminée** :

```python
for player, car in self.model.cars.items():
    player_input = self.input_handler.get_inputs(player)   # quelles touches sont maintenues ?
    self.apply_input(car, player_input)                     # transforme en commandes
self.model.update()                                         # le modèle calcule tout
```

**`apply_input` (lignes 158-168)** : 4 `if` séparés (pas de `elif`), pour pouvoir accélérer **et** tourner en même temps. Par exemple, `if player_input['accelerate']: car.accelerate()`.

**`render` (170-172)** : `self.view.draw(self.model)`.

**`quit` (174-178)** : `running = False`, `pygame.quit()` puis `sys.exit()`.

### 3.4 `controller/input_handler.py` (57 lignes) : les touches

- `MAPPING_P2` (lignes 5-10) : flèches → `"accelerate"`, `"brake"`, `"left"`, `"right"`.
- `MAPPING_P1` (lignes 13-20) : Z ou W → accélérer, S → freiner, Q ou A → gauche, D → droite. Il y a deux touches par action pour marcher en AZERTY et en QWERTY.
- `InputHandler.__init__` (26-28) : `self.mappings = {1: MAPPING_P1, 2: MAPPING_P2}`.
- `get_inputs(player)` (30-57) :
  1. `keys = pygame.key.get_pressed()` donne l'état de **toutes les touches maintenues** ;
  2. on crée `p = {"accelerate": False, "brake": False, "left": False, "right": False}` ;
  3. pour chaque touche du joueur, si elle est enfoncée, l'action passe à `True` ;
  4. on renvoie ce dictionnaire, par exemple `{"accelerate": True, "brake": False, "left": True, "right": False}`.

**Pourquoi `get_pressed` et pas `KEYDOWN` pour conduire ?** `KEYDOWN` n'arrive **qu'une fois**, au moment où on appuie. `get_pressed` dit si la touche est **encore maintenue**, à chaque image. Pour accélérer en continu, il faut `get_pressed`.

### 3.5 `model/game_model.py` (194 lignes) : l'état du jeu

**En haut du fichier :**
- `CAR_COLORS` (lignes 11-18) : les 6 couleurs proposées dans le menu.
- `CC_MODES` (lignes 21-25) : les cylindrées, sous la forme `(nom, multiplicateur, description)` : `("50cc", 0.7, "Lent")`, `("100cc", 1.0, "Normal")`, `("150cc", 1.35, "Rapide")`.

**`__init__` (lignes 31-55)** : tous les attributs du jeu :

| Attribut | Valeur au départ | Rôle |
|---|---|---|
| `state` | `GameState.MENU` | écran actuel |
| `selected_circuit` | `0` | numéro du circuit choisi |
| `circuit_names` | `["Grand Prix", "Lac gelé"]` | noms pour le menu, construits à partir de `CIRCUITS` |
| `circuit` | `None` | objet `Circuit`, créé seulement au lancement d'une course |
| `cars` | `{}` | voitures des joueurs |
| `race` | `None` | objet `RaceProgress` (tours, checkpoints, vainqueur) |
| `car_colors` | `{1: rose, 2: cyan}` | couleurs choisies |
| `cc_index` | `1` | cylindrée choisie (1 = 100cc) |
| `race_frames` | `0` | chronomètre, en images |
| `countdown` | `0` | images restantes du compte à rebours |
| `paused` | `False` | pause |
| `respawn_angles` | `{}` | orientation de chaque voiture à son dernier checkpoint |

**Les 3 `@property` (lignes 57-70)** : ce sont des méthodes qu'on utilise **comme des attributs, sans parenthèses** :
- `model.cc_label` → `"100cc"` ;
- `model.car_acceleration` → `0.07 × 1.0 = 0.07` en 100cc (0.049 en 50cc, 0.0945 en 150cc) ;
- `model.race_time` → `race_frames / 60`, en secondes.

**Méthodes du menu :**
- `set_color(player, index)` (72-76) : choisit une couleur au clic, **sauf si l'autre joueur l'a déjà**.
- `change_color(player, direction)` (78-86) : couleur suivante (+1) ou précédente (-1), en sautant celle de l'adversaire. Le `% len(CAR_COLORS)` fait revenir au début après la dernière.
- `change_cc(direction)` (88-90) : `cc_index = (cc_index + direction) % 3`.
- `change_circuit(direction)` (92-96) : même principe avec les circuits.

**`load_circuit` (lignes 98-113)**, méthode très importante, qui prépare une course neuve :
1. `self.circuit = create_circuit(self.selected_circuit)` : construit la grille de cases à partir du plan ;
2. `self.race = RaceProgress(...)` : une progression vide (0 tour, aucun checkpoint) ;
3. `self.cars = {}` et `self.race_frames = 0` ;
4. pour chaque départ (`start_positions`) : `self.spawn_car(player, col, row)` et `respawn_angles[player] = 0.0` ;
5. `self.paused = False` ;
6. `self.start_countdown()`.

**`start_countdown` (115-122)** : `countdown = (3 + 1) × 60 = 240` images.

**`get_countdown_text` (124-131)** : renvoie `"3"`, `"2"`, `"1"`, `"GO !"` ou `""` selon `countdown`.

**`spawn_car(player, col, row)` (133-148)** : `self.cars[player] = Car(col, row, couleur, accélération)`. **Crée une NOUVELLE voiture**, donc à l'arrêt.

**`update` (lignes 150-194)**, le cœur des règles, appelé à chaque image par le contrôleur :

| Lignes | Ce qui se passe |
|---|---|
| 152-154 | Si on n'est pas en course : on ne fait rien. |
| 156-157 | S'il y a un vainqueur ou si c'est en pause : on ne fait rien. |
| 158-159 | On diminue `countdown` de 1. |
| 161-162 | Tant que `countdown > 60` (pendant 3, 2, 1) : on s'arrête là, les voitures attendent. |
| 164 | `race_frames += 1` : le chronomètre avance. |
| 165 | Boucle sur chaque joueur et sa voiture. |
| 168 | `tile = circuit.get_tile_at_pixel(car.x, car.y)` : la case **sous le centre** de la voiture. |
| 170-176 | Si c'est `None` (hors de la carte) ou un `VoidTile` : on recrée la voiture au **dernier checkpoint** (`spawn_car`), on lui remet l'orientation retenue, puis `continue` passe au joueur suivant. |
| 178-179 | `race.register_tile(player, tile)` : la progression regarde si cette case est un checkpoint ou l'arrivée. |
| 180-184 | Si un nouveau checkpoint vient d'être validé : on retient l'angle de la voiture, arrondi au quart de tour (`round(angle / 90) * 90`). |
| 185-187 | S'il y a maintenant un vainqueur : `break` arrête la boucle. |
| 189-191 | Si la case est un `BoostTile` : `boost = tile.boost` (0.25), sinon 0. |
| 193-194 | `car.update_position(tile.traction, tile.grip, tile.drift_friction, boost)` : **la voiture bouge, avec les propriétés du terrain sous elle.** |

### 3.6 Les 6 classes de cases (`model/*_tile.py`)

Elles ont toutes la même forme. Exemple de `GrassTile` (`model/grass_tile.py`) :

```python
class GrassTile:
    def __init__(self, col: int, row: int):
        self.col = col                 # numéro de colonne (pas des pixels)
        self.row = row                 # numéro de ligne
        self.sprite = None             # l'image sera créée plus tard
        self.traction = 0.6            # efficacité du moteur et des freins (1 = route)
        self.grip = 0.05               # seuil de dérapage (petit = dérape facilement)
        self.drift_friction = 0.02     # freinage de la glissade sur le côté

    def get_sprite(self, tile_size=TILE_SIZE):
        if self.sprite and self.sprite.get_width() == tile_size:
            return self.sprite         # déjà créée : on la réutilise
        surface = pygame.Surface((tile_size, tile_size))
        surface.fill((40, 150, 60))    # vert
        pygame.draw.rect(surface, (30, 120, 45), surface.get_rect(), 2)   # contour
        self.sprite = surface          # on la garde pour la prochaine fois
        return self.sprite
```

**Valeurs de chaque terrain** (à connaître) :

| Terrain | Classe | traction | grip | drift_friction | En plus |
|---|---|---|---|---|---|
| Route | `RoadTile` | 1.0 | 0.10 | 0.03 | `start_player`, `checkpoint_id`, `is_finish` |
| Boost | `BoostTile` | 1.0 | 0.10 | 0.03 | `boost = 0.25` |
| Herbe | `GrassTile` | 0.6 | 0.05 | 0.02 | |
| Terre | `DirtTile` | 0.6 | 0.03 | 0.012 | |
| Glace | `IceTile` | 0.4 | 0.002 | 0.001 | |
| Vide | `VoidTile` | — | — | — | aucune propriété physique : on n'y roule jamais |

**`RoadTile`** a 3 attributs de plus, qui sont des arguments **facultatifs** du constructeur :
- `start_player` : `None`, ou 1 / 2 si c'est une case de départ ;
- `checkpoint_id` : `None`, ou 1 / 2 / 3 si c'est un checkpoint ;
- `is_finish` : `True` si c'est la ligne d'arrivée.

**`get_sprite` crée l'image une seule fois.** Au premier appel, `self.sprite` vaut `None` : on dessine l'image et on la range dans `self.sprite`. Aux appels suivants, on la renvoie directement. On évite ainsi de redessiner 192 cases 60 fois par seconde.

### 3.7 `model/circuit.py` (162 lignes) : la grille

- **Ligne 11** : `Tile = RoadTile | GrassTile | ...` ne crée **pas** de classe. C'est juste un nom qui veut dire « une case est l'un de ces types », utilisé dans les indications de type (`-> Tile | None`).
- **`Circuit.__init__(grid, name, lap_count)` (17-41)** :
  - range `name`, `lap_count`, `grid`, `rows = 12` et `cols = 16` ;
  - parcourt **toutes** les cases ; pour chaque `RoadTile` (les autres types n'ont pas ces attributs, d'où le test `isinstance` ligne 32) :
    - si `start_player` n'est pas `None` → `start_positions[joueur] = (col, row)` ;
    - si `checkpoint_id` n'est pas `None` → ajoute le numéro à `checkpoint_ids`, **une seule fois** (un checkpoint fait 2 cases de large).
- **`get_tile(col, row)` (43-49)** : renvoie `self.grid[row][col]`, ou `None` si c'est en dehors de la grille. **Attention à l'ordre : la méthode prend `(col, row)`, mais la liste s'indexe `[row][col]`.**
- **`get_tile_at_pixel(px, py)` (51-57)** : convertit des pixels en case avec `//`, puis appelle `get_tile`. Par exemple, `(150, 100)` donne la case colonne 2, ligne 1. `(-1, 100)` donne `None` (hors carte).
- **`CIRCUIT_1` (77-90)** et **`CIRCUIT_2` (94-107)** : les plans.
- **`CIRCUITS` (110-113)** : la liste `[("Grand Prix", CIRCUIT_1), ("Lac gelé", CIRCUIT_2)]`.
- **`CHECKPOINT_LETTERS` (116)** : `{"A": 1, "B": 2, "C": 3}`.
- **`create_circuit(index)` (125-162)** : deux boucles `for` avec `enumerate` (la ligne, puis chaque lettre), un grand `if / elif` qui crée la bonne case, et un `raise ValueError` si une lettre est inconnue. À la fin : `return Circuit(grid, name)`.

**Le circuit « Grand Prix », relevé par le code :**
- départs : J1 en `(4, 2)`, J2 en `(4, 3)` ;
- arrivée : `(5, 2)` et `(5, 3)` ;
- C1 (`A`) : `(12, 5)` et `(13, 5)`, à droite ;
- C2 (`B`) : `(10, 8)` et `(10, 9)`, en bas ;
- C3 (`C`) : `(1, 5)` et `(2, 5)`, à gauche.

Le tour se fait donc dans le sens des aiguilles d'une montre : vers la droite en haut, on descend à droite, vers la gauche en bas, puis on remonte à gauche.

### 3.8 `model/race_progress.py` (87 lignes) : les règles de la course

Cette classe ne lit pas le clavier et ne dessine rien. Elle reçoit une case et met à jour la progression.

**`__init__(start_positions, checkpoint_count, lap_count)` (11-42)**, pour chaque joueur :
- `passed_checkpoints[joueur] = []` ;
- `laps[joueur] = 0` ;
- `last_checkpoint[joueur] = sa case de départ` ;
- et `winner = None`.

**`register_tile(player, tile)` (44-87)** :
1. S'il y a déjà un vainqueur, ou si ce n'est pas une route : on ne fait rien.
2. `passed = self.passed_checkpoints[player]`.
3. **Si la case est un checkpoint** : on ne le valide que si c'est **le suivant dans l'ordre**, c'est-à-dire si `checkpoint_id == len(passed) + 1` :
   - avec `[]`, on attend C1 ; avec `[1]`, on attend C2 ; avec `[1, 2]`, on attend C3 ;
   - si c'est le bon : `passed.append(...)` et `last_checkpoint[player] = (col, row)`.
4. **Sinon, si c'est l'arrivée** et que **les 3 checkpoints** sont faits (`len(passed) == checkpoint_count`) :
   - `laps[player] += 1` ;
   - on **vide** la liste des checkpoints, pour imposer de les refaire au tour suivant (et pour ne pas compter un tour à chaque image passée sur la ligne) ;
   - si `laps[player] == lap_count` → `winner = player`.

Ces règles sont vérifiées par les tests de `tests/test_checkpoints.py` : sauter C1 empêche de valider C2, rester sur un checkpoint ne compte qu'une fois, l'arrivée sans les checkpoints ne compte pas, les joueurs sont indépendants, le premier arrivé gagne.

### 3.9 `model/car.py` (213 lignes) : la voiture

La physique est expliquée en détail dans la partie 5. Les attributs (`__init__`, lignes 14-37) :

| Ligne | Attribut | Valeur au départ | Signification |
|---|---|---|---|
| 19 | `base_acceleration` | 0.07 (100cc) | puissance du moteur |
| 21-22 | `x`, `y` | centre de la case de départ | position en pixels |
| 25-26 | `vx`, `vy` | 0.0 | vitesse en pixels par image, dans le repère de l'écran |
| 27 | `acceleration` | 0.0 | commande de cette image (+ accélère, − freine) |
| 29 | `angle` | 0.0 | orientation de la voiture en degrés (0 = vers la droite) |
| 31 | `steering_angle` | 0.0 | angle des roues (entre −30 et +30) |
| 33 | `steering_input` | 0 | commande de direction : −1 gauche, 1 droite, 0 rien |
| 35 | `drifting` | False | la voiture dérape-t-elle ? |
| 36 | `color` | couleur du joueur | |
| 37 | `sprite` | image construite par `build_sprite()` | |

Les méthodes :
- `accelerate()` (39) : `self.acceleration = base_acceleration` ;
- `brake()` (44) : `self.acceleration = -base_acceleration`. Cela ralentit, puis fait reculer ;
- `turn_left()` (49) : `steering_input = -1` ; `turn_right()` (53) : `steering_input = 1`.

**Ces 4 méthodes ne déplacent pas la voiture.** Elles enregistrent une **demande**, qui sera utilisée dans `update_position`, puis remise à zéro.

La suite :
- `get_local_speed()` (57) et `set_local_speed()` (75) : conversion entre « vitesse écran » et « vitesse voiture » (partie 5) ;
- `update_steering()` (83), `update_drift()` (102), `update_position()` (132) : la physique (partie 5) ;
- `build_sprite()` (190) : dessine la voiture (roues, carrosserie, pare-brise) dans une petite image transparente ;
- `get_rotated_sprite()` (207) : tourne l'image selon `angle`, et renvoie l'image et sa position, centrée sur `(x, y)`.

### 3.10 `view/game_view.py` (372 lignes) : l'affichage

**Fonctions en dehors de la classe (lignes 23-51)** : `color_rects`, `cc_rects`, `menu_button_rects` et `circuit_rects` renvoient les **rectangles cliquables**. Elles servent à la vue (pour dessiner) **et** au contrôleur (pour les clics) : les deux sont donc toujours alignés.

**`GameView.__init__` (57-78)** : garde l'écran, crée les polices, calcule `reference_speed = 0.07 / 0.015 ≈ 4.67` (la vitesse qui correspond à 180 km/h), et charge l'image de fond du menu.

**`draw(model)` (80-91)** : efface l'écran, appelle `_draw_menu`, `_draw_circuit_selection` ou `_draw_racing` selon `model.state`, puis `pygame.display.flip()` affiche tout d'un coup.

**`_draw_racing(model)` (200-229)**, dans cet ordre (ce qui est dessiné en dernier passe par-dessus) :
1. toutes les cases (`_draw_tile`) ;
2. les voitures (`car.get_rotated_sprite()` puis `blit`) ;
3. le HUD (`_draw_hud`) ;
4. le compte à rebours en gros ;
5. le panneau du vainqueur (`_draw_winner`), ou celui de pause (`_draw_pause`).

**`_draw_hud(model)` (253-313)** : chronomètre en haut au centre ; pour chaque joueur, un panneau en haut (nom, tour, checkpoints) et un compteur en bas. La vitesse en km/h est calculée lignes 289-290 :

```python
raw = math.hypot(car.vx, car.vy)               # norme de la vitesse, en pixels par image
kmh = int(raw / self.reference_speed * 180)    # règle de trois : 4.67 px/image = 180 km/h
```

Le badge affiche `"DRIFT!"` si `car.drifting`, sinon la cylindrée.

**`_draw_tile(tile)` (331-…)** : place l'image de la case à `(col × 64, row × 64)`, puis, si c'est une route, dessine le damier d'arrivée, le cadre `C1`/`C2`/`C3` des checkpoints, ou le cadre du départ.

---

## 4. Une image du jeu suivie pas à pas, avec de vrais nombres

**Situation** : circuit « Grand Prix », 100cc, le joueur 1 maintient Z, juste après le « GO ! ».

**Au départ** (`load_circuit` → `spawn_car(1, 4, 2)` → `Car(4, 2, ...)`) :
- `x = 4 × 64 + 32 = 288`, `y = 2 × 64 + 32 = 160` ;
- `vx = vy = 0`, `angle = 0` (vers la droite).

**Une image** :

1. **`GameController.run`** appelle `handle_events()`. Aucun événement (Z est maintenue, mais pas « nouvellement enfoncée »).
2. **`GameController.update`** : état `RACING`, pas de vainqueur. Pour le joueur 1 :
   - `get_inputs(1)` renvoie `{"accelerate": True, "brake": False, "left": False, "right": False}` ;
   - `apply_input` appelle `car.accelerate()`, donc `car.acceleration = 0.07`.
3. **`GameModel.update`** :
   - `countdown` diminue, la course a démarré, `race_frames += 1` ;
   - `get_tile_at_pixel(288, 160)` : `288 // 64 = 4`, `160 // 64 = 2` → la case `(4, 2)`, une `RoadTile` (le départ) ;
   - ce n'est pas du vide → `register_tile` : ni checkpoint, ni arrivée → rien ;
   - ce n'est pas un boost → `boost = 0` ;
   - `car.update_position(1.0, 0.10, 0.03, 0.0)`.
4. **`Car.update_position`** :
   - `update_steering()` : pas de direction demandée, les roues restent à 0° ;
   - rotation : roues droites, donc l'angle ne change pas ;
   - `forward = 0`, `side = 0` → pas de dérapage ;
   - accélération : `forward = 0 + 0.07 × 1.0 = 0.07` ;
   - frottement de l'air : `forward = 0.07 × (1 − 0.015) = 0.06895` ;
   - retour au repère de l'écran : `vx = 0.06895`, `vy = 0` ;
   - déplacement : `x = 288 + 0.06895 = 288.069` ;
   - remise à zéro : `acceleration = 0`, `steering_input = 0`.
5. **`GameController.render`** → `view.draw(model)` → `_draw_racing` : cases, voitures, HUD → `flip()`.
6. **`clock.tick(60)`** attend la fin du 60e de seconde.

**Les 5 premières images**, mesurées avec le vrai code :

| Image | `x` | `vx` (px/image) |
|---|---|---|
| 1 | 288.0689 | 0.06895 |
| 2 | 288.2058 | 0.13687 |
| 3 | 288.4096 | 0.20376 |
| 4 | 288.6792 | 0.26966 |
| 5 | 289.0138 | 0.33456 |

**Le compte à rebours**, mesuré :
- `load_circuit` met `countdown = 240` ;
- `"3"` est affiché pendant les images 1 à 59, `"2"` à partir de l'image 60, `"1"` à partir de 120, `"GO !"` à partir de 180, puis plus rien à partir de 240 ;
- **la voiture peut bouger à partir de l'image 180**, c'est-à-dire dès que `"GO !"` s'affiche ;
- le chronomètre (`race_frames`) commence aussi à compter à l'image 180.

---

## 5. La physique de la voiture expliquée simplement

Tout se passe dans `update_position` (`car.py`, lignes 132-188), une fois par image. La voiture garde sa vitesse dans le repère de l'écran (`vx`, `vy`), mais pour les calculs, il est plus simple de la regarder **depuis la voiture** :
- `forward` : vitesse **vers l'avant** (négative en marche arrière) ;
- `side` : vitesse **sur le côté** (positive vers la droite de la voiture).

`get_local_speed()` passe de `(vx, vy)` à `(forward, side)`, et `set_local_speed()` fait l'inverse. Les formules avec `cos` et `sin` sont des **projections** : elles mesurent quelle partie de la vitesse va dans la direction de la voiture, et quelle partie va sur le côté. Si `angle = 0` (voiture vers la droite), `forward = vx` et `side = vy`.

**Les 5 étapes de `update_position` :**

| Étape | Lignes | Ce qui se passe | En mots simples |
|---|---|---|---|
| 0 | 148 | `update_steering()` | Les roues braquent de 2,5° par image tant qu'on tient la touche, jusqu'à 30° (atteint en 12 images). Quand on lâche, elles reviennent au centre de 4° par image (8 images depuis 30°). |
| 1 | 154-157 | `turn = forward × tan(steering_angle)`, puis `angle += degrees(turn / 40)` | La voiture **pivote**, d'autant plus vite qu'elle roule vite et que les roues sont braquées. À l'arrêt, elle ne tourne pas. En marche arrière, `forward < 0`, donc elle tourne dans l'autre sens, comme une vraie voiture. À pleine vitesse sur la route, roues à 30°, elle tourne de **3,8° par image**. |
| 2 | 161-163 | On recalcule `(forward, side)`, puis `side = update_drift(side, grip, drift_friction)` | La voiture a pivoté, mais sa vitesse n'a pas encore tourné : une partie de la vitesse est maintenant **sur le côté**. Si cette partie est **plus petite que `grip`**, les pneus l'annulent : la voiture **adhère** (`drifting = False`, `side = 0`). Sinon, elle **dérape** (`drifting = True`), et `side` diminue seulement de `drift_friction`. Sur la glace, `grip = 0.002` : elle dérape presque toujours. |
| 3 | 167-170 | `forward += acceleration × traction`, puis `forward += boost` | Le moteur pousse vers l'avant. La `traction` du terrain réduit son effet : 100 % sur la route, 60 % sur l'herbe, 40 % sur la glace. Une case de boost ajoute 0,25 par image. |
| 4 | 174-178 | `forward *= 0.985`, `side *= 0.985`. Si la vitesse est très petite et qu'on n'accélère pas → `forward = 0` | L'air enlève 1,5 % de la vitesse à chaque image. C'est ce qui crée une **vitesse maximale** : quand ce que le moteur ajoute est égal à ce que l'air enlève, la vitesse ne monte plus. |
| 5 | 182-188 | `set_local_speed(...)`, puis `x += vx`, `y += vy`, et les commandes remises à 0 | La voiture se déplace. Les commandes ne valent que pour une image : c'est pour ça qu'il faut **maintenir** la touche. |

**Vitesses maximales**, mesurées avec le vrai code (en px/image, et le chiffre affiché dans le jeu) :

| Cylindrée | Route | Herbe | Terre | Glace |
|---|---|---|---|---|
| 50cc | 3.22 → 124 km/h | 1.93 → 74 km/h | 1.93 → 74 km/h | 1.29 → 49 km/h |
| 100cc | 4.60 → **177 km/h** | 2.76 → 106 km/h | 2.76 → 106 km/h | 1.84 → 70 km/h |
| 150cc | 6.21 → 239 km/h | 3.72 → 143 km/h | 3.72 → 143 km/h | 2.48 → 95 km/h |

Formule : `vitesse max = accélération × traction × 0,985 / 0,015`. Par exemple, en 100cc sur la route : `0.07 × 1 × 0.985 / 0.015 ≈ 4.60`.

Dans tous les cas, il faut **153 images (2,5 s)** pour atteindre 90 % de la vitesse maximale.

L'herbe et la terre ont la même traction (0.6), donc la même vitesse maximale. La différence est le `grip` : on dérape plus facilement sur la terre (0.03) que sur l'herbe (0.05).

**Après un checkpoint**, `respawn_angles` retient l'angle de la voiture **arrondi au quart de tour** : `round(37 / 90) × 90 = 0`, `round(100 / 90) × 90 = 90`, `round(−80 / 90) × 90 = −90`. Après une chute, la voiture repart bien droite, dans le sens de la course.

---

## 6. Où est stockée chaque information ?

Format : **classe.attribut** — fichier : ligne de création — qui le modifie.

### La voiture (`model/car.py`)

| Information | Où | Modifié par |
|---|---|---|
| Position | `Car.x`, `Car.y` — `car.py:21-22` | `update_position` (ligne 183-184) |
| Vitesse (écran) | `Car.vx`, `Car.vy` — `car.py:25-26` | `set_local_speed` (lignes 80-81) |
| Vitesse avant / côté | pas stockée : calculée par `get_local_speed()` | — |
| Vitesse en km/h | pas stockée : calculée dans `_draw_hud` — `game_view.py:289-290` | — |
| Orientation | `Car.angle` — `car.py:29` | `update_position` (ligne 157), et `GameModel.update` après une chute (ligne 174) |
| Angle des roues | `Car.steering_angle` — `car.py:31` | `update_steering` |
| Commande d'accélération | `Car.acceleration` — `car.py:27` | `accelerate`, `brake` ; remise à 0 ligne 187 |
| Commande de direction | `Car.steering_input` — `car.py:33` | `turn_left`, `turn_right` ; remise à 0 lignes 100 et 188 |
| Puissance du moteur | `Car.base_acceleration` — `car.py:19` | fixée à la création, d'après `GameModel.car_acceleration` |
| Dérapage | `Car.drifting` — `car.py:35` | `update_drift` (ligne 121) |
| Couleur | `Car.color` — `car.py:36` | fixée à la création, d'après `GameModel.car_colors` |
| Image | `Car.sprite` — `car.py:37` | créée une fois par `build_sprite` |

### Le circuit et les cases

| Information | Où |
|---|---|
| Position d'une case (un « bloc ») | `tile.col`, `tile.row` — dans le `__init__` de chaque classe de case (ligne 11-12) |
| Position d'une case en pixels | pas stockée : `col × TILE_SIZE`, calculée dans `_draw_tile` (`game_view.py:333`) |
| Toutes les cases | `Circuit.grid` — `circuit.py:23`, accès `grid[row][col]` |
| Propriétés d'un terrain | `tile.traction`, `tile.grip`, `tile.drift_friction` — lignes 17-21 de chaque fichier de case |
| Force du boost | `BoostTile.boost` — `boost_tile.py:23` |
| Départ, checkpoint, arrivée | `RoadTile.start_player`, `checkpoint_id`, `is_finish` — `road_tile.py:17-21` |
| Liste des départs | `Circuit.start_positions` — `circuit.py:28` (rempli lignes 35-37) |
| Liste des checkpoints | `Circuit.checkpoint_ids` — `circuit.py:29` |
| Nom et nombre de tours du circuit | `Circuit.name`, `Circuit.lap_count` — `circuit.py:20-21` |
| Plan en texte | `CIRCUIT_1`, `CIRCUIT_2` — `circuit.py:77` et `94` |
| Liste des circuits | `CIRCUITS` — `circuit.py:110` |

### La course (`model/race_progress.py`)

| Information | Où |
|---|---|
| Checkpoints validés dans le tour | `RaceProgress.passed_checkpoints` — ligne 29 |
| Tours terminés | `RaceProgress.laps` — ligne 31 |
| Case de retour après une chute | `RaceProgress.last_checkpoint` — ligne 33 |
| Vainqueur | `RaceProgress.winner` — ligne 35 |
| Nombre de checkpoints et de tours | `RaceProgress.checkpoint_count`, `lap_count` — lignes 26-27 |

### Le jeu (`model/game_model.py`)

| Information | Où |
|---|---|
| Écran actuel | `GameModel.state` — ligne 33 |
| Circuit choisi / chargé | `selected_circuit` (35), `circuit` (41) |
| Voitures | `GameModel.cars` — ligne 43 |
| Progression | `GameModel.race` — ligne 44 |
| Couleurs choisies | `GameModel.car_colors` — ligne 46 |
| Cylindrée | `GameModel.cc_index` — ligne 47, et `CC_MODES` ligne 21 |
| Chronomètre | `GameModel.race_frames` — ligne 49 (en secondes : `race_time`) |
| Compte à rebours | `GameModel.countdown` — ligne 51 |
| Pause | `GameModel.paused` — ligne 53 |
| Orientation de retour | `GameModel.respawn_angles` — ligne 55 |

### Le contrôle et l'affichage

| Information | Où |
|---|---|
| Touches des joueurs | `MAPPING_P1`, `MAPPING_P2` — `input_handler.py:5` et `13` |
| Fenêtre | `GameController.screen` — `game_controller.py:20` |
| Le jeu tourne-t-il ? | `GameController.running` — ligne 27 |
| Polices, image de fond | attributs de `GameView` — `game_view.py:61-78` |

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
    │   ├── GameView(screen)   → polices, image de fond
    │   └── InputHandler()
    └── controller.run()                          ← boucle, 60 fois par seconde :
        ├── handle_events()
        │   ├── QUIT              → quit()
        │   ├── KEYDOWN           → handle_keydown(touche)
        │   │                        → handle_menu_key / handle_circuit_key / handle_racing_key
        │   └── MOUSEBUTTONDOWN   → handle_mouse_click(position)
        ├── update()                              ← ne fait rien hors course
        │   ├── pour chaque joueur : get_inputs(joueur) → apply_input(voiture, touches)
        │   │                        → accelerate / brake / turn_left / turn_right
        │   └── model.update()
        │       ├── circuit.get_tile_at_pixel(x, y) → get_tile(col, row)
        │       ├── si vide : spawn_car(...) → Car(...) → build_sprite()
        │       ├── race.register_tile(joueur, case)
        │       └── car.update_position(traction, grip, drift_friction, boost)
        │           ├── update_steering()
        │           ├── get_local_speed()  (2 fois)
        │           ├── update_drift(...)
        │           └── set_local_speed(...)
        ├── render() → view.draw(model)
        │   ├── _draw_menu / _draw_circuit_selection / _draw_racing
        │   │   └── _draw_racing : _draw_tile → tile.get_sprite()
        │   │                      car.get_rotated_sprite()
        │   │                      _draw_hud, _draw_winner ou _draw_pause
        │   └── pygame.display.flip()
        └── clock.tick(60)
```

### Méthode par méthode

| Méthode | Appelée par | Quand | Combien de fois |
|---|---|---|---|
| `GameController.__init__` | `main` | au lancement | 1 fois |
| `GameModel.__init__`, `GameView.__init__` | `GameController.__init__` | au lancement | 1 fois |
| `run` | `main` | au lancement | 1 fois (elle contient la boucle) |
| `handle_events`, `update`, `render` | `run` | à chaque image | 60 fois par seconde |
| `handle_keydown` | `handle_events` | quand une touche **vient d'être** enfoncée | 1 fois par appui |
| `get_inputs`, `apply_input` | `GameController.update` | à chaque image **de course**, pour chaque joueur | 2 × 60 par seconde |
| `accelerate`, `brake`, `turn_left`, `turn_right` | `apply_input` | à chaque image où la touche est **maintenue** | |
| `GameModel.update` | `GameController.update` | à chaque image de course | |
| `update_position` | `GameModel.update` | à chaque image, pour chaque voiture, après le compte à rebours, si elle n'est pas dans le vide | |
| `update_steering`, `update_drift`, `get_local_speed`, `set_local_speed` | `update_position` | à chaque `update_position` | |
| `register_tile` | `GameModel.update` | à chaque image, pour chaque voiture | |
| `load_circuit` | `handle_circuit_key` (Entrée), `handle_circuit_click`, `handle_racing_key` (Entrée après victoire) | au début de chaque course | 1 fois par course |
| `create_circuit`, `Circuit.__init__`, `RaceProgress.__init__`, `start_countdown` | `load_circuit` | au début de chaque course | |
| `spawn_car` → `Car.__init__` → `build_sprite` | `load_circuit`, et `GameModel.update` | au départ, **et à chaque chute dans le vide** | |
| `get_sprite` d'une case | `_draw_tile` | à chaque image, mais l'image n'est **créée qu'au premier appel** | |
| `get_rotated_sprite` | `_draw_racing` | à chaque image, pour chaque voiture | |
| `get_countdown_text` | `_draw_racing` | à chaque image de course | |
| `set_color`, `cc_index = ...` | `handle_menu_click` | clic dans le menu | |
| `change_color`, `change_cc` | `handle_menu_key` | touches du menu | |
| `change_circuit` | `handle_circuit_key` | flèches dans la sélection | |
| `quit` | `handle_events`, `handle_menu_key`, `handle_menu_click` | croix, Échap au menu, bouton QUITTER | |

---

## 8. Exercices de code en direct, pas à pas

**Comment t'entraîner** : lis seulement « Ce qu'on te demande » et essaie **seul**, chronomètre en main. Puis compare avec la solution. Après chaque exercice, tape `git restore .` pour revenir au code d'origine. Pour un nouveau fichier créé, supprime-le aussi.

**La démarche à suivre pour TOUTE modification :**
1. **Quelle donnée ?** Faut-il un nouvel attribut, ou changer une valeur existante ?
2. **Dans quelle classe ?** Données et règles dans le **modèle**, dessin dans la **vue**, touches dans le **contrôleur**.
3. **Où l'initialiser ?** En général dans un `__init__`, ou dans `load_circuit` si ça doit repartir à zéro à chaque course.
4. **Où la modifier ?** En général dans `GameModel.update`, ou dans une méthode du contrôleur pour une touche.
5. **Où l'afficher ?** Dans `_draw_hud`, `_draw_winner`…
6. **Tester** : `python main.py`.

Les exercices 8.1 à 8.11 ont été testés sur une copie du projet.

---

### 8.1 Changer le nombre de tours (1 min)

**Ce qu'on te demande** : la course se joue en 5 tours au lieu de 3.

**Solution** : `constants.py`, ligne 28 :

```python
RACE_LAPS = 5  # nombre de tours pour gagner
```

**Pourquoi ça suffit** : `Circuit.__init__` utilise `RACE_LAPS` comme valeur par défaut de `lap_count`. `load_circuit` transmet `circuit.lap_count` à `RaceProgress`, et le HUD affiche `race.lap_count`.

**Variante, 5 tours pour un seul circuit** : dans `create_circuit` (`circuit.py`, ligne 162), remplacer `return Circuit(grid, name)` par :

```python
if index == 1:
    return Circuit(grid, name, 5)
return Circuit(grid, name)
```

---

### 8.2 Changer les propriétés d'un terrain existant (1 min)

**Ce qu'on te demande** : rendre la glace encore plus glissante, ou l'herbe plus lente.

**Solution** : dans `model/ice_tile.py`, lignes 17 à 21, baisser `traction` (moteur moins efficace) et `grip` (dérape plus facilement), par exemple `self.traction = 0.2`. Pour l'herbe : `model/grass_tile.py`, ligne 17, `self.traction = 0.3`.

**Pourquoi ça marche** : `GameModel.update` (ligne 193) passe `tile.traction`, `tile.grip` et `tile.drift_friction` à `update_position`.

---

### 8.3 Instancier un terrain avec d'autres propriétés, sans nouvelle classe (3 min)

**Ce qu'on te demande** : « Comment créer un terrain avec des propriétés différentes des terrains actuels ? »

**Idée** : `traction`, `grip` et `drift_friction` sont des **attributs d'instance**. On peut créer une case normale, puis changer ses attributs, et la mettre dans la grille.

**Solution** : dans `GameModel.load_circuit` (`game_model.py`), juste après la ligne 100 `self.circuit = create_circuit(self.selected_circuit)` :

```python
        # Une case d'herbe très collante en colonne 7, ligne 2 (sur la ligne droite du départ)
        herbe_collante = GrassTile(7, 2)
        herbe_collante.traction = 0.2
        herbe_collante.grip = 0.01
        self.circuit.grid[2][7] = herbe_collante     # grid[ligne][colonne]
```

Et en haut du fichier : `from model.grass_tile import GrassTile`.

**Attention aux deux pièges** :
- les numéros passés à `GrassTile(7, 2)` doivent être **les mêmes** que la place dans la grille : sinon, la case sera dessinée à un endroit et agira à un autre ;
- la grille s'indexe `[ligne][colonne]`, donc `grid[2][7]`.

**À dire à l'oral** : « Comme les propriétés sont des attributs d'instance, deux cases d'herbe peuvent avoir des valeurs différentes. Le modèle lit simplement `tile.traction` et ne regarde pas le type de la case. »

---

### 8.4 Créer un nouveau type de terrain : la boue (5 min)

**Ce qu'on te demande** : ajouter un terrain « boue », très lent, qu'on peut placer dans un circuit.

**Étape 1** : créer `model/mud_tile.py` en **copiant** `model/grass_tile.py` (Ctrl+C / Ctrl+V du fichier dans VS Code), puis modifier :

```python
class MudTile:
    """Boue : très faible traction."""

    def __init__(self, col: int, row: int):
        self.col = col
        self.row = row
        self.sprite: pygame.Surface | None = None
        self.traction = 0.3
        self.grip = 0.02
        self.drift_friction = 0.02

    def get_sprite(self, tile_size: int = TILE_SIZE) -> pygame.Surface:
        if self.sprite and self.sprite.get_width() == tile_size:
            return self.sprite
        surface = pygame.Surface((tile_size, tile_size))
        surface.fill((110, 75, 40))          # marron
        pygame.draw.rect(surface, (85, 55, 30), surface.get_rect(), 2)
        self.sprite = surface
        return self.sprite
```

**Étape 2** : dans `model/circuit.py`, en haut, ajouter l'import :

```python
from model.mud_tile import MudTile
```

**Étape 3** : ligne 11, ajouter le type :

```python
Tile = RoadTile | GrassTile | IceTile | DirtTile | VoidTile | BoostTile | MudTile
```

**Étape 4** : dans `create_circuit`, avant `elif letter == "P":` (ligne 154), ajouter :

```python
            elif letter == "M":
                grid_row.append(MudTile(col, row))
```

**Étape 5** : placer des `M` dans un plan, par exemple dans `CIRCUIT_1`, ligne 80 :

```python
    "GRRR1FRMRRPRRRGG",
```

**Pourquoi rien d'autre n'est à changer** : `GameModel.update` lit `tile.traction`, `tile.grip` et `tile.drift_friction` ; la vue appelle `tile.get_sprite()`. La nouvelle classe a ces mêmes attributs et cette même méthode.

---

### 8.5 Limiter la vitesse maximale (3 min)

**Ce qu'on te demande** : la voiture ne doit jamais dépasser une vitesse donnée.

**Étape 1** : `constants.py`, après la ligne 19 :

```python
CAR_MAX_SPEED = 3.0
```

**Étape 2** : `model/car.py`, ajouter `CAR_MAX_SPEED` dans l'import en haut (lignes 3-8).

**Étape 3** : dans `update_position`, juste après la ligne 175 (`side *= 1 - CAR_AIR_FRICTION`) :

```python
        forward = max(-CAR_MAX_SPEED, min(CAR_MAX_SPEED, forward))
```

**Explication** : `min(3.0, forward)` empêche de dépasser 3,0, et `max(-3.0, ...)` limite aussi la marche arrière. C'est la même technique que pour limiter `steering_angle` (lignes 97-98).

---

### 8.6 Compter et afficher les chutes de chaque joueur (5 min)

**Ce qu'on te demande** : afficher dans le HUD combien de fois chaque joueur est tombé dans le vide.

**Étape 1, la donnée** : dans `GameModel.__init__`, après la ligne 55 :

```python
        # Nombre de chutes dans le vide de chaque joueur
        self.falls: dict[int, int] = {}
```

**Étape 2, remise à zéro à chaque course** : dans `load_circuit`, dans la boucle, après la ligne 111 (`self.respawn_angles[player] = 0.0`) :

```python
            self.falls[player] = 0
```

**Étape 3, compter** : dans `update`, dans le `if` du vide, juste après `self.spawn_car(player, col, row)` (ligne 172) :

```python
                self.falls[player] += 1
```

**Étape 4, afficher** : dans `view/game_view.py`, `_draw_hud`, après la ligne 283 (`self.screen.blit(checks, ...)`) :

```python
            chutes = self.font_small.render(f"Chutes : {model.falls[player]}", True, COLOR_TEXT)
            self.screen.blit(chutes, (top.left + 140, top.top + 58))
```

**À dire à l'oral** : « La donnée va dans le modèle, l'affichage dans la vue. On la remet à zéro dans `load_circuit` pour que chaque course reparte à 0. »

---

### 8.7 Ajouter un circuit (5 min)

**Ce qu'on te demande** : ajouter un 3e circuit dans le menu.

**Étape 1** : dans `model/circuit.py`, après `CIRCUIT_2`, écrire un plan de **12 lignes de 16 lettres**, avec :
- un départ `1` et un départ `2` ;
- une arrivée `F` ;
- les checkpoints `A`, `B`, `C`, **dans l'ordre de la course** ;
- uniquement des lettres connues (sinon, `ValueError`).

Le plus rapide : copier `CIRCUIT_1` et changer quelques lettres :

```python
CIRCUIT_3 = [
    "GGGGGGGGGGGGGGGG",
    "GGGGGGGGGGGGGGGG",
    "GRRR1FRRRRPRRRGG",
    "GRRR2FRRRRPRRRGG",
    "GRRGIIIIIIIGRRGG",
    "GCCGGIIIIIGGAAGG",
    "GRRGGIIIIIGGRRGG",
    "GRRGGIIIIIGGRRGG",
    "GRRDDDDGRRBRRRGG",
    "GRRDDDDGRRBRRRGG",
    "GGGGGGGGGGGGGGGG",
    "GGGGGGGGGGGGGGGG",
]
```

**Étape 2** : l'ajouter dans `CIRCUITS` (ligne 110) :

```python
CIRCUITS = [
    ("Grand Prix", CIRCUIT_1),
    ("Lac gelé", CIRCUIT_2),
    ("Mon circuit", CIRCUIT_3),
]
```

**Pourquoi il apparaît tout seul dans le menu** : `GameModel.__init__` construit `circuit_names` en parcourant `CIRCUITS` ; `change_circuit` utilise `len(CIRCUITS)` ; `circuit_rects(count)` crée autant de boutons que de circuits.

---

### 8.8 Ajouter une touche pour revenir au dernier checkpoint (3 min)

**Ce qu'on te demande** : la touche R remet le joueur 1 à son dernier checkpoint.

**Solution** : dans `GameController.handle_racing_key` (`game_controller.py`), ajouter à la fin, après le `elif key == pygame.K_RETURN:` et son contenu :

```python
        elif key == pygame.K_r:
            if self.model.race is not None and self.model.race.winner is None:
                col, row = self.model.race.last_checkpoint[1]
                self.model.spawn_car(1, col, row)
                self.model.cars[1].angle = self.model.respawn_angles[1]
```

**Pourquoi dans `handle_racing_key`** : c'est une action **ponctuelle** (un appui = un retour), donc un événement `KEYDOWN`, comme la pause. Pour une action **continue** (accélérer), on passerait par `InputHandler`.

**Attention** : en AZERTY comme en QWERTY, R n'est pas utilisée par les joueurs, donc pas de conflit.

---

### 8.9 Afficher le temps du vainqueur (4 min)

**Ce qu'on te demande** : le panneau de victoire affiche aussi le temps de course.

**Étape 1** : `view/game_view.py`, ligne 315, ajouter un argument :

```python
    def _draw_winner(self, winner: int, race_time: float) -> None:
```

**Étape 2** : dans la même méthode, après l'affichage du titre (ligne 326) :

```python
        temps = self.font_small.render(f"Temps : {race_time:.2f} s", True, COLOR_TEXT)
        self.screen.blit(temps, temps.get_rect(center=(cx, cy + 2)))
```

`:.2f` affiche 2 chiffres après la virgule.

**Étape 3** : ligne 227, modifier l'appel :

```python
            self._draw_winner(model.race.winner, model.race_time)
```

**Pourquoi le temps ne bouge plus après la victoire** : `GameModel.update` s'arrête dès qu'il y a un vainqueur (ligne 156), donc `race_frames` n'augmente plus.

---

### 8.10 Ajouter une couleur ou une cylindrée (2 min)

**Ce qu'on te demande** : proposer une couleur de plus, ou une cylindrée « 200cc ».

**Couleur** : `game_model.py`, dans `CAR_COLORS` (lignes 11-18), ajouter `(255, 255, 255),  # Blanc`.

**Cylindrée** : dans `CC_MODES` (lignes 21-25), ajouter `("200cc", 1.7, "Extrême"),`.

**Pourquoi le menu suit tout seul** : `color_rects` et `cc_rects` utilisent `len(CAR_COLORS)` et `len(CC_MODES)` ; `change_cc` utilise `% len(CC_MODES)`.

---

### 8.11 Changer la durée du compte à rebours (1 min)

**Ce qu'on te demande** : un compte à rebours de 5 secondes.

**Solution** : `constants.py`, ligne 29 : `COUNTDOWN_SECONDS = 5`. `get_countdown_text` calcule le chiffre avec `(countdown - 1) // FPS` et affichera donc 5, 4, 3, 2, 1, puis GO !

---

### 8.12 Autres petites demandes possibles (à savoir où aller)

| Demande | Où modifier |
|---|---|
| Boost plus fort | `boost_tile.py`, ligne 23 : `self.boost = 0.5` |
| Changer les touches d'un joueur | `input_handler.py`, `MAPPING_P1` ou `MAPPING_P2` |
| Voiture plus grande | `constants.py`, `CAR_WIDTH` et `CAR_HEIGHT` |
| Voiture qui tourne plus serré | `constants.py`, réduire `CAR_WHEELBASE` ou augmenter `CAR_MAX_STEERING_ANGLE` |
| Voiture qui freine plus fort | `car.py`, `brake` : `self.acceleration = -2 * self.base_acceleration` |
| Couleur d'un terrain | `fill(...)` dans le `get_sprite` du fichier de la case |
| Changer la position de départ | déplacer `1` et `2` dans le plan du circuit |
| Mettre le jeu en 30 images par seconde | `constants.py`, `FPS = 30` (attention : tout ira 2 fois moins vite, car les vitesses sont en pixels **par image**) |

---

## 9. Fonctionnalités plus complexes : quoi répondre

Pour chaque idée, réponds en 4 temps : **les données** à ajouter, **la classe** où les mettre, **l'endroit de la boucle** où les utiliser, et **l'affichage**.

### 9.1 Des murs qui bloquent la voiture

- **Données** : une classe `WallTile` (lettre `W` dans `create_circuit`), avec les mêmes attributs que les autres cases.
- **Règle** : dans `GameModel.update`, **avant** de déplacer la voiture, calculer où elle serait à l'image suivante (`car.x + car.vx`, `car.y + car.vy`) et regarder la case avec `get_tile_at_pixel`. Si c'est un `WallTile` : ne pas déplacer, mettre la vitesse à 0, ou la faire rebondir (`car.vx = -car.vx * 0.5`).
- **Difficulté** : aujourd'hui, le déplacement se fait **dans** `update_position`. Il faudrait soit vérifier après coup et annuler le déplacement (`car.x -= car.vx`), soit séparer le calcul de la vitesse et le déplacement en deux méthodes.

### 9.2 Un adversaire contrôlé par l'ordinateur

- **Données** : une 3e voiture dans `GameModel.cars` (clé 3), avec un départ `3` dans le plan et une couleur dans `PLAYER_COLORS`.
- **Règle** : au lieu de lire le clavier, une méthode `commandes_ordinateur(car)` décide à chaque image :
  1. le prochain checkpoint est `len(race.passed_checkpoints[3]) + 1` (ou l'arrivée si les 3 sont faits) ;
  2. on prend le centre de sa case en pixels ;
  3. on calcule l'angle vers ce point avec `math.degrees(math.atan2(dy, dx))` ;
  4. on compare avec `car.angle` : s'il faut tourner à droite, `car.turn_right()`, sinon `car.turn_left()` ;
  5. `car.accelerate()`.
- **Où** : dans `GameController.update`, dans la boucle : `if player == 3:` → commandes de l'ordinateur, `else:` → clavier.
- **Ce qui marche déjà** : `RaceProgress` range tout par joueur dans des dictionnaires, donc il gère un 3e joueur sans changement.

### 9.3 Un 3e ou un 4e joueur humain

- `MAPPING_P3` dans `input_handler.py` (par exemple I, J, K, L), et `3: MAPPING_P3` dans `self.mappings`.
- Un départ `3` dans les plans, avec `letter in "123"` dans `create_circuit`.
- Une couleur `3:` dans `PLAYER_COLORS`.
- Dans `_draw_hud`, une 3e position de panneau (aujourd'hui `left = (player == 1)`).
- Le contrôleur et le modèle font déjà des boucles sur `cars.items()` : rien à changer.

### 9.4 Le temps de chaque tour et le meilleur tour

- **Données** : dans `RaceProgress`, `lap_times = {joueur: []}` et `lap_start = {joueur: 0}`.
- **Règle** : `register_tile` doit connaître le temps actuel, donc on ajoute un argument `race_frames`. Quand un tour est validé : `lap_times[player].append(race_frames - lap_start[player])`, puis `lap_start[player] = race_frames`. Le meilleur tour est `min(lap_times[player])`.
- **Affichage** : dans `_draw_hud`, convertir en secondes (`/ FPS`).

### 9.5 Des collisions entre les voitures

- **Règle** : dans `GameModel.update`, après avoir déplacé les deux voitures, calculer `distance = math.hypot(c1.x - c2.x, c1.y - c2.y)`. Si `distance < CAR_WIDTH` : les écarter un peu dans la direction qui les sépare, et échanger ou réduire leurs vitesses.

### 9.6 Des objets à ramasser (bonus)

- **Données** : une liste d'objets dans `GameModel`, chacun avec une position et un type (par exemple un dictionnaire `{"x": ..., "y": ..., "type": "turbo"}`).
- **Règle** : à chaque image, tester la distance entre chaque voiture et chaque objet. Si elle est petite, appliquer l'effet et retirer l'objet. Un effet qui dure : un compteur dans `Car` (`turbo_frames = 120`) diminué à chaque image, et un `boost` ajouté tant qu'il est positif.
- **Affichage** : dessiner les objets dans `_draw_racing`, entre les cases et les voitures.

### 9.7 Un circuit plus grand que l'écran (caméra)

- Le modèle **ne change pas** : les positions restent en pixels du circuit.
- La vue dessine tout avec un décalage : `(x - camera_x, y - camera_y)`, où la caméra suit la voiture. C'est un bon exemple de l'intérêt du MVC.

### 9.8 Un mode contre-la-montre à un joueur

- Dans `load_circuit`, ne créer que la voiture 1. Tout le reste fait des boucles sur `cars`, donc ça marche.
- Pour garder le meilleur temps entre deux parties : l'écrire dans un fichier texte à la victoire, et le relire au lancement.

### 9.9 Une pénalité quand on sort de la route

- Dans `GameModel.update`, si `isinstance(tile, GrassTile)` : ajouter des images au chronomètre du joueur, ou réduire la vitesse. Il faudrait alors un chronomètre **par joueur** (un dictionnaire), au lieu de `race_frames` commun.

**Phrase à placer** : « Grâce au MVC, on ajoute la règle dans le modèle, l'affichage dans la vue et la touche dans le contrôleur, sans tout mélanger. »

---

## 10. 60 questions d'entraînement avec leurs réponses

Cache la colonne de droite et réponds en **ouvrant le code**.

### Où est…

| # | Question | Réponse |
|---|---|---|
| 1 | Où est stockée la vitesse de la voiture ? | `Car.vx` et `Car.vy`, créés dans `Car.__init__` (`car.py:25-26`), en pixels par image. |
| 2 | Où est la position de la voiture ? | `Car.x`, `Car.y` (`car.py:21-22`), centre de la voiture, en pixels. |
| 3 | Où est la position d'une case ? | `tile.col`, `tile.row`, dans le `__init__` de chaque classe de case. |
| 4 | Comment obtenir la case sous la voiture ? | `model.circuit.get_tile_at_pixel(car.x, car.y)`. |
| 5 | Où est la vitesse en km/h ? | Nulle part dans le modèle : elle est calculée dans `_draw_hud` (`game_view.py:289-290`). |
| 6 | Où est le nombre de tours de chaque joueur ? | `RaceProgress.laps`, un dictionnaire `{joueur: tours}`. |
| 7 | Où est le vainqueur ? | `RaceProgress.winner` (`None` tant que personne n'a gagné). |
| 8 | Où sont les touches du joueur 1 ? | `MAPPING_P1`, dans `input_handler.py`. |
| 9 | Où est l'écran actuel ? | `GameModel.state`. |
| 10 | Où sont les propriétés de la glace ? | `IceTile.__init__` (`ice_tile.py:17-21`). |
| 11 | Où est la force du boost ? | `BoostTile.boost = 0.25` (`boost_tile.py:23`). |
| 12 | Où est le chronomètre ? | `GameModel.race_frames`, en images ; `race_time` le convertit en secondes. |
| 13 | Où est la cylindrée ? | `GameModel.cc_index`, qui désigne une ligne de `CC_MODES`. |
| 14 | Où est enregistré le dernier checkpoint ? | `RaceProgress.last_checkpoint[joueur]`, une case `(col, row)`. |
| 15 | Où est la liste des circuits ? | `CIRCUITS`, dans `circuit.py`. |
| 16 | Où est l'orientation de la voiture ? | `Car.angle`, en degrés, 0 = vers la droite. |
| 17 | Où sait-on si une voiture dérape ? | `Car.drifting`, mis à jour dans `update_drift`. |
| 18 | Où est stockée l'image d'une case ? | `tile.sprite`, créée au premier appel de `get_sprite`. |
| 19 | Où est la taille d'une case ? | `TILE_SIZE = 64`, dans `constants.py`. |
| 20 | Où sont les couleurs des joueurs ? | `GameModel.car_colors`, et chaque `Car.color`. |

### Quand…

| # | Question | Réponse |
|---|---|---|
| 21 | Quand `load_circuit` est-elle appelée ? | Quand on valide un circuit (Entrée ou clic), et quand on appuie sur Entrée après une victoire. |
| 22 | Quand `update_position` est-elle appelée ? | À chaque image de course, pour chaque voiture, par `GameModel.update`, après le compte à rebours et si la voiture n'est pas dans le vide. |
| 23 | Quand une voiture est-elle créée ? | Au début de chaque course (`load_circuit`), et après chaque chute dans le vide (`spawn_car`). |
| 24 | Quand `get_sprite` crée-t-elle vraiment l'image ? | Au premier dessin de la case ; ensuite, elle renvoie l'image gardée. |
| 25 | Quand le compte à rebours démarre-t-il ? | À la fin de `load_circuit`, avec `start_countdown()`. |
| 26 | À partir de quand la voiture peut-elle bouger ? | Quand `countdown` passe à 60 ou moins, c'est-à-dire pendant « GO ! », à partir de l'image 180. |
| 27 | Quand `register_tile` est-elle appelée ? | À chaque image de course, pour chaque voiture qui n'est pas dans le vide. |
| 28 | Quand `handle_keydown` est-elle appelée ? | Quand une touche vient d'être enfoncée (événement `KEYDOWN`). |
| 29 | Quand `get_inputs` est-elle appelée ? | À chaque image de course, une fois par joueur, par `GameController.update`. |
| 30 | Quand `Circuit.__init__` est-il appelé ? | À la fin de `create_circuit`, donc à chaque `load_circuit`. |
| 31 | Quand le chronomètre s'arrête-t-il ? | Quand il y a un vainqueur, ou en pause : `GameModel.update` s'arrête avant `race_frames += 1`. |
| 32 | Quand `quit` est-elle appelée ? | Croix de la fenêtre, Échap au menu, ou bouton QUITTER. |

### Pourquoi / comment…

| # | Question | Réponse |
|---|---|---|
| 33 | Pourquoi faut-il maintenir la touche pour accélérer ? | `acceleration` est remise à 0 à la fin de chaque `update_position` : la commande ne vaut qu'une image. |
| 34 | Pourquoi `get_pressed` pour conduire et `KEYDOWN` pour la pause ? | `get_pressed` donne les touches maintenues (action continue) ; `KEYDOWN` arrive une seule fois par appui (action ponctuelle). |
| 35 | Pourquoi y a-t-il une vitesse maximale ? | Le frottement de l'air enlève 1,5 % de la vitesse par image : quand il enlève autant que le moteur ajoute, la vitesse ne monte plus. |
| 36 | Quelle est la vitesse maximale en 100cc sur la route ? | Environ 4,6 px/image, affichée 177 km/h. |
| 37 | Pourquoi roule-t-on moins vite sur l'herbe ? | `traction = 0.6` : le moteur n'a que 60 % de son effet. |
| 38 | Pourquoi glisse-t-on sur la glace ? | `grip = 0.002` : presque toute vitesse sur le côté dépasse ce seuil, donc la voiture dérape. |
| 39 | Que se passe-t-il si la voiture sort de la carte ? | `get_tile_at_pixel` renvoie `None`, traité comme du vide : retour au dernier checkpoint. |
| 40 | Pourquoi la vitesse revient-elle à 0 après une chute ? | `spawn_car` crée une **nouvelle** `Car`, dont la vitesse vaut 0. |
| 41 | Pourquoi doit-on passer les checkpoints dans l'ordre ? | `register_tile` ne valide un checkpoint que si son numéro vaut `len(passed) + 1`. |
| 42 | Pourquoi ne compte-t-on pas un tour à chaque image passée sur la ligne ? | Après un tour, la liste des checkpoints est vidée, donc la condition « 3 checkpoints faits » devient fausse. |
| 43 | Pourquoi tester `isinstance(tile, RoadTile)` ? | Seules les routes ont `checkpoint_id`, `start_player` et `is_finish` ; sur une autre case, lire ces attributs provoquerait une erreur. |
| 44 | Pourquoi `grid[row][col]` ? | La grille est une liste de lignes ; chaque ligne est une liste de cases. On choisit donc d'abord la ligne. |
| 45 | Comment convertit-on des pixels en case ? | Division entière : `col = px // 64`. |
| 46 | Comment le jeu passe-t-il du menu à la course ? | Le contrôleur change `model.state` ; `update` et `draw` regardent cet état. |
| 47 | Pourquoi la voiture ne tourne-t-elle pas à l'arrêt ? | La rotation vaut `forward × tan(angle des roues)` : si `forward = 0`, la rotation vaut 0. |
| 48 | Pourquoi la direction s'inverse-t-elle en marche arrière ? | `forward` est négatif, donc la rotation change de signe. |
| 49 | Comment la vue sait-elle quoi dessiner ? | Elle reçoit le modèle dans `draw(model)` et lit ses attributs, sans les modifier. |
| 50 | Pourquoi `% len(CC_MODES)` dans `change_cc` ? | Pour revenir au début de la liste après le dernier élément (et à la fin quand on recule depuis le premier). |
| 51 | Qu'est-ce qu'une `@property` ? | Une méthode utilisée comme un attribut, sans parenthèses : `model.race_time`. |
| 52 | Que fait `Tile = RoadTile | GrassTile | ...` ? | Il donne un nom au groupe de types de cases, pour les indications de type. Ça ne crée pas de classe. |
| 53 | Pourquoi les fonctions `color_rects`, `cc_rects`… sont-elles hors de la classe ? | Elles servent à la vue (dessiner) et au contrôleur (clics) : les rectangles sont définis une seule fois, au même endroit. |
| 54 | Que fait `clock.tick(60)` ? | Elle attend pour que la boucle ne dépasse pas 60 tours par seconde. |
| 55 | Que fait `pygame.display.flip()` ? | Elle affiche d'un coup tout ce qui a été dessiné en mémoire pendant l'image. |
| 56 | Pourquoi l'angle de retour est-il arrondi à 90° ? | Pour que la voiture reparte droite dans le sens de la course, même si elle dérapait au checkpoint. |
| 57 | Que se passe-t-il quand on appuie sur P après la victoire ? | Rien : la pause est refusée si `race.winner` n'est pas `None`. |
| 58 | Pourquoi deux touches pour une même action (Z et W) ? | Pour marcher en clavier AZERTY et QWERTY. |
| 59 | Comment créer un terrain avec d'autres propriétés ? | Créer une case, puis changer ses attributs (`tile.traction = 0.2`), ou créer une nouvelle classe et une nouvelle lettre (partie 8.3 et 8.4). |
| 60 | Où ajouterais-tu une nouvelle règle de course ? | Dans le modèle : `GameModel.update` ou `RaceProgress.register_tile`. |

---

## 11. Lexique : Python et pygame utilisés dans le code

### Python

| Élément | Exemple dans le code | Signification |
|---|---|---|
| `//` | `px // TILE_SIZE` | division entière (150 // 64 = 2) |
| `%` | `(index + 1) % len(CAR_COLORS)` | reste de la division : sert à « boucler » sur une liste |
| `enumerate` | `for col, letter in enumerate(line)` | donne la position **et** l'élément |
| `.items()` | `for player, car in self.cars.items()` | parcourt un dictionnaire, avec la clé **et** la valeur |
| `.values()` | `for car in model.cars.values()` | parcourt seulement les valeurs |
| `isinstance(x, C)` | `isinstance(tile, VoidTile)` | vrai si `x` est un objet de la classe `C` |
| `None` | `self.winner = None` | « pas de valeur » |
| `is not None` | `if tile.checkpoint_id is not None` | teste qu'il y a une valeur |
| `continue` | après une chute | passe directement au tour de boucle suivant |
| `break` | après la victoire | sort de la boucle |
| `raise ValueError(...)` | lettre inconnue dans un plan | déclenche volontairement une erreur |
| f-string | `f"TOUR : {lap} / {race.lap_count}"` | insère des valeurs dans un texte |
| `{x:02d}`, `{x:.2f}` | chronomètre | entier sur 2 chiffres ; nombre à 2 décimales |
| `max(a, min(b, x))` | `steering_angle` | garde `x` entre `a` et `b` |
| `abs(x)` | `abs(side) > grip` | valeur absolue |
| `round(x)` | `round(car.angle / 90) * 90` | arrondi à l'entier le plus proche |
| déballage | `col, row = self.race.last_checkpoint[player]` | range les 2 valeurs d'un tuple dans 2 variables |
| `x if cond else y` | `2 if player == 1 else 1` | choisit une valeur selon une condition |
| `@property` | `race_time` | méthode utilisée sans parenthèses |
| indications de type | `x: float`, `-> bool`, `int | None` | précisent les types attendus ; Python ne les vérifie pas |
| `math.cos`, `math.sin`, `math.tan`, `math.radians`, `math.degrees`, `math.hypot` | `car.py` | trigonométrie (angles en radians), longueur d'un vecteur |
| `sys.exit()` | `quit()` | arrête le programme |

### pygame

| Élément | Signification |
|---|---|
| `pygame.init()` | prépare pygame |
| `pygame.display.set_mode((1024, 768))` | ouvre la fenêtre et renvoie l'écran sur lequel on dessine |
| `pygame.time.Clock()`, `clock.tick(60)` | limite à 60 images par seconde |
| `pygame.event.get()` | les événements en attente : `QUIT`, `KEYDOWN`, `MOUSEBUTTONDOWN` |
| `pygame.key.get_pressed()` | l'état de toutes les touches maintenues |
| `pygame.K_z`, `pygame.K_RETURN`… | les codes des touches |
| `pygame.Surface((l, h))` | une image en mémoire ; `SRCALPHA` = fond transparent |
| `surface.fill(couleur)` | remplit une image d'une couleur |
| `pygame.draw.rect`, `circle`, `polygon` | dessine une forme |
| `screen.blit(image, position)` | colle une image sur l'écran |
| `pygame.display.flip()` | affiche l'image calculée |
| `pygame.Rect(x, y, l, h)` | un rectangle (position et taille), pas une image |
| `rect.collidepoint(pos)` | vrai si le point est dans le rectangle (clic) |
| `rect.inflate(-8, -8)` | rectangle réduit de 8 pixels |
| `pygame.transform.rotate(image, angle)` | tourne une image |
| `pygame.font.SysFont("Arial", 24)`, `font.render(texte, True, couleur)` | crée une police, puis une image de texte |

---

## 12. Plan de travail et checklist du jour J

### Ce soir

| Durée | Quoi |
|---|---|
| 20 min | Lire la partie 2 (les 6 idées). Si une idée n'est pas claire, relire le code correspondant. |
| 45 min | Lire la partie 3 **avec le code ouvert**, fichier par fichier. Pour chaque méthode, dire à voix haute : qui l'appelle, et ce qu'elle fait. |
| 15 min | Refaire la partie 4 en mettant un `print(car.x, car.vx)` dans `update_position`, et regarder les nombres défiler en lançant le jeu. Enlève-le après (`git restore .`). |
| 1 h | Faire **seul** les exercices 8.1, 8.3, 8.4, 8.5, 8.6, 8.7 et 8.8, chronométrés. `git restore .` entre chaque. |
| 30 min | Questions 1 à 60 : cacher la réponse, répondre en ouvrant le code. Refaire celles ratées. |
| 15 min | Partie 9 : pour 3 ou 4 idées, s'entraîner à répondre à voix haute en 1 minute. |

**Idéal** : faire les questions **avec un camarade du groupe**, chacun interrogeant l'autre sur les fichiers qu'il n'a pas écrits.

### Checklist du jour J

- [ ] PC chargé, chargeur, adaptateur **HDMI** (et VGA au cas où).
- [ ] Le code à la version soumise. Dans le dossier du projet :
  ```powershell
  git log --oneline -1
  ```
  doit afficher `56dc0db`, et :
  ```powershell
  git status
  ```
  ne doit montrer **aucune modification**. Sinon, `git restore .`.
- [ ] Le jeu se lance avec l'environnement `.venv` (`python main.py`).
- [ ] VS Code ouvert sur le dossier du projet, avec ces onglets déjà ouverts : `main.py`, `constants.py`, `game_controller.py`, `game_model.py`, `car.py`, `circuit.py`, `race_progress.py`, `game_view.py`.
- [ ] Le terminal de VS Code ouvert dans le dossier du projet, pour `python main.py` et `git restore .`.
- [ ] Après une modification en direct, lancer le jeu pour **montrer que ça marche**.

Bonne Chance