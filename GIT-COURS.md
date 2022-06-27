# Démarrage rapide

Ce chapitre traite du démarrage rapide avec Git. Nous commencerons par expliquer les bases de la
gestion de version, puis nous parlerons de l’installation de Git sur votre système et finalement du
paramétrage pour commencer à l’utiliser. À la fin de ce chapitre vous devriez en savoir assez pour
comprendre pourquoi on parle beaucoup de Git, pourquoi vous devriez l’utiliser et vous devriez en
avoir une installation prête à l’emploi.

## À propos de la gestion de version

Qu’est-ce que la gestion de version et pourquoi devriez-vous vous en soucier ? Un gestionnaire de
version est un système qui enregistre l’évolution d’un fichier ou d’un ensemble de fichiers au cours
du temps de manière à ce qu’on puisse rappeler une version antérieure d’un fichier à tout moment.
Dans les exemples de ce livre, nous utiliserons des fichiers sources de logiciel comme fichiers sous
gestion de version, bien qu’en réalité on puisse l’utiliser avec pratiquement tous les types de
fichiers d’un ordinateur.
Si vous êtes un dessinateur ou un développeur web, et que vous voulez conserver toutes les
versions d’une image ou d’une mise en page (ce que vous souhaiteriez assurément), un système de
gestion de version (VCS en anglais pour Version Control System) est un outil qu’il est très sage
d’utiliser. Il vous permet de ramener un fichier à un état précédent, de ramener le projet complet à
un état précédent, de visualiser les changements au cours du temps, de voir qui a modifié quelque
chose qui pourrait causer un problème, qui a introduit un problème et quand, et plus encore.
Utiliser un VCS signifie aussi généralement que si vous vous trompez ou que vous perdez des
fichiers, vous pouvez facilement revenir à un état stable. De plus, vous obtenez tous ces avantages
avec peu de travail additionnel.

## Les systèmes de gestion de version locaux

La méthode courante pour la gestion de version est généralement de recopier les fichiers dans un
autre répertoire (peut-être avec un nom incluant la date dans le meilleur des cas). Cette méthode
est la plus courante parce que c’est la plus simple, mais c’est aussi la moins fiable. Il est facile
d’oublier le répertoire dans lequel vous êtes et d’écrire accidentellement dans le mauvais fichier ou
d’écraser des fichiers que vous vouliez conserver.
Pour traiter ce problème, les programmeurs ont développé il y a longtemps des VCS locaux qui
utilisaient une base de données simple pour conserver les modifications d’un fichier.

![Figure1](https://github.com/TICHANE-JM/EntrainementGIT/blob/7878f74c35b6bc2494f3df32c2b1d48ea8de07fe/image/fig1.png)

Un des systèmes les plus populaires était RCS, qui est encore distribué avec de nombreux systèmes
d’exploitation aujourd’hui. Cet outil fonctionne en conservant des ensembles de patchs (c’est-à-dire
la différence entre les fichiers) d’une version à l’autre dans un format spécial sur disque ; il peut
alors restituer l’état de n’importe quel fichier à n’importe quel instant en ajoutant toutes les
différences.

## Les systèmes de gestion de version centralisés

Le problème majeur que les gens rencontrent est qu’ils ont besoin de collaborer avec des
développeurs sur d’autres ordinateurs. Pour traiter ce problème, les systèmes de gestion de version
centralisés (CVCS en anglais pour Centralized Version Control Systems) furent développés. Ces
systèmes tels que CVS, Subversion, et Perforce, mettent en place un serveur central qui contient
tous les fichiers sous gestion de version, et des clients qui peuvent extraire les fichiers de ce dépôt
central. Pendant de nombreuses années, cela a été le standard pour la gestion de version.

![image](https://user-images.githubusercontent.com/107214400/175953433-31ae5c8d-c1b5-44e7-8770-c0e58f72bc2e.png)

