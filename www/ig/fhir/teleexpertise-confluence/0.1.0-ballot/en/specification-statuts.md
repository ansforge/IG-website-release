# Flux des statuts - Confluences Téléexpertise v0.1.0-ballot

## Flux des statuts

 
There is no translation page available for the current page, so it has been rendered in the default language 

**Ce document est la propriété exclusive du GIP GRADES ESEA Nouvelle-Aquitaine. Toute reproduction intégrale ou partielle ainsi que son utilisation, ou la communication à des tiers, sans l’autorisation explicite des auteurs, est illicite.**

### Flux Statuts

Ce volet CI-SIS se base sur les guides proches fonctionnellement : Annuaire Santé et FRCore d’InteropSanté.

Suite aux différents échanges avec les éditeurs, et souhaitant prendre en compte le scénario qui intègre le fait qu’un éditeur de logiciel de gestion de cabinets développe sa propre IHM de recherche d’offre de téléexpertise, nous avons décidé d’implémenter deux méthodes de récupération des statuts :

* Une méthode d’agrégation des statuts par confluences (Méthode « GET »)
* Une méthode de stockage des statuts envoyés par les Logiciels de Téléexpertise (LTLE), envoyés par ces derniers, à chaque changement de statut (méthode « PUT/PATCH »)

Les éditeurs de LTLE devront implémenter l’une ou l’autre des deux méthodes.

Pour rappel voici le cycle de vie des statuts d’une demande :

Figure 1. Workflow cycle de vie des statuts d'une demande

#### Cas d’usage

Figure 2. UseCase Statuts 

#### Les deux méthodes de récupération des statuts par Confluences

Figure 3. Diagramme de séquence simplifié présentant les deux méthodes de récupération des statuts par ESEA confluences

#### Méthode GET

##### Protocoles

Dans ce cas, la récupération des statuts des demandes par le logiciel de Confluence Téléexpertise sera faite à travers des requêtes de type GET lorsque le requérant clique pour accéder à la vue des statuts de Confluence Téléexpertise.

Le flux GET est fait pour chaque LTLE connu et interfacé à Confluences. Confluences agrège ensuite les différentes réponses dans une « vue » statuts.

| | | |
| :--- | :--- | :--- |
| Propriété | Valeur | Commentaire |
| Method | GET |  |
| Protocol | HTTPS |  |
| URL | Les URL des API LTLE |  |
| Authorization | À définir |  |
| Content-type | application/fhir+json |  |

##### Structure des flux

| | |
| :--- | :--- |
| Nom du flux | Description |
| Flux 1 : Statuts | Ce flux permet de faire passer les données concernant les statuts des demandes effectuées par le requérant depuis les LTLE vers la plateforme Confluences. |

Il s’agit d’une interaction Search.

Figure 4. Flux de récupération des statuts, méthode GET

La récupération de ce flux se fera au travers d’un bundle de type searchset.

Le flux statuts sera effectué par confluence à chaque appel de la vue statuts dans l’IHM Confluences TLE.

Dans les spécifications de l’envoi de la demande de téléexpertise, nous avions choisi d’utiliser la ressource ServiceRequest afin de modéliser la demande.

En V1 de ce flux nous avions choisi de faire porter les statuts de la demande par la ressource « Procedure » et notamment l’attribut procedure.status. Cependant, le jeu de valeur associé est très limité et très contraint. Ensuite, nous nous sommes intéressés à la ressource « Task » et l’attribut task.status, tout aussi contraint mais moins limité. En effet, cette ressource Task possède une liste de statuts répondant au mieux à notre besoin (pouvoir distinguer le statut « demande publiée » et « demande en cours »).

Finalement, suite à des échanges avec plusieurs experts techniques remarquant la complexité d’embarquer plusieurs ressources seulement pour obtenir un statut manquant, nous avons décidé d’utiliser la ressource ServiceRequest pour porter à la fois les informations liées à la demande de téléexpertise et l’évolution de son statut. À cette fin, nous avons ajouté une extension : statusReason dans la ressource ServiceRequest. Cette extension nous permet de rajouter des informations sur un statut de la demande (concrètement, elle nous permet de séparer un statut en deux). Cette extension est directement présente dans la structure de la ressource FHIR R6 de ServiceRequest, ce qui conforte notre démarche. Ainsi, on spécifie le statut « active » de la demande soit en « demande publiée » ou soit en « demande en cours ».

Si la requête permettant de récupérer les statuts s’est bien déroulée :

* Un header avec un code HTTP 200 OK est retourné.
* Un body contenant une ressource bundle dont le type est un searchset. Le bundle encapsule 0 à n ressources ServiceRequest correspondant aux critères de recherche plus les ressources incluses correspondant aux critères de recherche. Le service indique le total trouvé dans une balise total. Dans le cas où il n’y a pas de résultat le service renvoie total : 0.

Sinon, un code HTTP 500 Internal Server Error est retourné avec une ressource OperationOutcome contenant le détail des erreurs et avertissements résultant du traitement des entrées du Bundle.

Autres erreurs communes :

Un code HTTP 401 Unauthorized est retourné si l’authentification est non valide. Un code HTTP 403 Forbidden est retourné lorsque l’authentification ne possède pas les autorisations nécessaires. Un code HTTP 400 Bad Request est retourné lorsqu’il y a des erreurs dans la requête. Un code HTTP 404 Not Found est retourné si la ressource ciblée est introuvable. Un code HTTP 503 Service Unavailable est retourné si le service est indisponible.

**Critères de recherche** :

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ID | Description | Paramètre | Type | Obligatoire | Cardinalité |
| 1 | L’identifiant national du requérant (RPPS) | Requester.practitioner.identifier | Identifier | oui | [1..1] |
| 2 | Statut de la demande | status | code | non | [0..*] |
| 3 | Date de mise à jour | meta.lastUpdated | date | oui | [1..1] |

Par ailleurs, en complément des ressources ServiceRequest, afin de récupérer l’ensemble des informations qui leur sont rattachées et qui seront potentiellement exploitées par Confluences Téléexpertise (données du requis et adresse du requis), trois paramètres supplémentaires sont exploités :

* **_include=ServiceRequest:performer** indique qu’il est nécessaire de transmettre les ressources PractitionerRole référencées par l’attribut performer associées aux ServiceRequest. La présence de cette ressource est nécessaire pour permettre de faire le lien entre la demande et les ressources Practitioner et Organization associées au requis.
* **_include:iterate=PractitionerRole:practitioner** indique qu’il est nécessaire de transmettre les ressources practitioner référencées dans les ressources PractitionerRole transmises.
* **_include:iterate=PractitionerRole:organization** indique qu’il est nécessaire de transmettre les ressources organization référencées dans les ressources PractitionerRole transmises.

Il faudra s’assurer que le paramètre **iterate** et que les **include** soient bien implémentés dans la solution.

#### Méthode PUT/PATCH

##### Protocoles

Dans cette méthode, les statuts sont envoyés par les LTLE à Confluences à chaque changement de statut.

La mise à jour sera faite à travers des requêtes de type PUT (update) ou PATCH.

| | | |
| :--- | :--- | :--- |
| Propriété | Valeur | Commentaire |
| Method | PUT (update) /PATCH |  |
| Protocol | HTTPS |  |
| URL | Endpoint ESEA Confluences |  |
| Authorization | À définir |  |
| Content-type | application/fhir+json |  |

Les protocoles et la sécurité de ceux-ci peuvent évoluer pour suivre l’état de l’art dans ce domaine.

##### Structure des flux

| | |
| :--- | :--- |
| Nom du flux | Description |
| Flux 1' : Statuts | Ce flux permet de faire passer les données concernant les statuts des demandes effectuées par le requérant depuis les LTLE vers la plateforme Confluences. |

Concernant le flux 1’, il est attendu en réponse du LTLE, lorsque la ressource est créée :

* Un code 200 OK
* Un bundle de type transaction-response dans le body Concernant le flux 1’, il y a 2 types de requêtes possibles pour mettre à jour une ressource : PUT et PATCH. PATCH permet de faire des modifications partielles d’une ressource, cela devra être utilisé lorsqu’il y a seulement des modifications de données des attributs statuts et statusReason. Dans les cas où on ajoute, en plus du changement de statuts et statusReason, de nouvelles ressources comme le « performer » PractitionerRole (référence le requis qui répond à la demande), il faudra utiliser PUT (update).

Figure 5. Flux de récupération des statuts, méthode PUT/PATCH

[Lien vers la spécification FHIR](https://www.hl7.org/fhir/R4/http.html) Hormis pour les requêtes de type PATCH, l’envoi de ces flux se fera au travers d’un bundle de type Transaction. Dans le cas du PATCH il est attendu une mise à jour en utilisant la méthode FHIRPath. Les opérations à utiliser lors d’un PATCH sont add et replace pour les attributs status, statusReason. Comme dans la méthode GET, c’est la ressource FHIR « ServiceRequest » qui est utilisée pour véhiculer les statuts d’une demande. Si la mise à jour est un succès, le serveur confluences répond en renvoyant à minima :

* Un header avec un code 200 OK HTTP.
* Un header Last-Modified contenant la dernière date de mise à jour de la ressource mise à jour.
* Un header ETag contenant le nouvel identifiant de version de la ressource mise à jour. Si la mise à jour échoue, le serveur doit répondre :
* Un header avec un code erreur HTTP 4XX ou 5XX.
* Un body contenant une ressource OperationOutcome qui donne les détails sur la raison de l’échec

##### Standards utilisés

Ces spécifications techniques se basent sur le standard HL7 FHIR (R4). Elles font référence à un certain nombre de ressources du standard ainsi qu’aux spécifications de l’API RESTful FHIR (R4), basée sur le protocole http(s). La syntaxe retenue est la syntaxe JSON.

Les profils définis par ce guide pour ces flux sont les suivants :

| | |
| :--- | :--- |
| Titre du profil | Description |
| [CFLHealthcareServiceProfile](StructureDefinition-cfl-healthcare-service.md) | Profil issu de RORHealthcareService |
| [CFLOrganizationProfile](StructureDefinition-cfl-organization.md) | Profil d'une structure reliée à un requérant |
| [CFLPatientProfile](StructureDefinition-cfl-patient.md) | Profil issu de FRCorePatientINSProfile |
| [CFLPractitionerRoleProfile](StructureDefinition-cfl-practitioner-role.md) | Profil issu de AsPractitionerRoleProfile |
| [CFLPractitionerProfile](StructureDefinition-cfl-practitioner.md) | Profil issu de AsPractitionerProfile |
| [CFLServiceRequestLtleProfile](StructureDefinition-cfl-service-request-ltle.md) | Profil décrivant la demande de téléexpertise transmise au logiciel de téléexpertise (LTLE), issue de ServiceRequest R4 et complétée par l'URL pointant vers la bonne offre issue du ROR |
| [CFLServiceRequestRequerantProfile](StructureDefinition-cfl-service-request-requerant.md) | Profil décrivant une demande de téléexpertise issue de ServiceRequest R4 |
| [CFLTransactionResponseProfile](StructureDefinition-cfl-transaction-response.md) | Profil d'un bundle de type TransactionResponse transportant l'URL de redirection |

##### Vue fonctionnelle de la demande de TLE

Figure 6. Vue fonctionnelle (UML) de l’objet demande de téléexpertise

##### Contenu des flux

Nous décrivons ici les surcontraintes par rapport aux profils standards indiqués supra. Nous avons également laissé les attributs obligatoires.

Dans toutes les ressources décrites ci-après, les éléments « meta » sont obligatoires (source et profile).

Voir les profils dans la catégorie "liste des profils".

