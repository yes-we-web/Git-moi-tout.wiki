# Welcome to the Git-moi-tout wiki!!

![ Linus Torvals](https://upload.wikimedia.org/wikipedia/commons/thumb/0/01/LinuxCon_Europe_Linus_Torvalds_03_%28cropped%29.jpg/240px-LinuxCon_Europe_Linus_Torvalds_03_%28cropped%29.jpg)



Git est un gestionnaire de versions décentralisées open source. 
Créé par le Développeur Linus Torvalds ( le Papa de linux ) le 07/04/2005, le logiciel avait pour but de remplacer le programme payant Bitkeeper (de Larry McVoy).

On peut écrire sous différents langages : C, Shell Unix, Perl, Tool Command Language, Python et C++ pour le multiplateforme.
Linus nomme l'ensemble de ces projets en référence à sa personne. Git veut dire "connard" en argo Britannique.
La premiere version stable date du 21 décembre 2005, un an après le projet.

***

# Pourquoi avoir crée Git!

La première utilisation est bien sûr de garder et tracer les modifications d'un projet. C’est un point très important :
- il est possible de faire de nombreuses modifications sur les fichiers, puis de tout annuler pour revenir à une version précédente sans avoir besoin de tout annuler manuellement, ou de garder une copie des fichiers originaux, ...
- le logiciel de gestion de version permet de suivre l’historique, qui a modifié quoi, quand. La plupart de ces logiciels permettent d’entrer un commentaire au moment de sauver l’état des fichiers. Associé à la liste, générée automatiquement, des fichiers modifiés, ceci permet de suivre la vie d’un logiciel.

Le logiciel de gestion de version permet également de faciliter le travail entre plusieurs personnes. Chaque développeur travaille sur une copie des sources sur son propre ordinateur, puis quand il juge que sa version est correcte, il la transmet au logiciel de gestion de version, qui centralise les modifications. Les autres développeurs peuvent alors récupérer depuis cette base centrale la dernière version des fichiers.

Source : http://nicolas.weeger.org/Pourquoi-utiliser-un-logiciel-de.html.

***

# Installation Git

**Git pour Windows**

source : https://gitforwindows.org/

**Git pour Mac**

Il y a plusieurs façons d’installation Git sur Mac. La plus facile est d’installer les Xcode Command Line Tools. Sur Mavericks (10.9). Ou vous pouvez lancer git depuis le terminal, S’il n’est pas déjà installé, il vous demandera de le faire.
Si vous voulez une version à jour, installer-le à partir de l’installateur Git pour OS X disponible en téléchargement sur le site web de Git 

source : http://git-scm.com/download/mac.

**Installation sur Linux**

Pour l'installation de Git sur Linux via un terminal, vous pouvez utiliser les lignes de code suivantes en faisant bien attention à votre distributeur. Sur Fedora, par exemple, on utiliser dnf :

* $ dnf install git-all

Pour un distributeur basée sur Debian, telle que Ubuntu, essayer apt-get :


* $ apt-get install git-all

Si vous désirez plus d’options et d'instructions pour l'installation sur différentes versions Unix,
allez sur le site web de Git, à http://git-scm.com/download/linux.

***

# configurer son Git :
  
La configuration est plutôt simple, il faut définir le nom que vous voulez associer à tous vos commit exemple : TonyStark .

* $ git config --global user.name "[nom]".


Puis il faut Définir l'émail que vous voulez associer à tous vos commit exemple : tonystark@gmail.com .


* $ git config --global user.email "[adresse email]".


Pour finir, la colorisation de la sortie en ligne de commande:


* $ git config --global color.ui auto.

Pour plus d'information sur les différente configuration du Git, je vous invite à consulter cette page.

Source : https://git-scm.com/book/fr/v1/Personnalisation-de-Git-Configuration-de-Git