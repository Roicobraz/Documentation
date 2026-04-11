# Variables en C

- [Variables en C](#variables-en-c)
  - [Type](#type)
  - [Initialisation et Assignation](#initialisation-et-assignation)
  - [Convertion de type](#convertion-de-type)


## Type
Pour créer une variable, il est impératif de l'initialiser en lui donnant un type.  
Il faut bien le choisir.  
Car selon le type, il est possible d'utiliser ou non certaines fonctions.    
Les types existant en C sont :
|Type|Valeur max|Valeur min|
|---|---|---| 
|char   |-128               |127|
|int    |-32 768            |32 767|
|long   |-2 147 483 648     |2 147 483 647|
|float  |1.17549 x 10^-38   |3.40282 x 10^+38|
|double |2.22507 x 10^-308  |1.79769 x 10^+308|

Généralement pour les nombres entier on utilise le type `int` et pour les caractères `char`.   
(attention pour faire une chaîne de caractère on doit faire un tableau de caractères que l'on verras dans le prochain chapitre)

les types unsigned ou non signé ne peuvent être que positif.
|Type|Valeur max|Valeur min|
|---|---|---|
|unsigned char    |0  | 255|
|unsigned int     |0  | 65 535|
|unsigned long    |0  | 4 294 967 295|

## Initialisation et Assignation
Nous pouvons donc initialiser une variable : 
`int variableName;`.  
Et même plusieurs en même temps : 
`int variableName, otherVariable;`  
Il est également possible d'attribuer une valeur directement à l'initialisation : 
`int variableName = 4;`.   

## Convertion de type