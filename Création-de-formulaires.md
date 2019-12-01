# Outil de création de formulaires
Un outil a été développé afin de faciliter la création de formulaires sans devoir développer un formulaire sous format *HTML*. Les détails de son utilisation sont détaillés la section [Création de formulaires](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-donn%C3%A9es-s%C3%A9mantiques#cr%C3%A9ation-de-formulaires) de la documentation usager.

## Représentation d'un formulaire
Lorsqu'un formulaire est créé par l'[outil de création de formulaires](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-donn%C3%A9es-s%C3%A9mantiques#cr%C3%A9ation-de-formulaires), l'ontologie de métadonnées *Hercules Meta* située dans le répertoire relatif à la racine du projet: `path/to/project/researchspace/ontologies/hercules_meta.owl` est utilisée pour générer une représentation du formulaire. Cette représentation est sous forme de graphe lié formé de triplets RDF et est sauvegardée dans l'entrepôt *blazegraph* par défaut.

## Création du formulaire
La création des métadonnées pour représenter le formulaire se fait en 2 étapes. Tout d'abord, l'utilisateur doit spécifier le nom du formulaire ainsi que la classe de l'entité principale à créer par ce formulaire. Cette étape se fait sur la page `path/to/project/researchspace/app/data/templates/Template%3Ahttp%3A%2F%2Fhercules.gouv.qc.ca%2Fontology%2Fmeta%2FForm.html`. Les classes proposées sont toutes les classes de type `owl:class`, sauf celles ont un IRI commençant par `http://hercules.gouv.qc.ca/ontology/meta/`. L'entité de métadonnées du formulaire est créée lorsque l'utilisateur clique sur suivant.

Ensuite, l'utilisateur doit ajouter des champs d'entrées au formulaire. Les types d'entrées possibles sont ceux détaillés dans la section [Semantic Form]() documentation intégrée, sauf le *Composite Input* et le *Form Switch Input*. La section [Limitations]() détaille la raison de cette décision. 


## Affichage d'un formulaire
Une fois généré, un [gabarit](https://github.com/SamChaps/researchspace/wiki/Organisation-de-la-solution#gabarit-dentit%C3%A9es) pour les entités de type *Form*, une classe de l'ontologie de métadonnée discutée ci-haut, est utilisé pour afficher le formulaire. Ce *Template*, `path/to/project/researchspace/app/data/templates/http%3A%2F%2Fwww.hercules.gouv.qc.ca%2Fresource%2FForms%2FCreation.html`, fait usage de `semantic-query` afin de récupérer toutes les métadonnées du formulaires, et d'afficher les champs d'entrée du formulaire correctement selon la représentation générée du formulaire.

# Création de formulaire manuelle par *HTML*