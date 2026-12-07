# UM4EE101 – Programmation Orientée Objet en Python
## Examen blanc n°3 (entraînement)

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
 1  def fonction(s):
 2      d = {}
 3      for c in s:
 4          if c != " ":
 5              if c in d:
 6                  d[c] = d[c] + 1
 7              else:
 8                  d[c] = 1
 9      return d
10
11
12  equipe = {"Ana": [12, 15], "Bilal": [9], "Chloé": []}
13  mot = "kayak"
14
15  # Question 1
16  print(type(equipe))
17  print(type(equipe["Ana"]))
18  print(type(equipe["Ana"][1] / 3))
19  print(equipe["Bilal"][1])
20  print(equipe[0])
21  print(mot[-1] + mot[1:3])
22  print(len(equipe))
23  mot[0] = "K"
24
25  # Question 2
26  print(fonction("kayak"))
27  print(fonction("la la"))
```

1. **(2,5 pts)** Pour chaque instruction de la ligne 16 à la ligne 23, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche (la ligne 23 n'affiche rien). Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. **(1,5 pt)** Qu'affichent les instructions des lignes 26 et 27 ? De manière générale, que fait la fonction `fonction` ?
3. **(2 pts)** Modifiez la définition de la fonction `fonction` afin que le programme soit plus compréhensible. La nouvelle fonction doit réaliser exactement le même traitement, mais doit posséder une docstring, un nom explicite, et manipuler des variables dont les noms sont également explicites.

---

## Exercice 2 : Implémenter et utiliser une classe (10 points)

On souhaite écrire une classe `Stock` qui représente le stock d'un petit magasin. Chaque produit est identifié par son **nom**, et possède un **prix unitaire** (en euros) et une **quantité** disponible.

Exemple : le magasin `"Primeur"` possède 40 pommes à 0,50 €, 0 melon à 3,00 € et 100 kiwis à 0,25 €. La valeur totale du stock est 40 × 0,5 + 0 × 3 + 100 × 0,25 = 45 €, le produit le plus cher est `"melon"`, et le seul produit épuisé est `"melon"`.

### 1. Première partie : représenter un stock

(a) **(1 pt)** La classe `Stock` doit posséder des attributs permettant de représenter :
- le nom du magasin ;
- les produits du magasin, avec pour chacun son prix unitaire et sa quantité. On doit pouvoir retrouver facilement un produit à partir de son nom, et pouvoir modifier sa quantité.

Pour chacun des deux attributs, proposez un type de variable adéquat, en justifiant votre réponse.

(b) **(1 pt)** À partir de votre réponse à la question précédente, déclarez la classe `Stock` et implémentez son constructeur, qui prend en argument le nom du magasin. Initialement, le stock ne contient aucun produit.

### 2. Deuxième partie : remplir et consulter le stock

(a) **(1 pt)** Implémentez une méthode `ajouter` qui prend en argument le nom d'un produit, son prix unitaire et une quantité. Si le produit n'existe pas encore, il est créé. S'il existe déjà, la quantité est **ajoutée** à la quantité existante et le prix est remplacé par le nouveau prix. Elle ne retourne rien.

(b) **(1 pt)** Implémentez une méthode `valeur_totale` qui ne prend rien en argument (d'autre que `self`) et retourne la valeur totale du stock, c'est-à-dire la somme des prix unitaires multipliés par les quantités.

(c) **(1,5 pt)** Implémentez une méthode `plus_cher` qui retourne le nom du produit dont le prix unitaire est le plus élevé. Si le stock est vide, elle retourne une chaîne vide `""`.

(d) **(1 pt)** Implémentez une méthode `epuises` qui retourne la liste des noms des produits dont la quantité vaut 0.

### 3. Troisième partie : vendre et utiliser le stock

(a) **(1,5 pt)** Implémentez une méthode `vendre` qui prend en argument le nom d'un produit et une quantité. Si le produit existe et que la quantité disponible est suffisante, la quantité vendue est retirée du stock et la méthode retourne `True`. Sinon, le stock n'est pas modifié et la méthode retourne `False`.

(b) **(2 pts)** Écrivez un programme principal qui instancie un stock pour le magasin `"Primeur"`, puis affiche en boucle le menu suivant et demande un choix à l'utilisateur :

```
1 : ajouter  2 : vendre  3 : valeur du stock  4 : produits épuisés  0 : quitter
```

- `1` : demander le nom d'un produit, son prix unitaire et une quantité, puis l'ajouter au stock ;
- `2` : demander le nom d'un produit et une quantité, essayer de vendre, puis afficher `"Vente effectuée"` ou `"Vente impossible"` ;
- `3` : afficher la valeur totale du stock ;
- `4` : afficher la liste des produits épuisés, ou `"Aucun produit épuisé"` s'il n'y en a pas ;
- `0` : quitter la boucle et afficher `"Au revoir"`.

On supposera que l'utilisateur tape toujours un choix valide, un prix décimal et une quantité entière.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

On vous fournit le programme suivant :

```python
 1  class Robot:
 2      def __init__(self, nom, batterie):
 3          self.nom = nom
 4          self.batterie = batterie
 5          self.position = [0, 0]
 6
 7      def avancer(self, direction):
 8          if self.batterie < 10:
 9              return False
10          if direction == "N":
11              self.position[1] = self.position[1] + 1
12          elif direction == "E":
13              self.position[0] = self.position[0] + 1
14          self.batterie = self.batterie - 10
15          return True
16
17      def retour_base(self):
18          position = [0, 0]
19
20      def afficher(self):
21          print(self.nom, "en", self.position, "-", self.batterie, "%")
22
23
24  class Atelier:
25      def __init__(self, nom):
26          self.nom = nom
27          self.robots = {}
28
29      def ajouter(self, robot):
30          self.robots[robot.nom] = robot
31
32      def disponibles(self):
33          noms = []
34          for nom in self.robots:
35              if self.robots[nom].batterie >= 10:
36                  noms.append(nom)
37          return noms
38
39
40  # Programme principal
41  r1 = Robot("Alpha", 25)
42  r2 = Robot("Beta", 5)
43  atelier = Atelier("Lab")
44  atelier.ajouter(r1)
45  atelier.ajouter(r2)
46  for d in ["N", "N", "E"]:
47      r1.avancer(d)
48  r1.retour_base()
49
50  # Question 3
51  print(r1.position)
52  print(r1.batterie)
53  print(atelier.disponibles())
54  print(r2.avancer("E"))
55  print(r1.afficher())
56  print(atelier.robots["Beta"].nom)
57  print(atelier.robots[0])
58  print(r1.vitesse)
```

1. **(1,5 pt)** Quels sont les noms et les types des attributs des classes `Robot` et `Atelier` ?
2. **(1,5 pt)** Quels sont les noms, les arguments (noms et types) et les types de retour des méthodes des classes `Robot` et `Atelier` ? Votre réponse doit inclure les constructeurs.
3. **(2 pts)** Pour chaque instruction de la ligne 51 à la ligne 58, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes.
4. **(1 pt)** Donnez le diagramme de classe UML de la classe `Robot` et celui de la classe `Atelier` (sans représenter de relation entre les deux classes).
