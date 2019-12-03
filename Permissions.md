La configuration des rôles et des permissions qu'ils accordent se trouve dans le fichier **shiro.ini**, situé au chemin relatif à la racine du projet suivant: `path/to/project/metaphacts-platform/app/config/shiro.ini`

Ce fichier de configuration contient les éléments de configuration des deux catégories suivantes :

* [Utilisateurs](#utilisateurs)
* [Rôles](#rôles)

Plus d'informations à ce sujet se trouvent dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e), notamment dans la section *Security Configuration*. 

## Utilisateurs
La liste des utilisateurs existants dans la plateforme est définie sous la balise [Users]. Il est déconseillé de modifier les la configuration des utilisateurs à la main. La solution préférable est d'utiliser l'interface de modification des utilisateurs existants dans la page *Administration*. Plus d'information sur cette page se trouve dans la section [Administration](https://github.com/SamChaps/researchspace/wiki/Administration) de la documentation usager.

## Rôles
La liste des utilisateurs existants dans la plateforme est définie sous la balise [Roles]. Plus d'information sur les rôles présentement définis se trouve dans la section [Administration](https://github.com/SamChaps/researchspace/wiki/Administration#r%C3%B4les) de la documentation usager. La liste des permissions se trouve dans la [documentation intégrée](https://github.com/SamChaps/researchspace/wiki/Documentation-int%C3%A9gr%C3%A9e) mentionnée ci-haut, à la même section, soit *Security Configuration*.
