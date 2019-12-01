# Entrepôt par défaut

# Entrepôt *assets*
Cet entrepôt de données contient toutes les déclaration des [modèles de connaissance]().

# Entrepôt de test
Cet entrepôt de données est utilisé pour entreposer les résultats des tests afin d'éviter de polluer les entrepôts principaux. La configuration suivante devrait être utilisée par défaut:

```
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rep: <http://www.openrdf.org/config/repository#> .
@prefix sail: <http://www.openrdf.org/config/sail#> .
@prefix sr: <http://www.openrdf.org/config/repository/sail#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] a rep:Repository;
  rep:repositoryID "tests";
  rep:repositoryImpl [
      rep:repositoryType "openrdf:SailRepository";
      sr:sailImpl [
          sail:sailType "openrdf:NativeStore"
        ]
    ];
  rdfs:label "testsrepository for platform." .
```
