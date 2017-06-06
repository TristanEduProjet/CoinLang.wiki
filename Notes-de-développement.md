_
Cette page sert de notes pour les recherches et choix de développement.
_

***

# Stockage des variables
Le stockage des variables se fait pour l'instant avec l'implémentation donner par le professeur avec un tableau.

Il est prévu de remplacer cela par une hashtable.  
Bien que la librairie standard ait des structures de [hastable](https://www.gnu.org/software/libc/manual/html_node/Hash-Search-Function.html) et d'[arbre](https://www.gnu.org/software/libc/manual/html_node/Tree-Search-Function.html#Tree-Search-Function), elles demandent une gestion manuelle de la taille des structures.  
Une recherche sur internet donne plein de librairies fournissant des hastables et autres, le plus dur est de choisir.  
J'ai fini par tomber sur les [containers](https://en.wikipedia.org/wiki/Unordered_associative_containers_(C%2B%2B)) dont les [unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) dans la std du C++, mais n'est compris que dans la version 2011 et +. Donc les compilateurs anciens ne seront pas compatibles.
>>> Décidé d'utiliser l'implémentation standard car rapide & pas compliquée à mettre en place, et est performante.
Mise en place d'une interface pour permettre de la changée facilement au besoin.

# Stockage de des instructions
Le stockage des instructions composant le programme se fait par un arbre dont l'implémentation est donnée par le professeur.

Il peut-être intéressant de le remplacer par une implémentation plus optimisée (mais pas plus complilqué à utilisée et mettre en place), comme celle de la STL [t*](https://www.gnu.org/software/libc/manual/html_node/Tree-Search-Function.html).
