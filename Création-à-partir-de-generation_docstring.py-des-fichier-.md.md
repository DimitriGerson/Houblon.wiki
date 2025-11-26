A la racine du projet il y a un fichier generation_docstring.py   
Ce fichier crée un document .md à partir des docstrings (commentaire """ """)   
cette documentation est placée dans les fichiers .py  
Pour créer ces fichier la commande est la suivante : 
```bash
for f in src/*.py ; do python generation_docstring.py $f ; done
```
L'évolution sera de générer la documentation à chaque push sur le main.