# Corrigé – Examen écrit de POO du 09/03/2026 (deuxième session)

> Corrigé non officiel, rédigé pour réviser. Toutes les réponses ont été vérifiées en exécutant le code.
> Le sujet ne donne pas le barème question par question, seulement le total de chaque exercice.
> Fais d'abord le sujet seul, en 1h30, avant de lire ce corrigé.

---

## Exercice 1 : Bases de Python (6 points)

### Question 1

| Ligne | Instruction | Résultat |
|---|---|---|
| 23 | `type(x)` | `<class 'dict'>` |
| 24 | `type(x[0])` | **Erreur `KeyError`** : `x` est un dictionnaire dont les clés sont des noms de villes ; `0` n'est pas une clé. |
| 25 | `type("Paris")` | `<class 'str'>` |
| 26 | `type(x["Paris"])` | `<class 'list'>` (la valeur est `["Lyon", "Nantes", "Vierzon", "Lille", "Nancy"]`) |
| 27 | `type(x["Paris"][0])` | `<class 'str'>` (la valeur est `"Lyon"`) |
| 28 | `type(x["Paris"][0][4])` | **Erreur `IndexError`** : `x["Paris"][0]` est la chaîne `"Lyon"`, qui a 4 caractères, d'indices 0 à 3 ; l'indice 4 n'existe pas. |
| 29 | `type(x["Paris"][4][0])` | `<class 'str'>` : `x["Paris"][4]` est `"Nancy"`, et son premier caractère `"N"` est encore une chaîne. |

**Pièges à retenir** :
- on accède à un dictionnaire par sa **clé**, pas par un indice ;
- `[0][4]` et `[4][0]` ne donnent pas du tout la même chose : l'ordre des indices compte ;
- un caractère d'une chaîne est une chaîne.

### Question 2

La ligne 32 affiche **`True`**.
- Les voisines de Marseille sont `["Lyon", "Toulouse", "Nice"]`.
- On teste d'abord `"Lyon"` : cette ville est dans la liste de Vierzon, `["Paris", "Nantes", "Bordeaux", "Lyon"]`. La fonction renvoie donc `True` tout de suite, sans regarder les villes suivantes.

**En général**, `fonction(a, b, c)` renvoie `True` si au moins un élément de `a[b]` est aussi dans `a[c]`, et `False` sinon.

Si on voit `x` comme une carte où chaque ville est reliée à ses voisines, la fonction indique si les villes `b` et `c` ont **au moins une ville voisine en commun**, c'est-à-dire si on peut aller de `b` à `c` en passant par une seule ville intermédiaire.

Contre-exemple vérifié : `fonction(x, "Calais", "Nice")` renvoie `False`.

**Attention** :
- `return True` est **dans** la boucle : on s'arrête dès qu'on trouve une ville commune ;
- `return False` est **après** la boucle : on n'y arrive que si on n'a trouvé aucune ville commune.

### Question 3

```python
def ont_un_voisin_commun(voisins: dict, ville1: str, ville2: str) -> bool:
    """
    Indique si deux villes ont au moins une ville voisine en commun.

    Parameters
    ----------
    voisins : dict
        Dictionnaire qui associe à chaque ville la liste de ses villes voisines
    ville1 : str
        Nom de la première ville
    ville2 : str
        Nom de la deuxième ville

    Returns
    -------
    bool
        True si une voisine de ville1 est aussi voisine de ville2, False sinon
    """
    for voisine in voisins[ville1]:
        if voisine in voisins[ville2]:
            return True
    return False
```

Il faut aussi modifier l'appel : `print(ont_un_voisin_commun(x, "Marseille", "Vierzon"))`. On peut aussi renommer `x` en `voisins` dans le programme principal.

---

## Exercice 2 : Le morpion (10 points)

### 1(a) Types des attributs

| Attribut | Type | Justification |
|---|---|---|
| `grille` | `list` de 3 `list` de 3 `int` | Une liste de listes représente bien un tableau 3x3 : `grille[x][y]` est la case de la ligne `x` et de la colonne `y`. Elle est **modifiable**, ce qui permet de jouer dans une case. Chaque case vaut `0` si elle est vide, `1` pour un rond et `-1` pour une croix. Ce sont les mêmes valeurs que celles que doivent retourner les méthodes `verifier_...`. |
| `tour` | `int` | Il vaut `1` quand c'est aux ronds de jouer et `-1` quand c'est aux croix. On peut ainsi poser directement `self.tour` dans la grille, et changer de joueur avec `self.tour = -self.tour`. |

Variantes acceptées :
- des chaînes `" "`, `"o"`, `"x"` dans la grille ;
- un booléen `tour_ronds` ;
- une chaîne `"o"` / `"x"` pour le tour.

Il faut justifier son choix, et le reste du code doit rester cohérent avec ce choix.

Convention utilisée dans tout le corrigé : **`x` est le numéro de la ligne et `y` celui de la colonne**, de 0 à 2. La case `(0, 0)` est en haut à gauche.

### 1(b) Constructeur

```python
class Morpion:

    def __init__(self):
        self.grille = [[0, 0, 0], [0, 0, 0], [0, 0, 0]]
        self.tour = 1
```

Points attendus :
- la grille est vide au départ : 9 zéros ;
- ce sont les ronds qui commencent, donc `self.tour = 1`.

Comme dans le puissance 4 : ne pas écrire `[[0] * 3] * 3`. Cela crée **3 fois la même liste**, donc jouer dans une case la remplirait dans les 3 lignes.

### 2(a) `verifier_lignes`

```python
    def verifier_lignes(self) -> int:
        """Renvoie 1 si une ligne contient trois ronds, -1 si elle contient trois croix, 0 sinon."""
        for ligne in self.grille:
            if ligne[0] == 1 and ligne[1] == 1 and ligne[2] == 1:
                return 1
            if ligne[0] == -1 and ligne[1] == -1 and ligne[2] == -1:
                return -1
        return 0
```

L'énoncé écrit « -1 si il y a une des trois **colonnes** qui contient trois croix » pour `verifier_lignes`. C'est une erreur de frappe du sujet : il faut bien regarder les **lignes** pour les ronds comme pour les croix, sinon la question (b) n'aurait pas de sens.

Le `return 0` est **après** la boucle : on ne renvoie 0 qu'après avoir regardé les trois lignes.

### 2(b) `verifier_colonnes`

```python
    def verifier_colonnes(self) -> int:
        """Renvoie 1 si une colonne contient trois ronds, -1 si elle contient trois croix, 0 sinon."""
        for y in range(3):
            if self.grille[0][y] == 1 and self.grille[1][y] == 1 and self.grille[2][y] == 1:
                return 1
            if self.grille[0][y] == -1 and self.grille[1][y] == -1 and self.grille[2][y] == -1:
                return -1
        return 0
```

Pour une colonne `y`, on regarde la même position `y` dans chacune des 3 lignes.

### 2(c) `verifier_diagonales`

```python
    def verifier_diagonales(self) -> int:
        """Renvoie 1 si une diagonale contient trois ronds, -1 si elle contient trois croix, 0 sinon."""
        g = self.grille
        if g[0][0] == 1 and g[1][1] == 1 and g[2][2] == 1:
            return 1
        if g[0][2] == 1 and g[1][1] == 1 and g[2][0] == 1:
            return 1
        if g[0][0] == -1 and g[1][1] == -1 and g[2][2] == -1:
            return -1
        if g[0][2] == -1 and g[1][1] == -1 and g[2][0] == -1:
            return -1
        return 0
```

Les deux diagonales sont `(0,0) (1,1) (2,2)` et `(0,2) (1,1) (2,0)`.

### 2(d) `evaluer_grille`

```python
    def evaluer_grille(self) -> int:
        """Renvoie 1 si les ronds ont gagné, -1 si les croix ont gagné, 0 sinon."""
        if self.verifier_lignes() != 0:
            return self.verifier_lignes()
        if self.verifier_colonnes() != 0:
            return self.verifier_colonnes()
        return self.verifier_diagonales()
```

Point attendu : il faut **utiliser** les trois méthodes précédentes, avec `self.` et des parenthèses. Sur une grille vide, `evaluer_grille()` renvoie bien `0`.

### 3(a) `jouer`

```python
    def jouer(self, x: int, y: int) -> None:
        """Place le symbole du joueur dont c'est le tour dans la case (x, y), puis change de joueur."""
        self.grille[x][y] = self.tour
        self.tour = -self.tour
```

Points attendus :
- on utilise l'attribut `tour` pour savoir quel symbole poser ;
- on met à jour `tour` à la fin ;
- on ne retourne rien.

Avec d'autres types, le changement de joueur s'écrit avec un `if` : par exemple `if self.tour == "o": self.tour = "x"`, `else: self.tour = "o"`.

### 3(b) Programme principal

```python
partie = Morpion()
resultat = 0
nb_tours = 0
while nb_tours < 9 and resultat == 0:
    x = int(input("Ligne x (0, 1 ou 2) : "))
    y = int(input("Colonne y (0, 1 ou 2) : "))
    partie.jouer(x, y)
    resultat = partie.evaluer_grille()
    nb_tours = nb_tours + 1

if resultat == 1:
    print("Les ronds gagnent !")
elif resultat == -1:
    print("Les croix gagnent !")
else:
    print("Égalité !")
```

Points attendus :
- la boucle s'arrête au bout de 9 tours **ou** dès que quelqu'un gagne : d'où la condition `nb_tours < 9 and resultat == 0` ;
- `input` renvoie une chaîne, d'où `int(...)` ;
- après la boucle, `resultat` indique qui a gagné : s'il vaut 0 après 9 tours, il y a égalité.

Une boucle `for tour in range(9)` avec un `break` quand quelqu'un gagne est aussi acceptée.

**Exécution vérifiée** :
- **La partie de la figure 1**, avec les coups (1,1), (0,1), (1,0), (1,2), (2,0), (0,2), (0,0) : le jeu s'arrête après 7 tours et affiche `Les ronds gagnent !` (colonne de gauche).
- Croix alignées en diagonale : `Les croix gagnent !` après 6 tours.
- Croix alignées sur une ligne : `Les croix gagnent !` après 6 tours.
- Grille remplie sans alignement : `Égalité !` après 9 tours.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

### Question 1 : attributs

| Classe | Attribut | Type |
|---|---|---|
| `Point` | `nom` | `str` |
| `Point` | `position` | `tuple` de deux nombres `(x, y)` |
| `Rectangle` | `points` | `list` de 4 objets `Point` |

**Piège** : `largeur` et `hauteur` ne sont **pas** des attributs de `Rectangle`. Ce sont des arguments du constructeur, puis des variables locales de `calculer_aire`, mais elles ne sont jamais enregistrées avec `self.`. La classe `Rectangle` n'a donc **qu'un seul attribut**, `points`.

### Question 2 : méthodes

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Point` | `__init__` | `nom : str`, `position : tuple` | `None` |
| `Point` | `afficher_info` | — | `None` (elle **affiche**, mais ne **retourne** rien) |
| `Rectangle` | `__init__` | `position : tuple`, `largeur : int`, `hauteur : int` | `None` |
| `Rectangle` | `calculer_aire` | — | `int` |

### Question 3

**Ce qui se passe dans le programme principal** :
- `origine.position` vaut `(-2, -1)`.
- Le rectangle a une largeur de 4 et une hauteur de 2.
- Ses 4 points sont `A (-2, -1)`, `B (2, -1)`, `C (2, 1)` et `D (-2, 1)`.

| Ligne | Instruction | Résultat |
|---|---|---|
| 31 | `origine.position[0]` | `-2` |
| 32 | `origine["nom"]` | **Erreur `TypeError`** : un objet `Point` n'est pas un dictionnaire, on ne peut pas utiliser les crochets ; on accède à un attribut avec un point : `origine.nom`. |
| 33 | `rect.calculer_aire()` | `8` : largeur = 2 − (−2) = 4, hauteur = 1 − (−1) = 2, et 4 × 2 = 8. |
| 34 | `rect.pointA` | **Erreur `AttributeError`** : un `Rectangle` n'a pas d'attribut `pointA` ; `"A"` est le **nom** d'un point stocké dans la liste `points`, pas un attribut. |
| 35 | `rect.points.pointA` | **Erreur `AttributeError`** : `rect.points` est une **liste**, qui n'a pas d'attribut `pointA` ; le point A s'obtient avec `rect.points[0]`. |
| 36 | `rect.points[1].position[0]` | `2` : `points[1]` est le point B, de position `(2, -1)`. |

### Question 4 : diagrammes UML

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│              Point               │     │            Rectangle             │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + nom : str                      │     │ + points : list                  │
│ + position : tuple               │     │                                  │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + __init__(nom : str,            │     │ + __init__(position : tuple,     │
│            position : tuple)     │     │            largeur : int,        │
│ + afficher_info()                │     │            hauteur : int)        │
│                                  │     │ + calculer_aire() : int          │
└──────────────────────────────────┘     └──────────────────────────────────┘
```

Points attendus :
- trois compartiments : le nom de la classe, les attributs, puis les méthodes ;
- le type de chaque attribut ;
- `Rectangle` n'a que l'attribut `points` (et ni `largeur` ni `hauteur`) ;
- pour chaque méthode, ses arguments avec leur type (sans `self`) et son type de retour.

Pour aller plus loin, ce n'est plus au programme de cette année : on pourrait relier les deux classes par une composition, car un rectangle crée et contient 4 points.
