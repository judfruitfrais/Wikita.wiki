

## Introduction

Dans notre infrastructure, nous avons des serveurs MSSQL dans le SI et dans le SI comptable.
Certaines bases de données issues du SI sont recopiées chaque nuit dans les SI comptable et suffixées _copie_prod

Afin de maintenir une cohérence entre les scripts SQL exécutés sur différents environnements et pour éviter les impacts dus aux noms différents des bases de données, nous utilisons des synonymes. 

Cette documentation vise à expliquer pourquoi nous utilisons des synonymes et comment ce processus fonctionne, tant d'un point de vue fonctionnel que technique.

## Pourquoi utiliser des synonymes ?

### Avantages Fonctionnels

1. **Abstraction des Noms de Bases de Données :**
   Les synonymes permettent de masquer les noms réels des bases de données. Ainsi, les scripts SQL peuvent référencer les mêmes objets, quel que soit l'environnement (production ou comptable).

2. **Facilité de Maintenance :**
   En utilisant des synonymes, les modifications de noms de bases de données ou de schémas n'affectent pas les scripts SQL existants. Il suffit de mettre à jour les synonymes pour refléter les nouvelles structures.

3. **Cohérence Entre Environnements :**
   Les synonymes permettent de s'assurer que les scripts SQL sont identiques sur tous les environnements, facilitant ainsi les tests et le déploiement.

### Avantages Techniques

1. **Performance :**
   Les synonymes ne génèrent pas de surcharge significative et sont résolus rapidement par le moteur SQL.

2. **Flexibilité :**
   Ils permettent de rediriger les requêtes vers différentes bases de données ou schémas sans changer les scripts SQL sous-jacents.

## Comment cela fonctionne

### Processus Automatisé de Mise à Jour des Synonymes

Nous avons un plan de maintenance qui s'exécute chaque jour pour mettre à jour les synonymes sur le serveur comptable. Voici comment ce processus est configuré :

1. **Identification du Serveur :**
   La première étape consiste à vérifier si le serveur actuel est le serveur comptable (`RCTSQLCOMPTA` ou `PRODSQLCOMPTA`).

2. **Suppression des Synonymes Existants :**
   Pour chaque base de données cible (`pinsureCTR` et `pinsureSIN`), nous supprimons les synonymes existants dans les schémas `dbo` et `altima`.

3. **Création de Nouveaux Synonymes :**
   Après avoir supprimé les synonymes existants, nous exécutons une procédure stockée (`CreateSynonymsForTargetDatabase`) pour créer de nouveaux synonymes pointant vers les bases de données copiées de production (`pinsureCTR_copie_prod` et `pinsureSIN_copie_prod`).

```sql
CREATE PROCEDURE CreateSynonymsForTargetDatabase (
    @databaseName sysname
)
AS BEGIN
DECLARE @TSQL nvarchar(max) = N''
DECLARE @rn char(2),
    @SchemaName sysname;

    SET @rn = char(13) + char(10)   

    CREATE TABLE #DBSynonym(        
        [Schema] sysname NOT NULL,
        [Table] sysname NOT NULL
    )

    SET @TSQL = N'
        INSERT INTO #DBSynonym ([Schema], [Table])
        SELECT Schemas.name, Tables.name
        FROM [' + @databaseName + '].sys.tables 
        INNER JOIN [' + @databaseName + '].sys.schemas on tables.schema_id = schemas.schema_id      
    '

    EXEC (@TSQL)
    SET @TSQL = N''

    DECLARE MissingSchemasCursor CURSOR
    READ_ONLY
    FOR 
        SELECT newSchemas.[Schema]
        FROM #DBSynonym newSchemas
        LEFT JOIN sys.schemas on newSchemas.[Schema] = schemas.name
        WHERE schemas.schema_id is null
        GROUP BY newSchemas.[Schema]

    OPEN MissingSchemasCursor
    FETCH NEXT FROM MissingSchemasCursor INTO @SchemaName
    WHILE (@@fetch_status <> -1)
    BEGIN
        IF (@@fetch_status <> -2)
        BEGIN
            SET @TSQL = N'CREATE SCHEMA ' + QUOTENAME(@SchemaName) + N';'

            EXEC sp_executesql @TSQL
        END
        FETCH NEXT FROM MissingSchemasCursor INTO @SchemaName
    END
    CLOSE MissingSchemasCursor
    DEALLOCATE MissingSchemasCursor

    /*
    SELECT @TSQL = @TSQL +
        N'
        GO
        CREATE SCHEMA ' + QUOTENAME([Schema]) + N';'
    FROM #DBSynonym newSchemas
    LEFT JOIN sys.schemas on newSchemas.[Schema] = schemas.name
    WHERE schemas.schema_id is null
    GROUP BY newSchemas.[Schema]

    PRINT 'CREATE SCHEMAS : ' + ISNULL(@TSQL,'')
    EXEC sp_executesql @TSQL
    */
    SET @TSQL = N''

    SELECT @TSQL = @TSQL +
        N'
        CREATE SYNONYM ' + QUOTENAME([Schema]) + N'.' + QUOTENAME([Table]) + N'
        FOR ' + QUOTENAME(@databaseName) + N'.' + QUOTENAME([Schema]) + N'.' + QUOTENAME([Table]) + N';'
    FROM #DBSynonym


    EXEC sp_executesql @TSQL
    SET @TSQL = N''

END
GO
```

### Script SQL du Plan de Maintenance

Voici le script SQL utilisé dans le plan de maintenance pour mettre à jour les synonymes :

```sql
IF @@servername = 'RCTSQLCOMPTA'
BEGIN
	-- Mise à jour des synonymes pour pinsureCTR
	USE pinsureCTR
	DECLARE @SQL NVARCHAR(MAX) = N''
	SELECT @SQL += N'DROP SYNONYM IF EXISTS ' + QUOTENAME(SCHEMA_NAME([schema_id])) + N'.' + QUOTENAME(name) + N';' + CHAR(13) + CHAR(10)
	FROM sys.synonyms
	WHERE SCHEMA_NAME([schema_id]) = N'dbo' OR SCHEMA_NAME([schema_id]) = N'altima'
	EXEC sys.sp_executesql @SQL
	EXEC pinsureCTR.dbo.CreateSynonymsForTargetDatabase 'pinsureCTR_copie_prod'

	-- Mise à jour des synonymes pour pinsureSIN
	USE pinsureSIN
	DECLARE @SQL1 NVARCHAR(MAX) = N''
	SELECT @SQL1 += N'DROP SYNONYM IF EXISTS ' + QUOTENAME(SCHEMA_NAME([schema_id])) + N'.' + QUOTENAME(name) + N';' + CHAR(13) + CHAR(10)
	FROM sys.synonyms
	WHERE SCHEMA_NAME([schema_id]) = N'dbo' OR SCHEMA_NAME([schema_id]) = N'altima'
	EXEC sys.sp_executesql @SQL1
	EXEC pinsureSIN.dbo.CreateSynonymsForTargetDatabase 'pinsureSIN_copie_prod'
END
```

L'execution quotidienne de ce plan de maintenance permet de garantir que les synonymes sont à jour même en cas de modification d'une base source.

### Détails Techniques
Vérification du Serveur :
La condition IF @@servername = 'RCTSQLCOMPTA' garantit que le script ne s'exécute que sur le serveur comptable.

### Suppression des Synonymes :
Les requêtes DROP SYNONYM IF EXISTS suppriment tous les synonymes existants dans les schémas spécifiés (dbo et altima).

### Création des Synonymes :
La procédure stockée CreateSynonymsForTargetDatabase crée de nouveaux synonymes pointant vers les bases de données copiées de production. Cette procédure doit être définie au préalable et doit contenir la logique nécessaire pour créer les synonymes appropriés.


### Exemples Visuels
Voici des captures d'écran montrant l'organisation des bases de données et des synonymes dans SQL Server Management Studio (SSMS).


<img width="197" alt="Capture d’écran 2024-07-02 à 10 16 38" src="https://github.com/altima-assurances/wiki/assets/27963299/486c8418-4676-4d79-b1c8-ccecd4a30a28">


Cette capture d'écran montre l'arborescence des bases de données. On peut y voir deux bases de données spécifiques :

pinsureSIN : La base de données qui va porter les synonymes pointant vers pinsureSIN_copie_prod.

pinsureSIN_copie_prod : La copie de la base de production.

<img width="261" alt="Capture d’écran 2024-07-02 à 10 17 09" src="https://github.com/altima-assurances/wiki/assets/27963299/31a94c6e-8a63-422b-91ce-14d59f457129">

Cette capture d'écran montre l'organisation des objets dans la base de données pinsureSIN. 

Nous pouvons voir différentes que la base de données pinsureSIN ne comporte aucune table. 

Les synonymes listés ici permettent de rediriger les requêtes vers les tables appropriées, facilitant ainsi l'accès aux données sans nécessiter de modifications dans les scripts SQL. 

Les synonymes fonctionnent comme un alias. 



## Conclusion
L'utilisation des synonymes dans MSSQL permet de simplifier la gestion des scripts SQL sur différents environnements en masquant les noms réels des bases de données. Le processus automatisé de mise à jour des synonymes assure que ces derniers sont toujours à jour, garantissant ainsi la cohérence et la flexibilité de notre infrastructure SQL.

