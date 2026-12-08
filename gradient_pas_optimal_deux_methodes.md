# Méthode du gradient à pas optimal

Ce document présente deux façons d'effectuer une itération de la méthode du gradient à pas optimal, avec le même exemple.

## Exemple commun

On cherche à minimiser :

$$
J(x,y) = x^2 + 2y^2
$$

À partir du point initial :

$$
X_0 = (2, 1)
$$

Le gradient est :

$$
\nabla J(x,y) = \begin{pmatrix} 2x \\ 4y \end{pmatrix}
$$

Au point initial :

$$
\nabla J(X_0) = \begin{pmatrix} 4 \\ 4 \end{pmatrix}
$$

La direction de recherche est l'opposé du gradient :

$$
d_0 = -\nabla J(X_0) = (-4, -4)
$$

---

## Méthode 1 : minimisation directe de $G(\alpha)$

### 1. Écrire le nouveau point en fonction de $\alpha$

$$
X_1 = X_0 - \alpha \nabla J(X_0)
$$

$$
\begin{pmatrix} x_1 \\ y_1 \end{pmatrix} = \begin{pmatrix} 2 \\ 1 \end{pmatrix} - \alpha \begin{pmatrix} 4 \\ 4 \end{pmatrix}
$$

Donc :

$$
\boxed{\begin{cases} x_1 = 2 - 4\alpha \\ y_1 = 1 - 4\alpha \end{cases}}
$$

### 2. Construire $G(\alpha)$

On minimise la fonction au nouveau point :

$$
G(\alpha) = J\big(X_0 - \alpha \nabla J(X_0)\big)
$$

$$
G(\alpha) = (2 - 4\alpha)^2 + 2(1 - 4\alpha)^2
$$

En développant :

$$
G(\alpha) = (4 - 16\alpha + 16\alpha^2) + 2(1 - 8\alpha + 16\alpha^2)
$$

$$
\boxed{G(\alpha) = 6 - 32\alpha + 48\alpha^2}
$$

### 3. Trouver le pas optimal

$$
G'(\alpha) = -32 + 96\alpha
$$

On pose $G'(\alpha) = 0$ :

$$
-32 + 96\alpha = 0
$$

$$
\boxed{\alpha_{\text{opt}} = \frac{1}{3}}
$$

Vérification :

$$
G''(\alpha) = 96 > 0
$$

Il s'agit bien d'un minimum.

### 4. Calculer le nouveau point

$$
x_1 = 2 - 4 \times \frac{1}{3} = \frac{2}{3}
$$

$$
y_1 = 1 - 4 \times \frac{1}{3} = -\frac{1}{3}
$$

$$
\boxed{X_1 = \left( \frac{2}{3}, -\frac{1}{3} \right)}
$$

---

## Méthode 2 : multiplicateurs de Lagrange

Ici, on cherche directement le minimum de $J(x,y)$ sur la droite de recherche.

### 1. Déterminer l'équation de la droite

La droite passe par $X_0 = (2, 1)$ et a pour vecteur directeur $\nabla J(X_0) = (4, 4)$. Le gradient et son opposé définissent la même droite.

Un point $M = (x, y)$ appartient à cette droite si le vecteur

$$
\overrightarrow{X_0 M} = \begin{pmatrix} x - 2 \\ y - 1 \end{pmatrix}
$$

est parallèle à $(4, 4)$. Le déterminant doit donc être nul :

$$
\begin{vmatrix} x - 2 & 4 \\ y - 1 & 4 \end{vmatrix} = 0
$$

$$
4(x - 2) - 4(y - 1) = 0
$$

Après simplification (on divise par 4) :

$$
\boxed{x - y - 1 = 0}
$$

### 2. Formuler le problème sous contrainte d'égalité

$$
\boxed{\begin{cases} \min\limits_{x,y} \ J(x,y) = x^2 + 2y^2 \\ \text{sous la contrainte } x - y - 1 = 0 \end{cases}}
$$

### 3. Construire le lagrangien

On introduit le multiplicateur $\lambda$ :

$$
L(x, y, \lambda) = x^2 + 2y^2 + \lambda (x - y - 1)
$$

### 4. Écrire les conditions de Lagrange

$$
\frac{\partial L}{\partial x} = 2x + \lambda = 0
$$

$$
\frac{\partial L}{\partial y} = 4y - \lambda = 0
$$

On ajoute la contrainte :

$$
x - y - 1 = 0
$$

Le système est donc :

$$
\boxed{\begin{cases} 2x + \lambda = 0 \\ 4y - \lambda = 0 \\ x - y - 1 = 0 \end{cases}}
$$

### 5. Résoudre le système

Les deux premières équations donnent :

$$
\lambda = -2x \qquad \text{et} \qquad \lambda = 4y
$$

Donc :

$$
-2x = 4y \quad \Longrightarrow \quad x = -2y
$$

On remplace dans la contrainte :

$$
-2y - y - 1 = 0
$$

$$
-3y = 1 \quad \Longrightarrow \quad y = -\frac{1}{3}
$$

Puis :

$$
x = -2 \times \left( -\frac{1}{3} \right) = \frac{2}{3}
$$

Ainsi :

$$
\boxed{X_1 = \left( \frac{2}{3}, -\frac{1}{3} \right)}
$$

### 6. Retrouver le pas optimal

On utilise :

$$
X_1 = X_0 - \alpha \nabla J(X_0)
$$

Avec la première coordonnée :

$$
\frac{2}{3} = 2 - 4\alpha
$$

$$
4\alpha = \frac{4}{3}
$$

$$
\boxed{\alpha_{\text{opt}} = \frac{1}{3}}
$$

On retrouve le même point et le même pas que par la méthode directe.

---

## Comparaison des deux méthodes

| Étape | Méthode directe | Méthode de Lagrange |
|---|---|---|
| 1 | Écrire $X_1 = X_0 - \alpha \nabla J(X_0)$. | Déterminer la droite de recherche passant par $X_0$. |
| 2 | Construire $G(\alpha) = J\big(X_0 - \alpha \nabla J(X_0)\big)$. | Écrire la contrainte $C(x,y) = 0$ de la droite. |
| 3 | Résoudre $G'(\alpha) = 0$. | Construire $L = J + \lambda C$, puis résoudre les conditions de Lagrange. |
| 4 | Obtenir directement $\alpha_{\text{opt}}$. | Obtenir le point optimal, puis retrouver $\alpha_{\text{opt}}$. |

## À retenir pour l'examen

### Méthode directe

1. Calculer le gradient au point actuel.
2. Écrire le nouveau point en fonction de $\alpha$.
3. Construire $G(\alpha)$.
4. Résoudre $G'(\alpha) = 0$.
5. Vérifier qu'on a un minimum.
6. Calculer le nouveau point.

### Méthode avec Lagrange

1. Calculer le gradient au point actuel.
2. Déterminer la droite de recherche.
3. Écrire la contrainte d'égalité $C(x,y) = 0$.
4. Formuler $\min J(x,y)$ sous cette contrainte.
5. Construire le lagrangien $L = J + \lambda C$.
6. Résoudre le système de Lagrange.
7. Retrouver le pas optimal et le nouveau point.

> **Important :** les deux formulations minimisent $J$ le long de la même droite de recherche. Lorsqu'elles sélectionnent le même minimum, elles donnent le même résultat.
