# Git
## Sommaire
- La théorie derrière Git
    - [Qu'est ce que git ?](#local)
    - [Les dépôts distants](#remote)
- [Les commandes à connaitre](#commandes)

## Local
Git est un outil de versionning.   
Plus précisément, l'objectif est de pouvoir garder les différentes versions d'un projet, tout en pouvant travailler en équipes.

Git s'articule autour de branches, ces branches sont indépendantes les unes des autres.   
On peut les modifier, les ajouter, les supprimer et les fusionner.

Il est également possible de faire des Tags.

```
1. Local
    - pré-commit   
     |    
     |  commit  
     ▼  
    - post-commit
2. Staging (en attente d'être push)
    - pré-push
     |    
     | push  
     ▼  
    - post-push
3. Repository
```

## Remote

### Github

### Gitlab

### Bitbucket

## Commandes
Initialisation d'un dépôt git
``` bash
git init
```

Ajouter des fichiers dans le `Staging`
``` bash
git add <dossier/fichier>
```
``` bash
git add .
```

Envoyer dans le dépôt git local
``` bash
git commit -m "<en-tête du message>" -m "<message>"
```

Envoyer dans le dépôt git distant
``` bash
git push origin <nom de la branche>
```

Récupérer depuis un dépôt distant
``` bash
git fetch 
```
``` bash
git pull
```