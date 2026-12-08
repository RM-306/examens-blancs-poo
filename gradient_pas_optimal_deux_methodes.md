# Méthode du gradient à pas optimal

Ce document présente deux façons d'effectuer une itération de la méthode
du gradient à pas optimal, avec le même exemple.

## Exemple commun

On cherche à minimiser :

\[ J(x,y)=x^2+2y^2 \]

À partir du point initial :

\[ X_0=(2,1) \]

Le gradient est :

\[ `\nabla `{=tex}J(x,y)=
```{=tex}
\begin{pmatrix}2x\\4y\end{pmatrix}
```
\]

Au point initial :

\[ `\nabla `{=tex}J(X_0)=
```{=tex}
\begin{pmatrix}4\\4\end{pmatrix}
```
\]

La direction de recherche est l'opposé du gradient :

\[ d_0=-`\nabla `{=tex}J(X_0)=(-4,-4) \]

------------------------------------------------------------------------

# Méthode 1 --- Minimisation directe de (G(`\alpha`{=tex}))

## 1. Écrire le nouveau point en fonction de (`\alpha`{=tex})

\[ X_1=X_0-`\alpha`{=tex}`\nabla `{=tex}J(X_0) \]

\[
```{=tex}
\begin{pmatrix}x_1\\y_1\end{pmatrix}
```
=
```{=tex}
\begin{pmatrix}2\\1\end{pmatrix}
```
\-`\alpha`{=tex}
```{=tex}
\begin{pmatrix}4\\4\end{pmatrix}
```
\]

Donc :

\[ `\boxed{
\begin{cases}
x_1=2-4\alpha\\
y_1=1-4\alpha
\end{cases}}`{=tex} \]

## 2. Construire (G(`\alpha`{=tex}))

On minimise la fonction au nouveau point :

\[ G(`\alpha`{=tex})=J(X_0-`\alpha`{=tex}`\nabla `{=tex}J(X_0)) \]

\[ G(`\alpha`{=tex})=(2-4`\alpha`{=tex})^2+2(1-4`\alpha`{=tex})^2 \]

En développant :

\[ `\boxed{G(\alpha)=6-32\alpha+48\alpha^2}`{=tex} \]

## 3. Trouver le pas optimal

\[ G'(`\alpha`{=tex})=-32+96`\alpha`{=tex} \]

On pose (G'(`\alpha`{=tex})=0) :

\[ -32+96`\alpha=0`{=tex} \]

\[ `\boxed{\alpha_{\mathrm{opt}}=\frac13}`{=tex} \]

Vérification :

\[ G''(`\alpha`{=tex})=96\>0 \]

Il s'agit bien d'un minimum.

## 4. Calculer le nouveau point

\[ x_1=2-4`\left`{=tex}(`\frac13`{=tex}`\right`{=tex})=`\frac23`{=tex}
\]

\[ y_1=1-4`\left`{=tex}(`\frac13`{=tex}`\right`{=tex})=-`\frac13`{=tex}
\]

\[ `\boxed{X_1=\left(\frac23,-\frac13\right)}`{=tex} \]

------------------------------------------------------------------------

# Méthode 2 --- Multiplicateurs de Lagrange

Ici, on cherche directement le minimum de (J(x,y)) sur la droite de
recherche.

## 1. Déterminer l'équation de la droite

La droite passe par (X_0=(2,1)) et a pour vecteur directeur
(`\nabla `{=tex}J(X_0)=(4,4)). Le gradient et son opposé définissent la
même droite.

Un point (M=(x,y)) appartient à cette droite si :

\[ `\overrightarrow{X_0M}`{=tex}=
```{=tex}
\begin{pmatrix}x-2\\y-1\end{pmatrix}
```
\]

est parallèle à ((4,4)). Le déterminant doit donc être nul :

\[
```{=tex}
\begin{vmatrix}
x-2 & 4\\
y-1 & 4
\end{vmatrix}
```
=0 \]

\[ 4(x-2)-4(y-1)=0 \]

Après simplification :

\[ `\boxed{x-y-1=0}`{=tex} \]

## 2. Formuler le problème sous contrainte-égalité

\[ `\boxed{
\begin{cases}
\min\limits_{x,y} J(x,y)=x^2+2y^2\\
\text{sous la contrainte } x-y-1=0
\end{cases}}`{=tex} \]

## 3. Construire le Lagrangien

On introduit le multiplicateur (`\lambda`{=tex}) :

\[ L(x,y,`\lambda`{=tex})=x^2+2y^2+`\lambda`{=tex}(x-y-1) \]

## 4. Écrire les conditions de Lagrange

\[ `\frac{\partial L}{\partial x}`{=tex}=2x+`\lambda=0`{=tex} \]

\[ `\frac{\partial L}{\partial y}`{=tex}=4y-`\lambda=0`{=tex} \]

On ajoute la contrainte :

\[ x-y-1=0 \]

Le système est donc :

\[ `\boxed{
\begin{cases}
2x+\lambda=0\\
4y-\lambda=0\\
x-y-1=0
\end{cases}}`{=tex} \]

## 5. Résoudre le système

Les deux premières équations donnent :

\[ `\lambda`{=tex}=-2x `\qquad`{=tex}`\text{et}`{=tex}`\qquad`{=tex}
`\lambda`{=tex}=4y \]

Donc :

\[ -2x=4y `\quad`{=tex}`\Longrightarrow`{=tex}`\quad`{=tex} x=-2y \]

On remplace dans la contrainte :

\[ -2y-y-1=0 \]

\[ -3y=1 `\quad`{=tex}`\Longrightarrow`{=tex}`\quad`{=tex}
y=-`\frac13`{=tex} \]

Puis :

\[ x=-2`\left`{=tex}(-`\frac13`{=tex}`\right`{=tex})=`\frac23`{=tex} \]

Ainsi :

\[ `\boxed{X_1=\left(\frac23,-\frac13\right)}`{=tex} \]

## 6. Retrouver le pas optimal

On utilise :

\[ X_1=X_0-`\alpha`{=tex}`\nabla `{=tex}J(X_0) \]

Avec la première coordonnée :

\[ `\frac23`{=tex}=2-4`\alpha`{=tex} \]

\[ 4`\alpha`{=tex}=`\frac43`{=tex} \]

\[ `\boxed{\alpha_{\mathrm{opt}}=\frac13}`{=tex} \]

On retrouve le même point et le même pas que par la méthode directe.

------------------------------------------------------------------------

# Comparaison des deux méthodes

  -------------------------------------------------------------------------------------------------------------
  Méthode directe                                                   Méthode de Lagrange
  ----------------------------------------------------------------- -------------------------------------------
  Écrire (X_1=X_0-`\alpha`{=tex}`\nabla `{=tex}J(X_0)).             Déterminer la droite de recherche passant
                                                                    par (X_0).

  Construire                                                        Écrire la contrainte (C(x,y)=0) de la
  (G(`\alpha`{=tex})=J(X_0-`\alpha`{=tex}`\nabla `{=tex}J(X_0))).   droite.

  Résoudre (G'(`\alpha`{=tex})=0).                                  Construire (L=J+`\lambda `{=tex}C), puis
                                                                    résoudre les conditions de Lagrange.

  Obtenir directement (`\alpha`{=tex}\_{`\mathrm{opt}`{=tex}}).     Obtenir le point optimal, puis retrouver
                                                                    (`\alpha`{=tex}\_{`\mathrm{opt}`{=tex}}).
  -------------------------------------------------------------------------------------------------------------

## À retenir pour l'examen

### Méthode directe

1.  Calculer le gradient au point actuel.
2.  Écrire le nouveau point en fonction de (`\alpha`{=tex}).
3.  Construire (G(`\alpha`{=tex})).
4.  Résoudre (G'(`\alpha`{=tex})=0).
5.  Vérifier qu'on a un minimum.
6.  Calculer le nouveau point.

### Méthode avec Lagrange

1.  Calculer le gradient au point actuel.
2.  Déterminer la droite de recherche.
3.  Écrire la contrainte-égalité (C(x,y)=0).
4.  Formuler (`\min `{=tex}J(x,y)) sous cette contrainte.
5.  Construire le Lagrangien (L=J+`\lambda `{=tex}C).
6.  Résoudre le système de Lagrange.
7.  Retrouver le pas optimal et le nouveau point.

**Important :** les deux formulations minimisent (J) le long de la même
droite de recherche. Lorsqu'elles sélectionnent le même minimum, elles
donnent le même résultat.
