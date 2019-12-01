Les entrepôts de données peuvent être configurés 
Plus d'information à ce sujet se trouve dans la documentation intégrée à l'adresse [http://localhost:10214/resource/Help:RepositoryManager](http://localhost:10214/resource/Help:RepositoryManager), lorsque le projet est déployé localement.

# Entrepôt par défaut
Cet entrepôt de données contient la majorité des données, notamment les ontologies, les métadonnées et les entités créées. La configuration suivante devrait être utilisée par défaut: 

```
@prefix mph: <http://www.metaphacts.com/ontologies/platform/repository#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rep: <http://www.openrdf.org/config/repository#> .
@prefix sparql: <http://www.openrdf.org/config/repository/sparql#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] a rep:Repository;
  rep:repositoryID "default";
  rep:repositoryImpl [
      mph:quadMode true;
      rep:repositoryType "metaphactory:SPARQLRepository";
      sparql:query-endpoint <http://localhost:10080/blazegraph/sparql>
    ];
  rdfs:label "Default HTTP SPARQL Repository" .

```

# Entrepôt *assets*
Cet entrepôt de données contient toutes les déclaration des [modèles de connaissances](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-mod%C3%A8les-de-connaissance). La configuration suivante devrait être utilisée par défaut:

```
@prefix proxy: <http://www.openrdf.org/config/repository/proxy#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rep: <http://www.openrdf.org/config/repository#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] a rep:Repository;
  rep:repositoryID "assets";
  rep:repositoryImpl [
      rep:repositoryType "openrdf:ProxyRepository";
      proxy:proxiedID "default"
    ];
  rdfs:label "assetsrepository for platform." .
```

Cette configuration indique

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
