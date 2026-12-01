---
title: "1.3 Python - Loop Introduction - Solution"
description: "Familiarise-toi avec le concept de boucle en Python, à travers une première boucle for."
show_toc: true
parent: "1.3 Python - Loop Introduction"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-3-python-loop-introduction/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Loop

### 1.1 Les valeurs de 0 à 9

> Fais une boucle qui affiche les valeurs de 0 à 9.
>
> *Indice : utilise la fonction `range()`.*

```python
for i in range(10):
    print(i)
```

`range(10)` fournit les entiers de 0 inclus à 10 exclu.

### 1.2 Les valeurs de 1 à 20

> Fais une boucle qui affiche les valeurs de 1 à 20.

```python
for i in range(1, 21):
    print(i)
```

### 1.3 Les nombres pairs entre 2 et 20

> Fais une boucle qui affiche les nombres pairs entre 2 et 20 inclus.

```python
for i in range(2, 21, 2):
    print(i)
```

Le troisième paramètre de `range()` est le pas : on avance de 2 en 2.

### 1.4 Les valeurs de 10 à 1

> Fais une boucle qui affiche les valeurs de 10 à 1, donc dans l'ordre décroissant.

```python
for i in range(10, 0, -1):
    print(i)
```

Avec un pas négatif, `range()` compte à rebours. La borne de fin (0) est exclue.

### 1.5 Afficher 5 fois « Bonjour »

> Fais une boucle qui affiche 5 fois "Bonjour".

```python
for i in range(5):
    print("Bonjour")
```

### 1.6 « Bonjour » puis « Aurevoir », 5 fois

> Fais une boucle qui affiche "Bonjour", puis "Aurevoir", 5 fois, comme dans l'exemple ci-dessous.

```python
for i in range(5):
    print("Bonjour")
    print("Aurevoir")
```

### 1.7 Chaque lettre de « Blanquette »

> Fais une boucle qui affiche chaque lettre du mot "Blanquette", comme ceci :

```python
for lettre in "Blanquette":
    print(lettre)
```

### 1.8 Le numéro du tour de boucle

> Fais une boucle qui affiche, à chaque ligne, le numéro du tour de boucle, de « C'est le tour numéro 1 » à « C'est le tour numéro 9 », comme ci-dessous.

```python
for i in range(1, 10):
    print("C'est le tour numéro", i)
```

## Loop sur les éléments d'une `list`

### 2.1 Afficher chaque élément

> Fais une boucle qui affiche chacun des éléments de la `list` ci-dessous.

```python
cartoon = ['Babar', "Pingu", "oui-oui"]

for personnage in cartoon:
    print(personnage)
```

### 2.2 Les éléments qui commencent par « B »

> Fais une boucle qui n'affiche que les éléments de la liste ci-dessous qui commencent par la lettre "B".

```python
names = ["Ivan", "Geoffrey", "Benjamin", "Berthe", "Coline", "Achraf", "Géraldine", "Camille", "Benoît"]

for name in names:
    if name.startswith("B"):
        print(name)
```

La méthode `startswith()` renvoie `True` si la chaîne commence par le texte indiqué.

### 2.3 Les éléments supérieurs à 5

> Fais une boucle qui n'affiche que les éléments de la liste ci-dessous qui sont supérieurs à 5.

```python
number = [0, -3, 10, 6, 4, 5, -23, 12, 32]

for n in number:
    if n > 5:
        print(n)
```

### 2.4 Les éléments dont le carré est entre 25 et 50

> Fais une boucle qui n'affiche que les éléments de la liste ci-dessous dont le carré est strictement supérieur à 25 et strictement inférieur à 50.

```python
number = [0, -3, 10, 6, 4, 5, -23, 12, 32, 7]

for n in number:
    if n ** 2 > 25 and n ** 2 < 50:
        print(n)
```

Seuls 6 (36) et 7 (49) conviennent : le carré de 5 vaut exactement 25, il n'est donc pas supérieur à 25.
