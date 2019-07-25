# Creations d'un Dépôt.

### Créer un nouveau dépôt ou obtenir un dépôt depuis une adresse URL/SSH existante.

Pour Crée un dépôt local à partir du nom spécifié du dossier du projet : 

    $ git init [nom-du-dossier]

Pour récupérer un dépôt d'une adresse URL ou SSH : 

    $ git clone [url]

# Effectuer des changements dans un dépôt

### Consulter les modifications et effectuer une opération de commit

Pour visualisés tous les nouveaux fichiers et les fichiers modifiés à commiter : 

    $ git status

Pour afficher les modifications de fichier qui ne sont pas indexées : 

    $ git diff

Pour enregistre des fichiers ou projet de façon permanente dans l'historique des taches : 

    $ git commit -m "[message descriptif]"    

Pour ajoute une modification des mise a jour d'un fichier dans le répertoire de travail à la zone de stockage intermédiaire. **Attention les modifications ne sont réellement enregistrées que lorsque vous exécutez git commit** : 

    $ git add [fichier]