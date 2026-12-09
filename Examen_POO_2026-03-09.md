# UM4EE101 – Programmation Orientée Objet en Python
## Examen écrit – 09/03/2026 (deuxième session)

**Durée : 1h30 — Une feuille A4 recto-verso manuscrite autorisée**

> **Remarques**
> - **ATTENTION : énoncé pour les CIMES et IPS**
> - Les exercices sont indépendants et peuvent être réalisés dans l'ordre voulu.
> - Des points de malus pourront être attribués aux copies mal soignées.
> - Lorsque vous écrivez du code python, il faut que l'indentation soit clairement visible.
> - Le barème est sur 22 points avec 2 point bonus.

---

## Exercice 1 : Bases de Python (6 points)

On vous fournit le programme suivant :

```python
 1  def fonction(a, b, c):
 2      for p in a[b]:
 3          if p in a[c]:
 4              return True
 5      return False
 6
 7
 8  x = {
 9      "Calais": ["Lille"],
10      "Lille": ["Calais", "Paris"],
11      "Paris": ["Lyon", "Nantes", "Vierzon", "Lille", "Nancy"],
12      "Nantes": ["Paris", "Vierzon"],
13      "Vierzon": ["Paris", "Nantes", "Bordeaux", "Lyon"],
14      "Lyon": ["Paris", "Vierzon", "Marseille", "Nancy"],
15      "Nancy": ["Paris", "Lyon"],
16      "Bordeaux": ["Vierzon", "Toulouse"],
17      "Marseille": ["Lyon", "Toulouse", "Nice"],
18      "Toulouse": ["Bordeaux", "Marseille"],
19      "Nice": ["Marseille"]
20  }
21
22  # Question 1
23  print(type(x))
24  print(type(x[0]))
25  print(type("Paris"))
26  print(type(x["Paris"]))
27  print(type(x["Paris"][0]))
28  print(type(x["Paris"][0][4]))
29  print(type(x["Paris"][4][0]))
30
31  # Question 2
32  print(fonction(x, "Marseille", "Vierzon"))
```

1. Pour chaque instruction de la ligne 23 à la ligne 29, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. Qu'affiche l'instruction ligne 32 ? De manière générale, qu'est-ce que fait la fonction `fonction` ?
3. Modifiez la définition de la fonction `fonction`, afin que le programme soit davantage compréhensible. La nouvelle fonction doit réaliser exactement le même traitement, mais doit posséder une docstring, un nom explicite, et doit manipuler des variables dont les noms sont également plus explicites.

---

## Exercice 2 : Implémenter et utiliser une classe (10 points)

Les règles du jeu du morpion (tic tac toe en anglais) sont les suivantes :
- Deux joueurs s'affrontent, un joueur joue les ronds `o` et l'autre les croix `x`.
- Les joueurs placent tour à tour leur symbole dans une case de la grille.
- Quand trois symboles sont alignés (vertical, horizontal, ou en diagonale) le joueur correspondant gagne.

<p align="center"><img src="figure1_morpion.svg" alt="Déroulement d'une partie de morpion en 8 grilles" width="100%"></p>

<p align="center"><b>Figure 1</b> – Exemple de déroulement d'une partie de morpion.</p>

Dans cet exercice, on souhaite implémenter une classe permettant de jouer au morpion.

### 1. Première partie : représenter une partie de morpion

(a) La classe `Morpion` doit posséder des attributs permettant de représenter :
- L'état du jeu : une grille de taille 3x3 avec pour chaque case une information permettant de dire si la case est vide, remplie d'un rond, ou remplie d'une croix.
- Le tour : si c'est aux ronds ou aux croix de jouer.

Pour chacun des deux attributs, proposez un type de variable adéquat, en justifiant votre réponse.

(b) À partir de votre réponse à la question précédente, déclarez la classe `Morpion` et implémentez son constructeur. Initialement, on supposera que la grille de jeu est vide, et que c'est aux ronds de jouer.

### 2. Deuxième partie : évaluer une grille de jeu

(a) Implémentez dans votre classe `Morpion` une méthode `verifier_lignes` qui ne prend rien en argument (d'autre que `self`) et qui retourne en sortie un entier indiquant :
- 1 si il y a une des trois lignes qui contient trois ronds
- -1 si il y a une des trois colonnes qui contient trois croix
- 0 sinon

(b) Implémentez dans votre classe `Morpion` une méthode `verifier_colonnes` qui fait la même chose, mais en regardant cette fois les colonnes.

(c) Implémentez dans votre classe `Morpion` une méthode `verifier_diagonales` qui fait la même chose, mais en regardant cette fois les deux diagonales de la grille.

(d) Implémentez dans votre classe `Morpion` une méthode `evaluer_grille` qui utilise les trois méthodes précédentes et retourne 1 si les ronds ont gagné, -1 si les croix ont gagné, et 0 si aucun des deux n'a gagné.

### 3. Troisième partie : implémenter le déroulement d'une partie

(a) Implémentez une méthode `jouer` qui prend en argument une position `(x, y)` et joue dans la case correspondante. Attention, votre classe `Morpion` possède normalement un attribut qui indique si c'est le tour des ronds ou des croix. Il faut utiliser cet attribut pour savoir si on ajoute un rond ou une croix dans la grille, et le mettre à jour à la fin du tour. La méthode `jouer` ne devra rien retourner.

(b) Écrivez un programme principal qui instancie votre classe `Morpion` et implémente le déroulement d'une partie. À chaque tour, votre programme doit :
- Demander au joueur les coordonnées `(x, y)` de la case où jouer. On supposera pour cet exercice que les joueurs jouent toujours dans une case vide, il n'est pas nécessaire de vérifier la valeur donnée.
- Jouer dans cette case.
- Vérifier si quelqu'un a gagné.

Le jeu s'arrête au bout de 9 tours, ou si quelqu'un gagne avant le dernier tour. Votre programme devra afficher un message indiquant si il y a égalité, si les ronds gagnent, ou si les croix gagnent.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

On vous fournit le programme suivant :

```python
 1  class Point:
 2      def __init__(self, nom, position):
 3          self.nom = nom
 4          self.position = position
 5
 6      def afficher_info(self):
 7          print(
 8              f"Point {self.nom}: ({self.position[0]}, {self.position[1]})")
 9
10
11  class Rectangle:
12      def __init__(self, position, largeur, hauteur):
13          self.points = [
14              Point("A", position),
15              Point("B", (position[0] + largeur, position[1])),
16              Point("C", (position[0] + largeur, position[1] + hauteur)),
17              Point("D", (position[0], position[1] + hauteur))
18          ]
19
20      def calculer_aire(self):
21          largeur = self.points[1].position[0] - self.points[0].position[0]
22          hauteur = self.points[3].position[1] - self.points[0].position[1]
23          return largeur * hauteur
24
25
26  # Programme principal
27  origine = Point("O", (-2, -1))
28  rect = Rectangle(origine.position, 4, 2)
29
30  # Question 1
31  print(origine.position[0])
32  print(origine["nom"])
33  print(rect.calculer_aire())
34  print(rect.pointA)
35  print(rect.points.pointA)
36  print(rect.points[1].position[0])
```

1. Quels sont les noms et les types des attributs des classes `Point` et `Rectangle` ?
2. Quels sont les noms, les arguments (noms et types) et types de retour des méthodes des classes `Point` et `Rectangle` ? Votre réponse doit inclure les constructeurs.
3. Pour chaque instruction de la ligne 31 à la ligne 36, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
4. Donnez les diagrammes de classe UML des classes `Point` et `Rectangle`.
