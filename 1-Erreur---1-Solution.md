# Comment ajouter un fichier à l'index ?
### Sur la branche master, créer un fichier nom-du-fichier.txt, et faite un git status. Voici ce qui se passe:

$ git status

On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        nom-fichier.txt

nothing added to commit but untracked files present (use "git add" to track)

#### La commande nous dit qu'un fichier a été créer _MAIS_ git ne sait pas de quoi il s'agit, donc il nous faut l'ajouter. 
##### Pour résoudre ce problème il suffit juste de faire:

 $ git add nom-du-fichier.txt
 