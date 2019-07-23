# Welcome to the Git-moi-tout wiki!!

![ Linus Torvals](https://upload.wikimedia.org/wikipedia/commons/thumb/0/01/LinuxCon_Europe_Linus_Torvalds_03_%28cropped%29.jpg/240px-LinuxCon_Europe_Linus_Torvalds_03_%28cropped%29.jpg)

***

Git est un logiciel de gestion de versions décentralisé open source crée par le Développeur Linus Torvalds ( le Papa de linux ) le 7/04/2005. Pour remplacer le programme propriétaire Bitkeeper car Larry McVoy, le créateur de BitKeeper ne donné pas la possibilité d'utiliser ce dernier gratuitement.
Ecrit en C, Shell Unix, Perl, Tool Command Language, Python et C++ pour le multiplateforme.
Linus appelle tous ses projets d'après sa propre personne. Git veut dire "connard" en argo Britannique.
La premiere version stable date du 21 décembre 2005, un an après le projet.

   
# Pourquoi avoir crée Git!

La première utilisation est bien sûr de garder une trace des modifications. C’est un point très important :
- il est possible de faire de nombreuses modifications sur les fichiers, puis de tout annuler pour revenir à une version précédente sans avoir besoin de tout annuler manuellement, ou de garder une copie des fichiers originaux, ...
- le logiciel de gestion de version permet de suivre l’historique, qui a modifié quoi, quand. La plupart de ces logiciels permettent d’entrer un commentaire au moment de sauver l’état des fichiers. Associé à la liste, générée automatiquement, des fichiers modifiés, ceci permet de suivre la vie d’un logiciel.

Le logiciel de gestion de version permet également de faciliter le travail entre plusieurs personnes. Chaque développeur travaille sur une copie des sources sur son propre ordinateur, puis quand il juge que sa version est correcte, il la transmet au logiciel de gestion de version, qui centralise les modifications. Les autres développeurs peuvent alors récupérer depuis cette base centrale la dernière version des fichiers.

Source : http://nicolas.weeger.org/Pourquoi-utiliser-un-logiciel-de.html.

  
# Installation Git

**Git pour Windows**

source : https://gitforwindows.org/

**Git pour Mac**

Il existe plusieurs méthodes d’installation de Git sur un Mac. La plus facile est probablement d’installer les Xcode Command Line Tools. Sur Mavericks (10.9) ou postérieur, vous pouvez simplement essayer de lancer git dans le terminal la première fois. S’il n’est pas déjà installé, il vous demandera de le faire.
Si vous souhaitez une version plus à jour, vous pouvez aussi l’installer à partir de l’installateur binaire. Un installateur de Git pour OS X est maintenu et disponible au téléchargement sur le site web de Git à

source : http://git-scm.com/download/mac.
 
**Installation sur Linux**

Si vous voulez installer les outils basiques de Git sur Linux via un installateur binaire, vous pouvez généralement le faire au moyen de l’outil de gestion de paquet fourni avec votre distribution. Sur Fedora, par exemple, vous pouvez utiliser dnf :

* $ dnf install git-all

Sur une distribution basée sur Debian, telle que Ubuntu, essayer apt-get :


* $ apt-get install git-all

Pour plus d’options, des instructions d’installation sur différentes versions Unix sont disponibles sur le site web de Git, à http://git-scm.com/download/linux.

# Comment configurer son Git :
  
Définit le nom que vous voulez associer à toutes vos opérations de commit : 

* $ git config --global user.name "[nom]".


Définit l'émail que vous vouler associer à toutes vos opérations de commit:


* $ git config --global user.email "[adresse email]".


Activer la colorisation de la sortie en ligne de commande:


* $ git config --global color.ui auto.

Source : https://git-scm.com/book/fr/v1/Personnalisation-de-Git-Configuration-de-Git