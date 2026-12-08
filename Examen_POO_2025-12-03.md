# UM4EE101 – Programmation Orientée Objet en Python
## Examen écrit – 03/12/2025

**Durée : 1h30 — Une feuille A4 recto-verso manuscrite autorisée**

> **Remarques**
> - **ATTENTION : énoncé pour les CIMES et IPS**
> - Les exercices sont indépendants et peuvent être réalisés dans l'ordre voulu.
> - Des points de malus pourront être attribués aux copies mal soignées.
> - Lorsque vous écrivez du code python, il faut que l'indentation soit clairement visible.
> - Le barème est sur 23 points avec 3 point bonus.

---

## Exercice 1 : Bases de Python (6 points)

On vous fournit le programme suivant :

```python
 1  def fonction(a, b, c):
 2      r = []
 3      for p in a[b]:
 4          if p in a[c]:
 5              r += [p]
 6      return r
 7
 8
 9  x = {
10      "Alice": ["Bob", "Didier", "Clara"],
11      "Bob": ["Alice", "Clara", "Emma", "Giselle", "Farouk"],
12      "Clara": ["Alice", "Bob", "Didier", "Giselle"],
13      "Didier": ["Alice", "Clara"],
14      "Emma": ["Bob", "Farouk", "Giselle"],
15      "Farouk": ["Bob", "Emma", "Giselle"],
16      "Giselle": ["Bob", "Clara", "Farouk", "Emma"]
17  }
18
19  # Question 1
20  print(type(x))
21  print(type(x[0]))
22  print(type("Alice"))
23  print(type(x["Alice"]))
24  print(type(x["Alice"][0]))
25  print(type(x["Alice"][0][3]))
26  print(type(x["Bob"][3][0]))
27
28  # Question 2
29  print(fonction(x, "Clara", "Farouk"))
```

1. Pour chaque instruction de la ligne 20 à la ligne 26, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. Qu'affiche l'instruction ligne 29 ? De manière générale, qu'est-ce que fait la fonction `fonction` ?
3. Modifiez la définition de la fonction `fonction`, afin que le programme soit davantage compréhensible. La nouvelle fonction doit réaliser exactement le même traitement, mais doit posséder une docstring, un nom explicite, et doit manipuler des variables dont les noms sont également plus explicites.

---

## Exercice 2 : Comprendre un programme orienté objet (6 points)

On vous fournit le programme suivant :

```python
 1  class Livre:
 2      def __init__(self, titre, auteur):
 3          self.titre = titre
 4          if isinstance(auteur, Auteur):
 5              self.auteur = auteur
 6              auteur.ajouter_livre(self)
 7          else:
 8              raise ValueError(
 9                  "'auteur' doit être une instance de la classe Auteur.")
10
11      def afficher_info(self):
12          print(
13              f"Titre: {self.titre}, Auteur: {self.auteur.prenom} {self.auteur.nom}")
14
15
16  class Auteur:
17      def __init__(self, nom, prenom):
18          self.nom = nom
19          self.prenom = prenom
20          self.bibliographie = []
21
22      def ajouter_livre(self, livre):
23          if isinstance(livre, Livre) and livre not in self.bibliographie:
24              self.bibliographie.append(livre)
25          else:
26              raise ValueError(
27                  "'livre' doit être une instance de Livre.")
28
29
30  # Programme principal
31  auteur = Auteur("Hugo", "Victor")
32  livre1 = Livre("Les Misérables", auteur)
33  livre2 = Livre("Notre-Dame de Paris", auteur)
34
35  # Question 3
36  print(auteur.prenom)
37  print(auteur['nom'])
38  print(livre1.titre)
39  print(auteur.livre1)
40  print(auteur.bibliographie.livre1)
41  print(auteur.bibliographie[1].auteur.nom)
```

1. Quels sont les noms et les types des attributs des classes `Auteur` et `Livre` ?
2. Quels sont les noms, les arguments (noms et types) et types de retour des méthodes des classes `Auteur` et `Livre` ? Votre réponse doit inclure les constructeurs.
3. Pour chaque instruction de la ligne 36 à la ligne 41, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
4. Donnez les diagrammes de classe UML des classes `Auteur` et `Livre`.

---

## Exercice 3 : Implémenter et utiliser une classe (11 points)

<p align="center"><img src="figure1_puissance4.svg" alt="Grille de puissance 4 en cours de partie" width="360"></p>

> **Figure 1** – Exemple de partie de puissance 4. C'est aux jaunes de jouer. Le joueur ou la joueuse doit choisir une des sept colonnes. Le jeton jaune glisse ensuite jusqu'à la dernière case non occupée de la colonne choisie.

Le puissance 4 est un jeu de stratégie se jouant à deux sur une grille de jeu de dimension (6 × 7) comme représenté dans la figure 1. Le but du jeu est d'aligner une suite de 4 jetons de même couleur sur une grille comptant 6 rangées et 7 colonnes. Chaque joueur ou joueuse dispose de 21 jetons d'une couleur (par convention, en général jaune ou rouge). Tour à tour, les joueurs et joueuses placent un jeton dans la colonne de leur choix, le jeton coulisse alors jusqu'à la position la plus basse possible dans ladite colonne à la suite de quoi c'est à l'adversaire de jouer. La personne qui réalise en premier un alignement (horizontal, vertical ou diagonal) consécutif d'au moins quatre jetons de sa couleur, gagne la partie.

Dans cet exercice, on souhaite implémenter une classe permettant de jouer au puissance 4.

1. La classe `Puissance4` doit posséder des attributs permettant de représenter :
   - l'état de la grille de jeu à un instant donné ;
   - si c'est aux jaunes ou aux rouges de jouer.

   Pour chacun de ces deux attributs, proposez un type de variable adéquat, en justifiant brièvement votre réponse (une phrase suffit).

2. Déclarez la classe `Puissance4` et implémentez son constructeur. On supposera que les jaunes jouent toujours en premier, et que la grille est initialement vide.

3. On suppose que la classe dispose d'une méthode `verifier_grille`, déjà implémentée. Cette méthode ne prend rien en argument (d'autre que `self`), et retourne un entier entre 0 et 4 en fonction des situations suivantes :
   - 0 : Le jeu continue.
   - 1 : Les jaunes ont gagné.
   - 2 : Les rouges ont gagné.
   - 3 : Match nul.

   En utilisant la méthode `verifier_grille`, implémentez la méthode `jouer`, qui prend en argument l'indice de la colonne choisie par le joueur ou la joueuse, et place le jeton dans la grille. On supposera que l'indice de la colonne donné en argument est toujours valide (pas de colonne déjà remplie). Une fois le jeton placé, la méthode doit retourner `False` si la partie est terminée, et `True` sinon. Si la partie se termine, la méthode doit afficher un message indiquant si ce sont les jaunes ou les rouges qui ont gagné, ou si il y a match nul.

4. Implémentez une méthode `valide`, qui prend en argument un entier correspondant à l'indice d'une colonne, et retourne `True` si l'indice de colonne est valide, et `False` sinon. Une colonne est valide si sa valeur est comprise entre 0 et 6 (inclus) et si elle n'est pas entièrement remplie de jetons.

5. Écrivez un programme principal qui instancie la classe `Puissance4` et simule le déroulement d'une partie contre une IA basique :
   - Lorsque c'est le tour des jaunes, le programme demande à l'utilisateur.ice de choisir une colonne où jouer. Si la colonne choisie n'est pas valide, le programme doit redemander à l'utilisateur.ice de choisir une nouvelle colonne jusqu'à ce qu'une valeur valide soit saisie.
   - Lorsque c'est le tour des rouges, le programme principal tire au sort la colonne parmi la liste des colonnes valides. Vous pourrez pour cela utiliser la fonction `choice` du module `random` (que vous devrez importer). La fonction `choice` prend en argument une séquence (`list` ou `tuple` par exemple), et retourne un élément choisi au hasard dans cette séquence.

   Le programme doit s'arrêter une fois la partie terminée.
