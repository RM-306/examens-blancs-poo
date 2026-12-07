# Corrigé – Examen blanc n°3 de POO en Python

> Toutes les réponses ci-dessous ont été vérifiées en exécutant le code.
> Fais d'abord l'examen seul, en 1h30, avant de lire ce corrigé.

---

## Exercice 1 : Bases de Python (6 points)

### Question 1 (2,5 pts – environ 0,3 pt par ligne)

| Ligne | Instruction | Résultat |
|---|---|---|
| 16 | `type(equipe)` | `<class 'dict'>` |
| 17 | `type(equipe["Ana"])` | `<class 'list'>` (la valeur associée à la clé `"Ana"` est `[12, 15]`) |
| 18 | `type(equipe["Ana"][1] / 3)` | `<class 'float'>` : `15 / 3` vaut `5.0`. L'opérateur `/` renvoie **toujours** un `float`, même si la division tombe juste. |
| 19 | `equipe["Bilal"][1]` | **Erreur `IndexError`** : la liste `[9]` n'a qu'un élément, d'indice 0 ; l'indice 1 n'existe pas. |
| 20 | `equipe[0]` | **Erreur `KeyError`** : un dictionnaire ne s'indexe pas par position, mais par clé ; il n'y a pas de clé `0`. |
| 21 | `mot[-1] + mot[1:3]` | `kay` : `mot[-1]` est le dernier caractère `"k"`, et `mot[1:3]` va de l'indice 1 inclus à l'indice 3 **exclu**, soit `"ay"`. |
| 22 | `len(equipe)` | `3` : la longueur d'un dictionnaire est son nombre de **clés**. |
| 23 | `mot[0] = "K"` | **Erreur `TypeError`** : une chaîne de caractères n'est pas modifiable, on ne peut pas changer un de ses caractères. |

**Pièges à retenir** :
- un dictionnaire s'indexe par clé, pas par position (`KeyError`, alors qu'une liste donne `IndexError`) ;
- `/` donne un `float`, `//` donne un `int` si les deux nombres sont entiers ;
- dans une tranche `[a:b]`, l'indice `b` est exclu ;
- une chaîne, comme un tuple, ne se modifie pas.

### Question 2 (1,5 pt)

- Ligne 26 : `{'k': 2, 'a': 2, 'y': 1}`
- Ligne 27 : `{'l': 2, 'a': 2}` (l'espace est ignoré grâce au test de la ligne 4)
- **En général**, `fonction(s)` parcourt la chaîne `s` caractère par caractère et renvoie un **dictionnaire** qui associe à chaque caractère (sauf l'espace) son **nombre d'apparitions** dans la chaîne.

### Question 3 (2 pts : 0,5 nom de la fonction, 0,5 noms des variables, 1 docstring)

```python
def compter_lettres(texte: str) -> dict:
    """
    Compte le nombre d'apparitions de chaque caractère d'un texte, sans les espaces.

    Parameters
    ----------
    texte : str
        Texte à analyser

    Returns
    -------
    dict
        Dictionnaire {caractère: nombre d'apparitions}
    """
    compteurs = {}
    for lettre in texte:
        if lettre != " ":
            if lettre in compteurs:
                compteurs[lettre] = compteurs[lettre] + 1
            else:
                compteurs[lettre] = 1
    return compteurs
```

Il faut aussi modifier les appels : `print(compter_lettres("kayak"))`.

---

## Exercice 2 : Le stock du magasin (10 points)

### 1(a) Types des attributs (1 pt)

| Attribut | Type | Justification |
|---|---|---|
| `nom` | `str` | Le nom du magasin est un texte. |
| `produits` | `dict` | On retrouve un produit **par son nom**, donc le nom sert de **clé**. La valeur associée est une **liste** `[prix, quantité]`, par exemple `"pomme": [0.5, 40]`, de types `float` et `int`. On choisit une liste plutôt qu'un tuple car la quantité doit pouvoir être **modifiée**. |

Variantes acceptées : une valeur sous forme de tuple `(prix, quantité)`, mais il faut alors remplacer tout le tuple à chaque modification ; ou deux dictionnaires `prix` et `quantites`. Une liste de listes `[nom, prix, quantité]` est acceptée, mais elle oblige à parcourir toute la liste pour retrouver un produit.

### 1(b) Constructeur (1 pt)

```python
class Stock:

    def __init__(self, nom: str):
        self.nom = nom
        self.produits = {}
```

### 2(a) `ajouter` (1 pt)

```python
    def ajouter(self, produit: str, prix: float, quantite: int) -> None:
        """Ajoute une quantité d'un produit ; le crée s'il n'existe pas."""
        if produit in self.produits:
            self.produits[produit][0] = prix
            self.produits[produit][1] = self.produits[produit][1] + quantite
        else:
            self.produits[produit] = [prix, quantite]
```

Points attendus : le test `in` sur le dictionnaire, la création de la liste `[prix, quantite]`, et l'**addition** de la quantité (et pas son remplacement).
Vérifié : après `ajouter("pomme", 0.6, 10)` sur 40 pommes, on obtient `[0.6, 50]`.

### 2(b) `valeur_totale` (1 pt)

```python
    def valeur_totale(self) -> float:
        """Renvoie la somme des prix unitaires multipliés par les quantités."""
        total = 0
        for produit in self.produits:
            total = total + self.produits[produit][0] * self.produits[produit][1]
        return total
```

`for produit in self.produits` parcourt les **clés** du dictionnaire. Sur l'exemple, on obtient `45.0`.

### 2(c) `plus_cher` (1,5 pt)

```python
    def plus_cher(self) -> str:
        """Renvoie le nom du produit le plus cher, ou "" si le stock est vide."""
        produit_max = ""
        prix_max = 0
        for produit in self.produits:
            if produit_max == "" or self.produits[produit][0] > prix_max:
                produit_max = produit
                prix_max = self.produits[produit][0]
        return produit_max
```

Points attendus : le cas du stock vide (ici, la boucle ne tourne pas et on renvoie `""`), la comparaison avec le prix maximum, et la mise à jour du nom **et** du prix. Une version avec `if len(self.produits) == 0: return ""` au début est bien sûr acceptée.

### 2(d) `epuises` (1 pt)

```python
    def epuises(self) -> list:
        """Renvoie la liste des noms des produits dont la quantité vaut 0."""
        noms = []
        for produit in self.produits:
            if self.produits[produit][1] == 0:
                noms.append(produit)
        return noms
```

Sur l'exemple : `['melon']`.

### 3(a) `vendre` (1,5 pt)

```python
    def vendre(self, produit: str, quantite: int) -> bool:
        """Retire une quantité vendue ; renvoie False si la vente est impossible."""
        if produit not in self.produits:
            return False
        if self.produits[produit][1] < quantite:
            return False
        self.produits[produit][1] = self.produits[produit][1] - quantite
        return True
```

Points attendus : les **deux** cas d'échec (produit inconnu, quantité insuffisante), et le fait que le stock n'est modifié qu'en cas de succès. Il faut tester l'existence du produit **avant** d'accéder à `self.produits[produit]`, sinon on aurait une `KeyError`.
Vérifié : avec 100 kiwis, `vendre("kiwi", 100)` → `True` ; puis `vendre("kiwi", 1)` → `False` ; `vendre("fraise", 1)` → `False`.

### 3(b) Programme principal (2 pts)

```python
stock = Stock("Primeur")
choix = ""
while choix != "0":
    print("1 : ajouter  2 : vendre  3 : valeur du stock  4 : produits épuisés  0 : quitter")
    choix = input("Votre choix : ")
    if choix == "1":
        produit = input("Produit : ")
        prix = float(input("Prix unitaire : "))
        quantite = int(input("Quantité : "))
        stock.ajouter(produit, prix, quantite)
    elif choix == "2":
        produit = input("Produit : ")
        quantite = int(input("Quantité : "))
        if stock.vendre(produit, quantite):
            print("Vente effectuée")
        else:
            print("Vente impossible")
    elif choix == "3":
        print("Valeur du stock :", stock.valeur_totale(), "€")
    elif choix == "4":
        liste = stock.epuises()
        if len(liste) == 0:
            print("Aucun produit épuisé")
        else:
            print("Produits épuisés :", liste)
print("Au revoir")
```

Points attendus :
- la boucle `while` avec sa condition d'arrêt ;
- `input` renvoie une chaîne, d'où `choix == "1"`, `float(...)` pour le prix et `int(...)` pour la quantité ;
- le `if / elif` ;
- l'utilisation de la valeur de retour de `vendre` dans un `if` ;
- le cas de la liste vide pour le choix 4, et le message final.

**Exécution vérifiée** :
- ajout de 40 pommes à 0,5 € et de 100 kiwis à 0,25 € ;
- valeur → `Valeur du stock : 45.0 €` ;
- épuisés → `Aucun produit épuisé` ;
- vente de 100 kiwis → `Vente effectuée` ;
- vente de 50 pommes → `Vente impossible` ;
- épuisés → `Produits épuisés : ['kiwi']` ;
- valeur → `Valeur du stock : 20.0 €` ;
- `0` → `Au revoir`.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

### Question 1 : attributs (1,5 pt)

| Classe | Attribut | Type |
|---|---|---|
| `Robot` | `nom` | `str` |
| `Robot` | `batterie` | `int` |
| `Robot` | `position` | `list` de deux `int` (`[x, y]`) |
| `Atelier` | `nom` | `str` |
| `Atelier` | `robots` | `dict` : clé `str` (le nom du robot), valeur objet `Robot` |

Attention : `position` est bien un attribut, même s'il n'est pas un argument du constructeur. Il est créé dans `__init__` avec `self.position`.

### Question 2 : méthodes (1,5 pt)

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Robot` | `__init__` | `nom : str`, `batterie : int` | `None` |
| `Robot` | `avancer` | `direction : str` | `bool` |
| `Robot` | `retour_base` | — | `None` |
| `Robot` | `afficher` | — | `None` (elle **affiche**, mais ne **retourne** rien) |
| `Atelier` | `__init__` | `nom : str` | `None` |
| `Atelier` | `ajouter` | `robot : Robot` | `None` |
| `Atelier` | `disponibles` | — | `list` de `str` |

### Question 3 (2 pts – environ 0,25 pt par ligne)

**Ce qui se passe avant la ligne 51** :
- Alpha commence avec 25 % de batterie.
- Premier `"N"` : position `[0, 1]`, batterie 15.
- Deuxième `"N"` : position `[0, 2]`, batterie 5.
- `"E"` : la batterie (5) est inférieure à 10, donc `avancer` renvoie `False` **sans bouger**.
- **Le piège** : `retour_base` écrit `position = [0, 0]` **sans `self.`**. Cela crée une simple variable locale, qui disparaît à la fin de la méthode. L'attribut `self.position` n'est **pas** modifié. La correction serait `self.position = [0, 0]`.

| Ligne | Instruction | Résultat |
|---|---|---|
| 51 | `r1.position` | `[0, 2]` : le robot n'est pas revenu à la base (voir le piège). |
| 52 | `r1.batterie` | `5` |
| 53 | `atelier.disponibles()` | `[]` : Alpha a 5 % et Beta a 5 %, aucun n'a au moins 10 %. |
| 54 | `r2.avancer("E")` | `False` : la batterie de Beta (5) est trop faible. |
| 55 | `r1.afficher()` | Affiche **deux lignes** : `Alpha en [0, 2] - 5 %` (le `print` dans la méthode), puis `None` (le `print` extérieur affiche la valeur retournée, et la méthode ne retourne rien). |
| 56 | `atelier.robots["Beta"].nom` | `Beta` : `atelier.robots["Beta"]` est l'objet `r2`. |
| 57 | `atelier.robots[0]` | **Erreur `KeyError`** : `robots` est un dictionnaire dont les clés sont les noms ; il n'y a pas de clé `0`. |
| 58 | `r1.vitesse` | **Erreur `AttributeError`** : un objet `Robot` n'a pas d'attribut `vitesse`. |

**Pièges à retenir** :
- dans une méthode, oublier `self.` crée une variable locale au lieu de modifier l'attribut ;
- une méthode qui fait un `print` sans `return` renvoie `None` ;
- un dictionnaire s'indexe par clé, pas par position.

### Question 4 : diagrammes UML (1 pt)

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│              Robot               │     │             Atelier              │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + nom : str                      │     │ + nom : str                      │
│ + batterie : int                 │     │ + robots : dict                  │
│ + position : list                │     │                                  │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + __init__(nom : str,            │     │ + __init__(nom : str)            │
│            batterie : int)       │     │ + ajouter(robot : Robot)         │
│ + avancer(direction : str) : bool│     │ + disponibles() : list           │
│ + retour_base()                  │     │                                  │
│ + afficher()                     │     │                                  │
└──────────────────────────────────┘     └──────────────────────────────────┘
```

Points attendus :
- trois compartiments : le nom de la classe, les attributs, puis les méthodes ;
- le type de chaque attribut, **y compris `position`**, qui n'est pas un argument du constructeur ;
- pour chaque méthode, ses arguments avec leur type (sans `self`) et son type de retour ;
- comme demandé, aucune relation dessinée entre les deux classes.
