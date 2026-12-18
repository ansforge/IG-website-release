# JDVTypeCodeEtenduPortabilite - Portabilité des Données LGC v0.1.0

## ValueSet: JDVTypeCodeEtenduPortabilite 

 **References** 

* [XDM DocumentEntry](StructureDefinition-xdmDocumentEntry.md)

### Définition logique (CLD)

 

### Expansion

-------

 [Description du (des) tableau(x) ci-dessus](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "JDV-TypeCode-Etendu-Portabilite",
  "url" : "https://interop.esante.gouv.fr/ig/pdlgc/ValueSet/JDV-TypeCode-Etendu-Portabilite",
  "version" : "0.1.0",
  "name" : "JDVTypeCodeEtenduPortabilite",
  "title" : "JDVTypeCodeEtenduPortabilite",
  "status" : "draft",
  "date" : "2026-12-18T11:17:21+00:00",
  "publisher" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
  "contact" : [{
    "name" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
    "telecom" : [{
      "system" : "url",
      "value" : "https://esante.gouv.fr"
    }]
  }],
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "FR",
      "display" : "France (la)"
    }]
  }],
  "compose" : {
    "include" : [{
      "valueSet" : ["https://mos.esante.gouv.fr/NOS/JDV_J07-XdsTypeCode-CISIS/FHIR/JDV-J07-XdsTypeCode-CISIS|20261102120000"]
    },
    {
      "system" : "https://smt.esante.gouv.fr/fhir/CodeSystem/terminologie-cisis",
      "version" : "202609211638",
      "concept" : [{
        "code" : "GEN-092.08.08",
        "display" : "Autre document"
      }]
    }]
  }
}

```
