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