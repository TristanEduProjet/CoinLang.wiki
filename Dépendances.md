# Dépendances & Sous-modules Git

Certaines dépendances du projet étant des projets/dépôts git (externes), la façon la plus simple/propre de les inclure dans le projet est sous la forme de modules Git.

Tous les modules git présents dans le dépôt du projet sont renseignés dans le fichier `.gitmodules`.  
C'est grâce à ce fichier que Git sait que le fichier représentant le modules est un dépôt externe.

Les modules git ne sont pas à proprement parler des dépôts au sens classique du terme, mais plutôt une références à un autre dépôt. Ils peuvent ne pointer sur *rien*, ou sur un commit spécifique.  
Avec les versions récentes de Git, un sous-module peut suivre une branche.


## Notes
Ce qui suit servira de pense-bête sur l'utilisation des modules dans git.

### URL
```
https://git-scm.com/book/fr/v1/Utilitaires-Git-Sous-modules
https://stackoverflow.com/questions/3796927/how-to-git-clone-including-submodules
https://stackoverflow.com/questions/1777854/git-submodules-specify-a-branch-tag
https://www.kernel.org/pub/software/scm/git/docs/git-submodule.html
https://stackoverflow.com/questions/1777854/git-submodules-specify-a-branch-tag
https://stackoverflow.com/questions/1260748/how-do-i-remove-a-submodule

https://gist.github.com/kyleturner/1563153
https://chrisjean.com/git-submodules-adding-using-removing-and-updating/
http://blog.joncairns.com/2011/10/how-to-use-git-submodules/
https://github.com/blog/2104-working-with-submodules
```

### 1ère utilisation des modules
Lorsque c'est la 1ère fois que l'on utilise un sous-module dans le dépôt (en local), les modules apparaissent comme un simple dossier vide.  
Il faut commencer par initialiser git pour utiliser des modules :
```shell
git submodule init
```
Git sait maintenant que les sous-modules en sont.  
_On peut se placer dans le dossier du sous-modules et utiliser les commandes classiques._

Ensuite il reste à fixer les modules sur leur commit d'après l'historique du dépôt :
```shell
git submodule update
```
à faire sur chaque sous-module, ou en récursif pour faire tout les sous-modules en une fois :
```shell
git submodule update --recursive
```

### 1ère utilisation des modules (bis court)
Une version (beaucoup) plus courte pour initialiser et récupéré (tous) les sous-modules est :
```shell
git submodule update --init --recursive
```
_Note : il semblerait que les version récentes de Git récupères automatiquement les modules. À vérifier donc si les dossier sont vides ou non._

### Ajouter un module
```shell
git submodule add https://github.com/<user>/<repo>.git <subpath>/<dest>
# or
git submodule add git://github.com/<user>/<repo>.yyyy.git <path>/<dest>
# or
git submodule add git@github.com:<user>/<repo>.git <path>/<dest>
```
Ne pas oublier d'initialiser git si c'est la 1ère utilisation d'un module dans le projet ou en local.

### Ajouter un module suivant une branche
Depuis Git v1.8.2, il est possible de faire suivre une branche à un module :
```shell
# add submodule to track master branch
git submodule add -b master [URL to Git repo];

# update your submodule
git submodule update --remote
```
Le module suivra donc le dernier commit du dépôt distant, comme un dépôt classique.

### Modifier référence d'un sous-module
Pour faire pointer ou modifier la référence d'un sous-module préalablement déjà initialiser (`init` & `update`), 
```shell
cd <myrepo>/
git reset --hard V3.1.2 
cd ..
git commit -a -m "move myrepo to v3.1.2"
```
```shell
# to move the submodule to a particular tag:
cd submodule_directory
git checkout v1.0
cd ..
git add submodule_directory
git commit -m "moved submodule to v1.0"
git push
```

Puis les autres contributeurs devront faire sur leur local :
```shell
git pull
git submodule update
```

### Status du/des sous-module(s)
```shell
git submodule status 
```

### Supprimer un sous-module
_Il faut supprimer les 3-4 lignes du module dans `.gitmodules` et `.git/config` et le cache du module._

Pour supprimer un sous-module, il n'y a pas de façon "propre".
Solution ayant fonctionné ici (_sans slash à la fin du path du module_) :
```shell
git deinit -f -- <path/to/submodule>
git rm --cached <path/to/submodule>
rm <path/to/submodule>
```
Puis retiré la section correspondant au module de `.gitmodules` :
```
[submodule "path/to/submodule"]
	path = path/to/submodule
	url = https://github.com/user/depot.git
```
Ne pas oublier de commité le résultat.


## Autres
```
git submodule foreach -q --recursive 'branch="$(git config -f <path>.gitmodules submodule.$name.branch)"; git checkout $branch'
```
