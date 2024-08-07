# Context

Ce document a pour but de fournir une liste de bonnes pratiques afin d'harmoniser les développements à venir et en cours.

# Public cible

Les destinataires de ce document sont les développeurs et toute personne étant amenée à produire du code SQL.

# L'importance de la nomenclature

La base de données est le socle des applications. Il n'est pas rare qu'une base de données soit utilisée par plusieurs applications et que certaines applications soient migrées ou remplacées sans que la base de données subisse de modifications significatives.

# Convention

Tous les objets de la base de données doivent être nommés en utilisant le snake case (mots en minuscules séparés par des underscores).

Les identifiants doivent être écrits entièrement en minuscules sans inclure d'informations sur le type de données.

Les tables et champs techniques doivent être écrits en majuscules (DATABASEVERSION, DATE_CREATION...).

Autant que possible, il faut limiter les abréviations. Les SGBD proposent au minimum 30 caractères pour un nom de champ, souvent plus de 50. S'il est nécessaire d'abréger un nom, il faut essayer de se baser sur les abréviations déjà existantes dans le progiciel de l'entreprise.

Il faut privilégier l'utilisation du français.

Chaque moteur de base de données possède des mots réservés qu'il ne faut pas utiliser afin d'éviter les erreurs lors de l'écriture de requêtes (voir [ici](https://sqlpro.developpez.com/cours/motsreserves/)).

Les noms de table, champs et autres doivent être écrits au singulier.

Les caractères spéciaux et accentués peuvent poser des difficultés de compatibilité avec les applications, il ne faut pas les utiliser.

Les objets techniques tels que les clés primaires, les clés étrangères et les index doivent être identifiés par leur code technique et une description fonctionnelle.

Les bases de données doivent porter le même nom sur tous les environnemnts

Exemples :

Clé étrangère : fk_personne (abréviation technique + nom de la table)
Clé primaire : pk_contrat (abréviation technique + nom de la table)
Index : idx_nom_unique (abréviation technique + description)
Les objets tels que les tables, vues, procédures stockées, etc. n'ont pas besoin d'être identifiés comme tels grâce à leur nom.

Dans le cas d'une table de paramétrage ayant plusieurs jointures vers une même table, on peut utiliser un nom fonctionnel.
Exemple : param_transco : fk_statut, fk_etat

# Schéma technique

Chaque table doit comporter au minimum :

Une clé primaire technique en auto-incrément
Un champ date de création avec une valeur par défaut en GETDATE()
Un champ date de modification
Exemple de script :

```SQL
PRINT 'INT01_creation_brique_controle.sql'
GO

USE master

IF EXISTS(SELECT * FROM sys.databases WHERE name = 'Brique_Controle')
BEGIN
DROP DATABASE [Brique_Controle]
END

GO

CREATE DATABASE [Brique_Controle]
GO

USE [Brique_Controle]

CREATE TABLE [dbo].[controle]
(
pk_controle INT PRIMARY KEY IDENTITY (1,1),
controle VARCHAR(20) NOT NULL,
libelle VARCHAR(200),
periodicite VARCHAR(3) NOT NULL,
bdd VARCHAR(30) NOT NULL,
requete VARCHAR(MAX) NOT NULL,
fk_param_type_alerte INT NOT NULL,
actif BIT NOT NULL DEFAULT 0,
DATE_CREATION DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
DATE_MODIFICATION DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
CONSTRAINT fk_param_moyen_alerte_controle FOREIGN KEY (fk_param_type_alerte)
REFERENCES parametrage(pk_parametrage)
)

CREATE TABLE [dbo].[DATABASEVERSION](
[SCRIPT] [varchar](50) NOT NULL,
[VERSION] [varchar](50) NOT NULL,
[DATETIME] [datetime2] NOT NULL DEFAULT CURRENT_TIMESTAMP
) ON [PRIMARY]
GO

INSERT INTO DATABASEVERSION(SCRIPT, VERSION, DATETIME) VALUES('INT01', 1, CURRENT_TIMESTAMP)
GO
```

Chaque base de données doit posséder une table "databaseversion" qui a pour but d'enregistrer tous les scripts exécutés sur la base de données.

```SQL
CREATE TABLE [dbo].[DATABASEVERSION](
[SCRIPT] [varchar](50) NOT NULL,
[VERSION] [varchar](50) NOT NULL,
[DATETIME] [datetime] NOT NULL
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[DATABASEVERSION] ADD CONSTRAINT [DF_DATABASEVERSION_DATETIME] DEFAULT (getdate()) FOR [DATETIME]
GO
```

# Choix du SGBD

Quand c'est possible, les bases de données doivent être créées sur MSSQL. Il est possible d'utiliser PGSQL sous réserve de contraintes spécifiques.