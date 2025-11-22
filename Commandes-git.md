# Lister les commandes git dont je me sers :   
## supprimer une branche  
git branch -d nom_de_la_branche  
## changer de branche  
-git switch nom_de_la_branch  
## Lister les branches distantes  
-git branch -r
## Récupérer une branch distante
-git checkout -b feature1 origin/feature1
## Vérifier que la branche suit bien le remote
-git branch -vv  
## Nettoyer les branches distantes
-git fetch -p (ou git fetch --prune)
## Récupérer les branches distantes
-git fetch
## Créer une branche locale à partir d'une branche distante
-git checkout -b feature-x origin/feature-x
