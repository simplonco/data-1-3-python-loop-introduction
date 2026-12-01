---
title: "1.3 Python - Loop Introduction"
description: "Familiarise-toi avec le concept de boucle en Python, à travers une première boucle for."
show_toc: true
---

C'est le moment de commencer à se familiariser avec les _boucles_ en Python. Dans cette ressource, nous allons introduire ce concept, largement utilisé dans la plupart des langages de programmation.

## Objectifs

- ✅ Comprendre le concept de boucle
- ✅ Être capable de générer un code simple pour effectuer une boucle

## Les boucles

En programmation, les boucles sont essentielles. Aussi, elles existent pour la plupart des langages de programmation, pas seulement Python.  
C'est donc un concept avec lequel vous avez intérêt à vous familiariser.

Tout d'abord, *"à quoi peut bien servir une boucle ?"*  
Honnêtement, à plein de choses bien différentes. Mais ça, tu t'en rendras compte en pratiquant. Petit à petit, tu seras capable d'entremêler plusieurs concepts de base vues pendant la formation, pour les mettre en application face à de vraies problématiques, qu'elles soient professionnelles ou même personnelles !!!

On pourrait par exemple utiliser les boucles pour créer un jeu de quiz, trier des données...

Dans le cas de création de jeu de quiz, on pourrait utiliser les boucles pour que notre programme passe d'une première question à la suivante, une fois que l'utilisateur a répondu à la première question.  
Les boucles peuvent être utilisées pour répéter un processus plusieurs fois.  
Une fois que l'on maîtrise ce concept, on peut aisément être créatif grâce aux boucles, automatiser des tâches...

Pour le moment, concentrons-nous sur une introduction, dans le but de comprendre une boucle basique.

"*Comment fonctionne une boucle ? Qu'est ce que cela produit comme résultat ?"*

Prenons un exemple:

```python
for i in "tutti quanti":
  print(i)
-> t
-> u
-> t
-> t
-> i
->
-> q
-> u
-> a
-> n
-> t
-> i
```

Comme on peut le voir ci-dessus, on affiche chaque lettre de "*tutti quanti*" **tour à tour**.  
Tour à tour, car c'est exactement ce qu'a fait le code : plusieurs tours. D'où le nom **"boucle"**.  
À chaque tour, une nouvelle lettre s'affiche. Et ça tombe bien, car c'est exactement ce qu'on a demandé à notre code.

- "*for i in "tutti quanti":"*  --> Pour chaque caractère dans "*tutti quanti"*
- *print(i)* --> Affiche la valeur de ce caractère

Dans le code ci-dessus, *i* qui fait office de variable temporaire pour notre boucle, fait référence à chaque élément que le code va rencontrer à chaque tour.  
Une fois que tous les caractères de "*tutti quanti"* ont été rencontrés, et bien il n'y a plus aucune raison de faire des tours, donc la boucle s'arrête, et on peut observer le résultat du code.

## Challenge

Tu vas maintenant t'entraîner avec quelques exercices que tu trouveras dans le challenge de cette ressource.

Tu comprendras qu'il est possible de faire des boucles sur des "strings", comme dans l'exemple ci-dessus, mais pas que !  
Pour chaque exercice, lorsque tu es bloqué, il ne faut pas hésiter à se  documenter pour trouver la solution.  
Se documenter n'est pas une tâche facile lorsqu'on en a pas l'habitude. Mais c'est en forgeant que l'on devient forgeron.

Tu rencontreras une première question qui te demandera d'utiliser la 'Built-in Function' *range().*  
N'hésite pas à te documenter en tapant dans google : *range function python*

C'est parti !

Crée une copie du notebook suivant et réalise les missions qui s'y trouvent :[1.3 Python Loop Introduction](https://colab.research.google.com/github/simplonco/data-1-3-python-loop-introduction/blob/main/challenge.ipynb)  
Une fois réalisé, poste le lien vers votre notebook en commentaire pour validation, sans oublier de le rendre accessible en lecture pour toute personne disposant du lien.

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### Loop

#### 1.1 Les valeurs de 0 à 9

Fais une boucle qui affiche les valeurs de 0 à 9.

*Indice : utilise la fonction `range()`.*

#### 1.2 Les valeurs de 1 à 20

Fais une boucle qui affiche les valeurs de 1 à 20.

#### 1.3 Les nombres pairs entre 2 et 20

Fais une boucle qui affiche les nombres pairs entre 2 et 20 inclus.

#### 1.4 Les valeurs de 10 à 1

Fais une boucle qui affiche les valeurs de 10 à 1, donc dans l'ordre décroissant.

#### 1.5 Afficher 5 fois « Bonjour »

Fais une boucle qui affiche 5 fois "Bonjour".

#### 1.6 « Bonjour » puis « Aurevoir », 5 fois

Fais une boucle qui affiche "Bonjour", puis "Aurevoir", 5 fois, comme dans l'exemple ci-dessous.

![](images/sortie-attendue-1-6.png)

#### 1.7 Chaque lettre de « Blanquette »

Fais une boucle qui affiche chaque lettre du mot "Blanquette", comme ceci :

![](images/sortie-attendue-1-7.png)

#### 1.8 Le numéro du tour de boucle

Fais une boucle qui affiche, à chaque ligne, le numéro du tour de boucle, de « C'est le tour numéro 1 » à « C'est le tour numéro 9 », comme ci-dessous.

![](images/sortie-attendue-1-8.png)

### Loop sur les éléments d'une `list`

#### 2.1 Afficher chaque élément

Fais une boucle qui affiche chacun des éléments de la `list` ci-dessous.

```python
cartoon = ['Babar', "Pingu", "oui-oui"]
```

#### 2.2 Les éléments qui commencent par « B »

Fais une boucle qui n'affiche que les éléments de la liste ci-dessous qui commencent par la lettre "B".

```python
names = ["Ivan", "Geoffrey", "Benjamin", "Berthe", "Coline", "Achraf", "Géraldine", "Camille", "Benoît"]
```

#### 2.3 Les éléments supérieurs à 5

Fais une boucle qui n'affiche que les éléments de la liste ci-dessous qui sont supérieurs à 5.

```python
number = [0, -3, 10, 6, 4, 5, -23, 12, 32]
```

#### 2.4 Les éléments dont le carré est entre 25 et 50

Fais une boucle qui n'affiche que les éléments de la liste ci-dessous dont le carré est strictement supérieur à 25 et strictement inférieur à 50.

```python
number = [0, -3, 10, 6, 4, 5, -23, 12, 32, 7]
```

### Critères de validation

* Le fichier en lien est consultable
* Toutes les questions sont résolues

---

[Voir la solution](solution){:.alert-info}
