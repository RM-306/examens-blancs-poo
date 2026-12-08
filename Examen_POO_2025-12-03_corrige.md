# Corrigé – Examen écrit de POO du 03/12/2025

> Corrigé non officiel, rédigé pour réviser. Toutes les réponses ont été vérifiées en exécutant le code.
> Le sujet ne donne pas le barème question par question, seulement le total de chaque exercice.
> Fais d'abord le sujet seul, en 1h30, avant de lire ce corrigé.

---

## Exercice 1 : Bases de Python (6 points)

### Question 1

| Ligne | Instruction | Résultat |
|---|---|---|
| 20 | `type(x)` | `<class 'dict'>` |
| 21 | `type(x[0])` | **Erreur `KeyError`** : `x` est un dictionnaire dont les clés sont des prénoms ; `0` n'est pas une clé. |
| 22 | `type("Alice")` | `<class 'str'>` |
| 23 | `type(x["Alice"])` | `<class 'list'>` (la valeur est `["Bob", "Didier", "Clara"]`) |
| 24 | `type(x["Alice"][0])` | `<class 'str'>` (la valeur est `"Bob"`) |
| 25 | `type(x["Alice"][0][3])` | **Erreur `IndexError`** : `x["Alice"][0]` est la chaîne `"Bob"`, qui a 3 caractères, d'indices 0 à 2 ; l'indice 3 n'existe pas. |
| 26 | `type(x["Bob"][3][0])` | `<class 'str'>` : `x["Bob"][3]` est `"Giselle"`, et son premier caractère `"G"` est encore une chaîne. |

**Pièges à retenir** :
- on accède à un dictionnaire par sa **clé**, pas par un indice ;
- on peut enchaîner les indices : dictionnaire → liste → chaîne → caractère ;
- un caractère d'une chaîne est une chaîne.

### Question 2

La ligne 29 affiche **`['Bob', 'Giselle']`**.

On parcourt la liste de Clara, `["Alice", "Bob", "Didier", "Giselle"]`, et on garde les prénoms qui sont aussi dans la liste de Farouk, `["Bob", "Emma", "Giselle"]`.

**En général**, `fonction(a, b, c)` renvoie la liste des éléments de `a[b]` qui sont aussi dans `a[c]`, dans l'ordre de `a[b]`. Si on voit `x` comme un réseau d'amis, elle renvoie **les amis communs** de `b` et de `c`.

`r += [p]` revient à faire `r.append(p)`.

### Question 3

```python
def amis_communs(amis: dict, personne1: str, personne2: str) -> list:
    """
    Renvoie la liste des amis communs à deux personnes.

    Parameters
    ----------
    amis : dict
        Dictionnaire qui associe à chaque prénom la liste de ses amis
    personne1 : str
        Prénom de la première personne
    personne2 : str
        Prénom de la deuxième personne

    Returns
    -------
    list
        Amis de personne1 qui sont aussi amis de personne2,
        dans l'ordre de la liste de personne1
    """
    communs = []
    for ami in amis[personne1]:
        if ami in amis[personne2]:
            communs += [ami]
    return communs
```

Il faut aussi modifier l'appel : `print(amis_communs(x, "Clara", "Farouk"))`. On peut aussi renommer `x` en `amis` dans le programme principal.

---

## Exercice 2 : Comprendre un programme orienté objet (6 points)

### Question 1 : attributs

| Classe | Attribut | Type |
|---|---|---|
| `Livre` | `titre` | `str` |
| `Livre` | `auteur` | `Auteur` (un objet de la classe `Auteur`) |
| `Auteur` | `nom` | `str` |
| `Auteur` | `prenom` | `str` |
| `Auteur` | `bibliographie` | `list` d'objets `Livre` |

Attention : `bibliographie` est bien un attribut, même s'il n'est pas un argument du constructeur.

### Question 2 : méthodes

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Livre` | `__init__` | `titre : str`, `auteur : Auteur` | `None` |
| `Livre` | `afficher_info` | — | `None` (elle **affiche**, mais ne **retourne** rien) |
| `Auteur` | `__init__` | `nom : str`, `prenom : str` | `None` |
| `Auteur` | `ajouter_livre` | `livre : Livre` | `None` |

**Ce qui se passe dans le programme principal** :
- `Auteur("Hugo", "Victor")` : l'ordre des arguments est `(nom, prenom)`, donc `nom` vaut `"Hugo"` et `prenom` vaut `"Victor"`.
- Quand on crée `livre1`, le constructeur de `Livre` appelle `auteur.ajouter_livre(self)`, ce qui ajoute le livre à la bibliographie de l'auteur.
- Après la ligne 33, `auteur.bibliographie` vaut donc `[livre1, livre2]`.
- Les `raise ValueError(...)` déclenchent une erreur volontaire si on passe un objet du mauvais type. Ici, ils ne sont jamais déclenchés.

### Question 3

| Ligne | Instruction | Résultat |
|---|---|---|
| 36 | `auteur.prenom` | `Victor` |
| 37 | `auteur['nom']` | **Erreur `TypeError`** : un objet `Auteur` n'est pas un dictionnaire, on ne peut pas utiliser les crochets ; on accède à un attribut avec un point : `auteur.nom`. |
| 38 | `livre1.titre` | `Les Misérables` |
| 39 | `auteur.livre1` | **Erreur `AttributeError`** : `livre1` est le nom d'une variable du programme principal, pas un attribut de l'objet `auteur`. |
| 40 | `auteur.bibliographie.livre1` | **Erreur `AttributeError`** : `auteur.bibliographie` est une **liste**, qui n'a pas d'attribut `livre1` ; on accède à ses éléments par indice : `auteur.bibliographie[0]`. |
| 41 | `auteur.bibliographie[1].auteur.nom` | `Hugo` : `bibliographie[1]` est `livre2`, son auteur est l'objet `auteur`, dont le `nom` est `"Hugo"`. |

### Question 4 : diagrammes UML

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│              Livre               │     │              Auteur              │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + titre : str                    │     │ + nom : str                      │
│ + auteur : Auteur                │     │ + prenom : str                   │
│                                  │     │ + bibliographie : list           │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + __init__(titre : str,          │     │ + __init__(nom : str,            │
│            auteur : Auteur)      │     │            prenom : str)         │
│ + afficher_info()                │     │ + ajouter_livre(livre : Livre)   │
└──────────────────────────────────┘     └──────────────────────────────────┘
```

Points attendus :
- trois compartiments : le nom de la classe, les attributs, puis les méthodes ;
- le type de chaque attribut, y compris `bibliographie` ;
- pour chaque méthode, ses arguments avec leur type (sans `self`) et son type de retour.

Pour aller plus loin, ce n'est plus au programme de cette année : on pourrait relier les deux classes par une association (un livre a 1 auteur, un auteur a plusieurs livres).

---

## Exercice 3 : Le puissance 4 (11 points)

### Question 1 : types des attributs

| Attribut | Type | Justification |
|---|---|---|
| `grille` | `list` de 6 `list` de 7 `int` | Une liste de listes représente bien un tableau à 2 dimensions (6 rangées de 7 cases), et elle est **modifiable**, ce qui permet de poser des jetons. Chaque case vaut `0` si elle est vide, `1` pour un jeton jaune et `2` pour un jeton rouge. |
| `joueur` | `int` | Il vaut `1` quand c'est aux jaunes de jouer et `2` quand c'est aux rouges : ce sont les mêmes valeurs que dans la grille, ce qui permet de poser directement le jeton du joueur. |

Variantes acceptées :
- des chaînes `"."`, `"J"`, `"R"` dans la grille ;
- un booléen `tour_jaunes` (`True` si c'est aux jaunes de jouer) ;
- une chaîne `"jaune"` / `"rouge"` pour le joueur.

Il faut justifier son choix, et le reste du code doit rester cohérent avec ce choix.

### Question 2 : constructeur

```python
class Puissance4:

    def __init__(self):
        self.grille = []
        for i in range(6):
            self.grille.append([0, 0, 0, 0, 0, 0, 0])
        self.joueur = 1
```

Points attendus :
- la grille est vide au départ : 6 rangées de 7 zéros ;
- les jaunes commencent, donc `self.joueur = 1`.

**Piège classique** : écrire `self.grille = [[0] * 7] * 6`. Cela crée **6 fois la même liste**, donc poser un jeton dans une rangée le pose dans toutes les rangées. La boucle avec `append` crée bien 6 listes différentes.

Convention utilisée : la rangée `0` est **en haut** de la grille et la rangée `5` est **en bas**.

### Question 3 : `jouer`

```python
    def jouer(self, colonne: int) -> bool:
        """Place le jeton du joueur dans la colonne ; renvoie False si la partie est finie."""
        # le jeton descend jusqu'à la case vide la plus basse
        ligne = 5
        while self.grille[ligne][colonne] != 0:
            ligne = ligne - 1
        self.grille[ligne][colonne] = self.joueur

        resultat = self.verifier_grille()
        if resultat == 1:
            print("Les jaunes ont gagné !")
            return False
        elif resultat == 2:
            print("Les rouges ont gagné !")
            return False
        elif resultat == 3:
            print("Match nul !")
            return False

        # la partie continue : c'est à l'autre joueur
        if self.joueur == 1:
            self.joueur = 2
        else:
            self.joueur = 1
        return True
```

Points attendus :
- on cherche la case vide **la plus basse** de la colonne, en partant du bas (rangée 5) et en remontant ;
- on pose le jeton du joueur dont c'est le tour ;
- on utilise `verifier_grille` et on traite les 4 cas, avec les 3 messages de fin ;
- on change de joueur ;
- on retourne `False` si la partie est terminée et `True` sinon.

La boucle `while` ne sort jamais de la grille, car l'énoncé garantit que la colonne n'est pas pleine.

L'énoncé dit que `verifier_grille` retourne « un entier entre 0 et 4 », mais il ne décrit que les cas 0 à 3. On ne traite donc que ces 4 cas.

### Question 4 : `valide`

```python
    def valide(self, colonne: int) -> bool:
        """Renvoie True si on peut jouer dans cette colonne."""
        if colonne < 0 or colonne > 6:
            return False
        return self.grille[0][colonne] == 0
```

Points attendus :
- on teste les bornes **avant** d'accéder à la grille, sinon `self.grille[0][9]` provoquerait une `IndexError` ;
- une colonne est pleine si sa case **du haut** (rangée 0) est occupée.

Vérifié : `valide(-1)` → `False`, `valide(7)` → `False`, `valide(0)` → `True`, et une colonne remplie de 6 jetons → `False`.

### Question 5 : programme principal

```python
from random import choice

partie = Puissance4()
en_cours = True
while en_cours:
    if partie.joueur == 1:
        # tour des jaunes : l'utilisateur choisit
        colonne = int(input("Jaunes, choisissez une colonne (0 à 6) : "))
        while not partie.valide(colonne):
            colonne = int(input("Colonne non valide, choisissez-en une autre : "))
    else:
        # tour des rouges : l'IA tire au sort parmi les colonnes valides
        colonnes_valides = []
        for c in range(7):
            if partie.valide(c):
                colonnes_valides.append(c)
        colonne = choice(colonnes_valides)
    en_cours = partie.jouer(colonne)
```

Points attendus :
- l'import de `choice` depuis le module `random` ;
- une boucle principale qui s'arrête quand `jouer` retourne `False` ;
- pour les jaunes : `int(input(...))`, puis une boucle `while` qui redemande tant que la colonne n'est pas valide ;
- pour les rouges : construire la liste des colonnes valides, puis tirer au sort avec `choice` ;
- `jouer` affiche déjà le message de fin, il n'y a donc rien à ajouter après la boucle.

**Exécution vérifiée** :
- Saisies invalides : les colonnes `9` puis `-1` sont refusées, et la colonne `3` est acceptée.
- Partie complète contre l'IA : elle s'arrête sur `Les jaunes ont gagné !`.
- Tests séparés :
  - 4 jetons jaunes alignés verticalement : `jouer` affiche `Les jaunes ont gagné !` et retourne `False` au 7e coup ;
  - 4 jetons rouges alignés horizontalement : elle affiche `Les rouges ont gagné !` et retourne `False` au 8e coup.

### Annexe : une version de `verifier_grille` pour tester chez soi

L'énoncé la donne comme « déjà implémentée ». Elle n'est donc **pas à écrire** à l'examen. Mais sans elle, on ne peut pas exécuter le programme :

```python
    def verifier_grille(self) -> int:
        """0 : le jeu continue, 1 : les jaunes ont gagné, 2 : les rouges ont gagné, 3 : match nul."""
        directions = [(0, 1), (1, 0), (1, 1), (1, -1)]
        for ligne in range(6):
            for colonne in range(7):
                jeton = self.grille[ligne][colonne]
                if jeton != 0:
                    for direction in directions:
                        aligne = True
                        for k in range(1, 4):
                            l = ligne + direction[0] * k
                            c = colonne + direction[1] * k
                            if l < 0 or l > 5 or c < 0 or c > 6 or self.grille[l][c] != jeton:
                                aligne = False
                        if aligne:
                            return jeton
        for colonne in range(7):
            if self.grille[0][colonne] == 0:
                return 0
        return 3
```
