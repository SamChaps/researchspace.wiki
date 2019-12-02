L'organisation de la solution peut être résumée selon les éléments suivants:

* [Hierarchie des fichiers](#création-de-formulaires)
* [Pages de l'application](#création-dentités)
    * [Espaces de noms](#création-dentités-à-partir-de-formulaires)
    * [Pages statiques](#création-dentités-à-partir-de-graphes)
    * [Pages gabarits](#démo-création-dun-objet-fabriqué-par-lhomme)
## Hierarchie des fichiers

Les fichiers importants au développement de l'application se situe dams le répertoire `/path/to/project/researchspace/app`. La hierarchie de ces fichiers est expliquée dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section *Development and Bundling of "Apps"*.

## Pages de l'application

Les pages de l'application doivent se situer dans le répertoire `/path/to/project/researchspace/app/data/templates/`. Les pages de la plateforment sont séparées en deux types : les [pages statiques](#page-statique) et les [pages gabarits](#page-gabarit). Les noms de pages doivent être sous la forme d'un URI encodé en utilisant l'encodage en pourcent pour les URL. Par exemple, le fichier `http%3A%2F%2Fwww.hercules.gouv.qc.ca%2Fresource%2FStart.html` représente la page qui sera affichée lorsque l'utilisateur accède à l'url `http://www.hercules.gouv.qc.ca/resource/Start.html`. Cette dernière peut aussi être accéder par le url suivant: `http://www.hercules.gouv.qc.ca/resource/:Start.html`. Cela est parce que l'espace de nom vide et celui par défaut sont le même: `http://www.hercules.gouv.qc.ca/resource/`.

### Espaces de noms
La plateforme exploite le concept d'espace de noms afin d'organiser les différentes pages de manière logique et ainsi faciliter la navigation entre les différentes pages. Ces espaces de noms sont définis dans le fichier `/path/to/project/researchspace/app/config/namespaces.prop`. Chaque espace de nom est sous la forme `namespace = url`, où url est le url de base sous lequel toutes les pages de cet espace de nom  se trouvent.

Les espaces de noms agissent comme des préfixes qui peuvent être réutilisés lors du développement de pages subséquentes afin de faciliter la navigation vers d'autres pages. Ainsi, étant donné un espace de nom `Forms`, qui a le url `http://www.hercules.gouv.qc.ca/resource/Forms/`, la page `Creation` qui fait partie de ce dernier, peut être accédée par le url préfixé `Forms:Creation`. Conséquemment, le fichier qui définit cette page doit donc avoir le nom suivant: `http%3A%2F%2Fwww.hercules.gouv.qc.ca%2Fresource%2FForms%2FCreation.html`. Pour ce qui est des pages qui font partie de l'espace de nom vide, défini par ` = http://www.hercules.gouv.qc.ca/resource/` dans le fichier `namespaces.prop` mentionné plus tôt, elles peuvent être accédées par la syntaxe suivante `:PageName`. 

### Pages statiques
Les pages statiques sont des pages indépendantes aux entités. Plus d'informations à ce sujet se trouvent dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section _Template vs. Application Pages: Understanding the Difference_.

### Pages gabarits
Les pages gabarits sont des pages qui sont reliés à un certain type d'entité. Avec ces pages, il est possible d'afficher du contenu propre à l'entité puisque que ces pages s'exécutent avec le contexte de l'entités active. Il est possible de référer à l'entité courante de la page avec en utilisant `??` dans les requêtes SPARQL et en utilisant `[[this]]` dans les gabarits Handlebars. Plus d'informations à ce sujet se trouvent dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section _Template vs. Application Pages: Understanding the Difference_, ainsi que les sections sur l'utilisation de gabarits _Backend Templating with Handlebars.java_ et _Frontend Templating with Handlebars.js_.