Le but de ce script est de fusionner deux fichiers similaires (par exemple différentes versions d'un fichier de configuration) et d'écrire le fichier fusionné. À chaque endroit où les fichiers diffèrent le script demande à l'utilisateur quoi faire (choisir la ligne d'un fichier, l'ignorer, etc) et à la fin demande où écrire le résultat.

Le script est ici : https://github.com/louis-ab/DEV-II/blob/main/script/fusion.py
Les tests unitaires ici : https://github.com/louis-ab/DEV-II/blob/main/script/test_fusion.py
Le dossier contient deux fichiers nécessaires aux tests unitaires.

Le code coverage est bon pour les méthodes qui n’interagissent pas avec l’utilisateur, mais celles avec des prompts n'ont pas pu être testées.

   Name             Stmts   Miss  Cover   Missing
   ----------------------------------------------
   fusion.py          133     97    27%   37-39, 71-93, 101-110, 118-129, 137-163, 182-213, 216-217
   test_fusion.py      65      0   100%
   ----------------------------------------------
   TOTAL              198     97    51%
