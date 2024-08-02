## Norme & Guide D'utilisation

La norme et le guide d'utilisation sont décrit dans l'api-doc : 
[NORME & GUIDE D'UTILISATION](https://developer.altima-assurances.fr/guide)

Ce document est à destination des utilisateurs de l'api.
Les consignes ci-dessous sont plus à destination des développeurs de l'api.

## HTTP First !

✔️ Pensez la définition de votre api au niveau http

:x: Si vous pensez la définition de votre api au niveau du langage de programmation, vous risquez de créer des endpoints en conflit

Par exemple, si on définit les apis suivantes :
- GET /v2/persons/{id}
- GET /v2/persons/professions?secteurActivite={secteurId}

En Spring, on peut avoir l'impression d'avoir des endpoints distincts : 

```java
@GetMapping("/v2/persons/{id}")
public ResponseEntity<Person> getPersonById(@PathVariable("id") String personId) { ... }

@GetMapping("/v2/persons/professions")
public ResponseEntity<List<Profession>> getProfessions(@RequestParam("secteurActivite") String secteurActivite) { ... }
```

Mais d'un point de vue http, le endpoint `/v2/persons/{id}` répond aussi pour `/v2/persons/professions` avec id = professions 😱 

⚠️ Les query params ne sont pas pris en compte pour le routing car ils sont par définition optionnel en http.

## Langues utilisées

On distingue deux langues utilisées dans les définitions d'api : 
- la partie technique de l'api est écrite en anglais : url, headers, json ...
- la partie fonctionnelle est écrite en français

## Statuts utilisés par l'api

Ci-dessous la liste des statuts HTTP utilisés par l'API pour répondre.
Les développeurs doivent se conformer à cette liste et utiliser le code retour le plus adapté à la réponse.

L'intégration d'un nouveau statut à la liste devra faire l'objet d'un échange avec l'ensemble de l'équipe.

Liste : 
[200](https://github.com/altima-assurances/altima-api/wiki/API-Rest/_edit#200---ok) 
[201](https://github.com/altima-assurances/altima-api/wiki/API-Rest#201---ressource-cr%C3%A9%C3%A9e)
[204](https://github.com/altima-assurances/altima-api/wiki/API-Rest#204---aucune-ressource)
[400](https://github.com/altima-assurances/altima-api/wiki/API-Rest#400---mauvaise-requ%C3%AAte)
[401](https://github.com/altima-assurances/altima-api/wiki/API-Rest#401---acc%C3%A8s-non-autoris%C3%A9)
[403](https://github.com/altima-assurances/altima-api/wiki/API-Rest#403---acc%C3%A8s-interdit)
[404](https://github.com/altima-assurances/altima-api/wiki/API-Rest#404---ressource-non-trouv%C3%A9e)
[409](https://github.com/altima-assurances/altima-api/wiki/API-Rest#409---conflit)
[422](https://github.com/altima-assurances/altima-api/wiki/API-Rest#422---requ%C3%AAte-non-traitable)
[500](https://github.com/altima-assurances/altima-api/wiki/API-Rest#500---erreur-interne-du-serveur)

### Succès

#### 200 - OK

Consignes : 
Code de succès par défaut

Utilisation : 
- `HttpStatus.OK`
- `ResponseEntity.ok(...)`

#### 201 - Ressource créée

Consignes : Utiliser lors d'un retour d'une requête POST quand la ressource a été créée avec succès

Utilisation :
- `HttpStatus.CREATED`
- `ResponseEntity.created(...)`

#### 204 - Aucun contenu

Consignes : Utiliser lors d'une requête a été traité avec succès et qu'elle n'a pas besoin de retourner de contenu.

Exemple : POST /contrat421 { "status": "closed" }
Si le contrat est mis à jour et qu'on ne souhaite pas renvoyé le nouvel état du contrat, on peut signaler que le traitement a été effectué avec succès en renvoyant une réponse `204`.

Utilisation :
- `HttpStatus.NO_CONTENT`
- `ResponseEntity.noContent()`

### Erreurs client

#### 400 - Mauvaise requête

Consignes : Utiliser lorsqu'une requête ne peut pas être traitée à cause d'une erreur dans la requête transmise par le client et **qu'aucun code plus spécifique ne peut être utilisé**.

Utilisation :
- `HttpStatus.BAD_REQUEST`
- `ResponseEntity.badRequest()`

Résultat : 

```json
{
  "error": "Bad Request",
  "error_description": "Message d'erreur"
}
```

#### 401 - Accès non autorisé

Consignes : statut utilisé quand la requête ne contient pas les informations d'authentification ou qu'elles sont erronées.

Utilisation :
- `HttpStatus.UNAUTHORIZED`
- `new HttpException(message, HttpStatus.UNAUTHORIZED)`
- Dans `ApiKeyAction`, cette erreur sera retournée : 
  - si les headers nécessaires pour transmettre les clés d'API ne sont pas présent
  - si aucune clé API n'est définie pour l'identifiant d'application
  - si la clé API ne correspond pas à celle définie pour l'identifiant d'application

#### 403 - Accès interdit

Consignes : statut utilisé quand l'accès à la ressource n'est pas autorisé malgré les bonnes informations d'authentification fournies.

Utilisation : 
- `HttpStatus.FORBIDDEN`
- `new HttpException(message, HttpStatus.FORBIDDEN)`

#### 404 - Ressource non trouvée

Consignes : Statut utilisé lorsqu'une ressource n'existe pas à l'emplacement demandé.
Exemple : GET /personne/342 -> requête sur un identifiant technique n'existant pas, on répond `404`.

Note : l'erreur `404` est donc renvoyé si l'endpoint n'existe pas (pas de service /personne:id) ou si la ressource n'existe pas (pas de personne 342). Le développeur saura faire la différence en analysant le message d'erreur.

Utilisation : 
- `HttpStatus.NOT_FOUND`
- `ResponseEntity.notFound()`
- `new HttpException(message, HttpStatus.NOT_FOUND)`

#### 409 - Conflit

Consignes : Statut utilisé lorsque la requête n'est pas traitable d'un point de vue métier.
Exemple : 
- rétractation d'un contrat, la période de rétractation n'est pas respectée.
- création du contrat "contrat1234" alors qu'il existe déjà

Utilisation : 
- `new ConflictInputException(message)`
- `HttpStatus.CONFLICT`
- `new HttpException(message, HttpStatus.CONFLICT)`

Résultat : 

```json
{
  "error": "Conflict",
  "error_description": "Conflit lors de l'enregistrement.",
  "error_details": [
    "détails d'erreur ..."
  ]
}
```

#### 422 - Requête non traitable

Consignes : Statut utilisé lorsque la requête n'est pas valide.
Exemple : validation du json avec un champ manquant, format d'une date non respecté.

Utilisation : 
- `new InvalidInputException(message)`
- `HttpStatus.UNPROCESSABLE_ENTITY`
- `new HttpException(message, HttpStatus.UNPROCESSABLE_ENTITY)`

Résultat : 

```json
{
  "error": "Unprocessable Entity",
  "error_description": "Paramètre(s) d'entrée non valide(s).",
  "error_details": [
    "détails d'erreur ..."
  ]
}
```

### Erreurs du service

#### 500 - Erreur interne du serveur

Consignes : Statut utilisé lors d'une erreur de l'api.

Utilisation : 
- `HttpStatus.INTERNAL_SERVER_ERROR`
- `new HttpException(message, HttpStatus.INTERNAL_SERVER_ERROR)`
- Les `RuntimeException` sont traduits en erreur 500.

## Structure des URL

Les URL sont formés sur le principe suivant :
```
/<nom du produit>/v<numéro de version>/<nom de la feature>/<... ressource rest>
```

- nom du produit : ce nom est porté par Mashery, il n’apparaît pas dans les sources de l'application.
- nom de la feature : il s'agit d'un sous-ensemble d'endpoints cohérents d'un point de vue fonctionnel. 
- numéro de version : le numéro de version est lié à la feature. Lorsqu'une feature est modifiée, ce numéro change.
- ressource rest : reste de l'url décrivant la ressource mise à disposition par l'endpoint. Elle doit respecter les [conventions de nommage REST](https://restfulapi.net/resource-naming/).

On peut "lire" l'url de la façon suivante : 
> J'accède à la `ressource rest` de la feature `nom de la feature` en version `numéro de version` pour le produit `nom du produit`
Par exemple : 
> J'accède à la `voiture` de la feature `contrat` en version `4` pour le produit `auto`.

Au niveau du format de l'url, la norme suivante a été historiquement utilisée :
- Les ressources REST sont écrites au pluriel : "policies" ✔️ au lieu de "policy" ❌ 
- On utilise le [kebab-case](https://wiki.c2.com/?KebabCase) pour les mots composés : "administrative-endorsements" ✔️ au lieu de "administrativeEndorsements" ❌ 

D'un point de vue REST, la feature correspond à la ressource qui sert de point d'entrée.

- Si on traite de contrats, la feature (ressource "principale") est "policies".
- Si on traite d'avenants, la feature est "amendments" (pas sûr de la traduction).
- Si on traite de sinitres, la feature est "accidents" (pas sûr de la traduction non plus).

Dans chacun des cas, il peut y avoir des ressources complémentaires associées. Par exemple, sur les contrats, on pourrait aussi avoir les personnes assurées (GET /auto/v1/policies/:id/insured). On peut considérer que la feature est la ressource de plus "haut niveau".

Actuellement, les numéros de version sont composés d'un seul numéro. Il est possible qu'on migre vers un numéro orienté [SEMVER](https://semver.org/lang/fr/), avec `MAJEUR.MINEUR` : 
- version MAJEUR pour les changements non rétrocompatibles
- version MINEUR pour les changements rétrocompatibles

L'avantage de cette notation est une lisibilité pour le client : 
- si on passe d'une version 1.4 -> 2.0, le numéro de version MAJEUR a changé. Le client sait que des changements non rétrocompatibles sont présents cette nouvelle version.
- si on passe d'une version 1.4 -> 1.5, le numéro de version MINEUR a changé. Le client sait qu'à priori, il peut intégrer cette nouvelle API sans impact sur l'existant.

### Gestion technique du numéro de version dans un controller Spring

On prend le cas d'un API Rest exposant les contrats, on va considérer les endpoints suivants : 
- version actuelle en v2 :
  - GET /auto/v2/policies
  - GET /auto/v2/policies/:id
  - POST /auto/v2/policies
- version précédente (appelé Legacy) en v1 :
  - GET /auto/v1/policies
  - GET /auto/v1/policies/:id
  - POST /auto/v1/policies
  - DELETE /auto/v1/policies/:id : cet endpoint a disparu dans la nouvelle version (juste pour faire une différence entre les deux versions)

Du coté Spring, on va avoir deux controllers : 
- `PolicyController` : le controller de la version en cours
- `PolicyLegacyController` : le controller de la version n-1

#### Implémentation simplifiée

```java
@RestController
@RequestMapping("/v2/policies")
// Il est aussi possible de gérer le numéro de version dans les properties
// exemple : @RequestMapping("/${endpoints.policies.version}/policies")
class PolicyController {
    @GetMapping
    public Observable<ResponseEntity<JsObject>> list() { ... }

    @GetMapping("/{id}")
    public Observable<ResponseEntity<JsObject>> details(@PathVariable("id") Long id) { ... }

    @PostMapping
    public Observable<ResponseEntity<JsObject>> create(@RequestBody JsObject inputs) { ... }
}

@RestController
@RequestMapping("/v1/policies")
// Il est aussi possible de gérer le numéro de version dans les properties
// exemple : @RequestMapping("/${endpoints.policies.legacy.version}/policies")
class PolicyLegacyController {
    @GetMapping
    public Observable<ResponseEntity<JsObject>> list() { ... }

    @GetMapping("/{id}")
    public Observable<ResponseEntity<JsObject>> details(@PathVariable("id") Long id) { ... }

    @PostMapping
    public Observable<ResponseEntity<JsObject>> create(@RequestBody JsObject inputs) { ... }

    @DeleteMapping("/{id}")
    public Observable<ResponseEntity<JsObject>> delete(@PathVariable("id") Long id) { ... }
}
```

