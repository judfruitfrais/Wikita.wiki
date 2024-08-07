# 1. Connexion à l'instance avec l'utilisateur postgres

Description : Cette tâche vous permet de vous connecter à une instance PostgreSQL en utilisant l'utilisateur "postgres".

Instructions :

Connectez-vous en SSH à la machine.   
Exécutez les commandes : 
```
sudo su - postgres
psql
```


# 2. Création d'un compte super utilisateur

Description : Cette tâche consiste à créer un super utilisateur dans PostgreSQL.

Instructions :

```
pglift role create bob1 --password --login --superuser
```

<img width="898" alt="Capture d’écran 2023-11-07 à 10 54 34" src="https://github.com/altima-assurances/wiki/assets/27963299/af445d46-caf5-403f-b7bf-522222e7b984">

# 3. Suppression d'un compte utilisateur

Description : Cette tâche consiste à supprimer un utilisateur dans PostgreSQL.

Instructions :

```
pglift role drop bob
```

<img width="381" alt="Capture d’écran 2023-11-07 à 10 59 44" src="https://github.com/altima-assurances/wiki/assets/27963299/2ac3b86b-62ad-4566-8d59-6dbeb542f6a3">


# 4. Connexion à l'instance depuis un poste utilisateur 

Description : Vous permet de vous connecter à l'instance PostgreSQL depuis un poste utilisateur

Instructions :

* Ouvrez un terminal sur le poste utilisateur.
* Exécutez la commande : 
```
psql -U user_name -h adresse_instance -d nom_base_de_donnees
```

<img width="347" alt="Capture d’écran 2023-11-07 à 11 36 17" src="https://github.com/altima-assurances/wiki/assets/27963299/e3b567ee-6656-406c-ac0e-bc262a85c6dd">

# 5. Création d'une base de données

Description : Cette tâche vous permet de créer une nouvelle base de données PostgreSQL.

Instructions :
* Connectez-vous en tant que super utilisateur.
* Exécutez la commande:
```
pglift database  create newdb --owner bob
```
<img width="470" alt="Capture d’écran 2023-11-07 à 14 19 15" src="https://github.com/altima-assurances/wiki/assets/27963299/772b66ca-b7dd-4d83-917b-31c494de5b0f">



# 6. Implémentation et test du rôle reader

Description : le rôle pg_read_all_data est un rôle générique de postgreSQL donnant les droits de lecture sur l'ensemble des bases d'une instance 

Instructions :
* Connectez-vous en tant que super utilisateur.
* Exécutez la commande SQL :
```
GRANT pg_read_all_data TO user;
```

# 7. Implémentation et test du rôle writer

Description : le rôle pg_write_all_data est un rôle générique de postgreSQL donnant les droits de lecture sur l'ensemble des bases d'une instance 

Instructions :
* Connectez-vous en tant que super utilisateur.
* Exécutez la commande SQL :
```
GRANT pg_write_all_data TO user;
```

# 7. Implémentation et test du rôle owner

Description : le rôle pg_database_owner est un rôle générique de postgreSQL donnant les permissions de propriétaire sur l'ensemble des bases d'une instance 

Instructions :
* Connectez-vous en tant que super utilisateur.
* Exécutez la commande SQL :
```
GRANT pg_database_owner TO user;
```


# 8. Création d'un backup de base de données
Description : Cette tâche vous permet de créer une sauvegarde d'une base de données PostgreSQL.

Instructions :
* Connectez-vous en tant que postgres
* Utilisez la commande suivante :
```
pglift database -i main dump newbd
```

<img width="943" alt="Capture d’écran 2023-11-08 à 10 58 40" src="https://github.com/altima-assurances/wiki/assets/27963299/730d87dd-ae39-48c9-8bc9-006f1d727b80">


/!\ la command dump ne sauvegarde ni les rôles de la base de données ni les tablespaces. 


La sauvegarde sera enregistrée dans le dossier configuré pour la variable _dumps_directory_, pour dans notre exemple c'est  _/data_tech/postgres/15-main/dumps/_

Vous pouvez retrouver tous les paramètres de configuration de pglift avec la commande :

```pglift site-settings```

# 9. Restauration d'un backup de base de données

Description : Cette tâche vous permet de restaurer une sauvegarde d'une base de données PostgreSQL.

Instructions :
* Connectez-vous en tant que postgres
* Utilisez la commande suivante :
```
pglift instance exec 15/main -- pg_restore -d postgres --create --clean newdb_2023-11-08T10:52:22+01:00.dump
```

<img width="1055" alt="Capture d’écran 2023-11-08 à 16 00 33" src="https://github.com/altima-assurances/wiki/assets/27963299/2e7ca434-f096-4836-9dac-363c2226a959">


# 10. Liste des extensions utilisées

Description : Obtenir la liste des extensions installées sur la machine de dev PostgreSQL

Instructions :

* Exécutez la commande SQL : 
```SELECT * FROM pg_extension;```
* pg_cron
* unaccent
* uuid-ossp   
* pg_trgm
* pg_stat_statements
* dblink


# 11. Installation des extensions

Description : Cette tâche consiste à ré-installer les extensions dans PostgreSQL.


## pg_cron

-  En utilisateur l'utilisateur root, exécuter la commande suivante :     
  - ```sudo yum install -y pg_cron_15```     
-  Ajouter dans le fichier  postgresql.conf la ligne suivante :   
  - ```shared_preload_libraries = 'pg_cron'```
  - si la ligne existe déjà, il faut juste ajouter pg_cron à la liste des shared_preload_libraries en séparant avec une virgule.  
- Redémarrer le service postgreSQL avec les commandes suivantes :   
  - ```pglift instance stop main```
  - ```pglift instance start main```  
- Une fois connecter au serveur pgsql avec un super utilisateur taper la commande suivante :   
  - ```CREATE EXTENSION pg_cron;```   


## unaccent

* Connectez-vous en tant que postgres
* Exécuter la commande suivante :   

```CREATE EXTENSION unaccent;```


## uuid-ossp   

* Connectez-vous en tant que postgres
* Exécuter la commande suivante :  
 
```CREATE EXTENSION "uuid-ossp";```


## pg_trgm

* Connectez-vous en tant que postgres
* Exécuter la commande suivante :   

```CREATE EXTENSION pg_trgm;```


## pg_stat_statements

* Connectez-vous en tant que postgres
* Exécuter la commande suivante :   

```CREATE EXTENSION pg_stat_statements;```


## dblink

* Connectez-vous en tant que postgres
* Exécuter la commande suivante :   

```CREATE EXTENSION dblink;```

# 12. Stop et start du service pgsql

Description : Comment arrêter et démarrer le service postgreSQL

pglift nous propose un service manager, vous pouvez démarrer et arrêter postgreSQL avec les commandes suivantes :  

  - ```pglift instance stop main```
  - ```pglift instance start main```  

```main``` représente le nom de l'instance ciblée


# Annexes

Les logs pgsql se trouvent dans le répertoire suivant : 
``` cat sys0/pglift/postgresql/postgresql-15-main.log ```