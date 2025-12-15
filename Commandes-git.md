# Lister les commandes git dont je me sers :   
## supprimer une branche  
git branch -d nom_de_la_branche  
## changer de branche  
-git switch nom_de_la_branch  
## Lister les branches distantes  
-git branch -r
## Récupérer une branch distante en local
-git checkout -b feature1 origin/feature1
## Vérifier que la branche suit bien le remote
-git branch -vv  
## Nettoyer les branches distantes
-git fetch -p (ou git fetch --prune)
## Récupérer les branches distantes
-git fetch
## Supprimer une modification pas encore add
git checkout -- data.json
## Pour voir le graph
git log --oneline --decorate --graph --all