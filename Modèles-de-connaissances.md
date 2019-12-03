Les actions relatives aux modèles de connaissances sont les suivantes : 

* [Création de modèles de connaissances](#création-de-modèles-de-connaissances)
* [Importation/Exportation de modèles de connaissances](#importationexportation-de-modèles-de-connaissances)

## Création de modèles de connaissances
Les modèles de connaissances définissent une abstraction sur les connaissances de l'ontologie en spécifiant des gabarits complexes d'insertion, de sélection et de suppression de données.  

Les modèles de connaissances peuvent être utilisés pour indiquer aux formulaires et aux graphes comment lire et mettre à jour les valeurs atomiques des données liées. En outre, ils peuvent être utilisés pour spécifier certaines contraintes de validation, telles que les types de données, les cardinalités, les choix lors d'une sélection, etc.

Voici un exemple d'un modèle de connaissances propre à l'ontologie de la CIDOC-CRM : 

![modèle de connaissance](https://github.com/SamChaps/researchspace/wiki/images/hercules_modele_connaissances.jpg)

Ce modèle nommé _Produit_ spécifie la façon de manipuler les données relatives à un évènement de production modélisé par l'ontologie de la CIDOC-CRM. Comme il est possible de le voir dans les champs _Insert Pattern_ et _Delete Pattern_, le modèle de connaissances _Produit_ spécifie une insertion des triplets suivants : 

```
$subject <http://www.cidoc-crm.org/cidoc-crm/P108i_was_produced_by> $value . 
$value <http://www.cidoc-crm.org/cidoc-crm/P108_has_produced> $subject .
```
Une relation bidirectionnelle entre l'évènement de production et l'objet produit sera donc effectuée lors de l'utilisation de ce modèle de connaissances dans un graphe ou dans un formulaire.

Il est à noter qu'afin de ne pas compromettre le bon fonctionnement de la fonctionnalité de [création d'entités à partir de graphes](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-donn%C3%A9es-s%C3%A9mantiques#cr%C3%A9ation-dentit%C3%A9s-%C3%A0-partir-de-graphes), les champs _Insert Pattern_, _Select Pattern_ et _Delete Pattern_ des modèles de connaissances doivent nécessairement être définis.

Plus d'informations à ce sujet se trouvent dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section *Data Input / Authoring Components*. 

## Importation/Exportation de modèles de connaissances
La plateforme permet d'importer ou d'exporter les modèles de connaissances présentement définis dans la plateforme. La figure suivante indique les boutons permettant ces actions:
![Importation/Exportation](https://github.com/SamChaps/researchspace/wiki/images/hercules_modeles_connaissances_importation_exportation.jpg)