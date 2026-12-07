# Corrigé – Examen blanc n°1 de POO en Python (version nouveau programme)

> Toutes les réponses ci-dessous ont été vérifiées en exécutant le code.
> Essaie d'abord de faire l'examen seul, en 1h30, avant de lire ce corrigé.

---

## Exercice 1 : Bases de Python (6 points)

### Question 1 (2,5 pts – environ 0,35 pt par ligne)

| Ligne | Instruction | Résultat |
|---|---|---|
| 21 | `type(notes)` | `<class 'dict'>` |
| 22 | `type(notes["Alice"])` | `<class 'list'>` |
| 23 | `type(notes["Alice"][1])` | `<class 'int'>` (la valeur est `15`) |
| 24 | `type(notes[0])` | **Erreur `KeyError`** : `notes` est un dictionnaire dont les clés sont des noms (chaînes) ; `0` n'est pas une clé. |
| 25 | `type(notes["Chloé"][4])` | **Erreur `IndexError`** : la liste de Chloé a 4 éléments, d'indices 0 à 3 ; l'indice 4 n'existe pas. |
| 26 | `type(moyennes["David"])` | `<class 'float'>` : la division `/` donne toujours un `float`, même `10 / 1 = 10.0`. |
| 27 | `type("Bilal"[0])` | `<class 'str'>` : un caractère d'une chaîne est encore une chaîne (`"B"`). |

**Pièges à retenir** : on accède à un dictionnaire par sa **clé**, pas par un indice ; `/` donne un `float`.

### Question 2 (1,5 pt)

- `moyennes` vaut `{"Alice": 12.0, "Bilal": 9.5, "Chloé": 16.25, "David": 10.0}`.
- La ligne 30 affiche **`2`** : seules Alice (12.0) et Chloé (16.25) ont une moyenne **supérieure ou égale** à 12. Attention, Alice compte bien, car le test est `>=`.
- **En général**, `fonction(d, s)` compte le nombre de clés du dictionnaire `d` dont la valeur est supérieure ou égale au seuil `s`.

### Question 3 (2 pts : 0,5 nom de la fonction, 0,5 noms des variables, 1 docstring)

```python
def compter_au_dessus_du_seuil(valeurs_par_cle: dict, seuil: float) -> int:
    """
    Compte les clés dont la valeur est supérieure ou égale à un seuil.

    Parameters
    ----------
    valeurs_par_cle : dict
        Dictionnaire qui associe une valeur numérique à chaque clé
    seuil : float
        Valeur minimale à atteindre

    Returns
    -------
    int
        Nombre de clés dont la valeur est supérieure ou égale au seuil
    """
    nombre = 0
    for cle in valeurs_par_cle:
        if valeurs_par_cle[cle] >= seuil:
            nombre = nombre + 1
    return nombre
```

Il faut aussi modifier l'appel : `print(compter_au_dessus_du_seuil(moyennes, 12))`.

---

## Exercice 2 : Le pendu (10 points)

### 1(a) Types des attributs (1,5 pt – 0,5 par attribut avec justification)

| Attribut | Type | Justification |
|---|---|---|
| `mot` | `str` | Un mot est une suite de caractères. On peut parcourir ses lettres avec `for lettre in mot`, et tester `lettre in mot`. |
| `lettres_proposees` | `list` de `str` | Le nombre de lettres proposées change pendant la partie : il faut un type **modifiable** auquel on peut ajouter des éléments (`append`), et dans lequel on peut tester l'appartenance (`in`). Un tuple ne convient pas, car il n'est pas modifiable. |
| `essais_restants` | `int` | C'est un compteur entier qui diminue de 1 à chaque erreur. |

### 1(b) Constructeur (1 pt)

```python
class Pendu:

    def __init__(self, mot: str, essais: int = 6):
        self.mot = mot
        self.lettres_proposees = []
        self.essais_restants = essais
```

Points attendus : `self` en premier argument, valeur par défaut `essais=6`, liste vide au départ.

### 2(a) `mot_affiche` (1,5 pt)

```python
    def mot_affiche(self) -> str:
        """Renvoie le mot avec _ à la place des lettres non trouvées."""
        resultat = ""
        for lettre in self.mot:
            if lettre in self.lettres_proposees:
                resultat = resultat + lettre
            else:
                resultat = resultat + "_"
        return resultat
```

### 2(b) `est_gagne` (1 pt)

```python
    def est_gagne(self) -> bool:
        """Renvoie True si toutes les lettres du mot ont été proposées."""
        for lettre in self.mot:
            if lettre not in self.lettres_proposees:
                return False
        return True
```

Variante acceptée : `return "_" not in self.mot_affiche()`, qui réutilise la méthode précédente.

### 2(c) `est_perdu` (0,5 pt)

```python
    def est_perdu(self) -> bool:
        """Renvoie True si le joueur n'a plus d'essais."""
        return self.essais_restants == 0
```

### 2(d) `etat` (1 pt)

```python
    def etat(self) -> str:
        """Renvoie l'état de la partie, par exemple "P_T_O_ (5 essais restants)"."""
        return self.mot_affiche() + " (" + str(self.essais_restants) + " essais restants)"
```

Points attendus :
- la méthode **retourne** la chaîne, elle ne l'affiche pas avec `print` ;
- `str(...)` est indispensable pour concaténer l'entier `essais_restants` avec des chaînes, sinon on a une `TypeError` ;
- on réutilise `self.mot_affiche()`, sans oublier `self.` ni les parenthèses.

Une f-string est aussi acceptée : `return f"{self.mot_affiche()} ({self.essais_restants} essais restants)"`.

### 3(a) `proposer` (1,5 pt)

```python
    def proposer(self, lettre: str) -> None:
        """Propose une lettre et met à jour la partie."""
        if lettre in self.lettres_proposees:
            print("Lettre déjà proposée")
        else:
            self.lettres_proposees.append(lettre)
            if lettre not in self.mot:
                self.essais_restants = self.essais_restants - 1
```

Points attendus : test « déjà proposée », ajout dans la liste, perte d'un essai **seulement** si la lettre n'est pas dans le mot, aucun `return` de valeur.

### 3(b) Programme principal (2 pts)

```python
partie = Pendu("PYTHON")

while not partie.est_gagne() and not partie.est_perdu():
    print(partie.etat())
    lettre = input("Proposez une lettre : ")
    partie.proposer(lettre)

if partie.est_gagne():
    print("Gagné ! Le mot était", partie.mot)
else:
    print("Perdu ! Le mot était", partie.mot)
```

Points attendus : instanciation, boucle `while` avec la bonne condition d'arrêt, `input`, appel de `proposer`, message final.

**Exécution vérifiée** avec les lettres O, E, P, T, Y, H, N :
```
______ (6 essais restants)
____O_ (6 essais restants)
____O_ (5 essais restants)
P___O_ (5 essais restants)
P_T_O_ (5 essais restants)
PYT_O_ (5 essais restants)
PYTHO_ (5 essais restants)
Gagné ! Le mot était PYTHON
```

**Partie perdue vérifiée** avec les lettres A, A, Z, X, W, V, U : le deuxième A affiche `Lettre déjà proposée` sans faire perdre d'essai, puis le compteur descend jusqu'à 0 et le programme affiche `Perdu ! Le mot était PYTHON`.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

### Question 1 : attributs (1,5 pt)

| Classe | Attribut | Type |
|---|---|---|
| `Compte` | `titulaire` | `str` |
| `Compte` | `solde` | `int` (ou `float`) |
| `Compte` | `operations` | `list` de nombres (les montants : positifs pour un dépôt, négatifs pour un retrait) |
| `Banque` | `nom` | `str` |
| `Banque` | `comptes` | `list` d'objets `Compte` |

Attention : `operations` est bien un attribut, même s'il n'est pas un argument du constructeur.

### Question 2 : méthodes (1,5 pt)

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Compte` | `__init__` | `titulaire : str`, `solde : int` | `None` |
| `Compte` | `deposer` | `montant : int` | `None` |
| `Compte` | `retirer` | `montant : int` | `bool` |
| `Compte` | `description` | — | `str` |
| `Banque` | `__init__` | `nom : str` | `None` |
| `Banque` | `ouvrir_compte` | `titulaire : str`, `solde : int` | `Compte` |
| `Banque` | `total` | — | `int` |

### Question 3 (2 pts – environ 0,25 pt par ligne)

**Ce qui se passe avant la ligne 48** :
- Ana a 100 €, Bob a 50 €.
- Ligne 43 : Bob dépose 30 €. Il a donc 80 €, et `operations` vaut `[30]`.
- **Le piège** : la ligne 44 `c = b` ne crée **pas** un nouveau compte. `c` et `b` sont deux noms pour **le même objet**. Donc `c.retirer(20)` retire 20 € **du compte de Bob** : il a 60 €, et `operations` vaut `[30, -20]`.

| Ligne | Instruction | Résultat |
|---|---|---|
| 48 | `a.retirer(150)` | `False` : 150 > 100, le retrait est refusé et le solde d'Ana reste à 100. |
| 49 | `b.solde` | `60` : le retrait fait avec `c` a modifié le compte de Bob. |
| 50 | `b.operations` | `[30, -20]` |
| 51 | `len(banque.comptes)` | `2` : `c = b` n'a pas créé de compte ; seul `ouvrir_compte` en ajoute à la banque. |
| 52 | `banque.comptes[1].description()` | `Bob : 60 euros` |
| 53 | `banque.total()` | `160` (100 + 60) |
| 54 | `banque.comptes.titulaire` | **Erreur `AttributeError`** : `banque.comptes` est une **liste**, qui n'a pas d'attribut `titulaire` ; il faudrait écrire `banque.comptes[0].titulaire`. |
| 55 | `a.deposer()` | **Erreur `TypeError`** : `deposer` attend un argument `montant`, et on ne lui en donne aucun. |

**Pièges à retenir** :
- `c = b` donne un deuxième nom au même objet, il ne le copie pas ;
- on ne peut pas accéder à l'attribut d'un élément à travers la liste entière ;
- il faut donner à une méthode tous ses arguments, sauf `self`, qui est passé automatiquement.

### Question 4 : diagrammes UML (1 pt)

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│              Compte              │     │              Banque              │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + titulaire : str                │     │ + nom : str                      │
│ + solde : int                    │     │ + comptes : list                 │
│ + operations : list              │     │                                  │
├──────────────────────────────────┤     ├──────────────────────────────────┤
│ + __init__(titulaire : str,      │     │ + __init__(nom : str)            │
│            solde : int)          │     │ + ouvrir_compte(titulaire : str, │
│ + deposer(montant : int)         │     │     solde : int) : Compte        │
│ + retirer(montant : int) : bool  │     │ + total() : int                  │
│ + description() : str            │     │                                  │
└──────────────────────────────────┘     └──────────────────────────────────┘
```

Points attendus :
- trois compartiments : le nom de la classe, les attributs, puis les méthodes ;
- le type de chaque attribut, **y compris `operations`**, qui n'est pas un argument du constructeur ;
- pour chaque méthode, ses arguments avec leur type (sans `self`) et son type de retour ;
- comme demandé, aucune relation dessinée entre les deux classes.
