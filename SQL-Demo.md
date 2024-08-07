

# Mise en place

Creation d'une base de test pour presenter la lecture d'un plan d'exécution


``` SQL

USE Enquetes

DROP database demo

GO 

CREATE database demo
go

USE demo


CREATE TABLE [dbo].[espece]
(
	pk_espece			INT PRIMARY KEY IDENTITY (1,1),
	nom					VARCHAR(20) NOT NULL,
	DATE_CREATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	DATE_MODIFICATION	DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP
)

CREATE TABLE [dbo].[proprietaire]
(
	pk_proprietaire		INT PRIMARY KEY IDENTITY (1,1),
	nom					VARCHAR(20) NOT NULL,
	prenom				VARCHAR(20) NOT NULL,
	adresse				VARCHAR(100) NOT NULL,
	DATE_CREATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	DATE_MODIFICATION	DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP
)


CREATE TABLE [dbo].[animal]
(
	pk_animal			INT PRIMARY KEY IDENTITY (1,1),
	fk_espece			INT NOT NULL,
	fk_proprietaire		INT NOT NULL,
	date_naissance		DATETIME2 NOT NULL,
	identification		VARCHAR(100) NULL,
	poids				DECIMAL(10,2) NOT NULL,
	race				VARCHAR(100) NULL,
	DATE_CREATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	DATE_MODIFICATION	DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT fk_espece_animal FOREIGN KEY (fk_espece)
	REFERENCES espece(pk_espece),
	CONSTRAINT fk_proprietaire_animal FOREIGN KEY (fk_proprietaire)
	REFERENCES proprietaire(pk_proprietaire)
)

CREATE TABLE [dbo].[big_animal]
(
	pk_animal			INT PRIMARY KEY IDENTITY (1,1),
	fk_espece			INT NOT NULL,
	fk_proprietaire		INT NOT NULL,
	date_naissance		DATETIME2 NOT NULL,
	identification		VARCHAR(100) NULL,
	poids				DECIMAL(10,2) NOT NULL,
	race				VARCHAR(100) NULL,
	DATE_CREATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	DATE_MODIFICATION	DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT fk_espece_big_animal FOREIGN KEY (fk_espece)
	REFERENCES espece(pk_espece),
	CONSTRAINT fk_proprietaire_big_animal FOREIGN KEY (fk_proprietaire)
	REFERENCES proprietaire(pk_proprietaire)
)


CREATE TABLE veto
(
		pk_veto				INT PRIMARY KEY IDENTITY (1,1),
		nom					VARCHAR(20) NOT NULL,
		DATE_CREATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
		DATE_MODIFICATION	DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP
)


CREATE TABLE visite
(
	pk_visite 				INT PRIMARY KEY IDENTITY (1,1),
	fk_animal				INT NOT NULL,
	fk_veto					INT NOT NULL,
	date_visite				DATETIME2 NOT NULL,
	motif					VARCHAR(100) NULL,
	prix					DECIMAL(10,2),
	DATE_CREATION			DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	DATE_MODIFICATION		DATETIME2 NOT NULL DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT				fk_animal_visite FOREIGN KEY (fk_animal)
	REFERENCES				animal(pk_animal),
	CONSTRAINT				fk_veto_visite FOREIGN KEY (fk_veto)
	REFERENCES				veto(pk_veto)
)



INSERT INTO veto (nom) VALUES ('veto1')
INSERT INTO veto (nom) VALUES ('veto2')
INSERT INTO veto (nom) VALUES ('veto3')


INSERT INTO [espece] (nom) VALUES ('chat')
INSERT INTO [espece] (nom) VALUES ('chien')
INSERT INTO [espece] (nom) VALUES ('cheval')
INSERT INTO [espece] (nom) VALUES ('chevre')


INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom1','nom1','adresse1')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom2','nom2','adresse2')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom3','nom3','adresse3')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom4','nom4','adresse4')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom5','nom5','adresse5')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom6','nom6','adresse6')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom7','nom7','adresse7')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom8','nom8','adresse8')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom9','nom9','adresse9')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom10','nom10','adresse10')
INSERT INTO proprietaire (nom, prenom, adresse) VALUES ('penom11','nom11','adresse11')




DECLARE @cnt INT = 0;
WHILE @cnt < 400
BEGIN

	SET @cnt = (@cnt + 1)
	DECLARE @StartDate AS date;
	DECLARE @EndDate AS date;

	SELECT @StartDate = '01/01/2010', -- Date Format - DD/MM/YYY
		   @EndDate   = '31/07/2023';

	DECLARE @aniv DATETIME2 = (SELECT DATEADD(DAY, RAND(CHECKSUM(NEWID()))*(1+DATEDIFF(DAY, @StartDate, @EndDate)),@StartDate))
	DECLARE @fk_espece INT = (SELECT ABS(CHECKSUM(NEWID()) % 4) + 1)
	DECLARE @fk_proprietaire INT = (SELECT ABS(CHECKSUM(NEWID()) % 11) + 1)
	DECLARE @poids INT = (SELECT ABS(CHECKSUM(NEWID()) % 20) + 1)
	DECLARE @Identification VARCHAR(100) =(SELECT NEWID())


	INSERT INTO animal (fk_espece, fk_proprietaire, date_naissance, identification, poids, race)
	VALUES (@fk_espece,  @fk_proprietaire, @aniv, @Identification, @poids, NULL)	

END

GO

DECLARE @cnt INT = 0;
WHILE @cnt < 800000
BEGIN

	SET @cnt = (@cnt + 1)
	DECLARE @StartDate AS date;
	DECLARE @EndDate AS date;

	SELECT @StartDate = '01/01/2010', -- Date Format - DD/MM/YYY
		   @EndDate   = '31/07/2023';

	DECLARE @aniv DATETIME2 = (SELECT DATEADD(DAY, RAND(CHECKSUM(NEWID()))*(1+DATEDIFF(DAY, @StartDate, @EndDate)),@StartDate))
	DECLARE @fk_espece INT = (SELECT ABS(CHECKSUM(NEWID()) % 4) + 1)
	DECLARE @fk_proprietaire INT = (SELECT ABS(CHECKSUM(NEWID()) % 11) + 1)
	DECLARE @poids INT = (SELECT ABS(CHECKSUM(NEWID()) % 20) + 1)
	DECLARE @Identification VARCHAR(100) =(SELECT NEWID())


	INSERT INTO big_animal (fk_espece, fk_proprietaire, date_naissance, identification, poids, race)
	VALUES (@fk_espece,  @fk_proprietaire, @aniv, @Identification, @poids, NULL)	

END


```


# Les index

Recherche d'un animal par son numéro d'identification




```SQL
SELECT	 *	FROM animal
WHERE		identification = '97F7E885-3C28-4499-8DAB-76CE9EBE8D5E' 
```

Le plan d'execution indique 2 étapes, l'analyse de l'index cluster de la table (la clef primaire) puis l'affichage des données

<img width="415" alt="Capture d’écran 2023-08-02 à 15 28 16" src="https://github.com/altima-assurances/wiki/assets/27963299/97d1c3bc-e2b6-4f57-a61b-c51348e90225">


Le détail nous montre que le moteur à parcouru les 400 lignes de la table animal avant de retourner la ligne que nous cherchions

<img width="380" alt="Capture d’écran 2023-08-02 à 15 28 30" src="https://github.com/altima-assurances/wiki/assets/27963299/24449880-91fd-4aa3-bee4-ef873cd58848">


Si il n'est possible de n'avoir qu'un seul index cluster par table il est toutefois possible d'ajouter des index non cluster.

Ces index se comportent comme un sommaire en indiquant au moteur de base de données à quel endroit chercher la ligne demandée.


Ajoutons l'index suivant : 

```SQL
CREATE NONCLUSTERED INDEX [idx_identification_animal]
ON [dbo].[animal] ([identification])
```


Et relançons notre requête

```SQL
SELECT	 *	FROM animal
WHERE		identification = '97F7E885-3C28-4499-8DAB-76CE9EBE8D5E' 
```

Nous avons une étape suplémentaire lors du traitement de la requête, la recherche de l'index non cluster que nous venons de creer.

<img width="652" alt="Capture d’écran 2023-08-02 à 15 35 07" src="https://github.com/altima-assurances/wiki/assets/27963299/e634f3ea-ff0d-4592-b3f4-5dc55658be85">

Si l'on regarde le détail, le moteur n'a parcouru qu'une seule ligne pour trouver le résultat recherché

<img width="353" alt="Capture d’écran 2023-08-02 à 15 36 43" src="https://github.com/altima-assurances/wiki/assets/27963299/432e0275-134b-40fb-b521-8b67c991d416">


Il existe malgré tout, des limitations et des contraintes avec les index.

Si vous insérez des gros volumes de données sur des tables indexées, pour chaque ligne insérée, le moteur va recalculer son "sommaire", ce qui impacte directement le temps de traitement des insertions (ou modification) de données


Concernant les limitations, si vous utilisez l'instruction LIKE en début de chaine pour rechercher des données, alors le moteur ne pourras pas utiliser l'indexation et parcourra la totalité de la table.


```SQL
SELECT	 *	FROM animal
WHERE		identification LIKE '%7F7E885-3C28-4499-8DAB-76CE9EBE8D5%'
```

<img width="383" alt="Capture d’écran 2023-08-02 à 15 43 20" src="https://github.com/altima-assurances/wiki/assets/27963299/0e8b38ea-6ba4-419b-baae-225b4543f43d">



Si l'on place le joker en fin de chaine en revanche, le moteur utilise son index sans difficulté


```SQL
SELECT	 *	FROM animal
WHERE		identification LIKE '97F7E885-3C28-4499-8DAB-76CE9EBE8D5%' 
```


<img width="354" alt="Capture d’écran 2023-08-02 à 15 44 19" src="https://github.com/altima-assurances/wiki/assets/27963299/d9988193-aa6d-48d4-ba66-d26e7e0c63e8">


Et si on élargie la recherche, le moteur est capable de s'adapter à la demande

```
SELECT	 *	FROM animal
WHERE		identification LIKE '97%' 
```


<img width="354" alt="Capture d’écran 2023-08-02 à 15 45 26" src="https://github.com/altima-assurances/wiki/assets/27963299/c6bc6119-3acb-447b-a694-33dc50e97b5f">



Il faut voir les index comme un sommaire classé par ordre alphabétique, si vous cherchez tous les mots terminant par 'able' alors ca n'a pas d'utilité.
Et si vous devez insérez de nouveau mot, vous devez les placer un par un au bon endroit.
En revanche, vos recherches par ordre alphabétique seront facilitée.


Un plan d'execution effectuant des 'full scans' (lecture de toute une table) peut être un bon indice d'index manquant sur une table.



# Les jointures


On se méfie souvent des LEFT ou RIGHT JOIN, pas toujours à raison.
Dans un modèle de base de données propre avec des clefs étrangères, le plan d'execution peut être le même sur avec un LEFT ou un INNER JOIN.
Si votre requête est lente, pensez à regarder le plan d'execution et tester de changer la jointure pour évaluer son impact.


```SQL
SELECT * 
FROM	big_animal a 
INNER JOIN	proprietaire P  ON a.fk_proprietaire = P.pk_proprietaire
WHERE a.IDENTIFICATION='BBB017D9-7D13-4912-BA9F-64B750870A99'
```

<img width="1188" alt="Capture d’écran 2023-08-03 à 11 40 51" src="https://github.com/altima-assurances/wiki/assets/27963299/811c5119-927d-4d17-8797-16354864a1fd">


```SQL
SELECT * 
FROM	big_animal a 
LEFT JOIN	proprietaire P  ON a.fk_proprietaire = P.pk_proprietaire
WHERE a.IDENTIFICATION='BBB017D9-7D13-4912-BA9F-64B750870A99'
```


<img width="1193" alt="Capture d’écran 2023-08-03 à 11 41 15" src="https://github.com/altima-assurances/wiki/assets/27963299/287e7ca0-e421-4b6e-bc4d-1902af2901b9">



# Les ORDER BY


Le tri de données à un impact non négligeable sur le temps d'execution des requêtes.

```SQL
SELECT * 
FROM	animal a 
INNER JOIN	proprietaire P  ON a.fk_proprietaire = P.pk_proprietaire
```

<img width="864" alt="Capture d’écran 2023-08-03 à 14 27 33" src="https://github.com/altima-assurances/wiki/assets/27963299/d700d808-5a13-4250-a998-0e6f581a69a7">



Dans l'exemple ci-dessous l'opération ORDER BY prend 35% du temps d'execution de la requête.

```SQL
SELECT * 
FROM	animal a 
INNER JOIN	proprietaire P  ON a.fk_proprietaire = P.pk_proprietaire
ORDER BY a.date_naissance
```


<img width="829" alt="Capture d’écran 2023-08-03 à 14 28 14" src="https://github.com/altima-assurances/wiki/assets/27963299/3f633d63-3c6f-418b-a510-43f317f0ac04">




# Les statistiques


Vous pouvez utiliser la commande pour activer ou désactiver les statistiques d'execution de requête

```SQL
SET STATISTICS TIME  ON|OFF
```

Dans cet exemple on va sélectionner les chiens grace a un WITH puis faire une jointure avec la table propriétaire


```SQL
With Chiens (identification, pk_animal, fk_proprietaire) AS
(
	SELECT	a.identification, a.pk_animal, a.fk_proprietaire 
	FROM big_animal a
	INNER JOIN espece e ON e.pk_espece = a.fk_espece
	WHERE	e.nom = 'chien'
)
SELECT c.identification, c.pk_animal, c.fk_proprietaire
FROM Chiens c
INNER JOIN proprietaire P ON c.fk_proprietaire = p.pk_proprietaire
```

Statistiques : 

<img width="415" alt="Capture d’écran 2023-08-04 à 09 18 49" src="https://github.com/altima-assurances/wiki/assets/27963299/dffe7d81-220d-4dae-bfcd-481fc0a63ea6">


Plan d'exécution : 


<img width="1149" alt="Capture d’écran 2023-08-04 à 09 20 59" src="https://github.com/altima-assurances/wiki/assets/27963299/d8e55801-d02d-4fac-b55d-df0d3ca6ff2f">



Même exercice avec une requête plus classique 

```SQL
SELECT	a.identification, a.pk_animal, a.fk_proprietaire 
	FROM big_animal a
	INNER JOIN espece e ON e.pk_espece = a.fk_espece
	INNER JOIN proprietaire P ON a.fk_proprietaire = p.pk_proprietaire
	WHERE	e.nom = 'chien'
```

Statistiques : 

<img width="381" alt="Capture d’écran 2023-08-04 à 09 19 46" src="https://github.com/altima-assurances/wiki/assets/27963299/c95087a1-fa50-40fd-a805-ab409780cae6">


Plan d'exécution : 

<img width="989" alt="Capture d’écran 2023-08-04 à 09 21 23" src="https://github.com/altima-assurances/wiki/assets/27963299/9f5b67be-c90f-4795-87aa-1ad8d7aca033">



Et enfin avec une sous-requête : 

```SQL
SELECT c.identification, c.pk_animal, c.fk_proprietaire FROM
(
		SELECT	a.identification, a.pk_animal, a.fk_proprietaire 
		FROM big_animal a
		INNER JOIN espece e ON e.pk_espece = a.fk_espece
		WHERE	e.nom = 'chien'
) c
INNER JOIN proprietaire P ON c.fk_proprietaire = p.pk_proprietaire
```

Statistiques : 

<img width="403" alt="Capture d’écran 2023-08-04 à 09 20 16" src="https://github.com/altima-assurances/wiki/assets/27963299/0950c466-cfe1-4f64-8578-9e3463960b78">


Plan d'exécution : 

<img width="881" alt="Capture d’écran 2023-08-04 à 09 21 46" src="https://github.com/altima-assurances/wiki/assets/27963299/1647c327-96f1-424d-af8f-e09da074b6be">


Nous avons une possibilité très simple pour chambouler le plan d'execution.
Ajoutons un select *

```SQL
SELECT	* 
	FROM big_animal a
	INNER JOIN espece e ON e.pk_espece = a.fk_espece
	INNER JOIN proprietaire P ON a.fk_proprietaire = p.pk_proprietaire
	WHERE	e.nom = 'chien'
```


<img width="1209" alt="Capture d’écran 2023-08-04 à 09 24 11" src="https://github.com/altima-assurances/wiki/assets/27963299/26590c1e-4bd6-476f-8c82-2831f146f947">


<img width="428" alt="Capture d’écran 2023-08-04 à 09 24 47" src="https://github.com/altima-assurances/wiki/assets/27963299/1be62152-10a8-48cd-9ab8-b0bfca401b5e">


Le plan d'exécution est plus complexe, les temps d'analyse et de traitement quant à eux sont sensiblement plus long.



# Optimisation



L'exemple suivant est une requête qui s'execute en 12 secondes

```SQL
DECLARE @periode int;
DECLARE @date_controle DATETIME2;
DECLARE @count int = 0;
DECLARE @count2 int = 0;
DECLARE @triChrono int = 0;
DECLARE @codePartenaire varchar(100) = 'citya'; -- 65k lignes
--DECLARE @codePartenaire varchar(100) = vyv; -- 130 lignes
 
 
-- sélection de la période en fonction du partenaire passé en paramètre
SELECT @periode = (SELECT TOP(1)
        periode_parametree
    from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
    where code_partenaire = @codePartenaire
    ORDER BY code_produit ASC)
 
if @periode IS NULL OR @periode = ''
    SET @periode = 0;
 
--sélection de la date de contrôle en fonction du partenaire passé en paramètre
SELECT @date_controle = (SELECT TOP(1)
        date_debut_controle
    from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
    where code_partenaire = @codePartenaire
    ORDER BY code_produit ASC)
 
if @date_controle IS NULL OR @date_controle = ''
    SET @date_controle = '1970-01-01 00:00:01';
 
--détermination s'il faut réaliser un tri chronologique ou non
SELECT @triChrono = (SELECT TOP(1)
        TriContratChronologique
    from [Contrats_Partenaires].[dbo].[ParamPartenaire]
    where Partenaire = @codePartenaire);
 
--sous_contrat pour pouvoir réaliser un tri par numéro d'avenant ou par odre chronologique
with
    sous_contrat
    as
    (
        SELECT
            [numcnt]
      , [numavt]
      , [nummaj]
      , [vclientNum]
      , partenaire
    , row_number() OVER( partition BY numcnt, partenaire ORDER BY numcnt, cast(numavt AS int) DESC, cast(nummaj AS int) DESC , datemodification DESC) AS rangOrdinaire
    , row_number() OVER( partition BY numcnt, partenaire ORDER BY datemodification DESC)                                                              AS rangChronologique
        FROM [Contrats_Partenaires].[dbo].[T_Contrat]
        where partenaire = @codePartenaire
    ),
 
    -- sous_param_alerte_partenaire pour pouvoir réaliser le tri par code produit
    sous_param_alerte_partenaire
    as
    (
        select
            [code_partenaire]
      , [code_produit]
      , [type_alerte]
      , [delai_alerte_1]
      , [delai_alerte_2]
      , [DATE_CREATION]
      , [DATE_MODIFICATION]
      , [periode_parametree]
      , [date_debut_controle]
      , [tolerance_cas_ecart],
            row_number() OVER( partition BY code_partenaire ORDER BY code_partenaire DESC, code_produit ASC) AS rangCodeProduit
        from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
    )
 
--contrôle sur les contrats, tri par ordre ordinaire
    select
        code_partenaire, numcnt, null as clientnum
    from sous_param_alerte_partenaire pap
        inner join sous_contrat c on pap.code_partenaire = c.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and c.rangOrdinaire = 1
        and @triChrono = 0
        -- vérification avec la table souscripteur s'il n'y a pas de correspondance
        and NOT EXISTS (SELECT s.clientNum
        FROM [Contrats_Partenaires].[dbo].[T_Souscripteur] s
        where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire)
 
UNION ALL
 
    --contrôle sur les contrats, tri par ordre chronologique
    select
        code_partenaire, numcnt, null
    from sous_param_alerte_partenaire pap
        inner join sous_contrat c on pap.code_partenaire = c.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and c.rangChronologique = 1
        and @triChrono = 1
        -- vérification avec la table souscripteur s'il n'y a pas de correspondance
        and NOT EXISTS (SELECT s.clientNum
        FROM [Contrats_Partenaires].[dbo].[T_Souscripteur] s
        where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire)
 
UNION ALL
 
    --contrôle sur les souscripteurs, tri par ordre ordinaire
    select code_partenaire, null, clientnum
    from sous_param_alerte_partenaire pap
        inner join [Contrats_Partenaires].[dbo].[T_Souscripteur] s on pap.code_partenaire = s.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and @triChrono = 0
        -- vérification avec la table contrat s'il n'y a pas de correspondance (tri ordinaire)
        and NOT EXISTS (SELECT c.vclientNum
        FROM sous_contrat c
        where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire and c.rangOrdinaire= 1)
 
UNION ALL
 
    --contrôle sur les souscripteurs, tri par ordre chronologique
    select
        code_partenaire, null, clientnum
    from sous_param_alerte_partenaire pap
        inner join [Contrats_Partenaires].[dbo].[T_Souscripteur] s on pap.code_partenaire = s.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and @triChrono = 1
        -- vérification avec la table contrat s'il n'y a pas de correspondance (tri chrono)
        and NOT EXISTS (SELECT c.vclientNum
        FROM sous_contrat c
        where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire and c.rangChronologique= 1)
 
order by c.numcnt, clientnum

```

<img width="415" alt="Capture d’écran 2023-08-07 à 10 43 46" src="https://github.com/altima-assurances/wiki/assets/27963299/b6fbe03e-c4ff-4aaa-8932-78043dd21f9b">


On peut réduire l'impact dew row_number en utilisant des sous-requêtes.
De cette façon le row_number est appliqué sur moins de ligne ce qui réduit son temps de traitement


```SQL
DECLARE @periode int;
DECLARE @date_controle DATETIME2;
DECLARE @count int = 0;
DECLARE @count2 int = 0;
DECLARE @triChrono int = 0;
DECLARE @codePartenaire varchar(100) = 'citya'; -- 65k lignes
--DECLARE @codePartenaire varchar(100) = vyv; -- 130 lignes
 
 
-- sélection de la période en fonction du partenaire passé en paramètre
SELECT @periode = (SELECT TOP(1)
        periode_parametree
    from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
    where code_partenaire = @codePartenaire
    ORDER BY code_produit ASC)
 
if @periode IS NULL OR @periode = ''
    SET @periode = 0;
 
--sélection de la date de contrôle en fonction du partenaire passé en paramètre
SELECT @date_controle = (SELECT TOP(1)
        date_debut_controle
    from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
    where code_partenaire = @codePartenaire
    ORDER BY code_produit ASC)
 
if @date_controle IS NULL OR @date_controle = ''
    SET @date_controle = '1970-01-01 00:00:01';
 
--détermination s'il faut réaliser un tri chronologique ou non
SELECT @triChrono = (SELECT TOP(1)
        TriContratChronologique
    from [Contrats_Partenaires].[dbo].[ParamPartenaire]
    where Partenaire = @codePartenaire);
 
--sous_contrat pour pouvoir réaliser un tri par numéro d'avenant ou par odre chronologique
with
    sous_contrat
    as
    (
                               SELECT [numcnt]
                                                 , [numavt]
                                                 , [nummaj]
                                                 , [vclientNum]
                                                 , partenaire
                                                 ,row_number() OVER( partition BY numcnt, partenaire ORDER BY numcnt, cast(numavt AS int) DESC, cast(nummaj AS int) DESC , datemodification DESC) AS rangOrdinaire
                                               ,row_number() OVER( partition BY numcnt, partenaire ORDER BY datemodification DESC) AS rangChronologique
                                 FROM 
                                 (
                                               SELECT  [numcnt]
                                                                 , [numavt]
                                                                 , [nummaj]
                                                                 , [vclientNum]
                                                                 , partenaire
                                                                 , datemodification
                                               FROM [Contrats_Partenaires].[dbo].[T_Contrat]
                                               where partenaire = @codePartenaire
                               ) C
  
    ),
 
    -- sous_param_alerte_partenaire pour pouvoir réaliser le tri par code produit
    sous_param_alerte_partenaire
    as
    (
                              
 
                               SELECT  [code_partenaire]
                                                 , [code_produit]
                                                 , [type_alerte]
                                                 , [delai_alerte_1]
                                                 , [delai_alerte_2]
                                                 , [DATE_CREATION]
                                                 , [DATE_MODIFICATION]
                                                 , [periode_parametree]
                                                 , [date_debut_controle]
                                                 , [tolerance_cas_ecart] 
                                                 ,  row_number() OVER( partition BY code_partenaire ORDER BY code_partenaire DESC, code_produit ASC) AS rangCodeProduit
                               FROM 
                               (
                                               select
                                                               [code_partenaire]
                                                 , [code_produit]
                                                 , [type_alerte]
                                                 , [delai_alerte_1]
                                                 , [delai_alerte_2]
                                                 , [DATE_CREATION]
                                                 , [DATE_MODIFICATION]
                                                 , [periode_parametree]
                                                 , [date_debut_controle]
                                                 , [tolerance_cas_ecart] 
                                               from [Contrats_Partenaires].[dbo].[T_param_alerte_partenaire]
                                               where [code_partenaire] = @codePartenaire
                               ) C
    )
 
--contrôle sur les contrats, tri par ordre ordinaire
    select
                                               code_partenaire, 
                                               numcnt, 
                                               null as clientnum
    from sous_param_alerte_partenaire pap
        inner join sous_contrat c on pap.code_partenaire = c.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and c.rangOrdinaire = 1
        and @triChrono = 0
        -- vérification avec la table souscripteur s'il n'y a pas de correspondance
        and NOT EXISTS (
                                               SELECT s.clientNum
                                               FROM [Contrats_Partenaires].[dbo].[T_Souscripteur] s
                                               where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire
                               )
 
UNION ALL
 
    --contrôle sur les contrats, tri par ordre chronologique
    select
        code_partenaire, 
                               numcnt, 
                               null
    from sous_param_alerte_partenaire pap
        inner join sous_contrat c on pap.code_partenaire = c.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and c.rangChronologique = 1
        and @triChrono = 1
        -- vérification avec la table souscripteur s'il n'y a pas de correspondance
        and NOT EXISTS (
                                               SELECT s.clientNum
                                               FROM [Contrats_Partenaires].[dbo].[T_Souscripteur] s
                                               where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire
                               )
 
UNION ALL
 
    --contrôle sur les souscripteurs, tri par ordre ordinaire
    select code_partenaire, null, clientnum
    from sous_param_alerte_partenaire pap
        inner join [Contrats_Partenaires].[dbo].[T_Souscripteur] s on pap.code_partenaire = s.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and @triChrono = 0
        -- vérification avec la table contrat s'il n'y a pas de correspondance (tri ordinaire)
        and NOT EXISTS (
                                               SELECT c.vclientNum
                                               FROM sous_contrat c
                                               where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire and c.rangOrdinaire= 1
                                               )
 
UNION ALL
 
    --contrôle sur les souscripteurs, tri par ordre chronologique
    select
        code_partenaire, null, clientnum
    from sous_param_alerte_partenaire pap
        inner join [Contrats_Partenaires].[dbo].[T_Souscripteur] s on pap.code_partenaire = s.partenaire
    -- contrôle unique si la dernière date de modification est inférieur à la date du jour moins la période déterminée
    where pap.DATE_MODIFICATION < DATEADD(hour,-@periode,GETDATE())
        --contrôle si la derniere date de modification est supérieure ou égale à la date du dernier contrôle
        and pap.DATE_MODIFICATION >= @date_controle
        and pap.code_partenaire = @codePartenaire
        and pap.rangCodeProduit = 1
        and @triChrono = 1
        -- vérification avec la table contrat s'il n'y a pas de correspondance (tri chrono)
        and NOT EXISTS (SELECT c.vclientNum
        FROM sous_contrat c
        where s.clientnum = c.vclientNum and s.partenaire = @codePartenaire and c.rangChronologique= 1)
 
order by c.numcnt, clientnum

```

<img width="387" alt="Capture d’écran 2023-08-07 à 10 44 46" src="https://github.com/altima-assurances/wiki/assets/27963299/e5cd7c60-a350-4206-91f4-8c8063a311d7">


La requête tourne maintenant en 8 sec, soit 30% de reduction du temps d'execution





# Optimisation - Méthode de contournement


Dans le cas d'une requête avec un left outer join sans contrainte de clef étrangère, nous avons un temps de traitement un peu long sur l'environnement rctpart.
Le problème n'est pas reproduit en dev ou la volumétrie est moindre.



```
SELECT c.*
        FROM T_Contrat c
LEFT join [T_Souscripteur] s on c.vclientNum = s.clientnum
        where s.clientnum IS NULL and c.partenaire = 'vyv'
```

<img width="433" alt="Capture d’écran 2023-08-08 à 10 55 27" src="https://github.com/altima-assurances/wiki/assets/27963299/e35a6485-9e27-4a3d-a339-1c67be28f665">


La colonne vclientNum de la table T_contrat est une colonne calculée, issue d'une valeur json du champs [Json]


<img width="847" alt="Capture d’écran 2023-08-08 à 10 56 21" src="https://github.com/altima-assurances/wiki/assets/27963299/c714ff71-3fe1-483c-b7ce-a16cfa9b5ca9">


Nous n'avons pas la possibilité de spécifier le type pour des colonnes calculées et malgré un index on ne gagne pas en performance.


On va contourner le problème en créant une vue indexée et spécifiant le type de la colonne calculée.


```SQL
--Set the options to support indexed views.
SET NUMERIC_ROUNDABORT OFF;
SET ANSI_PADDING, ANSI_WARNINGS, CONCAT_NULL_YIELDS_NULL, ARITHABORT,
   QUOTED_IDENTIFIER, ANSI_NULLS ON;

--Create view with SCHEMABINDING.
IF OBJECT_ID ('V_Contrat', 'view') IS NOT NULL
   DROP VIEW V_Contrat ;
GO
CREATE VIEW V_Contrat
   WITH SCHEMABINDING
   AS
     	SELECT		CAST(id AS INT) id,	
					CAST(dateCreation AS datetime2) dateCreation,	
					CAST(dateModification AS datetime2) dateModification,
					CAST(numcnt AS VARCHAR(20)) numcnt,	
					CAST(numavt AS INT) numavt,	
					CAST(nummaj AS INT) nummaj,	
					json,	
					CAST(partenaire AS VARCHAR(20)) partenaire,	
					CAST(pays AS VARCHAR(20)) pays,	
					CAST(devise AS VARCHAR(20)) devise,	
					CAST(endpoint AS VARCHAR(200)) endpoint,	
					CAST(vclientNum AS VARCHAR(20)) vclientNum
		FROM dbo.T_Contrat 
GO

--Create an index on the view.
CREATE UNIQUE CLUSTERED INDEX IDX_V1
   ON V_Contrat (id);

CREATE INDEX IDX_V2
   ON V_Contrat (vclientNum);

CREATE NONCLUSTERED INDEX [IDX_V3]
ON [dbo].[V_Contrat] ([partenaire])
INCLUDE ([dateCreation],[dateModification],[numcnt],[numavt],[nummaj],[json],[pays],[devise],[endpoint],[vclientNum])
```


Si on ré-éxecute la même requête en utilisant la vue en lieu et place de la table le résultat est sensiblement plus rapide 


```SQL
SELECT c.*
        FROM V_Contrat c
LEFT join [T_Souscripteur] s on c.vclientNum = s.clientnum
        where s.clientnum IS NULL and c.partenaire = 'vyv'
```


<img width="431" alt="Capture d’écran 2023-08-08 à 11 12 35" src="https://github.com/altima-assurances/wiki/assets/27963299/1102574f-eafc-4971-9f78-271678de6173">




# Optimiser une colonne JSON


Il est possible d'utiliser le format JSON au sein d'une colonne SQL serveur.  
Toutefois si on peut obtenir des performances correctes il faut utiliser quelques astuces.  
  
  
Pour les exemples suivants, j'ai utilisé une table UserDetailTest qui contient plus de 500 000 lignes avec 2 colonnes : un UserId et un nvarchar(max) pour contenir une petite chaîne de détails JSON comme suit :  

```SELECT *, LEN(DetailsJSON) AS [Len(DetailsJSON)] FROM UserDetailTest```


![image](https://github.com/altima-assurances/wiki/assets/27963299/ec423dbf-2a73-4e8d-b789-85306250c6f1)


Pour les exemples suivants j'active les statistiques : 

```
CHECKPOINT
DBCC DROPCLEANBUFFERS
SET STATISTICS TIME ON
```


Pour sélectionner des valeurs JSON dans le SQL on utilise la fonction JSON_VALUE.  
Cette fonction reçoit 2 arguments, le premier est une expression pour la valeur JSON et le second un chemin pour la valeur que nous voulons sélectionner.

```SELECT JSON_VALUE('{"PostalCode":"376–3765","PhoneNumber":"351003765718"}', '$.PhoneNumber')```

![image](https://github.com/altima-assurances/wiki/assets/27963299/cc68287c-ea14-4534-8a88-3257843d9bf7)



## Filtrer du json


Il y'a plusieurs façons de filtrer les données en JSON, commençons par la pire

![image](https://github.com/altima-assurances/wiki/assets/27963299/57bb36d4-99dd-4c99-8892-c8c339a5723a)

En faisant un like sur le contenu brut du chan json, nous obtenons notre résultat en 17 sec.
Dans cette configuration le moteur SQL fait un scan total de la table.


Si on utilise la fonction JSON_VALUE

![image](https://github.com/altima-assurances/wiki/assets/27963299/cd8fb834-a5fd-48f1-a920-81e54da19774)

On réduit le temps d'execution à 3 secondes, c'est nettement mais ca reste long pour l'experience utilisateur.


il est possible d'indexer un champs JSON grace à la creation de computed colonne ou colonne calculées.  

```
ALTER TABLE UserDetailTest 
 ADD vPhoneNumber AS
 CAST(JSON_VALUE(DetailsJSON, ‘$.PhoneNumber’) AS NVARCHAR(255));
```

La conversion tronque la sortie de JSON_VALUE pour s'assurer qu'elle ne dépasse pas la longueur maximale pour la clé de l'index (1700 caractères). 
Si nous utilisons cette colonne pour filtrer notre select, le résultat plus ou moins équivalent au précédent : 

![image](https://github.com/altima-assurances/wiki/assets/27963299/6dbd8912-7699-470f-a86c-f038f6d96806)


Mais nous pouvons maintenant placer un index sur la colonne.  

```CREATE INDEX idx_vPhoneNumber ON [UserDetailTest] (vPhoneNumber);```


Le temps d'execution est maintenant de 13 millisecondes



