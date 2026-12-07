# UM4EE101 – Programmation Orientée Objet en Python
## Examen blanc n°2 (entraînement)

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
 1  def fonction(t, c):
 2      r = []
 3      for e in t:
 4          if e[1] == c:
 5              r.append(e[0])
 6      return r
 7
 8
 9  films = [
10      ("Inception", "SF", 2010, 8.8),
11      ("Le Roi Lion", "Animation", 1994, 8.5),
12      ("Interstellar", "SF", 2014, 8.7),
13      ("Coco", "Animation", 2017, 8.4),
14      ("Dune", "SF", 2021, 8.0),
15  ]
16
17  # Question 1
18  print(type(films))
19  print(type(films[0]))
20  print(type(films[0][2]))
21  print(type(films[1][0][3]))
22  print(type(films[5]))
23  print(type(films["Dune"]))
24  print(len(films[2][0]))
25  films[0][3] = 9.0
26
27  # Question 2
28  print(fonction(films, "SF"))
29  print(fonction(films, "Comédie"))
```

1. **(2,5 pts)** Pour chaque instruction de la ligne 18 à la ligne 25, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche (la ligne 25 n'affiche rien). Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. **(1,5 pt)** Qu'affichent les instructions des lignes 28 et 29 ? De manière générale, que fait la fonction `fonction` ?
3. **(2 pts)** Modifiez la définition de la fonction `fonction` afin que le programme soit plus compréhensible. La nouvelle fonction doit réaliser exactement le même traitement, mais doit posséder une docstring, un nom explicite, et manipuler des variables dont les noms sont également explicites.

---

## Exercice 2 : Implémenter et utiliser une classe (10 points)

On souhaite écrire une classe `Playlist` qui représente une liste de lecture de morceaux de musique. Chaque morceau est décrit par son **titre** et sa **durée en secondes**.

Exemple : une playlist nommée `"Révisions"` qui contient `"Lofi"` (185 s), `"Piano"` (242 s) et `"Pluie"` (120 s) dure au total 547 s, soit 9 min 7 s, et son morceau le plus long est `"Piano"`.

### 1. Première partie : représenter une playlist

(a) **(1 pt)** La classe `Playlist` doit posséder des attributs permettant de représenter :
- le nom de la playlist ;
- les morceaux de la playlist, dans l'ordre où ils ont été ajoutés, avec pour chacun son titre et sa durée.

Pour chacun des deux attributs, proposez un type de variable adéquat, en justifiant votre réponse. Pour les morceaux, précisez aussi le type utilisé pour représenter **un** morceau.

(b) **(1 pt)** À partir de votre réponse à la question précédente, déclarez la classe `Playlist` et implémentez son constructeur, qui prend en argument le nom de la playlist. Initialement, la playlist ne contient aucun morceau.

### 2. Deuxième partie : consulter la playlist

(a) **(0,5 pt)** Implémentez une méthode `ajouter` qui prend en argument un titre et une durée, et ajoute ce morceau à la fin de la playlist. Elle ne retourne rien.

(b) **(1 pt)** Implémentez une méthode `duree_totale` qui ne prend rien en argument (d'autre que `self`) et retourne la durée totale de la playlist, en secondes.

(c) **(1 pt)** Implémentez une méthode `duree_totale_texte` qui retourne la durée totale sous forme de texte, par exemple `"9 min 7 s"` pour 547 secondes. Vous pouvez utiliser la méthode précédente.

(d) **(1,5 pt)** Implémentez une méthode `plus_long` qui retourne le titre du morceau le plus long. Si la playlist est vide, elle retourne une chaîne vide `""`.

(e) **(0,5 pt)** Implémentez une méthode `contient` qui prend en argument un titre et retourne `True` si un morceau de la playlist porte ce titre, et `False` sinon.

### 3. Troisième partie : modifier et utiliser la playlist

(a) **(1,5 pt)** Implémentez une méthode `supprimer` qui prend en argument un titre et retire de la playlist le premier morceau qui porte ce titre. Elle retourne `True` si un morceau a été supprimé, et `False` si aucun morceau ne porte ce titre.

(b) **(2 pts)** Écrivez un programme principal qui instancie une playlist nommée `"Révisions"`, puis affiche en boucle le menu suivant et demande un choix à l'utilisateur :

```
1 : ajouter  2 : durée totale  3 : plus long  4 : supprimer  0 : quitter
```

- `1` : demander un titre et une durée en secondes, puis ajouter le morceau ;
- `2` : afficher la durée totale sous forme de texte ;
- `3` : afficher le titre du morceau le plus long ;
- `4` : demander un titre, essayer de le supprimer, et afficher s'il a bien été supprimé ou s'il n'était pas dans la playlist ;
- `0` : quitter la boucle et afficher `"Au revoir"`.

On supposera que l'utilisateur tape toujours un choix valide et une durée entière.

---

## Exercice 3 : Comprendre un programme orienté objet (6 points)

On vous fournit le programme suivant :

```python
 1  class Etudiant:
 2      def __init__(self, nom, notes):
 3          self.nom = nom
 4          self.notes = notes
 5
 6      def ajouter_note(self, note):
 7          self.notes.append(note)
 8
 9      def moyenne(self):
10          if len(self.notes) == 0:
11              return 0
12          return sum(self.notes) / len(self.notes)
13
14      def est_admis(self):
15          return self.moyenne() >= 10
16
17
18  class Promotion:
19      def __init__(self, annee):
20          self.annee = annee
21          self.etudiants = []
22
23      def inscrire(self, etudiant):
24          self.etudiants.append(etudiant)
25
26      def nb_admis(self):
27          compteur = 0
28          for etudiant in self.etudiants:
29              if etudiant.est_admis():
30                  compteur = compteur + 1
31          return compteur
32
33
34  # Programme principal
35  notes_communes = [12, 9]
36  e1 = Etudiant("Lina", notes_communes)
37  e2 = Etudiant("Malik", notes_communes)
38  e1.ajouter_note(3)
39  promo = Promotion(2026)
40  promo.inscrire(e1)
41  promo.inscrire(e2)
42
43  # Question 3
44  print(e1.moyenne())
45  print(e2.notes)
46  print(promo.nb_admis())
47  print(promo.etudiants[1].nom)
48  print(e1.moyenne)
49  print(promo.etudiants.nom)
50  print(e2.est_admis(15))
```

1. **(1,5 pt)** Quels sont les noms et les types des attributs des classes `Etudiant` et `Promotion` ?
2. **(1,5 pt)** Quels sont les noms, les arguments (noms et types) et les types de retour des méthodes des classes `Etudiant` et `Promotion` ? Votre réponse doit inclure les constructeurs.
3. **(2 pts)** Pour chaque instruction de la ligne 44 à la ligne 50, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes.
4. **(1 pt)** Donnez le diagramme de classe UML de la classe `Etudiant` et celui de la classe `Promotion` (sans représenter de relation entre les deux classes).
