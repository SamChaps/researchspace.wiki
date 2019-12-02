Il est possible de supporter plusieurs langues d'affichage grâce à [i18n](https://jknack.github.io/handlebars.java/i18n.html). Afin d'ajouter, de supprimer ou de modifier une langue de la plateforme, il ne suffit que de suivre quelques étapes.

1. Créer un fichier `messages_[langue].properties` (ex. messages_en.properties pour l'anglais et messages_fr.properties pour le français)
    * &nbsp;&nbsp;&nbsp;&nbsp; Il est important que les fichiers .properties soient ouvert et sauvegarder avec l'encodage `Western ISO 8859-1`.

![Nom des fichiers i18n](https://github.com/SamChaps/researchspace/wiki/images/i18n_file_name.jpg)

2. Ajouter les mots clés et leur mot traduits associés au fichier créé précédemment en suivant les conventions des fichiers de type .properties. (ex. `home=Home` pour l’anglais et `home=Accueil` pour le français)
    * &nbsp;&nbsp;&nbsp;&nbsp; Il est important que les fichiers .properties partagent les mêmes mots clés puisque ceux-ci désignent le mot associé dans la langue voulue.

![Contenus des fichiers i18n](https://github.com/SamChaps/researchspace/wiki/images/i18n_file_content.jpg)

3. Placer ensuite les fichiers .properties à la racine du _classpath_ du projet.
    * &nbsp;&nbsp;&nbsp;&nbsp; Dans le cas de Researchspace et Hercules, les fichiers doivent êtres à la racine de `path/to/project/metaphacts-platform/webapp/WEB-INF/classes/` (Voir [messages_fr.properties](https://github.com/SamChaps/researchspace/blob/hercules/metaphacts-platform/webapp/WEB-INF/classes/messages_fr.properties))
4. Les chaînes de caractères de l’application doivent ensuite être remplacés par les mots-clés définis dans les fichiers .properties tel que mentionné à l’étape 2.
    * &nbsp;&nbsp;&nbsp;&nbsp; Il est possible d'utiliser le helper i18n dans les fichiers HTML (.html) à l'aide de la syntaxe suivante : `[[i18n "motClé" locale=(urlParam "preferredLanguage")]]`
![Exemple de code i18n HTML](https://github.com/SamChaps/researchspace/wiki/images/i18n_code_exemple_html.jpg)
    * &nbsp;&nbsp;&nbsp;&nbsp; Il est possible d'utiliser le helper i18n dans les fichiers Handlebars (.hbs) à l'aide de la syntaxe suivante : `{{i18n "motClé" locale=(urlParam "preferredLanguage")}}`
![Exemple de code i18n hbs](https://github.com/SamChaps/researchspace/wiki/images/i18n_code_exemple_hbs.jpg)
    * La précision du _locale_ à l'aide de `urlParam "preferredLanguage"` permet d'utiliser la langue du fureteur web par défaut de l'utilisateur comme langage d'affichage.

        **N. B. :** Due à des limitations de la plateforme, l’utilisation du paramètre `urlParam "preferredLanguage"` ne fonctionne que lorsque celui-ci est employé dans les fichiers HTML. Pour le moment, les fichiers gabarit .hbs ne peuvent supporter qu’une seule langue d’affichage. Voir le problème [Support i18n pour les .hbs #6](https://github.com/SamChaps/researchspace/issues/6).

Afin de permettre le changement de langue, il est possible d’utiliser la balise HTML `mp-user-language-switch` et de préciser les langues d’affichage disponible. Voici un exemple du code ainsi que de l’apparence de menu de sélection de langue : 
![Exemple de code i18n](https://github.com/SamChaps/researchspace/wiki/images/i18n_code_dropdown.jpg)