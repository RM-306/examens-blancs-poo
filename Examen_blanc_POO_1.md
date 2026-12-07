# UM4EE101 – Programmation Orientée Objet en Python
## Examen blanc n°1 (entraînement) – version corrigée pour le nouveau programme

**Durée : 1h30 — Une feuille A4 recto-verso manuscrite autorisée**

> **Remarques**
> - Examen d'entraînement, limité au nouveau programme de révision : fonctions, conditions, boucles, structures de données (listes, tuples, dictionnaires, chaînes), classes, attributs, représentation UML d'une classe (sans les relations entre classes).
> - Les exercices sont indépendants et peuvent être réalisés dans l'ordre voulu.
> - Lorsque vous écrivez du code Python, l'indentation doit être clairement visible.
> - Le barème est sur 22 points, dont 2 points bonus.

---

## Exercice 1 : Bases de Python (6 points)

On vous fournit le programme suivant :

```python
 1  def fonction(d, s):
 2      r = 0
 3      for k in d:
 4          if d[k] >= s:
 5              r = r + 1
 6      return r
 7
 8
 9  notes = {
10      "Alice": [12, 15, 9],
11      "Bilal": [8, 11],
12      "Chloé": [17, 14, 16, 18],
13      "David": [10],
14  }
15
16  moyennes = {}
17  for nom in notes:
18      moyennes[nom] = sum(notes[nom]) / len(notes[nom])
19
20  # Question 1
21  print(type(notes))
22  print(type(notes["Alice"]))
23  print(type(notes["Alice"][1]))
24  print(type(notes[0]))
25  print(type(notes["Chloé"][4]))
26  print(type(moyennes["David"]))
27  print(type("Bilal"[0]))
28
29  # Question 2
30  print(fonction(moyennes, 12))
```

1. **(2,5 pts)** Pour chaque instruction de la ligne 21 à la ligne 27, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. **(1,5 pt)** Que contient le dictionnaire `moyennes` après la ligne 18 ? Qu'affiche l'instruction ligne 30 ? De manière générale, que fait la fonction `fonction` ?
3. **(2 pts)** Modifiez la définition de la fonction `fonction` afin que le programme soit plus compréhensible. La nouvelle fonction doit réaliser exactement le même traitement, mais doit posséder une docstring, un nom explicite, et manipuler des variables dont les noms sont également explicites.

---

## Exercice 2 : Implémenter et utiliser une classe (10 points)

Les règles du jeu du **pendu** sont les suivantes :
- Un mot secret est choisi. Au départ, le joueur ne voit qu'un tiret bas `_` par lettre du mot.
- À chaque tour, le joueur propose une lettre. Si elle est dans le mot, toutes ses occurrences sont dévoilées. Sinon, le joueur perd un essai.
- Le joueur gagne s'il découvre toutes les lettres du mot. Il perd s'il n'a plus d'essais.

Exemple avec le mot `PYTHON` et 6 essais :

| Tour | Lettre proposée | Mot affiché | Essais restants |
|---|---|---|---|
| départ | — | `______` | 6 |
| 1 | `O` | `____O_` | 6 |
| 2 | `E` | `____O_` | 5 |
| 3 | `P` | `P___O_` | 5 |
| 4 | `T` | `P_T_O_` | 5 |

Dans cet exercice, on souhaite implémenter une classe permettant de jouer au pendu.

### 1. Première partie : représenter une partie de pendu

(a) **(1,5 pt)** La classe `Pendu` doit posséder des attributs permettant de représenter :
- le mot secret ;
- les lettres déjà proposées par le joueur ;
- le nombre d'essais restants.

Pour chacun des trois attributs, proposez un type de variable adéquat, en justifiant votre réponse.

(b) **(1 pt)** À partir de votre réponse à la question précédente, déclarez la classe `Pendu` et implémentez son constructeur. Le constructeur prend en argument le mot secret et le nombre d'essais, qui vaut 6 par défaut. Initialement, aucune lettre n'a été proposée.

### 2. Deuxième partie : consulter l'état de la partie

(a) **(1,5 pt)** Implémentez une méthode `mot_affiche` qui ne prend rien en argument (d'autre que `self`) et qui retourne une chaîne de caractères : le mot secret où chaque lettre non encore proposée est remplacée par `_`. Par exemple, `"P_T_O_"` au tour 4 de l'exemple.

(b) **(1 pt)** Implémentez une méthode `est_gagne` qui retourne `True` si toutes les lettres du mot secret ont été proposées, et `False` sinon.

(c) **(0,5 pt)** Implémentez une méthode `est_perdu` qui retourne `True` si le joueur n'a plus d'essais, et `False` sinon.

(d) **(1 pt)** Implémentez une méthode `etat` qui retourne une chaîne de caractères décrivant l'état de la partie, par exemple `"P_T_O_ (5 essais restants)"` au tour 4 de l'exemple. Vous pouvez utiliser la méthode `mot_affiche`.

### 3. Troisième partie : implémenter le déroulement d'une partie

(a) **(1,5 pt)** Implémentez une méthode `proposer` qui prend en argument une lettre et met à jour la partie :
- si la lettre a déjà été proposée, la méthode affiche `"Lettre déjà proposée"` et ne change rien ;
- sinon, la lettre est ajoutée aux lettres proposées, et si elle n'est pas dans le mot secret, le joueur perd un essai.

La méthode `proposer` ne devra rien retourner.

(b) **(2 pts)** Écrivez un programme principal qui instancie votre classe `Pendu` avec le mot `"PYTHON"` et implémente le déroulement d'une partie. À chaque tour, votre programme doit :
- afficher l'état de la partie ;
- demander une lettre au joueur (on supposera que le joueur tape toujours une seule lettre majuscule) ;
- proposer cette lettre.

Le jeu s'arrête quand le joueur a gagné ou perdu. Votre programme devra alors afficher un message indiquant si le joueur a gagné ou perdu, et rappeler le mot secret.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

On vous fournit le programme suivant :

```python
 1  class Compte:
 2      def __init__(self, titulaire, solde):
 3          self.titulaire = titulaire
 4          self.solde = solde
 5          self.operations = []
 6
 7      def deposer(self, montant):
 8          self.solde = self.solde + montant
 9          self.operations.append(montant)
10
11      def retirer(self, montant):
12          if montant > self.solde:
13              return False
14          self.solde = self.solde - montant
15          self.operations.append(-montant)
16          return True
17
18      def description(self):
19          return self.titulaire + " : " + str(self.solde) + " euros"
20
21
22  class Banque:
23      def __init__(self, nom):
24          self.nom = nom
25          self.comptes = []
26
27      def ouvrir_compte(self, titulaire, solde):
28          compte = Compte(titulaire, solde)
29          self.comptes.append(compte)
30          return compte
31
32      def total(self):
33          somme = 0
34          for compte in self.comptes:
35              somme = somme + compte.solde
36          return somme
37
38
39  # Programme principal
40  banque = Banque("Banque du Campus")
41  a = banque.ouvrir_compte("Ana", 100)
42  b = banque.ouvrir_compte("Bob", 50)
43  b.deposer(30)
44  c = b
45  c.retirer(20)
46
47  # Question 3
48  print(a.retirer(150))
49  print(b.solde)
50  print(b.operations)
51  print(len(banque.comptes))
52  print(banque.comptes[1].description())
53  print(banque.total())
54  print(banque.comptes.titulaire)
55  print(a.deposer())
```

1. **(1,5 pt)** Quels sont les noms et les types des attributs des classes `Compte` et `Banque` ?
2. **(1,5 pt)** Quels sont les noms, les arguments (noms et types) et les types de retour des méthodes des classes `Compte` et `Banque` ? Votre réponse doit inclure les constructeurs.
3. **(2 pts)** Pour chaque instruction de la ligne 48 à la ligne 55, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes.
4. **(1 pt)** Donnez le diagramme de classe UML de la classe `Compte` et celui de la classe `Banque` (sans représenter de relation entre les deux classes).
