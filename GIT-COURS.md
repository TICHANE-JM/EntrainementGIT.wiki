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




