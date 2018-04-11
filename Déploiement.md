Le déploiement se faire grâce à Capistrano. De manières a pouvoir disposer des options de debug sur la version de développement, une branche `production` à été créer et est utilisé par capistrano pour le déploiement. Pour spécifier la branche à déployer il faut rajouter le ligne suivante au fichier de configuration `config\deploy\production.rb`.

```ruby
set :branch, 'production'
``` 

Fichiers statiques
-----------------

De manières à rajouter la gestion des fichiers statique lors du déploiement il faut réaliser plusieurs modification.

1. Mettre les fichiers statique dans un dossier `static` de l'application
2. Spécifier le répertoire, devant contenir les fichiers statiques sur le serveur, dans le fichier `settings.py` de Django.
    ```python
    STATIC_ROOT = "/var/www/static/"
    ``` 
3. Exécuter la commande `python manage.py collectstatics`
4. Rajouter un alias à Nginx pour le chemin `/static/`
    ```
    location /static {
        alias /var/www/static/;
    }
    ```
5. Configurer Capistrano pour lancer la commande `python manage.py collectstatics` automatiquement
    ```ruby
    execute "python3.6 #{release_path}/BeerEmpire/manage.py collectstatic --no-input"
    ```
Base de données
---------------

Nous avons décidé de ne pas automatiser les migrations de la base de données par capistrano.
Il faut donc exécuter la commande `python manage.py migrate` pour lancer les migrations de la base de données.