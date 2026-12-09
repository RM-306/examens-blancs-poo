# Programmation Orientée Objet en Python
## Examen écrit – 09/12/2026

**Durée : 1h — Aucun document autorisé**

> **Remarques**
> - Les exercices sont indépendants et peuvent être réalisés dans l'ordre voulu.
> - Des points de malus pourront être attribués aux copies mal soignées.
> - Lorsque vous écrivez du code python, il faut que l'indentation soit clairement visible.

---

## Exercice 1 : Passer d'un programme non orienté objet à un programme orienté objet (12 points)

On vous fournit le programme suivant :

```python
 1  def fonction(cours, cours_valides, prerequis):
 2      for p in prerequis[cours]:
 3          if p not in cours_valides:
 4              return False
 5      return True
 6
 7
 8  g = {
 9      "Intro Image": ["Python"],
10      "Deep Learning": ["Intro IA", "Python", "Optimisation"],
11      "Image Avancé": ["Deep Learning", "Intro Image"],
12      "Imagerie Médicale": ["Image Avancé"],
13      "Commande": ["Dynamique", "ROS"],
14      "Apprentissage pour la commande": ["Commande", "Deep Learning"]
15  }
16
17
18  # Question 1
19  print(type(g))
20  print(type(g[0]))
21  print(type("Deep Learning"))
22  print(type(g["Deep Learning"]))
23  print(type(g["Commande"][1]))
24  print(type(g["Commande"][1][3]))
25  print(type(g["Deep Learning"][2][0]))
26
27  # Question 2
28  print(fonction("Deep Learning", ["Intro IA", "ROS"], g))
```

1. Pour chaque instruction de la ligne 19 à la ligne 25, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
2. Qu'affiche l'instruction ligne 28 ? De manière générale, qu'est-ce que fait la fonction `fonction` ?
3. Définissez une classe `Cours` avec son constructeur définissant deux attributs : le nom du cours et la liste de ses prérequis (une liste d'instance de la classe `Cours`). Les valeurs initiales de ces deux attributs sont fournies en entrée du constructeur.
4. Transformez la fonction `fonction` en méthode de la classe `Cours`. Au passage, donnez-lui un nom plus explicite, et ajoutez une docstring pour décrire ce qu'elle fait.
5. Implémentez une méthode `ajouter_prerequis` qui ajoute un prérequis au cours. Cette méthode prendra en argument `self` ainsi que le nouveau cours qu'on ajoute en prérequis.
6. Implémentez une méthode `tous_les_prerequis` qui retourne la liste de noms de tous les cours devant être validés avant de pouvoir suivre un cours donné, y compris les prérequis indirects. Cette méthode ne prendra rien en entrée d'autre que `self` (représentant le cours dont on calcule les prérequis), et devra retourner une liste de noms de cours.

   Attention à :
   - prendre en compte les prérequis indirects : "Python" est un prérequis de "Image Avancé" car c'est un prérequis de "Intro Image" qui est lui même un prérequis de "Image Avancé" ;
   - ne pas compter deux fois le même cours : "Python" est doublement un prérequis de "Image Avancé", par l'intermédiaire de "Intro Image" et par l'intermédiaire de "Deep Learning", il doit n'apparaître qu'une fois dans la liste retournée par la méthode ;
   - retourner la liste des noms de cours et non pas la liste d'instances de la classe `Cours`.

   Par exemple, si cette méthode est appelée depuis l'instance de la classe `Cours` correspondant au cours "Imagerie Médicale", elle devra retourner la liste de cours suivante (l'ordre n'est pas important) :

   ```python
   ['Deep Learning', 'Image Avancé', 'Intro IA', 'Intro Image', 'Optimisation', 'Python']
   ```

---

## Exercice 2 : Comprendre un programme orienté objet (8 points)

On vous fournit le programme suivant :

```python
 1  class Equipage:
 2
 3      def __init__(self, nom, membres):
 4          self.nom = nom
 5          self.membres = membres
 6
 7      def ajouter_membre(self, membre):
 8          if isinstance(membre, Personne):
 9              self.membres.append(membre)
10          else:
11              raise TypeError("Le membre doit être un objet de type Personne.")
12
13
14  class Personne:
15
16      def __init__(self, nom, equipage):
17          self.nom = nom
18          if isinstance(equipage, Equipage):
19              self.equipage = equipage
20              equipage.ajouter_membre(self)
21          else:
22              raise TypeError("L'équipage doit être un objet de type Equipage.")
23
24
25  # Programme principal
26  equipage = Equipage("Strawhats", [])
27  personne1 = Personne("Luffy", equipage)
28  personne2 = Personne("Zoro", equipage)
29
30  # Question 3
31  print(equipage.nom)
32  print(equipage["nom"])
33  print(personne1.nom)
34  print(equipage.personne1)
35  print(equipage.membres.personne1)
36  print(equipage.membres[1].equipage.nom)
```

1. Quels sont les noms et les types des attributs des classes `Equipage` et `Personne` ?
2. Quels sont les noms, les arguments (noms et types) et types de retour des méthodes des classes `Equipage` et `Personne` ? Votre réponse doit inclure les constructeurs.
3. Pour chaque instruction de la ligne 31 à la ligne 36, dire si elle fonctionne ou si elle renvoie une erreur. Si elle fonctionne, indiquez ce qu'elle affiche. Si elle renvoie une erreur, expliquez rapidement pourquoi (en une phrase). Si une instruction renvoie une erreur, répondez quand même pour les instructions suivantes, même si en réalité le programme devrait s'arrêter.
4. Ajoutez à la classe `Personne` une méthode `changer_equipage` qui prend en argument le nouvel équipage que rejoint la personne (en plus de `self`). Attention à bien garantir que le transfert vers le nouvel équipage ne crée pas d'incohérence dans les données. À la fin du transfert, la personne ne doit plus faire partie des membres de son ancien équipage, et doit faire partie des membres de son nouvel équipage.
