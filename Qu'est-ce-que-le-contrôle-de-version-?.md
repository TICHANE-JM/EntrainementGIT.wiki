# Comment le contrôle de version permet aux équipes DevOps et de développement ultra performantes de prospérer.

Le contrôle de version, également appelé contrôle de source, désigne la pratique consistant à suivre et à gérer les changements apportés au code d'un logiciel. Les systèmes de contrôle de version sont des outils logiciels qui permettent aux équipes de développement de gérer les changements apportés au code source au fil du temps. Avec l'accélération des environnements de développement, les systèmes de contrôle de version aident les équipes de développement à travailler plus rapidement et plus intelligemment. Ils sont particulièrement utiles pour les équipes **DevOps**, car ils leur permettent de réduire le temps de développement et d'assurer le succès des déploiements.

Les logiciels de contrôle de version gardent une trace de chaque changement apporté au code dans un type spécial de base de données. Si une erreur est commise, les développeurs peuvent revenir en arrière et comparer les versions antérieures du code, ce qui leur permet de corriger l'erreur tout en minimisant les perturbations pour tous les membres de l'équipe.

Pour la plupart des projets de développement, le code source est comme les joyaux de la couronne : un bien précieux dont la valeur doit être protégée. Pour la plupart des équipes de développement, le code source est un dépôt de connaissances et d'explications inestimable sur le domaine du problème, que les développeurs ont rassemblées et affinées en déployant des efforts minutieux. Le contrôle de version protège le code source à la fois contre les catastrophes et contre les dégradations occasionnelles dues aux erreurs humaines et aux conséquences imprévues.

Les développeurs qui travaillent en équipe écrivent continuellement du nouveau code source et modifient le code source existant. Le code d'un projet, d'une app ou d'un composant logiciel est généralement organisé en une structure de dossiers ou « arborescence de fichiers ». Un développeur de l'équipe peut travailler sur une nouvelle fonctionnalité, tandis qu'un autre corrige un bug sans rapport en changeant le code. Chaque développeur peut apporter ses changements dans plusieurs parties de l'arborescence de fichiers.

Le contrôle de version aide les équipes à résoudre ce genre de problèmes, en suivant chaque changement individuel de chaque contributeur et en aidant à prévenir les conflits entre les tâches concomitantes. Les changements apportés à une partie du logiciel peuvent être incompatibles avec ceux apportés par un autre développeur travaillant en même temps. Ce type de problème doit être identifié et résolu de manière ordonnée sans bloquer le travail du reste de l'équipe. En outre, dans tout projet de développement, le moindre changement peut introduire de nouveaux bugs, et un nouveau logiciel ne peut être considéré comme fiable tant qu'il n'a pas été testé. Les tests et le développement se poursuivent donc en parallèle jusqu'à ce qu'une nouvelle version soit prête.

Un bon logiciel de contrôle de version prend en charge le workflow préféré d'un développeur sans imposer une méthode de travail particulière. Idéalement, il fonctionne également sur n'importe quelle plateforme, plutôt que de dicter aux développeurs le système d'exploitation ou la chaîne d'outils qu'ils doivent utiliser. Les bons systèmes de contrôle de version facilitent un flux continu de changements du code plutôt que le verrouillage des fichiers. En effet, ce mécanisme est frustrant et maladroit, car il donne le feu vert à un développeur tout en bloquant l'avancement des autres.

Les équipes de développement qui n'utilisent aucune forme de contrôle de version se heurtent souvent à des problèmes tels que le fait de ne pas savoir quels changements ont été mis à la disposition des utilisateurs ou l'apport de changements incompatibles entre deux éléments indépendants, qui doivent alors être minutieusement démêlés et retravaillés. Vous êtes un développeur et vous n'avez jamais utilisé le contrôle de version ? Vous avez peut-être déjà ajouté des versions à vos fichiers, avec des suffixes comme « final » ou « dernier », puis vous vous êtes par la suite retrouvé avec une nouvelle version finale ? Ou bien vous avez commenté des blocs de code parce que vous vouliez désactiver certaines fonctionnalités sans supprimer du code, par peur d'en avoir besoin ultérieurement ? Le contrôle de version est une solution à ces problèmes.

De nos jours, les logiciels de contrôle de version constituent un élément essentiel des pratiques professionnelles de toute équipe de développement moderne. Les développeurs individuels, qui sont habitués à travailler avec un système de contrôle de version performant au sein de leurs équipes, reconnaissent généralement la valeur incroyable que le contrôle de version leur procure, même sur de petits projets en solo. Une fois habitués aux puissants avantages des systèmes de contrôle de version, de nombreux développeurs n'envisageraient pas de travailler sans eux, même pour des projets non liés au développement.

## Avantages des systèmes de contrôle de version

Le contrôle de version est une bonne pratique pour les équipes **DevOps** et de développement ultra performantes. Il permet également aux développeurs d'aller plus vite et aux équipes de développement de rester efficaces et agiles à mesure qu'elles s'agrandissent et incluent davantage de développeurs.

Les systèmes de contrôle de version (VCS) ont connu de grandes améliorations au cours des dernières décennies, et certains sont meilleurs que d'autres. Les VCS sont parfois connus sous le nom d'outils de gestion du code source (SCM) ou de systèmes de contrôle des révisions (RCS). Git est l'un des outils VCS les plus populaires utilisés aujourd'hui. Git est un VCS distribué, une catégorie connue sous le nom de DVCS, dont nous parlerons plus loin. Comme beaucoup des systèmes VCS les plus populaires d'aujourd'hui, Git est gratuit et open source. Quels que soient la désignation ou le système utilisé, voici les principaux avantages que vous devez attendre du contrôle de version.

1. Un historique complet des changements à long terme de chaque fichier. Autrement dit, le moindre changement effectué par de nombreuses personnes au fil des ans. Les changements comprennent la création et la suppression de fichiers, ainsi que l'édition de leur contenu. Les différents outils VCS se distinguent par la manière dont ils gèrent le renommage et le déplacement des fichiers. Cet historique doit également comprendre l'auteur, la date et des notes écrites sur l'objet de chaque changement. Le fait de disposer de l'historique complet permet de revenir aux versions précédentes pour aider à l'analyse des causes profondes des bugs, ce qui est crucial lorsqu'il est question de corriger des problèmes dans les anciennes versions d'un logiciel. Si des développeurs travaillent activement sur le logiciel, presque toute version du logiciel peut être considérée comme « ancienne ».

2. Branching et merges. Le fait que les membres d'une équipe travaillent simultanément est une évidence, mais il peut être intéressant pour les personnes autonomes de pouvoir travailler sur des flux de changements indépendants. La création d'une « branche » dans des outils VCS permet de garder plusieurs flux de travail indépendants les uns des autres, tout en offrant la possibilité de merger ces tâches, ce qui permet aux développeurs de vérifier que les changements sur les différentes branches n'entrent pas en conflit. De nombreuses équipes de développement adoptent une pratique de branching pour chaque fonctionnalité et/ou pour chaque version. Il existe de nombreux workflows différents parmi lesquels les équipes peuvent choisir lorsqu'elles décident d'utiliser les installations de branching et de merges dans des outils VCS.

3. Traçabilité. Pouvoir retracer chaque changement apporté au logiciel et le connecter à des logiciels de gestion de projet et de suivi des bugs comme **Jira**, et être capable d'annoter chaque changement avec un message décrivant son but peut contribuer entre autres à l'analyse des causes profondes et à d'autres analyses forensiques. Avoir sous la main l'historique annoté du code pendant sa lecture, essayer de comprendre ce qu'il fait et pourquoi il est ainsi conçu peut permettre aux développeurs d'apporter des changements appropriés et harmonieux, en accord avec le design prévu du système. Cela peut être particulièrement important pour travailler efficacement avec le code existant et pour permettre aux développeurs d'estimer les futures tâches avec précision.

S'il est possible de développer des logiciels sans utiliser de contrôle de version, cela expose le projet à un risque énorme, qu'il ne serait conseillé à aucune équipe professionnelle de prendre. La question n'est donc pas de savoir s'il faut utiliser le contrôle de version, mais quel système de contrôle de version utiliser.

Le choix est vaste, mais nous allons ici nous concentrer sur un seul outil, Git.

##  Gestion des codes sources

La gestion du code source (SCM) est utilisée pour suivre les modifications apportées à un référentiel de code source. SCM suit un historique des modifications apportées à une base de code et aide à résoudre les conflits lors de la fusion des mises à jour de plusieurs contributeurs. SCM est également synonyme de contrôle de version. 

À mesure que les projets logiciels augmentent en lignes de code et en nombre de contributeurs, les coûts des frais généraux de communication et la complexité de la gestion augmentent également. SCM est un outil essentiel pour alléger la pression organisationnelle des coûts de développement croissants.

### Introduction

Ce tutoriel aborde diverses méthodes de réécriture et de modification de l'historique Git. Git utilise plusieurs méthodes différentes pour enregistrer les changements. Nous aborderons les atouts et les faiblesses de chacune d'elles, et nous expliquerons comment les utiliser. Ce tutoriel développe certaines des raisons les plus courantes pour lesquelles les instantanés commités sont écrasés et vous explique comment éviter les pièges associés à cette opération.

La principale tâche de Git est de s'assurer que vous ne perdiez jamais un changement commité. Git est également conçu pour vous donner le contrôle total de votre workflow de développement. Il vous permet notamment de définir avec exactitude l'apparence de votre historique de projet, mais il crée également des conditions pouvant entraîner la perte de commits. Git fournit ses commandes de réécriture de l'historique en se dégageant de toute responsabilité en cas de perte de contenu découlant de leur utilisation.

Git comprend plusieurs mécanismes de stockage de l'historique et d'enregistrement des changements, parmi lesquels : commit `--amend`, `git rebase` et `git reflog`. Ces options permettent de personnaliser le _workflow_. À l'issue de ce tutoriel, vous maîtriserez des commandes qui vous permettront de restructurer vos commits Git et vous serez en mesure d'éviter les pièges courants lors de la réécriture de l'historique.

Ce mécanisme fondamental de prévention des conflits a pour effet secondaire de fournir une communication passive à l'équipe de développement. L'équipe peut alors surveiller et discuter des travaux en cours que le SCM surveille. Le SCM suit un historique complet des modifications apportées à la base de code. Cela permet aux développeurs d'examiner et de réviser les modifications susceptibles d'avoir introduit des bogues ou des régressions.

### Ne pas modifier les commits publics

Les commits modifiés sont en réalité des commits entièrement nouveaux. Les anciens commits ne se trouveront plus dans votre branche actuelle. Les conséquences associées sont les mêmes que pour la réinitialisation d'un instantané public. Évitez de modifier un commit sur lequel repose le travail d'autres développeurs. Cette situation est déroutante, et il est difficile de revenir en arrière.

Pour modifier des commits plus anciens ou plusieurs commits, vous pouvez utiliser `git rebase` afin de combiner une séquence de commits dans un nouveau commit de base. Dans le mode standard, `git rebase` vous permet de réécrire l'historique, c'est-à-dire d'appliquer automatiquement des commits de votre branche de travail actuelle à l'élément HEAD de la branche transmise. Puisque vos nouveaux commits vont remplacer les anciens, il est important de ne pas utiliser `git rebase` sur des commits publics. Sinon, votre historique de projet disparaîtra.

Durant un rebase, la commande edit ou `e` interrompt la lecture du rebase à ce commit, ce qui vous permet d'apporter des changements supplémentaires avec `git commit --amend`. Git interrompt la lecture et affiche le message suivant .

### Messages multiples

* **Squasher des commits pour nettoyer l'historique**
Notez que les commits modifiés à l'aide d'une commande rebase possèdent un ID différent des commits d'origine. Les commits marqués d'une coche recevront un nouvel ID si les commits précédents ont été réécrits.
* **Récapitulatif**
git rebase vous donne la possibilité de modifier votre historique, alors que le rebase interactif vous permet de le faire sans laisser de traces. Vous avez ainsi la liberté de faire des erreurs, de les corriger et d'affiner votre travail tout en conservant un historique de projet propre et linéaire.
* **Le filet de sécurité : git reflog**
Les journaux de référence ou reflogs constituent un mécanisme utilisé par Git pour enregistrer les mises à jour appliquées aux pointes des branches et à d'autres références de commit. Le reflog vous permet de revenir sur les commits même s'ils ne sont pas référencés par une branche ou un tag. Une fois l'historique réécrit, le reflog contient des informations sur l'ancien état des branches et vous permet d'y revenir si nécessaire. À chaque mise à jour de la pointe de votre branche quelle qu'en soit la raison (en changeant de branche, en faisant un pull de nouveaux changements, en réécrivant l'historique ou simplement en ajoutant de nouveaux commits), une nouvelle entrée est ajoutée au reflog. Dans cette section, nous verrons brièvement la commande `git reflog` et nous étudierons quelques cas d'usage courants.
* **Utilisation**
Cette commande affiche le reflog pour le dépôt local
* **Exemple**
Pour comprendre `git reflog`, nous allons étudier un exemple concret.
* **Convenez d'un flux de travail**
Par défaut, les SCM proposent des modes de contribution de forme très libre. Il est important que les équipes établissent des modèles de collaboration partagés. Les flux de travail SCM établissent des modèles et des processus pour fusionner des branches. Si une équipe n'est pas d'accord sur un flux de travail partagé, cela peut entraîner une surcharge de communication inefficace au moment de fusionner les branches.

### Résumé
nous avons vu plusieurs méthodes pour modifier l'historique et annuler des changements dans Git. Nous avons étudié le processus git rebase dans les grandes lignes. Voici les enseignements clés : 
* Vous disposez de plusieurs méthodes pour réécrire l'historique avec Git.
* Utilisez `git commit --amend` pour modifier votre dernier message de log.
* Utilisez `git commit --amend` pour apporter des changements au dernier commit.
* Utilisez `git rebase` pour combiner des commits et modifier l'historique d'une branche.
* À l'inverse d'une commande git rebase standard, `git rebase -i` vous offre un contrôle plus fin sur les changements apportés à l'historique.

## Qu'est ce que GIT

Git est de loin le système de contrôle de version le plus largement utilisé aujourd'hui. Git est un projet open source avancé, qui est activement maintenu. À l'origine, il a été développé en 2005 par Linus Torvalds, le créateur bien connu du noyau du système d'exploitation Linux. De plus en plus de projets logiciels reposent sur Git pour le contrôle de version, y compris des projets commerciaux et en open source. Les développeurs qui travaillent avec Git sont bien représentés dans le pool de talents disponible, et la solution fonctionne bien sur une vaste gamme de systèmes d'exploitation et d'environnements de développement intégrés (IDE).

Par sa structure décentralisée, Git illustre parfaitement ce qu'est un système de contrôle de version décentralisé (DVCS). Plutôt que de consacrer un seul emplacement pour l'historique complet des versions du logiciel comme c'était souvent le cas dans les systèmes de contrôle de version ayant fait leur temps, comme CVS et Subversion (également connu sous le nom de SVN), dans Git, chaque copie de travail du code est également un dépôt qui contient l'historique complet de tous les changements.

En plus d'être décentralisé, Git a été conçu pour répondre à trois objectifs : performances, sécurité et flexibilité.

### Performances
Les performances brutes de Git sont très élevées par rapport à de nombreuses alternatives. Commiter de nouveaux changements, créer des branches, faire des merges et comparer les anciennes versions… Toutes ces actions sont optimisées pour les performances. Les algorithmes implémentés dans Git tirent parti de connaissances approfondies sur les attributs courants des arborescences de fichiers de code source réel, la manière dont ils sont modifiés au fil du temps et les schémas d'accès.

Contrairement à certains logiciels de contrôle de version, Git n'est pas dupe des noms des fichiers au moment de déterminer le type de stockage et l'historique de version de l'arborescence des fichiers. Au lieu de cela, Git se concentre sur le contenu du fichier lui-même. Après tout, les fichiers de code source sont fréquemment renommés, partagés et réorganisés. Le format d'objet des fichiers du dépôt Git associe le codage différentiel (stockage de différences de contenu) et la compression ; en clair, il stocke explicitement les contenus du répertoire et les objets de métadonnées de version.

La décentralisation a également de grands avantages sur le plan des performances.

Par exemple, imaginons qu'Alice, une développeuse, apporte des changements au code source en ajoutant une fonctionnalité pour la livraison 2.0 à venir, puis qu'elle crée des commits de ces changements en y associant des messages descriptifs. Ensuite, elle travaille sur une deuxième fonctionnalité et réalise à nouveau des commits de ces changements. Bien sûr, ces changements sont stockés comme des tâches isolées dans l'historique de version. Par la suite, Alice bascule sur la branche de la version 1.3 du même logiciel pour corriger un bug qui n'affecte que cette version plus ancienne. Le but est de permettre à l'équipe d'Alice de livrer un correctif de bug, la version 1.3.1, avant que la version 2.0 ne soit prête. Alice peut ensuite retourner sur la branche 2.0 pour continuer à travailler sur de nouvelles fonctionnalités pour cette version ; le tout sans accéder au réseau, ce qui lui permet de travailler rapidement et efficacement. Elle pourrait même effectuer ces tâches à bord d'un avion. Une fois qu'elle est prête à envoyer tous les changements commités individuellement vers le dépôt distant, Alice peut les « pusher » en une fois.

### Sécurité

L'intégrité du code source géré a été la priorité absolue lors de la conception de Git. Le contenu des fichiers, les liens entre les fichiers et les répertoires, les versions, les tags, les commits : tous ces éléments du dépôt Git sont sécurisés à l'aide d'un algorithme de hachage sécurisé cryptographiquement, appelé SHA1. Celui-ci protège le code et l'historique des changements contre toute modification accidentelle ou malveillante, tout en assurant une traçabilité complète de l'historique.

Avec Git, vous êtes sûr de disposer d'un historique authentique de votre code source.

D'autres systèmes de contrôle de version ne prévoient pas de protection contre des modifications secrètes à une date ultérieure. Toute entreprise qui dépend du développement logiciel peut ainsi faire face à d'importantes failles de sécurité.

### Flexibilité

Lors de la conception de Git, l'un des principaux objectifs a été la flexibilité. Git est flexible à plusieurs niveaux : que ce soit pour la prise en charge de divers workflows de développement non linéaires, pour son efficacité dans l'élaboration de projets de différente envergure ou pour sa compatibilité avec de nombreux systèmes et protocoles existants.

Git a été conçu pour prendre en charge le branching et le tagging en priorité (contrairement à SVN), et les opérations qui concernent les branches et les tags (comme les merges et les reverts) sont également stockées dans l'historique des changements. Peu de systèmes de contrôle de version offrent un tel niveau de suivi.

### Contrôle de version avec Git

Git est la solution idéale pour la plupart des équipes de développement actuelles. Si chaque équipe est différente et doit faire sa propre analyse, voici les principales raisons pour lesquelles le contrôle de version avec Git est l'option à privilégier :

**Git est un outil de qualité**
Git offre les fonctionnalités, les performances, le niveau de sécurité et la flexibilité dont la plupart des équipes et des développeurs ont besoin. Ces avantages de Git sont repris en détail ci-dessus. Lorsqu'elles les comparent à d'autres solutions, beaucoup d'équipes préfèrent Git.

**Git s'est imposé comme la norme de facto**
Parmi les outils du genre, Git est le plus adopté. Git séduit pour plusieurs raisons. Chez Atlassian, le code source de nos projets est essentiellement géré dans Git.

Un grand nombre de développeurs ont déjà travaillé avec Git, et il est fort probable qu'une proportion importante de jeunes diplômés ne connaissent que cet outil. Si certaines entreprises ont beaucoup de choses à apprendre au moment de passer d'un autre système de contrôle de version à Git, bon nombre de leurs développeurs actuels et à venir n'ont pas besoin de formation.

Outre le large pool de talents, la prédominance de Git implique aussi que de nombreux logiciels et services tiers sont déjà intégrés à Git y compris les IDE et nos propres outils comme le client de bureau DVCS, [Sourcetree](http://www.sourcetreeapp.com/fr/), le logiciel de suivi des tickets et des projets, [Jira](https://www.atlassian.com/fr/software/jira), ainsi que le service d'hébergement de code, [Bitbucket](https://bitbucket.org/product/fr/).

Si vous êtes un développeur inexpérimenté et que vous souhaitez acquérir des compétences utiles dans les outils de développement, en particulier le contrôle de version, Git doit figurer sur votre liste.

**Git est un projet open source de qualité**
Git est un projet open source bien pris en charge, qui a bénéficié d'une gestion solide pendant plus de dix ans. Les mainteneurs du projet ont su faire preuve de jugement et ont adopté une stratégie réfléchie pour répondre aux besoins à long terme de leurs utilisateurs, en publiant régulièrement de nouvelles versions pour améliorer l'ergonomie et les fonctionnalités. La qualité du logiciel open source est évidente, et un nombre incalculable d'entreprises misent sur cette qualité.

Git est largement approuvé et compte une vaste base d'utilisateurs. La documentation est excellente et abondante : elle inclut des livres, des tutoriels et des sites Web dédiés. Mais ce n'est pas tout : vous trouverez également des podcasts et des tutoriels vidéo.

La mise en open source réduit les coûts pour les développeurs amateurs, puisqu'ils peuvent utiliser Git gratuitement. Pour les projets open source, Git est incontestablement le successeur des anciennes générations de systèmes de contrôle de version ayant fait leurs preuves, comme SVN et CVS.

**Critiques de Git**
Une critique récurrente affirme que Git est difficile à maîtriser. Une partie de la terminologie de Git sera nouvelle pour les nouveaux venus et pour les utilisateurs d'autres systèmes, la terminologie Git peut être différente, par exemple, revert dans Git signifie autre chose que dans SVN ou CVS. Néanmoins, Git est très puissant et fournit de nombreuses fonctionnalités à ses utilisateurs. Apprendre à utiliser ces fonctionnalités peut prendre un certain temps, mais une fois assimilées, elles permettront aux équipes d'augmenter leur vitesse de développement.

Les équipes qui utilisent un système de contrôle de version non distribué et qui ont l'habitude d'utiliser un dépôt centralisé auront peut-être du mal à s'en séparer. Pourtant, si Git a été conçu comme un système de contrôle de version décentralisé (DVCS), il vous permet quand même d'utiliser un dépôt canonique officiel, où tous les changements apportés au logiciel sont stockés. Comme tous les développeurs disposent d'un dépôt complet, leur travail n'est pas conditionné par la disponibilité et les performances du serveur « central ». Pendant les pannes et lorsqu'ils sont hors ligne, les développeurs peuvent toujours consulter l'historique du projet dans son intégralité. Comme Git est flexible en plus d'être décentralisé, vous pouvez continuer à travailler comme à votre habitude, tout en profitant des avantages supplémentaires du logiciel. Vous ne vous rendez peut-être pas compte que vous passez à côté de certains d'entre eux.

Maintenant que vous en savez plus sur le contrôle de version, sur Git et sur son utilité pour les équipes de développement, poursuivez votre lecture pour découvrir les avantages que Git peut apporter à votre entreprise dans son ensemble.

## Pourquoi Git pour votre entreprise ?

Passer d'un système de contrôle de version centralisé à Git change la façon dont votre équipe de développement crée des logiciels. Et, si votre entreprise s'appuie sur ses logiciels pour des applications stratégiques, tout changement de votre workflow de développement se répercute sur l'ensemble de votre activité.



