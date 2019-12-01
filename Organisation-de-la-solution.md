## Hierarchie des fichiers

Les fichiers importants au développement de l'application se situe à `/path/to/project/researchspace/app`. La hierarchie de ces fichiers est expliquée dans la documentation de ResearchSpace à l'adresse  [http://localhost:10214/resource/Help:Apps](http://localhost:10214/resource/Help:Apps) lorsque le projet est déployé localement.

## Page de l'application

Les pages de l'applications doivent se situer à `/path/to/project/researchspace/app/data/templates/`. Les noms de pages doivent être sous la forme d'un URI encodé en utilisant l'encodage en pourcent pour les URL. Par exemple, le fichier `http%253A%252F%252Fwww.hercules.gouv.qc.ca%252Fresource%252FStart.html` représente la page qui sera 

Tout d'abord, il est nécessaire de comprendre le principe d'_entitée_. 

Les différentes pages de l'application se séparent entre deux types :
* Les [pages statiques](#page-statique)
* Les [pages gabarits](#page-gabarit)

## Page statique
Les pages statiques sont des pages indépendantes aux entitées. 

## Page gabarit
Les pages gabarits sont des pages qui sont reliés à un certain type d'entité. Avec ces pages, il est possible d'afficher du contenu propre à l'entité puisque que ces pages s'exécutent avec le contexte de l'entités active. Ces pages doivent avoir le . Il est possible de référer à l'entitée courante de la page avec en utilisant `??` dans les requêtes SPARQL et en utilisant `[[this]]` dans les gabarits Handlebars. 