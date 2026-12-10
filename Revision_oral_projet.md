# Révision de l'oral – projet de jeu de course 2D

L'oral n'est pas une présentation. On te pose des questions préparées à partir du dépôt GitHub, et tu dois répondre **en lisant et en modifiant le code**. Il y a 5 types de questions (d'après le mail) :

1. **Où** est stockée une information ?
2. **Quand** une méthode est-elle appelée ?
3. **Comment instancier** un terrain avec d'autres propriétés ?
4. **Coder en direct** une petite fonctionnalité (quelques minutes).
5. **Expliquer** comment tu ferais une fonctionnalité plus complexe.

Les questions peuvent porter sur **tout le code**, y compris les parties d'Adam et de Sharuk. Pas d'héritage, d'encapsulation ni de relations.

---

## 0. Méthode de travail (ce soir)

| Étape | Durée | Quoi faire |
|---|---|---|
| 1 | 15 min | Lancer le jeu et jouer. Pour chaque chose que tu vois (menu, couleurs, cylindrée, compte à rebours, boost, chute, checkpoint, victoire, pause), retrouver **le fichier et la méthode** qui la gèrent. |
| 2 | 30 min | Suivre **une image (frame)** du début à la fin dans le code, avec la partie 2 ci-dessous, en ouvrant chaque méthode. |
| 3 | 30 min | Apprendre le tableau « Où est stockée l'information » (partie 1). Se faire interroger par un camarade, ou se poser les questions au hasard. |
| 4 | 1 h | Faire **soi-même** les modifications de la partie 4, **sans regarder la solution**, puis annuler avec `git restore .`. Chronométrer : moins de 5 min chacune. |
| 5 | 20 min | Préparer à l'oral une réponse de 3 ou 4 phrases pour chaque idée de la partie 5. |
| 6 | 10 min | Relire les pièges de la partie 6. |

**Conseil le plus important** : à l'oral, **ne réponds jamais de mémoire**. Ouvre le fichier, montre la ligne, puis explique. C'est exactement ce qu'on attend de toi.

**Outils de VS Code à maîtriser** :
- `Ctrl+Maj+F` : chercher un mot dans tout le projet (par exemple `traction`) ;
- `F12`, ou `Ctrl+clic` : aller à la définition d'une méthode ;
- `Maj+F12` : voir tous les endroits où une méthode est appelée ;
- `Ctrl+P` : ouvrir un fichier par son nom.

---

## 1. Où est stockée l'information ?

| Information | Où | Remarque |
|---|---|---|
| Position de la voiture | `Car.x`, `Car.y` (`model/car.py`, `__init__`) | En pixels, centre de la voiture. x vers la droite, y vers le **bas**. |
| Vitesse de la voiture | `Car.vx`, `Car.vy` | En pixels **par image**, dans le repère de l'écran. |
| Vitesse avant / sur le côté | `get_local_speed()` la calcule à partir de `vx`, `vy` et `angle` | Ce n'est pas stocké : c'est recalculé. |
| Vitesse en km/h | Calculée dans la **vue** : `_draw_hud` (`view/game_view.py`) avec `math.hypot(car.vx, car.vy)` | Ce n'est pas stocké dans le modèle. |
| Orientation de la voiture | `Car.angle` (en degrés, 0 = vers la droite) | |
| Angle des roues | `Car.steering_angle` (limité à ±30°) | Différent de `angle`. |
| Commande de la frame | `Car.acceleration`, `Car.steering_input` | Remises à 0 à la fin de `update_position`. |
| Puissance du moteur | `Car.base_acceleration` | Dépend de la cylindrée : `GameModel.car_acceleration`. |
| La voiture dérape ? | `Car.drifting` (booléen) | Affiché « DRIFT! » dans le HUD. |
| Couleur d'une voiture | `Car.color`, choisie dans `GameModel.car_colors` | |
| Toutes les voitures | `GameModel.cars` : dictionnaire `{1: Car, 2: Car}` | La clé est le numéro du joueur. |
| Position d'une case (un « bloc ») | `tile.col`, `tile.row` (numéros de case) | En pixels : `col * TILE_SIZE` (voir `_draw_tile`). |
| Toutes les cases | `Circuit.grid` : liste de lignes, `grid[row][col]` | `get_tile(col, row)` et `get_tile_at_pixel(px, py)`. |
| Propriétés d'un terrain | `tile.traction`, `tile.grip`, `tile.drift_friction` | Plus `tile.boost` pour `BoostTile`. Le vide n'en a pas. |
| Plan des circuits | `CIRCUIT_1`, `CIRCUIT_2` (`model/circuit.py`), listés dans `CIRCUITS` | Une lettre par case. |
| Départs | `RoadTile.start_player`, regroupés dans `Circuit.start_positions` | |
| Checkpoints | `RoadTile.checkpoint_id`, regroupés dans `Circuit.checkpoint_ids` | |
| Progression de course | `RaceProgress` : `passed_checkpoints`, `laps`, `last_checkpoint`, `winner` | Un dictionnaire par joueur. |
| Nombre de tours | `RACE_LAPS` (`constants.py`), puis `Circuit.lap_count` et `RaceProgress.lap_count` | |
| Écran actuel | `GameModel.state` (`GameState.MENU`, `CIRCUIT_SELECTION`, `RACING`) | |
| Chronomètre | `GameModel.race_frames` (en images), `race_time` (en secondes) | `race_time` est une *property* : on l'utilise sans parenthèses. |
| Compte à rebours | `GameModel.countdown` (en images) | |
| Pause | `GameModel.paused` | |
| Sens de la voiture au checkpoint | `GameModel.respawn_angles` | |
| Cylindrée | `GameModel.cc_index`, liste `CC_MODES` | |
| Touches des joueurs | `MAPPING_P1`, `MAPPING_P2` (`controller/input_handler.py`) | |
| Réglages généraux | `constants.py` (taille de la fenêtre, FPS, taille des cases, physique) | |

---

## 2. Quand une méthode est-elle appelée ?

### Au lancement (`python main.py`)

1. `main()` appelle `pygame.init()`, puis crée un `GameController()`.
2. `GameController.__init__` crée la fenêtre, l'horloge, un `GameModel()` (état `MENU`), une `GameView` et un `InputHandler`.
3. `controller.run()` lance la **boucle principale**.

### À chaque image (60 fois par seconde), dans `run()`

1. `handle_events()` traite les événements ponctuels :
   - fermer la fenêtre → `quit()` ;
   - une touche **appuyée** → `handle_keydown()`, puis `handle_menu_key` / `handle_circuit_key` / `handle_racing_key` selon l'écran ;
   - un clic gauche → `handle_mouse_click()`.
2. `update()` ne fait rien si on n'est pas en course ou s'il y a déjà un vainqueur. Sinon :
   - pour chaque joueur : `input_handler.get_inputs(player)` lit les touches **maintenues**, puis `apply_input()` appelle `car.accelerate()`, `brake()`, `turn_left()` ou `turn_right()` ;
   - puis `model.update()`.
3. `render()` appelle `view.draw(model)`, qui appelle `_draw_menu`, `_draw_circuit_selection` ou `_draw_racing`, puis `pygame.display.flip()`.
4. `clock.tick(FPS)` attend pour ne pas dépasser 60 images par seconde.

### Dans `GameModel.update()` (pendant la course)

1. Diminue `countdown`. Pendant « 3, 2, 1 », rien ne bouge.
2. `race_frames += 1` : le chronomètre avance.
3. Pour chaque voiture :
   - `circuit.get_tile_at_pixel(car.x, car.y)` donne la case sous la voiture ;
   - si c'est du vide ou si la voiture est hors de la carte → `spawn_car()` au dernier checkpoint. **Une nouvelle `Car` est créée**, donc la vitesse revient à 0 ;
   - sinon : `race.register_tile()` (checkpoints, tours, victoire), puis `car.update_position(traction, grip, drift_friction, boost)`.
4. `update_position` appelle `update_steering()`, `get_local_speed()`, `update_drift()` et `set_local_speed()`.

### Méthodes appelées seulement à certains moments

| Méthode | Appelée quand |
|---|---|
| `GameModel.load_circuit()` | Entrée dans la sélection de circuit, clic sur un circuit, ou Entrée après une victoire. |
| `create_circuit()` puis `Circuit.__init__` | Dans `load_circuit`. Le constructeur cherche les départs et les checkpoints. |
| `RaceProgress.__init__` | Dans `load_circuit` : une course neuve. |
| `Car.__init__` et `build_sprite()` | Dans `spawn_car` : au chargement du circuit **et à chaque chute**. |
| `start_countdown()` | À la fin de `load_circuit`. |
| `tile.get_sprite()` | À chaque dessin d'une case, mais l'image n'est **créée qu'une seule fois** (au premier affichage), puis réutilisée. |
| `change_color`, `change_cc` | Dans le menu (ZQSD, flèches) ; `set_color` au clic. |
| `change_circuit()` | Avec les flèches dans l'écran de sélection. |

---

## 3. Instancier un terrain avec d'autres propriétés

**Solution 1, sans nouvelle classe** : les propriétés sont des **attributs d'instance**, on peut donc les changer après la création.

```python
from model.grass_tile import GrassTile

herbe_collante = GrassTile(7, 2)      # colonne 7, ligne 2
herbe_collante.traction = 0.2         # au lieu de 0.6
herbe_collante.grip = 0.01
circuit.grid[2][7] = herbe_collante   # attention : grid[ligne][colonne]
```

Ça marche directement, car `GameModel.update` lit `tile.traction`, `tile.grip` et `tile.drift_friction` sans se soucier du type de la case.

**Solution 2, un nouveau type de terrain** (par exemple de la boue, avec la lettre `M`). Testé :

1. Copier `model/grass_tile.py` en `model/mud_tile.py`, renommer la classe `MudTile`, et changer les valeurs (`traction = 0.3`, `grip = 0.02`) et la couleur.
2. Dans `model/circuit.py` :
   - ajouter `from model.mud_tile import MudTile` ;
   - ajouter `| MudTile` dans la ligne `Tile = ...` ;
   - dans `create_circuit`, ajouter :
     ```python
     elif letter == "M":
         grid_row.append(MudTile(col, row))
     ```
   - mettre des `M` dans un plan, par exemple `"GRRR1FRMRRPRRRGG"`.

**Valeurs actuelles des terrains**, à connaître :

| Terrain | traction | grip | drift_friction | Spécial |
|---|---|---|---|---|
| Route `R` | 1.0 | 0.10 | 0.03 | départs, checkpoints, arrivée |
| Boost `P` | 1.0 | 0.10 | 0.03 | `boost = 0.25` |
| Herbe `G` | 0.6 | 0.05 | 0.02 | |
| Terre `D` | 0.6 | 0.03 | 0.012 | |
| Glace `I` | 0.4 | 0.002 | 0.001 | |
| Vide `V` | — | — | — | retour au dernier checkpoint |

Ce que ça signifie : `traction` règle l'efficacité du moteur et des freins. Un `grip` petit fait déraper plus facilement. `drift_friction` freine la glissade sur le côté.

---

## 4. Modifications en direct (à t'entraîner)

Fais-les **toi-même d'abord**. Après chaque essai, annule tout avec :

```powershell
git restore .
```

Les solutions 4.1 à 4.4 ont été testées sur une copie du projet. Les autres sont simples, mais vérifie-les en lançant le jeu.

**4.1 Changer le nombre de tours**
- Pour tous les circuits : `RACE_LAPS = 5` dans `constants.py`.
- Pour un seul circuit : `Circuit(grid, name, 5)` dans `create_circuit`.

**4.2 Limiter la vitesse maximale**
- Dans `constants.py` : `CAR_MAX_SPEED = 3.0`, à importer dans `car.py`.
- Dans `Car.update_position`, juste après les frottements de l'air (étape 4) :
  ```python
  forward = max(-CAR_MAX_SPEED, min(CAR_MAX_SPEED, forward))
  ```
  C'est le même procédé que pour limiter `steering_angle` dans `update_steering`.

**4.3 Compter les chutes de chaque joueur**
- `GameModel.__init__` : `self.falls = {}`.
- `load_circuit`, dans la boucle sur les joueurs : `self.falls[player] = 0`.
- `update`, dans le `if` du vide, après `spawn_car` : `self.falls[player] += 1`.
- Pour l'afficher, dans `_draw_hud` après les checkpoints :
  ```python
  chutes = self.font_small.render(f"Chutes : {model.falls[player]}", True, COLOR_TEXT)
  self.screen.blit(chutes, (top.left + 140, top.top + 58))
  ```

**4.4 Ajouter un circuit**
- Écrire un nouveau plan `CIRCUIT_3` de 16 lettres × 12 lignes, avec les deux départs `1` et `2`, une arrivée `F` et les checkpoints `A`, `B`, `C`.
- L'ajouter dans `CIRCUITS` : `("Mon circuit", CIRCUIT_3)`.
- Il apparaît **tout seul** dans le menu : `circuit_names` est construit à partir de `CIRCUITS`, et `circuit_rects(count)` crée autant de boutons qu'il y a de circuits.

**4.5 Changer une touche** : modifier `MAPPING_P1` ou `MAPPING_P2`, par exemple `pygame.K_e: "accelerate"`.

**4.6 Changer la force d'un boost ou d'un terrain** : modifier `self.boost` dans `BoostTile.__init__`, ou les valeurs du terrain.

**4.7 Ajouter une touche « retour au checkpoint » (R pour le joueur 1)**, dans `handle_racing_key` :

```python
elif key == pygame.K_r and self.model.race is not None:
    col, row = self.model.race.last_checkpoint[1]
    self.model.spawn_car(1, col, row)
```

**4.8 Afficher le temps du vainqueur** : `_draw_winner` ne reçoit que `winner`. On peut lui passer aussi `model.race_time`, ou appeler `self.font.render(f"{model.race_time:.2f} s", ...)` dans `_draw_racing`.

---

## 5. Fonctionnalités plus complexes (à expliquer, pas à coder)

Pour chaque idée, la méthode est la même : **dire quelles données ajouter, dans quelle classe, et à quel endroit de la boucle les utiliser**.

| Idée | Comment je ferais avec notre code |
|---|---|
| **Murs** qui bloquent la voiture | Une classe `WallTile` et une lettre `W`. Dans `GameModel.update`, avant de déplacer la voiture, regarder la case de la **position suivante** (`car.x + car.vx`, `car.y + car.vy`). Si c'est un mur, annuler le déplacement ou faire rebondir (`car.vx = -car.vx * 0.5`). |
| **Adversaire contrôlé par l'ordinateur** | Une 3e voiture dans `GameModel.cars` (clé 3), avec un départ `3` dans le plan. Au lieu de lire le clavier, une fonction choisit la commande : elle vise le centre du prochain checkpoint (`len(race.passed_checkpoints[3]) + 1`), calcule l'angle vers ce point avec `math.atan2`, et appelle `turn_left`/`turn_right` selon la différence avec `car.angle`, puis `accelerate`. `RaceProgress` marche déjà, car tout est rangé par joueur dans des dictionnaires. |
| **3e ou 4e joueur** | Ajouter `MAPPING_P3` et `3: MAPPING_P3` dans `InputHandler`, un départ `3` dans les plans, une couleur dans `PLAYER_COLORS`, et un panneau en plus dans le HUD. Le contrôleur fait déjà une boucle sur tous les joueurs de `model.cars`. |
| **Temps de chaque tour / meilleur tour** | Dans `RaceProgress`, un dictionnaire `lap_times = {joueur: [liste des temps]}`. Quand un tour est validé dans `register_tile`, ajouter le temps. Il faut donc passer `race_frames` en argument à `register_tile`. |
| **Collisions entre voitures** | Dans `GameModel.update`, après les déplacements : si la distance entre les centres (`math.hypot(dx, dy)`) est inférieure à `CAR_WIDTH`, écarter les voitures et échanger ou réduire leurs vitesses. |
| **Objets à ramasser** (bonus) | Une liste d'objets dans `GameModel`, chacun avec une position et un type. À chaque `update`, tester la distance avec chaque voiture. Si une voiture en touche un, appliquer l'effet (par exemple un boost pendant N images, avec un compteur stocké dans `Car`). |
| **Circuit plus grand que l'écran** | Une « caméra » : la vue dessine tout avec un décalage `(x - camera_x, y - camera_y)`, centré sur la voiture. Le modèle ne change pas, c'est l'intérêt du MVC. |
| **Mode un seul joueur / contre-la-montre** | Ne créer qu'une voiture dans `load_circuit`. Le reste du code fait déjà des boucles sur le dictionnaire `cars`. |
| **Sauvegarder le meilleur temps** | À la victoire, écrire `race_time` dans un fichier texte, et le relire au lancement pour l'afficher dans le menu. |

Une phrase à placer : *« Grâce au MVC, on ajoute la règle dans le modèle, l'affichage dans la vue et la touche dans le contrôleur, sans mélanger les trois. »*

---

## 6. Pièges : à savoir expliquer si on te montre la ligne

- **`grid[row][col]`** : on indique d'abord la ligne, puis la colonne. Mais `get_tile(col, row)` prend les arguments dans l'ordre inverse.
- **`px // TILE_SIZE`** : une position en pixels devient un numéro de case (avec des cases de 64 px, x = 150 donne la colonne 2).
- **`%`** dans `change_circuit` et `change_cc` : après le dernier élément, on revient au premier.
- **`isinstance(tile, RoadTile)`** : seules les routes ont `checkpoint_id` et `start_player` ; on vérifie le type avant de lire ces attributs.
- **`Tile = RoadTile | GrassTile | ...`** : ça ne crée pas de classe, c'est juste un nom pour les indications de type (« une case est l'un de ces types »).
- **`@property`** (`race_time`, `car_acceleration`, `cc_label`) : une méthode qu'on utilise **comme un attribut**, sans parenthèses : `model.race_time`.
- **`max(-M, min(M, x))`** : garde `x` entre -M et M.
- **Les commandes ne durent qu'une image** : `acceleration` et `steering_input` sont remises à 0. C'est pour ça qu'on lit les touches **maintenues** avec `pygame.key.get_pressed()`, et pas avec l'événement `KEYDOWN` (qui ne sert qu'aux menus et à la pause).
- **`get_local_speed`** : `cos` et `sin` projettent la vitesse de l'écran sur l'axe de la voiture (vers l'avant / sur le côté). Si `side` est petit, les pneus l'annulent et la voiture adhère ; s'il est grand, elle dérape.
- **`continue`** dans `update` passe au joueur suivant après une chute ; **`break`** arrête tout dès qu'il y a un vainqueur.
- **`spawn_car` crée une nouvelle `Car`** : c'est pour ça que la vitesse revient à 0 après une chute.
- **`quit()` appelle `sys.exit()`** : le programme s'arrête là, donc le `pygame.quit()` de la fin de `main()` n'est presque jamais atteint.
- **Les images des cases** sont créées une seule fois par `get_sprite`, puis gardées dans `self.sprite`.
- **Le modèle ne dessine rien, la vue ne modifie rien** : la vitesse en km/h est calculée dans la vue, uniquement pour l'affichage.

---

## 7. Checklist pour le jour de l'oral

- [ ] PC chargé, chargeur, adaptateur **HDMI** (et VGA au cas où).
- [ ] Le code à la version soumise : dans le dossier du projet, `git log --oneline -1` doit afficher `56dc0db`, et `git status` ne doit montrer aucune modification.
- [ ] Le jeu se lance : `python main.py` avec ton environnement `.venv`.
- [ ] VS Code ouvert sur le dossier du projet, avec les fichiers principaux déjà ouverts dans des onglets.
- [ ] Après une modification en direct demandée à l'oral, si tu veux revenir à l'état d'origine : `git restore .`
- [ ] Relire aussi les parties d'Adam et de Sharuk.
