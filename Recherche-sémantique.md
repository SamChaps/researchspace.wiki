La documentation exhaustive de la recherche sémantique se trouve dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section _Semantic Search Framework_.

La page actuelle de recherche sémantique, accessible par la page _Tableau de bord_ comme indiquée dans la section [Recherche d'entités par conditions sémantiques](https://github.com/SamChaps/researchspace/wiki/Recherche-d'entit%C3%A9s#recherche-dentit%C3%A9s-par-conditions-s%C3%A9mantiques) de la documentation usager, est implémentée dans le fichier suivant `researchspace\app\data\templates\http%3A%2F%2Fwww.hercules.gouv.qc.ca%2Fresource%2FSemanticSearch.html`. Les catégories, les relations et les profiles de recherche sont tous explicitement définis à l'intérieur du code et ne présente aucune évolutivité ni adaptabilité aux données. Néanmoins, bien que ces configurations soient fixes, elles offrent un portrait sommaire des possibilités de la recherche sémantique.

Le fichier `researchspace\app\data\templates\http%3A%2F%2Fwww.hercules.gouv.qc.ca%2Fresource%2FSearch.html` provenant de la solution de Researchspace démontre la possibilité d'utiliser des métadonnées pour améliorer l'évolutivité de la recherche sémantique en populant les profiles de recherche par un appel SPARQL. Par contre, pour l'instant, l'intégration de cette page n'a pas été réalisée.



