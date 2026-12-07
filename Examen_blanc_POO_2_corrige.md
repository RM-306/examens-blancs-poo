# Corrigé – Examen blanc n°2 de POO en Python

> Toutes les réponses ci-dessous ont été vérifiées en exécutant le code.
> Fais d'abord l'examen seul, en 1h30, avant de lire ce corrigé.

---

## Exercice 1 : Bases de Python (6 points)

### Question 1 (2,5 pts – environ 0,3 pt par ligne)

| Ligne | Instruction | Résultat |
|---|---|---|
| 18 | `type(films)` | `<class 'list'>` |
| 19 | `type(films[0])` | `<class 'tuple'>` |
| 20 | `type(films[0][2])` | `<class 'int'>` (la valeur est `2010`) |
| 21 | `type(films[1][0][3])` | `<class 'str'>` : `films[1][0]` est `"Le Roi Lion"`, et son caractère d'indice 3 est `"R"`, qui est encore une chaîne. |
| 22 | `type(films[5])` | **Erreur `IndexError`** : la liste a 5 éléments, d'indices 0 à 4 ; l'indice 5 n'existe pas. |
| 23 | `type(films["Dune"])` | **Erreur `TypeError`** : on accède à une liste par un indice entier, pas par une chaîne (ce n'est pas un dictionnaire). |
| 24 | `len(films[2][0])` | `12` : c'est la longueur de la chaîne `"Interstellar"`. |
| 25 | `films[0][3] = 9.0` | **Erreur `TypeError`** : un tuple n'est pas modifiable, on ne peut pas changer un de ses éléments. |

**Pièges à retenir** : on indexe une liste avec un entier (pas avec une chaîne) ; un tuple ne se modifie pas ; un caractère d'une chaîne est une chaîne.

### Question 2 (1,5 pt)

- Ligne 28 : `['Inception', 'Interstellar', 'Dune']`
- Ligne 29 : `[]` (aucun film n'a le genre `"Comédie"`)
- **En général**, `fonction(t, c)` parcourt une liste de tuples et renvoie la **liste des premiers éléments** (les titres) des tuples dont le **deuxième élément** (le genre) vaut `c`. Autrement dit, elle renvoie les titres des films d'un genre donné.

### Question 3 (2 pts : 0,5 nom de la fonction, 0,5 noms des variables, 1 docstring)

```python
def titres_du_genre(films: list, genre: str) -> list:
    """
    Renvoie les titres des films d'un genre donné.

    Parameters
    ----------
    films : list
        Liste de tuples (titre, genre, année, note)
    genre : str
        Genre recherché

    Returns
    -------
    list
        Titres des films de ce genre, dans l'ordre de la liste
    """
    titres = []
    for film in films:
        if film[1] == genre:
            titres.append(film[0])
    return titres
```

Il faut aussi modifier les appels : `print(titres_du_genre(films, "SF"))`.

---

## Exercice 2 : La playlist (10 points)

### 1(a) Types des attributs (1 pt)

| Attribut | Type | Justification |
|---|---|---|
| `nom` | `str` | Le nom est un texte. |
| `morceaux` | `list` de `tuple` | Une **liste** garde l'ordre d'ajout et se modifie (ajout, suppression). Chaque morceau est un **tuple** `(titre, durée)`, par exemple `("Piano", 242)` : un couple de valeurs fixes, de types `str` et `int`. |

Variante acceptée : deux listes parallèles (titres et durées), mais elle est moins pratique. Un dictionnaire `{titre: durée}` est accepté avec une justification, mais il ne permet pas deux morceaux du même titre.

### 1(b) Constructeur (1 pt)

```python
class Playlist:

    def __init__(self, nom: str):
        self.nom = nom
        self.morceaux = []
```

### 2(a) `ajouter` (0,5 pt)

```python
    def ajouter(self, titre: str, duree: int) -> None:
        """Ajoute un morceau à la fin de la playlist."""
        self.morceaux.append((titre, duree))
```

Attention aux doubles parenthèses : on ajoute **un** tuple.

### 2(b) `duree_totale` (1 pt)

```python
    def duree_totale(self) -> int:
        """Renvoie la durée totale de la playlist, en secondes."""
        total = 0
        for morceau in self.morceaux:
            total = total + morceau[1]
        return total
```

### 2(c) `duree_totale_texte` (1 pt)

```python
    def duree_totale_texte(self) -> str:
        """Renvoie la durée totale sous la forme "9 min 7 s"."""
        total = self.duree_totale()
        return f"{total // 60} min {total % 60} s"
```

`//` donne le quotient de la division entière (les minutes), `%` donne le reste (les secondes) : 547 // 60 = 9 et 547 % 60 = 7.

### 2(d) `plus_long` (1,5 pt)

```python
    def plus_long(self) -> str:
        """Renvoie le titre du morceau le plus long, ou "" si la playlist est vide."""
        if len(self.morceaux) == 0:
            return ""
        titre_max = self.morceaux[0][0]
        duree_max = self.morceaux[0][1]
        for morceau in self.morceaux:
            if morceau[1] > duree_max:
                titre_max = morceau[0]
                duree_max = morceau[1]
        return titre_max
```

Points attendus : le cas de la liste vide, l'initialisation avec le premier morceau (et pas avec 0 sans réfléchir), et la mise à jour du titre **et** de la durée.

### 2(e) `contient` (0,5 pt)

```python
    def contient(self, titre: str) -> bool:
        """Renvoie True si un morceau porte ce titre."""
        for morceau in self.morceaux:
            if morceau[0] == titre:
                return True
        return False
```

### 3(a) `supprimer` (1,5 pt)

```python
    def supprimer(self, titre: str) -> bool:
        """Retire le premier morceau qui porte ce titre ; renvoie True si réussi."""
        for i in range(len(self.morceaux)):
            if self.morceaux[i][0] == titre:
                self.morceaux.pop(i)
                return True
        return False
```

Le `return True` juste après `pop` est important : on arrête la boucle dès qu'on a supprimé, sinon les indices seraient décalés.

### 3(b) Programme principal (2 pts)

```python
playlist = Playlist("Révisions")
choix = ""
while choix != "0":
    print("1 : ajouter  2 : durée totale  3 : plus long  4 : supprimer  0 : quitter")
    choix = input("Votre choix : ")
    if choix == "1":
        titre = input("Titre : ")
        duree = int(input("Durée en secondes : "))
        playlist.ajouter(titre, duree)
    elif choix == "2":
        print("Durée totale :", playlist.duree_totale_texte())
    elif choix == "3":
        print("Morceau le plus long :", playlist.plus_long())
    elif choix == "4":
        titre = input("Titre à supprimer : ")
        if playlist.supprimer(titre):
            print(titre, "a été supprimé")
        else:
            print(titre, "n'est pas dans la playlist")
print("Au revoir")
```

Points attendus : la boucle `while` avec sa condition d'arrêt, `input` renvoie une chaîne (d'où `choix == "1"` et `int(...)` pour la durée), le `if / elif`, l'utilisation des méthodes, et le message final.

**Exécution vérifiée** : ajout de Lofi (185 s) et Piano (242 s), puis durée → `7 min 7 s`, plus long → `Piano`, suppression de Jazz → `Jazz n'est pas dans la playlist`, suppression de Piano → `Piano a été supprimé`, durée → `3 min 5 s`, puis `0` → `Au revoir`.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

### Question 1 : attributs (1,5 pt)

| Classe | Attribut | Type |
|---|---|---|
| `Etudiant` | `nom` | `str` |
| `Etudiant` | `notes` | `list` de nombres (`int` ou `float`) |
| `Promotion` | `annee` | `int` |
| `Promotion` | `etudiants` | `list` d'objets `Etudiant` |

### Question 2 : méthodes (1,5 pt)

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Etudiant` | `__init__` | `nom : str`, `notes : list` | `None` |
| `Etudiant` | `ajouter_note` | `note : float` | `None` |
| `Etudiant` | `moyenne` | — | `float` (ou `int` 0 si aucune note) |
| `Etudiant` | `est_admis` | — | `bool` |
| `Promotion` | `__init__` | `annee : int` | `None` |
| `Promotion` | `inscrire` | `etudiant : Etudiant` | `None` |
| `Promotion` | `nb_admis` | — | `int` |

### Question 3 (2 pts – environ 0,3 pt par ligne)

**Le piège** : `e1` et `e2` reçoivent **la même liste** `notes_communes`. Une liste est modifiable, et les deux attributs `notes` désignent le même objet. Quand la ligne 38 ajoute 3 aux notes de Lina, Malik reçoit aussi ce 3. Les deux ont donc les notes `[12, 9, 3]`.

| Ligne | Instruction | Résultat |
|---|---|---|
| 44 | `e1.moyenne()` | `8.0` (24 / 3) |
| 45 | `e2.notes` | `[12, 9, 3]` : la même liste que Lina, qui a été modifiée. |
| 46 | `promo.nb_admis()` | `0` : les deux ont 8.0 de moyenne. Sans le piège, Malik aurait eu 10.5, et on aurait trouvé 1. |
| 47 | `promo.etudiants[1].nom` | `Malik` |
| 48 | `e1.moyenne` | Fonctionne, mais **sans les parenthèses** la méthode n'est pas appelée : on affiche l'objet méthode lui-même, du type `<bound method Etudiant.moyenne of <__main__.Etudiant object at 0x...>>`. |
| 49 | `promo.etudiants.nom` | **Erreur `AttributeError`** : `promo.etudiants` est une liste, qui n'a pas d'attribut `nom` ; il faudrait `promo.etudiants[0].nom`. |
| 50 | `e2.est_admis(15)` | **Erreur `TypeError`** : `est_admis` ne prend aucun argument en plus de `self`, et on lui en donne un. |

### Question 4 : diagrammes UML (1 pt)

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│             Etudiant             │     │            Promotion             │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + nom : str                      │     │ + annee : int                    │
│ + notes : list                   │     │ + etudiants : list               │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + __init__(nom : str,            │     │ + __init__(annee : int)          │
│            notes : list)         │     │ + inscrire(etudiant : Etudiant)  │
│ + ajouter_note(note : float)     │     │ + nb_admis() : int               │
│ + moyenne() : float              │     │                                  │
│ + est_admis() : bool             │     │                                  │
└──────────────────────────────────┘     └──────────────────────────────────┘
```

Points attendus :
- trois compartiments : le nom de la classe, les attributs, puis les méthodes ;
- le type de chaque attribut ;
- pour chaque méthode, ses arguments avec leur type (sans `self`) et son type de retour ;
- comme demandé, aucune relation dessinée entre les deux classes.
