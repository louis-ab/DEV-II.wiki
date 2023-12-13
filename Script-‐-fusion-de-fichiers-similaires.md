Le but de ce script est de fusionner deux fichiers similaires (par exemple différentes versions d'un fichier de configuration) et d'écrire le fichier fusionné. À chaque endroit où les fichiers diffèrent le script demande à l'utilisateur quoi faire (choisir la ligne d'un fichier, l'ignorer, etc) et à la fin demande où écrire le résultat.

Le script est ici : https://github.com/louis-ab/DEV-II/blob/main/script/fusion.py

Les tests unitaires ici : https://github.com/louis-ab/DEV-II/blob/main/script/test_fusion.py

Le dossier contient deux fichiers nécessaires aux tests unitaires.

Le code coverage est bon pour les méthodes qui n’interagissent pas avec l’utilisateur, mais celles avec des prompts n'ont pas pu être testées.

![cov](https://github.com/louis-ab/DEV-II/assets/147056896/516f8093-2171-4acd-a5dd-e367ae61fda0)
