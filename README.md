# Bienvenue dans My Levenshtein

## Tâche
Le but est d'écrire une fonction qui calcule la version Qwasar du nombre de Levenshtein entre deux chaînes de caractères : une valeur qui montre à quel point deux mots sont différents.

La fonction reçoit deux chaînes et renvoie le nombre de positions où leurs caractères ne sont pas les mêmes. La difficulté est de bien gérer les cas particuliers : deux chaînes de longueurs différentes doivent renvoyer -1, et deux chaînes vides doivent renvoyer 0.

## Description
J'ai résolu l'exercice en JavaScript en trois étapes :
1. Si les deux chaînes n'ont pas la même longueur, la fonction renvoie -1.
2. Sinon, une boucle `for` parcourt les deux chaînes en même temps, position par position.
3. À chaque fois que les caractères à la même position sont différents, le compteur `differences` augmente de 1. La fonction renvoie ce compteur à la fin.

Exemples :
- "GGACTGA" et "GGACTGA" → 0
- "ACCAGGG" et "ACTATGG" → 2
- "GGACGGATTCTG" et "AGG" → -1
- "" et "" → 0

## Installation
Aucune installation nécessaire. Il suffit d'avoir Node.js.

## Utilisation
Appelez la fonction avec deux chaînes :

    console.log(my_levenshtein("ACCAGGG", "ACTATGG")); // 2

Pour tester, ajoutez cette ligne à la fin du fichier, puis lancez :

    node my_levenshtein.js

### L'équipe
DOUANLA FOPA Junior
