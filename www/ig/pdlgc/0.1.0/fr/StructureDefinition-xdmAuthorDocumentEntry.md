# XDM AuthorDocumentEntry - Portabilité des Données LGC v0.1.0

## Modèle logique: XDM AuthorDocumentEntry 

**Utilisations:**

* Utilise ce/t/te Modèle logique: [XDM DocumentEntry](StructureDefinition-xdmDocumentEntry.md)

Vous pouvez également vérifier [les usages dans le FHIR IG Statistics](https://packages2.fhir.org/xig/resource/ans.fr.pdlgc|current/StructureDefinition/StructureDefinition-xdmAuthorDocumentEntry.json)

### Vues formelles du contenu du profil

 [Description des profils, des différentiels, des instantanés et de leurs représentations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tableau différentiel (differential)](#tabs-diff) 
*  [Tableau récapitulatif (snapshot)](#tabs-snap) 
*  [Statistiques/Références](#tabs-summ) 
*  [Tous](#tabs-all) 

Cette structure est dérivée de [XDMAuthor](StructureDefinition-xdmAuthor.md) 

#### Bindings terminologiques

Cette structure est dérivée de [XDMAuthor](StructureDefinition-xdmAuthor.md) 

 **Vue différentielle** 

Cette structure est dérivée de [XDMAuthor](StructureDefinition-xdmAuthor.md) 

 **Vue d'ensembleView** 

#### Bindings terminologiques

Cette structure est dérivée de [XDMAuthor](StructureDefinition-xdmAuthor.md) 

 

Autres représentations du profil : [CSV](../StructureDefinition-xdmAuthorDocumentEntry.csv), [Excel](../StructureDefinition-xdmAuthorDocumentEntry.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "xdmAuthorDocumentEntry",
  "url" : "https://interop.esante.gouv.fr/ig/pdlgc/StructureDefinition/xdmAuthorDocumentEntry",
  "version" : "0.1.0",
  "name" : "XDMAuthorDocumentEntry",
  "title" : "XDM AuthorDocumentEntry",
  "status" : "active",
  "date" : "2026-12-18T11:17:21+00:00",
  "publisher" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
  "contact" : [{
    "name" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
    "telecom" : [{
      "system" : "url",
      "value" : "https://esante.gouv.fr"
    }]
  }],
  "description" : "Modèle logique d'un auteur d'un document\nCette métadonnée représente les personnes physiques et/ou les systèmes (dispositifs, automates, services numériques référencés…) auteurs d’un document. \nL’auteur peut être : \n-  Un professionnel (personne physique) via son logiciel de professionnel, \n- Le patient/usager (personne physique) via Mon espace Santé, \n-  Un système de structure (dispositif, automate, appareil connecté…), ",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "FR",
      "display" : "France (la)"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "AuthorDocumentEntryCDA",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "AuthorDocumentEntryCDA",
    "comment" : "Mapping CDA"
  },
  {
    "identity" : "AuthorDocumentEntryDICOMKOS",
    "uri" : "https://www.dicomstandard.org/",
    "name" : "AuthorDocumentEntryDICOMKOS",
    "comment" : "Mapping DICOM KOS"
  }],
  "kind" : "logical",
  "abstract" : false,
  "type" : "https://interop.esante.gouv.fr/ig/pdlgc/StructureDefinition/xdmAuthorDocumentEntry",
  "baseDefinition" : "https://interop.esante.gouv.fr/ig/pdlgc/StructureDefinition/xdmAuthor|0.1.0",
  "derivation" : "specialization",
  "differential" : {
    "element" : [{
      "id" : "xdmAuthorDocumentEntry",
      "path" : "xdmAuthorDocumentEntry",
      "short" : "XDM AuthorDocumentEntry",
      "definition" : "Modèle logique d'un auteur d'un document\nCette métadonnée représente les personnes physiques et/ou les systèmes (dispositifs, automates, services numériques référencés…) auteurs d’un document. \nL’auteur peut être : \n-  Un professionnel (personne physique) via son logiciel de professionnel, \n- Le patient/usager (personne physique) via Mon espace Santé, \n-  Un système de structure (dispositif, automate, appareil connecté…), ",
      "mapping" : [{
        "identity" : "AuthorDocumentEntryCDA",
        "map" : "Author"
      },
      {
        "identity" : "AuthorDocumentEntryDICOMKOS",
        "map" : "Author"
      }]
    },
    {
      "id" : "xdmAuthorDocumentEntry.institution",
      "path" : "xdmAuthorDocumentEntry.institution",
      "short" : "Cet attribut représente la structure de l’auteur. Pour les documents d’expression personnelle du patient, cette métadonnée est absente."
    },
    {
      "id" : "xdmAuthorDocumentEntry.person[x]",
      "path" : "xdmAuthorDocumentEntry.person[x]",
      "short" : "Cet attribut représente l’auteur (humain ou système) ayant contribué au document. Pour les documents d’expression personnelle du patient, cette métadonnée fait référence au patient."
    },
    {
      "id" : "xdmAuthorDocumentEntry.role",
      "path" : "xdmAuthorDocumentEntry.role",
      "short" : "cette métadonnée représente le rôle joué par l’auteur vis-à-vis du patient lors de la constitution du lot de soumission, c'est-à-dire à quel titre l’auteur est intervenu vis-à-vis du patient (ex : médecin traitant, Responsable de l'admission, Membre de l'équipe de soins, etc.).",
      "mapping" : [{
        "identity" : "AuthorDocumentEntryCDA",
        "map" : "author/functionCode@displayName"
      },
      {
        "identity" : "AuthorDocumentEntryDICOMKOS",
        "map" : "Cet attribut n'a pas besoin d’être alimenté par un élément du DICOM KOS"
      }]
    },
    {
      "id" : "xdmAuthorDocumentEntry.specialty",
      "path" : "xdmAuthorDocumentEntry.specialty",
      "mapping" : [{
        "identity" : "AuthorDocumentEntryCDA",
        "map" : "author/assignedAuthor/code@code"
      },
      {
        "identity" : "AuthorDocumentEntryDICOMKOS",
        "map" : "Cette métadonnée peut ne pas être renseignée dans le cas d’un DICOM KOS.   Si elle contient une valeur, elle devra contenir le code : 'DISPOSITIF' du JDV_J01_XdsAuthorSpecialty_CISIS"
      }]
    }]
  }
}

```
