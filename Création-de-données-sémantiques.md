La création de données sémantiques n’a jamais été aussi facile qu’avec Hercules. En effet, la plateforme est munie des outils de création de données suivante : 

* [Création de formulaires](#création-de-formulaires)
* [Création d'entités](#création-dentités)
    * [Création d'entités à partir de formulaires](#création-dentités-à-partir-de-formulaires)
    * [Démo : Création d’un objet fabriqué par l’homme](#démo-création-dun-objet-fabriqué-par-lhomme)
    * [Création d'entités à partir de graphes](#création-dentités-à-partir-de-graphes)

## Création de formulaires
Une fois connecté avec votre compte utilisateur préférer, dirigez-vous dans le [tableau de bord](https://github.com/SamChaps/researchspace/wiki/Navigation#Tableau-de-bord) à l'aide de la [barre de navigation](https://github.com/SamChaps/researchspace/wiki/Navigation#Barre-de-navigation). Sur la page du tableau de bord, sélectionner, sous l’onglet Création et modification, Formulaires. 

![Création de formulaires](https://github.com/SamChaps/researchspace/wiki/images/hercules_creation_de_formulaires.jpg)

De cet endroit, vous pourrez consulter les formulaires existants ou en créer des nouveaux grâce au bouton _Création d'un nouveau formulaire_.

![Création d'un nouveau formulaire](https://github.com/SamChaps/researchspace/wiki/images/hercules_formulaire_creation_dun_nouveau_formulaire.jpg)

Il est ensuite obligatoire de donner un nom au formulaire à créer et de préciser le type de l’entité que créera le formulaire. Évidemment, la sélection d’un type nécessite au préalable d’avoir importé une ontologie. Une fois les champs remplis, appuyer sur le bouton _Suivant_. 

![Sélection du nom du formulaire et du type d’entité à créer](https://github.com/SamChaps/researchspace/wiki/images/hercules_formulaire_creation.jpg)

La page Définition des champs d’entrée du formulaire permet ensuite de préciser les champs que contiendra ledit formulaire. Une variété de choix de champ d’entrée sont disponibles, parmi ceux-ci l’on retrouve l’entrée textuelle, l’entrée de sélection, l’entrée de date, l’entrée de liste de choix ainsi que l’entrée de case à cocher. Il est aussi nécessaire d’expliciter, pour chaque entrée, le modèle de connaissance liant l’entité créer par le formulaire à l’entrée. Voici un exemple :

![Création des champs](https://github.com/SamChaps/researchspace/wiki/images/hercules_formulaire_creation_des_champs.jpg)

Une fois le bouton _Créer_ appuyé, vous serez en mesure de consulter le formulaire créé. La page _Formulaires_ affichera maintenant le nouveau formulaire que vous venez de créer.

![Confirmation de création](https://github.com/SamChaps/researchspace/wiki/images/hercules_formulaire_confirmation_creation.jpg)

**N. B. :** Cette fonctionnalité est un outil permettant la création de formulaires de façon simple sans faire intervenir du développement. Il est aussi possible de faire de la création de formulaires supportant des cas plus complexes à l’aide de HTML, voir la [documentation développeur](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-formulaires#cr%C3%A9ation-manuelle-de-formulaire-par-html). 

## Création d'entités
La section suivante détaillera la création d’entités à partir de formulaires ainsi que par graphes. Les deux méthodes nécessitent évidemment d’être connecté avec un compte utilisateurs permettant l’ajout de données.

### Création d'entités à partir de formulaires
Une fois connecté avec votre compte utilisateur préférer, dirigez-vous dans le [tableau de bord](https://github.com/SamChaps/researchspace/wiki/Navigation#Tableau-de-bord) à l'aide de la [barre de navigation](https://github.com/SamChaps/researchspace/wiki/Navigation#Barre-de-navigation). Sur la page du tableau de bord, sélectionner, sous l’onglet Création et modification, _Formulaires_. Ensuite, sélectionner le formulaire à utiliser dans le but de créer l’entité désirée. À des fins de simplicité, l’exemple ci-dessous utilisera le formulaire créé dans l’exemple précédent.

![Selection du formulaire](https://github.com/SamChaps/researchspace/wiki/images/hercules_formulaire_confirmation_creation.jpg)

Une fois dans le formulaire, vous n'avez qu'à compléter les champs requis afin de procéder à la création de l'entité voulue. Sélectionner _Créer_ afin de confirmer la création.

![Création d’une entité](https://github.com/SamChaps/researchspace/wiki/images/hercules_creation_de_donnees_marteau.jpg)

Une fois confirmé, vous serez redirigé vers l’entité en question dans le but de permettre sa visualisation.

![Exemple de marteau créé](https://github.com/SamChaps/researchspace/wiki/images/hercules_creation_de_donnees_marteau_exemple.jpg)

L'onglet Démo permet d'explorer certaines des fonctionnalités disponible par la plateforme Hercules sans nécessairement avoir besoins d'être connecté à une compte. Pour le moment, seule la création d’un objet fabriqué par l’homme est accessible sous l’onglet Démo.

### Démo : Création d’un objet fabriqué par l’homme
Cette fonctionnalité démontre la capacité qu’à la plateforme à utiliser des formulaires afin de simplifier l’entrée de données. En effet, grâce à ce formulaire, il est possible de créer une instance d’un objet fabriqué par l’homme (Man-Made Object). Il ne suffit que de compléter les champs demandés par le formulaire afin de créer une entité. Deux onglets sont disponibles permettant une saisie personnalisée ; 

L’onglet _Informations générales_ permet de saisir les informations de base concernant.

![Démo onglet Informations générales](https://github.com/SamChaps/researchspace/wiki/images/hercules_demo_formulaire_informations_generales.jpg)

L’onglet _Composant_, quant à elle, permet l’ajout de composantes formant l’objet.

![Démo onglet Composant](https://github.com/SamChaps/researchspace/wiki/images/hercules_demo_formulaire_composantes.jpg)

Les captures d’écrans ci-dessus démontrent une utilisation possible de cette fonctionnalité en ajoutant une hachette historique fictive.

### Création d'entités à partir de graphes

Une fois connecté avec votre compte utilisateur préférer, dirigez-vous dans le [tableau de bord](https://github.com/SamChaps/researchspace/wiki/Navigation#Tableau-de-bord) à l'aide de la [barre de navigation](https://github.com/SamChaps/researchspace/wiki/Navigation#Barre-de-navigation). Sur la page du tableau de bord, sélectionner, sous l’onglet Création et modification, _Graphes_.

![Tableau de bord, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/0.png)

Afin d'illustrer la création d'entités à partir de graphes, l'exemple suivant présentera la création d'une entité `Hache` de type `Chose matérielle` étant composé d'une `Tête` et d'un `Manche` étant toutes deux des entités de type `Chose matérielle`. Cette page a été conçu pour cette example, mais pourrait être généralisée, voir la page [Création de données par graphe](https://github.com/SamChaps/researchspace/wiki/Cr%C3%A9ation-de-donn%C3%A9es-par-graphe).
 
Pour commencer la création d'une nouvelle entité, il suffit de cliquer sur le `+` se situant à droite du type de l'entité à créer.

![Création d'une nouvelle entité, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/1.png)

Pour finaliser la création la nouvelle entité, il suffit de remplir le formulaire comprenant ici que le label. Pour l'exemple, cette entité sera la `Hache`.

![Création d'une nouvelle entité, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/2.png)

Pour commencer l'ajout d'un nouveau lien vers une nouvelle entité, il suffit de cliquer sur l'icône :electric_plug: et de glisser le curseur vers l'emplacement de la nouvelle entité.

![Ajout d'un nouveau lien vers une nouvelle entité, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/3.png)

Pour finaliser l'ajout du nouveau lien, il suffit de remplir le formulaire comprenant ici que le type de l'entité et le type du lien.

![Ajout d'un nouveau lien vers une nouvelle entité, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/4.png)

Pour finaliser la création de la nouvelle entité, il suffit de remplir le formulaire comprenant ici que le label. Pour l'exemple, cette entité sera la `Tête`.

![Ajout d'un nouveau lien vers une nouvelle entité, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/5.png)

Pour commencer l'ajout d'un nouveau lien vers une entité existente, il suffit de cliquer sur l'icône :electric_plug: et de glisser le curseur vers l'emplacement de l'entité existente.

![Ajout d'un nouveau lien vers une entité existente, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/6.png)

Pour finaliser l'ajout du nouveau lien, il suffit de remplir le formulaire comprenant ici que le type du lien.

![Ajout d'un nouveau lien vers une entité existente, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/7.png)

Pour conclure l'exemple, en suivant les mêmes étapes, l'entité `Manche` sera créée. Lors que le travail est teminé, toutes les données doivent être sauvegardé en cliquant sur le bouton correspondant.

![Sauvegarde, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/9.png)

Maintenant, sur la page de la nouvelle entité créée `Hache`, il est possible de voir les nouveaux liens créés. 

![Nouvelle entité créée, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/10.png)

De plus, sur la page de _Graphes_, il est possible d'utiliser des entités existentes en cliquant sur le type de l'entité et en la glissant à partir de la section des instances vers la zone de travail.

![Utilisation d'entités existentes, Graphes](https://github.com/SamChaps/researchspace/wiki/images/authoring_diagram/11.png)