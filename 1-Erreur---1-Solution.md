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
 
# Quelle commande faut faire aprés la modification d'un fichier ?
grzelkamickael@yesweweb-X542UA:~/Documents$ git status

On branch master

Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   test2.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   test2.txt

## Dans ce cas la nous avons ajouter le fichier, puis nous l'avons modifié et Git nous dit en faisant un git status qu'un fichier a justement été modifié mais pas enregistré.

### Donc nous réglons ce problème par: 

$ git commit -m"[message descriptif]"