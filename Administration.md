# Gestion des utilisateurs et des permissions
Dans l'onglet Sécurité de la page d'administration, il est possible de gérer les utilisateurs ainsi que leurs rôles définissant leur permission. Voici une suite d'images identifiant comment y accéder :
![bouton administration](https://github.com/SamChaps/researchspace/wiki/images/hercules_bouton_administration.jpg)

![bouton sécurité](https://github.com/SamChaps/researchspace/wiki/images/hercules_bouton_securite.jpg)

## Liste des utilisateurs
La page Sécurité permet de visualiser la liste des utilisateurs de la plateformes, leurs rôles, ainsi que les permissions associées à leurs rôles, dans les colonnes *User Principal*, *Roles* et *Permissions* respectivement. La figure suivante illustre ce tableau:
![liste utilisateurs](https://github.com/SamChaps/researchspace/wiki/images/hercules_liste_utilisateurs.jpg)

## Création utilisateurs
Si aucun utilisateur n'est sélectionné dans la liste montrée ci-haut, il est alors possible d'en créer un nouveau à l'aide du menu suivant situé plus bas sur la page:
![création utilisateurs](https://github.com/SamChaps/researchspace/wiki/images/hercules_creation_utilisateur.jpg)

## Gestion des utilisateurs
Cependant, si un utilisateur est sélectionné, il est alors possible de modifier son mot de passe, ses rôles, ou bien le supprimer. La figure suivante illustre le menu de gestion d'un utilisateur pour l'utilisateur sélectionné *admin*:
![création utilisateurs](https://github.com/SamChaps/researchspace/wiki/images/hercules_gestion_utilisateurs.jpg)

## Rôles
Les rôles présentement définis sont *admin*, *user* et *anon*.
### Rôle *admin*
Ce rôle est le rôle d'administrateur, ayant le plus haut niveau de permission. Il accorde la permission de tout faire et tout visionner.

### Rôle *user*
Ce rôle devrait être attribué aux autres utilisateurs de la plateforme. Ce rôle accorde la permission de lecture des données, de modification des données ainsi qu'un accès restreint aux pages qui ne relève pas de l'administration.

### Rôle *anon*
Ce rôle est attribué à tout utilisateur accédant à la plateforme sans s'être préalablement authentifié. Ces derniers ont donc accès aux pages qui relève pas de l'administration, notamment la page principale et le endpoint *SPARQL*. Ce rôle n'accorde que des droits d'écriture, mais pas de lecture. Les utilisateurs anonymes peuvent donc faire des requêtes et visionner les données mais ne peuvent en aucun cas les modifier.

### Modification des rôles
Il est possible d'ajouter des rôles ou bien d'en modifier des existants en modifiant la configuration de la plateforme. Cet aspect de la configuration est détaillé dans la section [Accès et Permissions](https://github.com/SamChaps/researchspace/wiki/Acc%C3%A8s-et-permissions) de la documentation développeur.