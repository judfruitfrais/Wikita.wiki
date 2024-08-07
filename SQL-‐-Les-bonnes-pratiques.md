# Sommaire

# 1. Introduction

## 1.1 Objectif du document

Le présent document a pour objectif de sensibiliser les développeurs SQL aux bonnes pratiques en matière de développement de requêtes SQL. Il vise à fournir des lignes directrices essentielles pour écrire des requêtes efficaces, sécurisées et bien structurées, afin d'améliorer la qualité et les performances des développements.

## 1.2 Importance des bonnes pratiques SQL

Les bonnes pratiques SQL sont cruciales pour assurer la robustesse et la performance des applications qui utilisent des bases de données. En suivant ces pratiques, les développeurs peuvent minimiser les risques d'erreurs, d'attaques par injection SQL, et garantir la stabilité de la base de données. L'utilisation de requêtes optimisées permet également d'optimiser le temps d'exécution et d'améliorer l'efficacité globale des applications.

## 1.3 Responsabilités des développeurs SQL

Les développeurs SQL jouent un rôle essentiel dans la création et la maintenance de requêtes SQL.  ils sont responsables de la compréhension des exigences fonctionnelles, de concevoir des requêtes performantes et sécurisées, ainsi que de garantir l'intégrité des données dans la base de données.

En suivant les bonnes pratiques présentées dans ce document, les développeurs SQL contribueront à renforcer la fiabilité, la sécurité et les performances de nos applications basées sur des bases de données, tout en favorisant un développement collaboratif et une meilleure gestion des données.



# 2. Commentaires et Documentation

## 2.1 Utilisation de commentaires

Les commentaires sont des éléments essentiels lors du développement de requêtes SQL. Ils permettent de fournir des informations contextuelles sur la logique, les intentions et les détails des requêtes. L'utilisation appropriée de commentaires facilite la compréhension du code pour les développeurs qui interviennent ultérieurement, y compris vous-même.

Quelques bonnes pratiques concernant les commentaires :
- Ajouter des commentaires pour expliquer la logique complexe ou les sections délicates des requêtes.
- Éviter les commentaires redondants qui ne fournissent aucune information utile.
- Mettre à jour les commentaires lorsque la logique de la requête est modifiée.

## 2.2 Documentation des requêtes SQL

La documentation des requêtes SQL est une pratique souvent négligée mais extrêmement bénéfique. Elle consiste à fournir une documentation détaillée sur les requêtes, leurs objectifs, les résultats attendus et les éventuels effets secondaires.

La documentation des requêtes doit inclure :
- Une description claire du but de la requête.
- La liste des tables, des colonnes et des jointures impliquées.
- Des exemples de résultats attendus.

Cette documentation aide non seulement les développeurs SQL à comprendre rapidement les requêtes, mais elle est également utile pour les DBA et les autres membres de l'équipe qui doivent gérer la base de données.


# 3. Optimisation des Requêtes SQL

L'optimisation des requêtes SQL permet de garantir des performances optimales des bases de données. Des requêtes optimisées permettent de réduire le temps d'exécution, d'économiser des ressources du système et d'améliorer la réactivité de l'application. Voici quelques bonnes pratiques pour optimiser les requêtes SQL :

## 3.1 Utilisation de jointures efficaces

Privilégiez l'utilisation de jointures explicites (INNER JOIN, LEFT JOIN, etc.) plutôt que des sous-requêtes lorsque cela est possible. 
Les jointures explicites sont généralement plus performantes, car elles permettent au moteur de base de données d'optimiser l'ordre d'exécution des opérations.


## 3.2 Éviter les opérations coûteuses

Évitez les opérations coûteuses, telles que les opérations de recherche avec LIKE '%pattern%' ou les opérations de tri sur de grandes quantités de données, car elles peuvent ralentir considérablement les performances. Privilégiez des opérations plus rapides et spécifiques lorsque cela est possible.

## 3.3 Éviter l'utilisation de WITH (Common Table Expressions) pour de grandes requêtes


Les Common Table Expressions (CTE) sont utiles pour simplifier les requêtes complexes en définissant des résultats intermédiaires réutilisables. Cependant, une utilisation excessive de WITH dans de grosses requêtes peut entraîner des problèmes de performance et de débogage.

Trop de CTE dans une requête peut surcharger le moteur de base de données, ralentissant ainsi les performances. De plus, la gestion des dépendances et des interactions entre les CTE peut devenir compliquée et augmenter les risques d'erreurs.

Pour des requêtes complexes, privilégiez des alternatives telles que des tables temporaires ou des vues, qui offrent une meilleure lisibilité et facilitent le débogage. Réservez l'utilisation de WITH aux cas où cela améliore réellement la compréhension de la requête.

En limitant l'utilisation de WITH, vous pourrez créer des requêtes SQL plus performantes, plus lisibles et surtout plus faciles à déboguer.


## 3.4 Sélection appropriée des colonnes

Évitez d'utiliser SELECT * (sélection de toutes les colonnes) dans vos requêtes. Spécifiez uniquement les colonnes nécessaires pour réduire la quantité de données renvoyée par la base de données. Cela permet de minimiser les temps de transmission des données et d'améliorer les performances globales.

## 3.5 Utilisation d'index pour améliorer les performances

Créez des index sur les colonnes utilisées fréquemment dans les clauses WHERE et JOIN. Les index permettent d'accélérer les recherches en facilitant l'accès aux données spécifiques, réduisant ainsi la charge de travail du moteur de base de données.

## 3.6 Profilage et optimisation des requêtes

Utilisez des outils de profilage tels que l'Explorateur de requêtes (Query Explorer) pour analyser les plans d'exécution des requêtes. Comprenez comment les requêtes sont exécutées et recherchez les opérations coûteuses ou les goulots d'étranglement. En comprenant les points faibles des requêtes, vous pourrez les optimiser de manière efficace.

L'optimisation des requêtes est un processus continu. N'hésitez pas à réévaluer régulièrement les performances de vos requêtes et à les ajuster au besoin pour maintenir un niveau élevé de réactivité et d'efficacité du système.

En mettant en œuvre ces bonnes pratiques d'optimisation des requêtes SQL, vous contribuerez à améliorer les performances des applications et à garantir une expérience utilisateur fluide et réactive.


# 4. Sécurité des Requêtes SQL

## 4.1 Prévention des attaques par injection SQL

L'injection SQL est l'une des attaques les plus courantes sur les applications web et les systèmes utilisant des bases de données. Pour prévenir ce type d'attaque, il est essentiel d'utiliser des requêtes préparées ou des paramètres liés. Au lieu de concaténer directement des valeurs dans vos requêtes, utilisez des marqueurs de paramètres et liez les valeurs de manière sécurisée. Cela empêche les attaquants d'injecter du code SQL malveillant dans vos requêtes.

## 4.2 Utilisation de requêtes préparées 

Les requêtes préparées permettent de séparer les instructions SQL des données de manière sécurisée. En utilisant cette approche, les moteurs de base de données peuvent distinguer entre le code SQL et les valeurs des paramètres, évitant ainsi les risques d'injection SQL. De plus, les requêtes préparées améliorent également les performances en réutilisant les plans d'exécution pour des requêtes similaires.



# 5. Gestion des Transactions

## 5.1 Utilisation des transactions pour garantir l'intégrité des données

Les transactions sont un mécanisme essentiel pour assurer l'intégrité des données dans une base de données. Une transaction est un ensemble d'opérations qui sont traitées comme une seule unité logique. Elle permet d'assurer que toutes les opérations à l'intérieur de la transaction sont effectuées avec succès, sinon aucune modification n'est enregistrée dans la base de données.

L'utilisation appropriée des transactions est cruciale pour maintenir la cohérence et l'intégrité des données, en particulier dans des situations où plusieurs opérations doivent être exécutées de manière atomique, c'est-à-dire soit toutes les opérations réussissent, soit aucune n'est exécutée.

Pour gérer les transactions, vous devez vous familiariser avec les concepts suivants :

1. Début et fin de transaction : Vous devez indiquer explicitement le début et la fin d'une transaction à l'aide des commandes appropriées (par exemple, BEGIN TRANSACTION et COMMIT pour terminer avec succès, ou ROLLBACK pour annuler en cas d'échec).

2. Points de sauvegarde (Savepoints) : Vous pouvez définir des points de sauvegarde dans une transaction pour pouvoir annuler jusqu'à un certain point en cas de besoin (à l'aide de ROLLBACK TO SAVEPOINT).

3. Transaction isolée : Par défaut, les transactions sont isolées les unes des autres pour éviter les interférences entre elles. Cela signifie que les modifications apportées dans une transaction ne sont visibles pour les autres transactions qu'après avoir été validées (via COMMIT).

Il est essentiel de comprendre le contexte dans lequel une transaction doit être utilisée. Par exemple, lors de l'insertion de données dans plusieurs tables liées, vous devez les inclure dans une transaction pour vous assurer que toutes les modifications sont cohérentes et qu'aucune donnée n'est laissée dans un état incohérent.

En utilisant les transactions de manière appropriée, vous garantissez que les opérations de la base de données sont effectuées de manière fiable et que l'intégrité des données est préservée, ce qui est essentiel pour assurer le bon fonctionnement de nos applications.

# 6. Bonnes Pratiques de Conception de Base de Données

Une conception de base de données bien pensée est essentielle pour garantir l'efficacité, la flexibilité et la stabilité de notre système. 
Vous pouvez consulter le [document de nomenclature ALTIMA](https://github.com/altima-assurances/wiki/wiki/Nomenclature-SQL)

Voici quelques bonnes pratiques de conception de base de données à prendre en compte lors du développement de notre schéma de base de données :

## 6.1 Utilisation de clés primaires et étrangères

Les clés primaires et étrangères jouent un rôle essentiel dans les relations entre les tables de la base de données. Une clé primaire est une colonne (ou un ensemble de colonnes) qui identifie de manière unique chaque enregistrement dans une table. Une clé étrangère est une colonne qui établit un lien entre deux tables, en faisant référence à la clé primaire d'une autre table.

En utilisant correctement les clés primaires et étrangères, vous garantissez l'intégrité référentielle de la base de données, évitez les données orphelines, et facilitez les jointures entre les tables lors des requêtes.

L'utilisation des clef primaire et étrangère améliore également l'efficacité et la rapidité d'execution des requêtes

## 6.2 Éviter les noms réservés

Lorsque vous choisissez des noms pour les tables, les colonnes et autres objets de la base de données, évitez d'utiliser des mots réservés par le système de gestion de base de données (SGBD). Les mots réservés sont des mots-clés utilisés par le SGBD pour des opérations spécifiques et ne doivent pas être utilisés comme noms d'objets.

L'utilisation de noms réservés peut entraîner des erreurs dans les requêtes ou les opérations sur la base de données. Choisissez des noms descriptifs, significatifs et sans ambiguïté pour faciliter la compréhension et la maintenance du schéma de base de données.



# 7. Nettoyage et Maintenance de la Base de Données

La maintenance régulière de la base de données est essentielle pour assurer des performances optimales et éviter l'accumulation de données inutiles. Dans cette section, nous allons nous concentrer sur la "Suppression des données obsolètes" et l'importance de mettre en place des purges régulières de données lorsque cela est nécessaire.

## 7.1 Suppression des données obsolètes

Au fil du temps, des données obsolètes ou périmées peuvent s'accumuler dans la base de données. Cela peut inclure des enregistrements liés à d'anciennes transactions, des journaux d'événements périmés ou des données temporaires qui ne sont plus nécessaires.

Il est essentiel de mettre en place des mécanismes de nettoyage régulier pour supprimer ces données obsolètes. Les données inutiles occupent de l'espace disque et peuvent entraîner des ralentissements des requêtes et des performances globales du système.

La fréquence des purges de données dépendra du contexte de votre application et de la politique de rétention des données. Certaines données peuvent nécessiter une suppression quotidienne, tandis que d'autres peuvent être conservées plus longtemps pour des raisons de conformité ou d'historique. C'est une décision qui doit être prise en collaboration avec les responsables métier et les administrateurs de la base de données.

Lors de la mise en place des purges de données, assurez-vous de prendre en compte les relations entre les tables et les contraintes d'intégrité référentielle. Veillez à ce que les suppressions soient effectuées de manière cohérente pour éviter les données orphelines ou les incohérences dans la base de données.

N'oubliez pas de documenter les politiques de suppression des données et d'inclure des mécanismes de suivi et d'audit pour vérifier l'efficacité et l'impact des purges.

En mettant en place des purges régulières de données obsolètes, vous maintiendrez une base de données propre, efficace et optimisée, contribuant ainsi à une meilleure performance globale de notre système.



# 8. Optimisation des Performances et Plans d'Exécution

L'optimisation des performances des requêtes SQL est essentielle pour garantir une réactivité optimale de nos applications et API.
Une compréhension des plans d'exécution, des techniques d'optimisation et des pièges courants permettra d'améliorer significativement les performances des requêtes.

## 8.1 Comprendre les Plans d'Exécution

### 8.1.1 Qu'est-ce qu'un plan d'exécution ?
   
   Un plan d'exécution est un schéma détaillé utilisé par le moteur de base de données pour exécuter une requête SQL. Il décrit l'ordre des opérations à effectuer pour récupérer les données et les méthodes d'accès aux tables et aux index. Comprendre le plan d'exécution nous permet d'identifier les opérations coûteuses et les goulots d'étranglement.

### 8.1.2 Importance de l'analyse des plans d'exécution

   L'analyse des plans d'exécution est un bon moyen pour évaluer l'efficacité des requêtes SQL. En comprenant les opérations effectuées lors de l'exécution d'une requête, nous pouvons identifier les problèmes de performances et les zones d'optimisation. Cela nous permet d'apporter des ajustements pour améliorer les temps de réponse et réduire la charge sur le système.

## 8.2 Outils pour Analyser les Plans d'Exécution

### 8.2.1 Explorateur de requêtes (Query Explorer)
   
   L'Explorateur de requêtes est un outil intégré à certains SGBD (comme Microsoft SQL Server Management Studio) qui permet d'obtenir et de visualiser les plans d'exécution des requêtes. En utilisant l'Explorateur de requêtes, nous pouvons examiner les plans d'exécution pour comprendre comment le moteur de base de données traite nos requêtes.

### 8.2.2 Plan d'exécution (Execution Plan)
   
   Le Plan d'exécution est une représentation graphique ou textuelle du plan d'exécution d'une requête. Il montre les opérateurs d'exécution, leur ordre d'exécution et les coûts associés à chaque opération. Le Plan d'exécution est un outil essentiel pour visualiser et analyser les performances de nos requêtes.

## 8.3 Interprétation des Plans d'Exécution

### 8.3.1 Lecture des opérateurs d'exécution (Operators)
   
   Les plans d'exécution contiennent des opérateurs qui représentent les différentes opérations effectuées lors de l'exécution d'une requête, telles que les scans de table, les jointures, les tris, etc. Comprendre chaque opérateur et ses implications nous permet d'identifier les opérations coûteuses et de prendre des mesures pour les optimiser.

### 8.3.2 Identification des goulots d'étranglement (Bottlenecks)
   
   En examinant le plan d'exécution, nous pouvons identifier les goulots d'étranglement, c'est-à-dire les opérations qui consomment le plus de ressources et ralentissent l'exécution globale de la requête. En identifiant ces points critiques, nous pouvons cibler les optimisations pour améliorer les performances.

### 8.3.3 Détection des scans de table inutiles
   
   Les scans de table, où le moteur de base de données parcourt l'intégralité d'une table, peuvent être coûteux en termes de performances. En analysant le plan d'exécution, nous pouvons identifier les scans de table inutiles et chercher des opportunités pour utiliser des index ou d'autres stratégies d'accès plus efficaces.

## 8.4 Techniques d'Optimisation des Plans d'Exécution

### 8.4.1 Utilisation des index appropriés
   
   Les index jouent un rôle crucial dans l'optimisation des requêtes. En choisissant judicieusement les colonnes à indexer, nous pouvons accélérer l'accès aux données et améliorer les performances des requêtes. Cependant, il est essentiel de trouver le bon équilibre, car trop d'index peuvent entraîner des coûts de maintenance et d'insertion supplémentaires.

### 8.4.2 Réécriture de requêtes pour des performances améliorées
   
   Parfois, une requête peut être réécrite pour améliorer son efficacité. En utilisant des jointures plus appropriées ou en divisant une requête complexe en sous-requêtes plus simples, nous pouvons optimiser la façon dont le moteur de base de données traite la requête et améliorer les performances globales.


## 8.5 Bonnes Pratiques pour les Requêtes Complexes

### 8.5.1 Division des tâches en sous-requêtes
   
   Lors de l'écriture de requêtes complexes, divisez-les en sous-requêtes plus gérables. Cela facilite l'optimisation et permet au moteur de base de données de traiter chaque sous-requête de manière plus efficace.


### 8.5.2 Limitation des résultats avec TOP ou LIMIT
   
   Lorsque vous n'avez besoin que d'un nombre limité de résultats, utilisez l'instruction TOP (pour Microsoft SQL Server) ou LIMIT (pour PostgreSQL et MySQL) pour limiter les résultats retournés par la requête.


# 9. Bonnes pratiques pour les suppressions de données

La suppression de données est une opération délicate et doit être effectuée avec prudence.  
Il est important de s'assurer que seules les données souhaitées sont supprimées, car une fois supprimées, elles ne peuvent pas être récupérées.  
Les suppressions intervenant sur les données de production doivent être identifiable et justifiable lors des audits annuels.

## 9.1 Utiliser des jointures plutôt que des clés primaires

Lors de la suppression de données, il est recommandé d'utiliser des jointures permettant d'identifier la source des données supprimées plutôt que des clés primaires.  
Cela permet en cas d'audit de justifier ce qui a été supprimé.
Il est également important d'ajouter des commentaires permettant de comprendre le besoin de suppression de données.

Exemple de requête a éviter : 

```SQL
delete from quittanceventilee 
where
pk_quittance_ventilee in (
'216258',
'216259',
'216260',
'216261',
'216262',
'216263',
'216264',
'216265');
```

Cette requête ne permet pas d'identifier l'origine des quittances ventilées qui sont supprimées.  


Avec la requête suivante nous avons une meilleure traçabilité, toutefois le IN n'est pas optimal en terme de performance.  

```SQL
delete from quittanceventilee
where pk_quittance_ventilee in (
SELECT pk_quittance_ventilee
from QuittanceVentilee QV 
inner join Quittance Q on QV.fk_quittance = Q.pk_quittance  
inner join Contrat C on C.pk_contrat = Q.fk_contrat 
where C.num_contrat = '00000000AUC000014198' and C.num_avt  = 3 and C.num_maj = 2 and Q.version = 13 
and fk_quittance not in (216254,216255) );
```


La requête suivante concilie performance ET traçabilité

```SQL
DELETE QV
from QuittanceVentilee QV 
inner join Quittance Q on QV.fk_quittance = Q.pk_quittance  
inner join Contrat C on C.pk_contrat = Q.fk_contrat 
where C.num_contrat = '00000000AUC000014198' and C.num_avt  = 3 and C.num_maj = 2 and Q.version = 13 
and fk_quittance not in (216254,216255);
```

## 9.2 Éviter les requêtes avec IN et sous-requête

L'utilisation de jointures est généralement plus efficace que l'utilisation de IN avec une sous-requête. Comme le montre l'exemple précédent, il est préférable d'utiliser une jointure pour supprimer des données basées sur les valeurs d'une autre table.

## 9.3 Conclusion

Il est crucial d'adopter des bonnes pratiques lors de la suppression de données dans une base de données SQL.  
Utiliser des jointures avec des numéros de contrat plutôt que des clés primaires permet de justifier les suppressions lors d'un audit.  
De plus, l'utilisation de jointures est généralement plus efficace que l'utilisation de IN avec une sous-requête.  
En suivant ces conseils, vous pouvez vous assurer que vos suppressions sont à la fois efficaces et traçables.

# 10. Les triggers

L'utilisation de trigger engendre de nombreuses difficultés pour le développement et le maintient d'application.


## 10.1 Transparence 

Les triggers peuvent changer le comportement d'opérations apparemment simples et cela peut être déroutant si on ne sait pas qu'un trigger est en jeu.

## 10.2 Simplicité 

Un trigger complexifie la compréhension des actions d'une application

## 10.3 Gestion des erreurs 

Une erreur dans un trigger peut avoir des conséquences graves sur l'opération qui l'a déclenché.

## 10.4 Complexité cachée 

Les triggers opèrent en arrière-plan, ce qui peut rendre le débogage difficile lorsque les choses ne se passent pas comme prévu.

## 10.5 Problèmes de performance 

Les triggers peuvent ralentir les opérations de base de données, surtout s'ils sont mal conçus.

## 10.6 Dépendance 

Une dépendance excessive aux triggers peut rendre votre base de données trop liée à une logique spécifique, la rendant moins flexible à l'évolution.

## 10.9 Maintenance

La maintenance des triggers peut être difficile, en particulier dans les grands systèmes où les triggers peuvent avoir des effets secondaires inattendus.

## 10.8 Testabilité 

Tester des triggers peut être plus complexe que de tester du code d'application régulier.


En conclusion, il est presque toujours préférable d'éviter l'utilisation de trigger, si vous pensez devoir en utiliser, rapprocher vous de l'équipe ingénierie.


# 11. Les jointures CROSS JOIN

Le CROSS JOIN en SQL est une méthode permettant de combiner toutes les lignes de deux tables ou plus. Ce type de jointure est rarement nécessaire et peut avoir des implications majeures en termes de performance.

Le `CROSS JOIN` produit une combinaison de chaque ligne de la première table avec chaque ligne de la deuxième table. Si la première table contient `n` lignes et la deuxième `m` lignes, le résultat contiendra `n x m` lignes.

```
SELECT colonnes
FROM table1
CROSS JOIN table2;
```


### `employes`

| id | nom      |
|----|----------|
| 1  | Martin   |
| 2  | Dupont   |
| 3  | Leclerc  |

### `projets`

| id | titre          |
|----|----------------|
| 1  | Projet Alpha   |
| 2  | Projet Beta    |


### `Résultat`

| nom     | titre        |
|---------|--------------|
| Martin  | Projet Alpha |
| Martin  | Projet Beta  |
| Dupont  | Projet Alpha |
| Dupont  | Projet Beta  |
| Leclerc | Projet Alpha |
| Leclerc | Projet Beta  |


## 11.1 Implications en termes de performance

Le CROSS JOIN est souvent considéré comme dangereux en raison de sa capacité à générer de très grands ensembles de données, surtout lorsqu'il est utilisé avec de grandes tables. Ce comportement peut entraîner une consommation excessive de ressources et une dégradation des performances.

## 11.2 Points à noter

Étant donné que le CROSS JOIN produit une combinaison de toutes les lignes, son utilisation non maîtrisée peut rapidement saturer la mémoire et le stockage.
Si un CROSS JOIN est nécessaire, envisagez d'ajouter des conditions de filtrage dans la clause WHERE pour limiter les résultats.


## 11.3 Conclusion

Le CROSS JOIN est un outil qui peut être utile dans des scénarios spécifiques, mais il est aussi dangereux s'il est utilisé sans précaution. Il est essentiel de comprendre ses implications et de l'utiliser judicieusement.
N'hésitez pas à faire des tests sur des petits volumes de données et gardez à l'esprit que tout augmentation de volumétrie des bases de données impactera les CROSS JOIN de manière exponentielle.



# 12. Requêtes Complexe

## 12.1 Introduction:

L'efficacité des requêtes de base de données est primordiale pour garantir des performances optimales.  
Alors que la simplicité des requêtes peut souvent être maintenue dans le code, il est essentiel d'adopter une approche différente pour les requêtes plus complexes.  
Nous allons explorer pourquoi et comment sortir des requêtes _complexes_ (avec plus de 3 jointures) sous forme de vues ou de procédures stockées.

## 12.2 Pourquoi externaliser les requêtes complexes?

1. **Lisibilité et Maintenance du Code** : Extraire les requêtes complexes permet de garder le code propre et de faciliter sa maintenance. Au lieu d'avoir une longue requête au milieu de votre code, vous pouvez simplement appeler une vue ou une procédure stockée par son nom.  

2. **Performance** : Les bases de données sont optimisées pour gérer les requêtes et, dans certains systèmes, les procédures stockées peuvent bénéficier d'une compilation et d'une optimisation spécifique, les vues, quant à elles, peuvent être indexées.

3. **Réutilisabilité** : Une fois qu'une vue ou une procédure stockée est créée, elle peut être réutilisée dans plusieurs endroits sans avoir à réécrire ou copier la même requête.  

4. **Sécurité** : Les procédures stockées offrent une couche supplémentaire de sécurité en limitant l'exposition directe des détails de la requête et en offrant des moyens d'empêcher les injections SQL.

## 12.3 Comment externaliser une requête?

1. **Identifier les Requêtes Complexes** : Avant tout, identifiez les requêtes dans votre code qui ont plus de trois jointures ou qui sont longues et complexes.

2. **Créer une Vue** :
   - Une vue est essentiellement une requête sauvegardée qui agit comme une table virtuelle.
   - Utile pour les requêtes qui ne nécessitent pas de paramètres d'entrée.
   - Exemple:
     ```sql
     CREATE VIEW VueDesUtilisateurs AS
     SELECT ... 
     FROM table1
     JOIN table2 ON ...
     JOIN table3 ON ...
     JOIN table4 ON ...
     WHERE ...
     ```

3. **Créer une Procédure Stockée** :
   - Utile pour les requêtes plus dynamiques qui nécessitent des paramètres.
   - Peut aussi être utilisée pour exécuter plusieurs requêtes en une seule action.
   - Exemple:
     ```sql
     CREATE PROCEDURE ProcedureDesUtilisateurs (@param1 INT, @param2 VARCHAR(50))
     AS
     BEGIN
        SELECT ... 
        FROM table1
        JOIN table2 ON ...
        JOIN table3 ON ...
        JOIN table4 ON ...
        WHERE colonne1 = @param1 AND colonne2 = @param2
     END
     ```

4. **Mise en œuvre dans le Code** : Une fois votre vue ou votre procédure stockée créée, vous pouvez l'appeler dans votre code comme n'importe quelle autre requête ou table.

## 12.4 Conclusion:

L'externalisation des requêtes complexes est une étape importante pour assurer la performance, la sécurité, et la maintenabilité de votre application.  


