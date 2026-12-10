# Corrigé – Examen écrit de POO du 09/12/2026

> Corrigé non officiel, rédigé pour réviser. Toutes les réponses ont été vérifiées en exécutant le code.
> Le sujet ne donne pas le barème question par question, seulement le total de chaque exercice.

---

## Exercice 1 : Passer d'un programme non orienté objet à un programme orienté objet (12 points)

### Question 1

| Ligne | Instruction | Résultat |
|---|---|---|
| 19 | `type(g)` | `<class 'dict'>` |
| 20 | `type(g[0])` | **Erreur `KeyError`** : `g` est un dictionnaire dont les clés sont des noms de cours ; `0` n'est pas une clé. |
| 21 | `type("Deep Learning")` | `<class 'str'>` |
| 22 | `type(g["Deep Learning"])` | `<class 'list'>` (la valeur est `["Intro IA", "Python", "Optimisation"]`) |
| 23 | `type(g["Commande"][1])` | `<class 'str'>` (la valeur est `"ROS"`) |
| 24 | `type(g["Commande"][1][3])` | **Erreur `IndexError`** : `g["Commande"][1]` est la chaîne `"ROS"`, qui a 3 caractères, d'indices 0 à 2 ; l'indice 3 n'existe pas. |
| 25 | `type(g["Deep Learning"][2][0])` | `<class 'str'>` : `g["Deep Learning"][2]` est `"Optimisation"`, et son premier caractère `"O"` est encore une chaîne. |

### Question 2

La ligne 28 affiche **`False`**.
- Les prérequis de « Deep Learning » sont `["Intro IA", "Python", "Optimisation"]`.
- « Intro IA » est dans les cours validés, mais « Python » ne l'est pas : la fonction renvoie donc `False` dès qu'elle tombe sur « Python ».

**En général**, `fonction(cours, cours_valides, prerequis)` renvoie `True` si **tous** les prérequis de `cours` sont dans la liste `cours_valides`, et `False` dès qu'il en manque un. Autrement dit, elle indique si l'étudiant **peut suivre ce cours**.

Contre-exemple vérifié : `fonction("Commande", ["Dynamique", "ROS"], g)` renvoie `True`.

**Attention** :
- `return False` est **dans** la boucle : on s'arrête au premier prérequis manquant ;
- `return True` est **après** la boucle : on n'y arrive que si aucun prérequis ne manque.

### Question 3 : la classe `Cours`

```python
class Cours:

    def __init__(self, nom: str, prerequis: list):
        self.nom = nom
        self.prerequis = prerequis
```

Points attendus :
- deux attributs, `nom` (`str`) et `prerequis` (`list` d'objets `Cours`) ;
- leurs valeurs viennent des arguments du constructeur, comme le demande l'énoncé.

**Différence importante avec le dictionnaire `g`** : dans `g`, les prérequis sont des **noms** (des chaînes). Dans la classe, ce sont des **objets `Cours`**. Pour obtenir le nom d'un prérequis, il faut donc écrire `cours.nom`.

### Question 4 : `fonction` devient une méthode

```python
    def peut_etre_suivi(self, cours_valides: list) -> bool:
        """
        Indique si le cours peut être suivi, c'est-à-dire si tous ses
        prérequis directs font partie des cours déjà validés.

        Parameters
        ----------
        cours_valides : list
            Noms (str) des cours déjà validés

        Returns
        -------
        bool
            True si tous les prérequis sont validés, False sinon
        """
        for cours in self.prerequis:
            if cours.nom not in cours_valides:
                return False
        return True
```

Ce qui change par rapport à la fonction :
- l'argument `cours` disparaît : c'est maintenant `self` ;
- l'argument `prerequis` (le dictionnaire) disparaît aussi : on utilise l'attribut `self.prerequis` ;
- on compare `cours.nom` à la liste `cours_valides`, car les prérequis sont des objets.

Variante acceptée : `cours_valides` est une liste d'objets `Cours`, et on teste alors `cours not in cours_valides`. Il faut préciser son choix dans la docstring.

Vérifié : pour « Deep Learning », `peut_etre_suivi(["Intro IA", "ROS"])` renvoie `False`, et `peut_etre_suivi(["Intro IA", "Python", "Optimisation"])` renvoie `True`.

### Question 5 : `ajouter_prerequis`

```python
    def ajouter_prerequis(self, cours: "Cours") -> None:
        """Ajoute un cours à la liste des prérequis, s'il n'y est pas déjà."""
        if cours not in self.prerequis:
            self.prerequis.append(cours)
```

Le test `not in` n'est pas exigé par l'énoncé, mais il évite d'ajouter deux fois le même prérequis. Un simple `self.prerequis.append(cours)` est aussi accepté.

### Question 6 : `tous_les_prerequis`

**Idée** : les prérequis de mon cours, ce sont ses prérequis directs **plus** les prérequis de chacun d'eux. Une méthode peut donc s'appeler elle-même sur chaque prérequis : c'est une méthode **récursive**.

```python
    def tous_les_prerequis(self) -> list:
        """
        Renvoie les noms de tous les cours à valider avant de suivre ce cours,
        prérequis indirects compris, chacun une seule fois.
        """
        noms = []
        for cours in self.prerequis:
            if cours.nom not in noms:
                noms.append(cours.nom)
            for nom in cours.tous_les_prerequis():
                if nom not in noms:
                    noms.append(nom)
        return noms
```

Comment ça marche :
- pour chaque prérequis direct, on ajoute son **nom** (et pas l'objet) ;
- puis on ajoute les noms de **ses** prérequis, en appelant la même méthode sur lui ;
- le test `if ... not in noms` évite les doublons (« Python » n'apparaît qu'une fois) ;
- la récursion s'arrête toute seule : un cours sans prérequis, comme « Python », renvoie `[]`.

**Version sans récursion**, avec une liste de cours « à traiter » :

```python
    def tous_les_prerequis(self) -> list:
        """Même résultat, sans que la méthode s'appelle elle-même."""
        noms = []
        a_traiter = []
        for cours in self.prerequis:
            a_traiter.append(cours)
        while len(a_traiter) > 0:
            cours = a_traiter.pop()
            if cours.nom not in noms:
                noms.append(cours.nom)
                for prerequis in cours.prerequis:
                    a_traiter.append(prerequis)
        return noms
```

Tant qu'il reste des cours à traiter, on en prend un. S'il est nouveau, on note son nom et on ajoute ses propres prérequis à la liste. Ne pas recopier `self.prerequis` avec `a_traiter = self.prerequis` : les deux noms désigneraient la même liste, et les `pop()` videraient la vraie liste des prérequis du cours.

**Exécution vérifiée** : pour « Imagerie Médicale », les deux versions renvoient les 6 cours attendus par l'énoncé, chacun une seule fois (dans un ordre différent, ce que l'énoncé autorise). Pour « Apprentissage pour la commande », on obtient `['Commande', 'Dynamique', 'ROS', 'Deep Learning', 'Intro IA', 'Python', 'Optimisation']`.

Pour tester chez soi, il faut créer les cours **en commençant par ceux qui n'ont pas de prérequis** :

```python
python = Cours("Python", [])
intro_ia = Cours("Intro IA", [])
optimisation = Cours("Optimisation", [])
intro_image = Cours("Intro Image", [python])
deep_learning = Cours("Deep Learning", [intro_ia, python, optimisation])
image_avance = Cours("Image Avancé", [deep_learning, intro_image])
imagerie_medicale = Cours("Imagerie Médicale", [image_avance])
print(imagerie_medicale.tous_les_prerequis())
```

---

## Exercice 2 : Comprendre un programme orienté objet (8 points)

### Question 1 : attributs

| Classe | Attribut | Type |
|---|---|---|
| `Equipage` | `nom` | `str` |
| `Equipage` | `membres` | `list` d'objets `Personne` |
| `Personne` | `nom` | `str` |
| `Personne` | `equipage` | `Equipage` (un objet de la classe `Equipage`) |

### Question 2 : méthodes

| Classe | Méthode | Arguments (en plus de `self`) | Retour |
|---|---|---|---|
| `Equipage` | `__init__` | `nom : str`, `membres : list` | `None` |
| `Equipage` | `ajouter_membre` | `membre : Personne` | `None` |
| `Personne` | `__init__` | `nom : str`, `equipage : Equipage` | `None` |

**Ce qui se passe dans le programme principal** :
- Quand on crée une `Personne`, son constructeur appelle `equipage.ajouter_membre(self)`, ce qui l'ajoute à la liste des membres.
- Après la ligne 28, `equipage.membres` vaut donc `[personne1, personne2]`, c'est-à-dire Luffy puis Zoro.
- Les `raise TypeError(...)` déclenchent une erreur volontaire si on passe un objet du mauvais type. Ici, ils ne sont jamais déclenchés.

### Question 3

| Ligne | Instruction | Résultat |
|---|---|---|
| 31 | `equipage.nom` | `Strawhats` |
| 32 | `equipage["nom"]` | **Erreur `TypeError`** : un objet `Equipage` n'est pas un dictionnaire, on ne peut pas utiliser les crochets ; on accède à un attribut avec un point : `equipage.nom`. |
| 33 | `personne1.nom` | `Luffy` |
| 34 | `equipage.personne1` | **Erreur `AttributeError`** : `personne1` est le nom d'une variable du programme principal, pas un attribut de l'objet `equipage`. |
| 35 | `equipage.membres.personne1` | **Erreur `AttributeError`** : `equipage.membres` est une **liste**, qui n'a pas d'attribut `personne1` ; on accède à ses éléments par indice : `equipage.membres[0]`. |
| 36 | `equipage.membres[1].equipage.nom` | `Strawhats` : `membres[1]` est Zoro, son équipage est l'objet `equipage`, dont le nom est `"Strawhats"`. |

### Question 4 : `changer_equipage`

```python
    def changer_equipage(self, nouvel_equipage: Equipage) -> None:
        """Fait passer la personne de son équipage actuel au nouvel équipage."""
        if not isinstance(nouvel_equipage, Equipage):
            raise TypeError("L'équipage doit être un objet de type Equipage.")
        self.equipage.membres.remove(self)
        self.equipage = nouvel_equipage
        nouvel_equipage.ajouter_membre(self)
```

Il faut mettre à jour **les trois informations** qui décrivent le lien entre la personne et ses équipages, sinon les données deviennent incohérentes :
1. retirer la personne de la liste des membres de l'**ancien** équipage (`remove`) ;
2. changer l'attribut `equipage` de la personne ;
3. ajouter la personne aux membres du **nouvel** équipage, en réutilisant `ajouter_membre`.

**Erreurs classiques** :
- changer seulement `self.equipage` : la personne apparaît encore dans les membres de l'ancien équipage ;
- faire `self.equipage = nouvel_equipage` **avant** le `remove` : on retirerait alors la personne du **nouvel** équipage, où elle n'est pas encore, ce qui provoque une `ValueError`.

Le test `isinstance` du début est facultatif, mais il suit le style du constructeur. Comme il est fait **avant** toute modification, un mauvais argument provoque une erreur sans rien modifier.

**Exécution vérifiée** :
- Zoro passe dans un équipage « Autre » : « Strawhats » n'a plus que `['Luffy']` comme membres, « Autre » a `['Zoro']`, et `personne2.equipage.nom` vaut `Autre`.
- Avec un mauvais argument, la méthode lève une `TypeError` et rien n'est modifié.
