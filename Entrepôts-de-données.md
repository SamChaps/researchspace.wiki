Initialement, les trois entrepôts suivants sont définis:
* [Entrepôt par défaut](#entrepôt-par-défaut)
* [Entrepôt _assets_](#entrepôt-assets) 
* [Entrepôt de test](#entrepôt-de-test) 

Ces entrepôts de données peuvent être configurés par le biais de l'interface utilisateur. L'image suivante indique comment y parvenir :
![Entrepôts de données](https://github.com/SamChaps/researchspace/wiki/images/hercules_administration_entrepot_de_donnees.jpg)
 
Plus d'informations à ce sujet se trouvent dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section *Data Repositories Configuration*

## Entrepôt par défaut
Cet entrepôt de données contient la majorité des données, notamment les ontologies, les métadonnées et les entités créées. La configuration suivante peut être utilisée: 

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

## Entrepôt *assets*
Cet entrepôt de données contient toutes les déclarations des [modèles de connaissances](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-mod%C3%A8les-de-connaissance). La configuration suivante peut être utilisée:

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

Cette configuration indique que l'entrepôt de données *assets* réfère à l'entrepôt de données par défaut. Ainsi, toutes requêtes à cet entrepôt de données, soit par le point d'accès SPARQL où un `semantic-context`, seront plutôt faites contre l'entrepôt de données par défaut. Il pourrait être préférable de séparer ces deux entrepôts afin de garder les [modèles de connaissances](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-mod%C3%A8les-de-connaissance) séparés du reste des données. Il est à noter qu'un tel changement nécessiterait d'apporter des changements à l'[outil de création de formulaires](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-formulaires), qui fait des requêtes contre l'entrepôt par défaut pour aller récupérer les [modèles de connaissances](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-mod%C3%A8les-de-connaissance).

## Entrepôt de test
Cet entrepôt de données est utilisé pour entreposer les résultats des tests afin d'éviter de polluer les entrepôts principaux. La configuration suivante peut être utilisée:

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
