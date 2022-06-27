# Vous voulez utiliser git ?

Mais vous ne voulez pas seulement apprendre les commandes, vous voulez comprendre ce que vous utilisez ?

## L'idée
J'aime avoir des cartes dans ma tête. Je n'écris pas de « cartes mentales » car ce sont des types de diagrammes bien connus. Maintenant, je parle d'avoir des cadres, des structures ou tout type de représentation graphique dans l'esprit. Par exemple, j'ai commencé à apprendre l'addition en imaginant des dés dans ma tête.

J'ai donc préparé quelques dessins. Il n'est pas nécessaire de pouvoir voir les dessins pour comprendre ce post. J'inclus une explication pour chacun d'eux en raison de ma conscience de l'accessibilité.

De plus, dans ce cas, il est très important d'enseigner le vocabulaire. Sinon, ils ne comprendront pas les messages Git. Les dessins sont un bon moyen de les initier à ce vocabulaire.

## Un système de contrôle de version distribué

![image](https://user-images.githubusercontent.com/107214400/175531658-abf92334-63fe-417f-895d-70c80e62f81d.png)


Dans l'image ci-dessus, il y a 4 cases. L'un d'eux est isolé, tandis que les trois autres sont regroupés dans ce que j'appellerai l' _environnement de développement_ .

Commençons par ce qui est seul. Le _**référentiel distant**_ est l'endroit où vous envoyez des modifications lorsque vous souhaitez les partager avec d'autres et d'où vous obtenez vos modifications. Si vous avez utilisé d'autres systèmes de contrôle de version, cela n'a rien d'intéressant.

L' _**environnement de développement**_ est ce que vous avez sur votre machine locale. Les trois parties sont votre répertoire de travail , la zone de préparation et le _**référentiel**_ local . Nous en apprendrons plus à leur sujet lorsque nous commencerons à utiliser git

Choisissez un emplacement où vous souhaitez placer votre environnement de développement . Accédez simplement à votre dossier personnel ou à l'endroit où vous souhaitez placer vos projets. Vous n'avez pas besoin de créer un nouveau dossier pour votre environnement de développement .

## Obtenir un référentiel distant

Maintenant, nous voulons prendre un _**référentiel distant**_ et mettre ce qu'il contient sur votre machine.

Nous allons utiliser le référentiel que j'ai fait [https://github.com/TICHANE-JM/EntrainementGIT](https://github.com/TICHANE-JM/EntrainementGIT)

> Pour ce faire, utilisez la commande `git clone https://github.com/TICHANE-JM/entrainementGIT.git`
>
> Mais après ce tutoriel vous devrez repousser les modifications apportées dans votre environnement de développement vers le référentiel distant, et github n'autorise pas une personne à le faire dans le référentiel de quelqu'un d'autre, donc la meilleure chose à faire est de le [forker](https://docs.github.com/en/get-started/quickstart/contributing-to-projects) . Il y a un bouton pour le faire dans le coin supérieur droit de cette page.

Maintenant que vous avez déjà une copie de mon _référentiel_ distant dans votre compte github après l'avoir forké , il est temps de l'obtenir sur votre machine.

Pour cela nous utilisons `git clone https://github.com/{Nom_Utilisateur}/EntrainementGit.git`

Comme vous pouvez le voir dans le diagramme ci-dessous, cela copie le _référentiel distant_ à deux endroits, son répertoire de travail et le référentiel local . Vous voyez maintenant comment git est distribué le contrôle de version . Le référentiel local est une copie de _Remote_ et agit exactement comme lui. La seule différence est que vous ne le partagez avec personne.
![image](https://user-images.githubusercontent.com/107214400/175541054-5b3ab31c-607b-46b4-962e-981ceccf5752.png)

## Ajouter de nouvelles choses

Quelqu'un a-t-il déjà placé un fichier nommé `Albert.txt` dans le _référentiel distant_ . C'est un peu solitaire là-bas, alors créons un nouveau fichier et appelons-le `Gilbert.txt`.

Ce que vous venez de faire est d'ajouter un fichier à votre _répertoire de travail_ . Il existe deux types de fichiers dans votre répertoire de travail : les fichiers suivis , que git connaît, et les fichiers _non suivis_ , que git ne connaît pas (encore).

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/2.jpg)

Pour voir ce qui se passe dans votre répertoire de travail, exécutez `git status`, qui vous indiquera sur quelle branche vous vous trouvez, si votre référentiel local est différent de _Remote_ et des _fichiers suivis_ et non suivis .

Vous verrez `Gilbert.txt` qu'il n'est pas _suivi_ et `git status` vous indique même comment changer cela. Dans la figure ci-dessous, vous pouvez voir ce qui se passe lorsque vous suivez l'astuce et exécutez `git add Gilbert.txt `: Vous avez ajouté le fichier à la _Staging Area_ , où vous collectez toutes les modifications que vous souhaitez inclure dans le _Repository_.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/3.jpg)

Lorsque vous avez ajouté toutes vos modifications (qui est maintenant simplement add `Gilbert.txt`), vous êtes prêt à valider ce que vous venez de faire dans le _Local Repository_ .

Les modifications que vous avez apportées représentent une partie importante du travail, donc lorsque vous exécutez `git commit`, un éditeur de texte s'ouvre et vous permet d'écrire un message indiquant tout ce que vous venez de faire. Lorsque vous enregistrez et fermez le fichier de message, votre validation est ajoutée au référentiel local .

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/4.jpg)

Vous pouvez également ajouter votre message de validation sur la ligne de commande si vous l'appelez `git commit` comme ceci : `git commit -m "Ajouter moi Gilbert s'il vous plaît"`. 

Maintenant, vos modifications se trouvent dans votre référentiel local, qui est un bon endroit pour elles, tant que personne d'autre n'en a besoin ou que vous n'êtes pas encore prêt à les partager.
Pour partager vos commits avec _le référentiel distant_ , vous devez les pousser ( `push`).

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/5.jpg)

Après avoir exécuté la commande `git push`, les modifications seront envoyées au _référentiel distant_ . Dans le diagramme ci-dessous, vous voyez l'état après votre `push`.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/6.jpg)

## Faire des changements

Jusqu'à présent, nous venons d'ajouter un nouveau fichier. De toute évidence, la partie la plus intéressante du contrôle de version est la modification des fichiers.

Jetez un oeil au fichier `Albert.txt`.
Il contient en fait du texte, mais Gilbert.txt ce n'est pas le cas, alors changeons cela et mettons `Salut!! Je suis Gilbert. J'espère que vous allez bien suis nouveau ici..`

Si vous exécutez `git status` maintenant, vous verrez que Gilbert.txt est modifié ( `modified`). Dans cet état, les modifications ne concernent que votre _répertoire de travail_ .

Si vous voulez voir ce qui a changé dans votre _répertoire de travail_, vous pouvez exécuter `git diff` et voir la sortie suivante : 
```shell
diff --git a/Gilbert.txt b/Gilbert.txt
index e69de29..3ed0e1b 100644
--- a/Bob.txt
+++ b/Bob.txt
@@ -0,0 +1 @@
Salut!! Je suis Gilbert. J'espère que vous allez bien suis nouveau ici.
```
Allez-y et lancez `git add Gilbert.txt` comme vous l'avez fait avant. Comme nous le savons, cela déplace vos modifications vers la _Staging Area_ .

Je veux voir les modifications que nous venons d'apporter, alors recommençons !!  `git diff`  Vous remarquerez que cette fois la sortie est vide. En effet `git diff` ne fonctionne que sur les modifications apportées à votre _répertoire de travail_ .

Pour montrer quels changements sont déjà dans la _Staging Area_ , nous pouvons exécuter `git diff --staged` et nous verrons la même sortie diff qu'avant.

Je viens de remarquer que nous avons mis deux points d'exclamation après le 'Salut'. Je n'aime pas ça, alors modifions le fichier `Bob.txt` , donc c'est juste "Salut !"

Si nous exécutons maintenant `git status`, nous verrons qu'il y a deux modifications : celle que nous avons déjà envoyée à la _Staging Area_ , où nous avons ajouté du texte, et celle que nous venons de faire, qui se trouve toujours dans le répertoire de travail.

Nous pouvons jeter un coup d'œil à l'écart `git diff` entre le _répertoire de travail_ et ce que nous avons déjà poussé vers la _zone_ de préparation , pour montrer ce qui a changé depuis que nous nous sommes sentis prêts à valider les changements.

```Shell
diff --git a/Bob.txt b/Bob.txt
index 8eb57c4..3ed0e1b 100644
--- a/Bob.txt
+++ b/Bob.txt
@@ -1 +1 @@
-Salut!! Je suis Gilbert. J'espère que vous allez bien suis nouveau ici.
+Salut! Je suis Gilbert. J'espère que vous allez bien suis nouveau ici.
```
Puisque le changement correspond à ce que nous voulions, exécutons-le pour actualiser l'état actuel du fichier avec `git add Gilbert.txt` .

Nous sommes maintenant prêts à faire un `commit` . J'ai créé le commit `git commit -m "Modification du fichier Gilbert.txt" parce que je sentais que pour un si petit changement, écrire une ligne suffirait.

Comme nous le savons, les modifications se trouvent désormais dans le _référentiel_ local . Nous pouvons toujours vouloir savoir quel changement nous venons de faire et ce qui était là avant.

Nous pouvons le faire en comparant les commits. Chaque commit dans git a un hachage unique par lequel il est référencé.

Je tons un coup d'oeil à `git log` , non seulement nous voyons une liste de tous les commits _hachés_ tels que l'_auteur_ et la _date_, mais nous voyons également l'état de notre référentiel local et les dernières informations locales sur les _branches distantes_.

Pour le moment, `git log` ça ressemble à ça :
```Shell
commit 87a4ad48d55e5280aa608cd79e8bce5e13f318dc (HEAD -> master)
Author: {VOUS} <{VOTRE EMAIL}>
Date:   Fri Jun 24 16:32:48 2022 -0300

    Modification du fichier Gilbert.txt

commit 8af2ff2a8f7c51e2e52402ecb7332aec39ed540e (origin/master, origin/HEAD)
Author: {VOUS} <{VOTRE EMAIL}>
Date:   Fri Jun 24 16:32:48 2022 -0300

    Ajout de Gilbert

commit 71a6a9b299b21e68f9b0c61247379432a0b6007c \1
Author: Tichane Jean-Michel <tichane.jeanmichel@gmail.com>
Date:   Fri Jun 24 16:40:08 2022 -0300

    Ajouter Albert

commit ddb869a0c154f6798f0caae567074aecdfa58c46
Author: Tichane Jean-Michel <tichane.jeanmichel@gmail.com>
Date:   Fri Jun 24 16:40:08 2022 -0300


    Ajout du Wiki du tutorial

   Toutes les modifications apportées au didacticiel sont compressées dans ce commit pour que le journal ne soit pas encombré.
```

Ici, nous voyons des choses intéressantes:
* Les deux premiers commits sont faits par moi.
* Votre commit initial pour ajouter Gilbert est le _HEAD_ actuel de la branche master dans le _Remote Repository_ . Nous reverrons cela lorsque nous parlerons des branches et des modifications à distance.
* Le dernier commit dans le _référentiel local_ est celui que nous venons de faire et nous connaissons maintenant son hachage.

>Notez que les hachages des commits seront différents pour vous. Si vous voulez savoir exactement comment git arrive à ces ID de révision, jetez un œil [à cet article sur l'anatomie d'un commit]() .

Pour comparer ce commit et le précédent, nous pouvons utiliser `git diff <commit>^!` (Où `^!`indique à git de comparer le commit avec ce qui l'a précédé). Donc dans ce cas on lance `git diff 87a4ad48d55e5280aa608cd79e8bce5e13f318dc^!`.

Nous pouvons également faire la même chose pour le même résultat avec `git diff 8af2ff2a8f7c51e2e52402ecb7332aec39ed540e 87a4ad48d55e5280aa608cd79e8bce5e13f318dc`  pour comparer deux commits. Notez que le format ici est `git diff <commit1> <commit2>`, donc notre nouveau commit2 est le deuxième.

Dans le diagramme ci-dessous, vous voyez à nouveau les différentes étapes d'un changement et les commandes diff correspondantes.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/7.jpg)

Maintenant que nous sommes sûrs d'avoir effectué le changement souhaité, allez-y et lancez-vous `git push`.

## Succursale

Une autre chose qui rend git génial est le fait que travailler avec des branches est vraiment une partie facile et essentielle de la façon dont vous travaillez avec git.

En fait, nous travaillons sur une branche depuis que nous avons commencé.

Lorsque vous clonez le _référentiel distant_ , votre _environnement_ de développement démarre automatiquement sur la branche principale du _référentiel_, c'est-à-dire master .

>Il y a un mouvement en cours pour que la branche principale cesse d'être appelée _master_ et devienne _tronc_ ou _main_ . Linux, Github et d'autres sociétés adoptent la nouvelle nomenclature. C'est une excellente proposition et totalement alignée sur le mouvement `#BlackLivesMatter`. Vous pouvez en savoir plus en lisant l'article [La vue d'ensemble derrière le changement de nom de la branche principale GitHub](https://dev.to/sylviapap/the-bigger-picture-behind-the-github-master-branch-name-change-35h8) .

La plupart des workflows git insèrent vos modifications à une branche avant de les fusionner ( `merge`) dans _master_ . En règle générale, vous travaillerez seul jusqu'à ce que vous soyez prêt et sûr que vos modifications peuvent être fusionnées dans le _master_ .

> De nombreux gestionnaires de référentiels git tels que _GitLab_ et __GitHub autorisent la protection des branches_ , ce qui signifie que tout le monde ne peut pas simplement pousser ( `push`) les modifications . Le _maître_ est généralement protégé par défaut.

Ne vous inquiétez pas, nous reviendrons sur toutes ces choses plus en détail lorsque nous en aurons besoin.

Pour le moment, nous voulons créer une branche pour apporter quelques modifications. Peut-être que vous voulez juste essayer quelque chose par vous-même et ne pas perturber l'état de fonctionnement de votre branche _master_ , ou vous ne pouvez pas pousser ( `push`) vers _master_ .

Les succursales sont situées dans le référentiel _local_ et _distant_ . Lorsque vous créez une nouvelle branche, le contenu de cette branche sera une copie de la branche sur laquelle vous travaillez actuellement.

Apportons quelques modifications à `Albert.txt`! Que diriez-vous de mettre du texte sur la deuxième ligne ?

Nous voulons partager ce changement, mais pas le mettre tout de suite dans _master_ , alors créons une branche pour lui en utilisant `git branch <branch name>`.

Pour créer une nouvelle branche appelée change_albert, vous pouvez exécuter la commande git branch change_albert.

Cela ajoute la nouvelle branche au _référentiel local_ .

Bien que _votre répertoire de travail_ et votre _zone de travail_ ne se soucient pas vraiment des branches, vous construisez toujours `commit` avec la branche sur laquelle vous vous trouvez actuellement.

Vous pouvez considérer les _branches_ dans git comme des pointeurs, pointant vers une série de commits. Lorsque vous créez un `commit`, vous ajoutez ce vers quoi vous pointez actuellement.

Le simple fait d'ajouter une branche ne vous y amène pas directement, cela crée simplement un pointeur. En fait, l'état actuel de votre _référentiel_ local peut être vu comme un autre pointeur, appelé _HEAD_ , qui pointe vers la branche et le commit sur lesquels vous vous trouvez actuellement.

Si cela semble compliqué, les diagrammes ci-dessous aideront à clarifier un peu les choses :

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/8.jpg)

Pour basculer vers notre nouvelle branche, vous devrez utiliser le `git checkout change_albert`. ce qui reviens simplement à déplacer _HEAD_ vers la branche que vous spécifiez.

> Si vous souhaitez basculer vers une branche juste après sa création, une option pratique est `-b` disponible pour la commande `checkout`, qui vous permet de faire directement `checkout`  sur une nouvelle branche, vous n'avez donc pas besoin de la créer au préalable.
>
>Donc, pour construire et basculer `change_albert` vers notre branche nous aurions également pu exécuter `git checkout -b change_albert`. Plus simple, non ?

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/9.jpg)

Vous remarquerez que votre _répertoire de travail_ n'a pas changé et le fait que nous ayons modifié `Albert.txt` n'est toujours pas lié à la branche sur laquelle nous nous trouvons. Maintenant, vous pouvez ajouter ( `add`) et apporter `commit` la modification à `Albert.txt`, comme nous l'avons fait dans _master_ auparavant, ce qui déplacera le fichier vers la _zone de transit_ (à ce stade, il n'est pas encore lié à la branche) et enfin "commit" votre modification à la branche `change_albert`.

Il y a juste une chose que vous ne pouvez pas encore faire. Essayez de transférer ( `git push`) vos modifications vers le _référentiel distant_ .
Vous verrez l'erreur suivante et - comme git est toujours prêt à vous aider - une suggestion sur la façon de résoudre le problème :

> fatal: The current branch change_alice has no upstream branch.
> To push the current branch and set the remote as upstream, use
>
>    git push --set-upstream origin change_albert

Mais nous ne voulons pas le faire aveuglément. Nous sommes ici pour comprendre ce qui se passe réellement. Que sont donc les branches et les _remotes_ en amont ?

Vous vous souvenez quand nous avons cloné _le référentiel distant_ il y a quelque temps ? À ce stade, il ne contenait pas seulement ce tutoriel et `Albert.txt`, mais en fait deux branches.

Lorsque nous avons copié des éléments du référentiel distant dans votre environnement de développement , certaines étapes supplémentaires ont eu lieu sous le capot.

Git a défini _le remote_ de votre _référentiel local_ comme étant le _référentiel distant_ que vous avez cloné et lui a donné le nom par défaut `origin`.

> Votre référentiel local peut suivre plusieurs remotes et elles peuvent avoir des noms différents, mais nous allons nous contenter dans ce didacticiel d' `origin` .

Ensuite, il a copié les deux branches distantes dans votre _référentiel local_ et l'a finalement changé en _maître_ pour vous ( `git checkout`).

Ce faisant, une autre étape implicite a lieu. Lorsque vous créez un nom de branche qui correspond exactement aux branches distantes avec `checkout` , vous obtenez une nouvelle branche _locale_ liée à la branche _distante_ . La branche _distante_ est la branche en _amont_ de votre _local_ .

Dans les diagrammes précédents, vous ne pouvez voir que les branches locales dont vous disposez. Vous pouvez voir cette liste de branches locales en exécutant la commande `git branch`.

Si vous souhaitez également voir les branches distantes connues de votre _référentiel local_ , vous pouvez exécuter `git branch -a` pour toutes les répertorier.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/10.jpg)

Nous pouvons maintenant exécuter la commande suggérée `git push --set-upstream origin change_albert` et pousser ( `push`) les modifications de notre branche vers une nouveau _remote_ . Cela créera la branche change_albert dans le _référentiel distant_ et définira le nouvel _emplacement_ de `change_albert` pour suivre cette nouvelle branche.

> Il existe une autre option si nous voulons vraiment que notre branche suive quelque chose qui existe déjà dans le _référentiel distant_ . Peut-être qu'un collègue a déjà poussé certains changements alors que nous travaillions sur un problème connexe dans notre branche locale, et nous aimerions intégrer les deux. Ensuite, nous pourrions simplement définir l' _amont_ sur notre branche change_albert en tant que nouveau _remote_ en utilisant `git branch --set-upstream-to=origin/change_albert` puis suivre la branche _remote_ .

Après cela, jetez un œil à votre _référentiel distant_ sur github, votre branche sera là, prête à être vue et utilisée par d'autres.

Nous verrons bientôt comment vous pouvez intégrer les modifications d'autres personnes dans votre environnement de développement, mais nous allons d'abord travailler un peu plus avec les branches, pour introduire tous les concepts qui entrent également en jeu lorsque nous recevons des nouvelles du _référentiel distant _.

## Fusion

Étant donné que vous et tous les autres en général travaillerez sur des branches, nous devons parler de la façon d'obtenir des modifications d'une branche à l'autre en les _fusionnant_ .

Nous venons de modifier le fichier `Albert.txt` sur la branche `change_albert`, et je dirais que nous sommes satisfaits des changements que nous avons apportés.

Si vous exécutez `git checkout master`, ce que `commit` nous avons fait sur l'autre branche ne sera pas là. Pour pousser les modifications vers master, nous devons fusionner ( `merge`) la branche `change_albert` dans master.

Notez que vous fusionnez toujours une branche spécifique avec celle sur laquelle vous vous trouvez actuellement.

## Fusionner en avance rapide

Comme nous avons déjà vérifié le _master_ , nous pouvons maintenant exécuter `git merge change_albert` .

Comme il n'y a pas d'autres modifications en conflit sur `Albert.txt` et que nous n'avons rien changé dans _master_ , cela se passera sans problème dans la soi-disant "fusion" _rapide_ .

Dans les diagrammes ci-dessous, vous pouvez voir que cela signifie simplement que le pointeur principal peut simplement être transmis à l'emplacement de `change_albert` .

Le premier diagramme montre l'état avant notre fusion ( `merge`). Le _master_ est toujours dans le commit dont il était à l'origine, et sur l'autre branche, nous avons fait un autre commit.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/11.jpg)

Le deuxième diagramme montre ce qui a changé avec notre `merge`.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/12.jpg)

## Fusionner des branches divergentes

Essayons quelque chose de plus complexe.

Ajoutez du texte , une ligne dans `Gilbert.txt` sur master et validez.

Ensuite, exécutez `git checkout change_albert`, modifiez `Albert.txt` et validez.

Dans le diagramme ci-dessous, vous pouvez voir à quoi ressemble maintenant notre historique de validation. _Master_ et `change_albert` proviennent du même commit, mais ils ont depuis _divergé_ , chacun ayant son propre commit supplémentaire.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/13.jpg)

Si vous revenez à master( `git checkout master`) et exécutez `git merge change_albert`, une fusion rapide n'est pas possible. Au lieu de cela, votre éditeur de texte préféré s'ouvrira et vous permettra de modifier le message de validation de fusion que git est sur le point de créer pour rapprocher les deux branches. Vous pouvez simplement utiliser le message par défaut. Le diagramme ci-dessous montre l'état de notre historique git après la fusion ( `merge`).

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/14.jpg)

Le nouveau commit pousse les modifications que nous avons apportées à la branche `change_albert` vers _master_ .

Comme vous vous en souvenez peut-être, les révisions dans git ne sont pas seulement un instantané de vos fichiers, mais contiennent également des informations sur leur origine. Chaque `commit` a un ou plusieurs commits parents. Notre nouveau commit de `merge` a pour parents le dernier commit de _master_ et le commit que nous avons fait pour la branche `change_albert`.

## Résoudre les conflits

Jusqu'à présent, nos changements n'ont pas interféré les uns avec les autres.

Créons un conflit et résolvons-le.

Créer et vérifier une nouvelle branche. Vous savez comment, mais essayez peut-être de l'utiliser `git checkout -b` pour vous faciliter la vie. J'ai appelé le mien `branche_de_gege`.

Dans cette branche, nous allons modifier le `Gilbert.txt`. La première ligne devrait toujours être `Salut! Je suis Gilbert. J'espère que vous allez bien suis nouveau ici`. Remplacez ceci par `Salut! Je suis Gege. J'espère que vous allez bien suis nouveau ici`.

Effectuez `commit` de votre modification et revenez ( ) à la `checkout` branche _master_ . Ici, nous allons changer la même ligne `Salut! Je suis Gilbert. J'espère que vous allez bien fut un temps ou j'étais ici. ` et effectuer un `commit` des changements.

Il est maintenant temps un `merge` pour brancher la `branche_de_gege` avec _master_ . Lorsque vous essayez ceci, vous verrez le message suivant :

```Shell
Auto-merging Gilbert.txt
CONFLICT (content): Merge conflict in Gilbert.txt
Automatic merge failed; fix conflicts and then commit the result.
```
La même ligne a changé dans les deux branches, et git ne peut pas le gérer seul.

Si vous exécutez `git status`, vous obtiendrez toutes les instructions utiles sur la façon de procéder.

Tout d'abord, nous devons résoudre le conflit manuellement.

> Pour un conflit facile comme celui-ci, votre éditeur de texte préféré fera très bien l'affaire. Pour fusionner des fichiers volumineux avec de nombreuses modifications, un outil plus puissant vous facilitera la vie, et je suppose que votre IDE préféré (dans mon cas c'est VSCODE) est livré avec des outils de contrôle de version et une belle vue pour la fusion.

Si vous ouvrez Gilbert.txt, vous verrez quelque chose de similaire à ceci (j'ai tronqué tout ce que nous avons mis sur la deuxième ligne avant):

```Shell
<<<<<<< HEAD

=======
Salut! Je suis Gege. J'espère que vous allez bien suis nouveau ici.
>>>>>>> branche_de_gege
[... tout ce que vous mettez à la ligne 2]
```
En haut, vous voyez ce qui a changé dans Gilbert.txt le HEAD actuel. Ci-dessous, ce qui a changé dans la branche que nous fusionnons.

Pour résoudre le conflit manuellement, il vous suffit d'avoir un contenu raisonnable et sans les lignes spéciales que git a introduites dans le fichier.

Alors allez-y et changez le fichier en quelque chose comme ceci :

```Shell
Salut! Je suis gege. J'espère que vous allez bien fut un temps ou j'étais ici.
[...]
```
À partir de là, ce que nous faisons est exactement ce que nous ferions pour tout changement. Nous le mettons en scène lorsque nous exécutons `add Gilbert.txt`, puis faisons le `commit`.

Nous connaissons déjà le commit des modifications que nous avons apportées pour résoudre le conflit. C'est le _commit de fusion_ qui est toujours présent lors de la fusion.

Si jamais vous vous retrouvez au milieu d'une résolution de conflit que vous ne voulez vraiment pas faire un `merge`, vous pouvez simplement annuler ( `abort`) en exécutant la commande `git merge --abort`.

## Rebasage

Git a un autre moyen propre d'intégrer les changements entre deux branches, qui s'appelle `rebase`.

Nous nous souvenons encore qu'une branche est toujours basée sur une autre. Lorsque vous le créez, vous partez de quelque part.

Dans notre exemple de fusion simple, nous sommes passés de _master_ à un commit spécifique, puis avons validé quelques modifications sur _master_ et la branche `change_albert`.

Lorsqu'une branche s'écarte de celle sur laquelle elle est basée et que vous souhaitez fusionner les dernières modifications dans votre branche actuelle, `rebase` offre un moyen plus propre de le faire qu'un merge( `merge`).

Comme nous l'avons vu, un `merge` introduit un _commit de fusion_ dans lequel les deux historiques sont à nouveau fusionnés.

En termes simples, le rebasage ne change que le point d'histoire (le commit) sur lequel votre branche est basée.

Pour essayer cela, commençons par vérifier à nouveau la branche _principale_ , puis créons une nouvelle branche basée sur celle-ci. J'ai nommé ma branche add_pierre, ajouté un nouveau fichier nommé Pierre.txt et l'ai validé avec le message 'Add Pierre'.

Après le commit, revenez à _master_ , apportez une modification et validez. J'ai ajouté un peu plus de texte dans `Albert.txt`.

Comme dans notre exemple de fusion, l'histoire de ces deux branches a divergé en un ancêtre commun, comme vous pouvez le voir dans le diagramme ci-dessous.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/15.jpg)

Maintenant, exécutons-le à nouveau `checkout add_pierre` , prenons le changement qui a été fait dans _master_ et transférons-le à la branche sur laquelle nous travaillons !

Lorsque nous exécutons `git rebase master`, nous basons notre branche `add_pierre` sur l' état actuel de la branche _master_ .

La sortie de cette commande nous donne un bon indice de ce qui se passe :

```Shell
First, rewinding head to replay your work on top of it...
Applying: Ajouter Patrick
```

Comme nous nous en souvenons, _HEAD_ est le pointeur vers le commit actuel sur lequel nous nous trouvons dans notre _Dev Environment_ .

`add_pierre` pointe vers le même endroit  qu'avant le début de la rebase. Pour rebaser, il remonte d'abord à l'ancêtre commun, avant de passer à la tête actuelle de la branche sur laquelle nous voulons nous baser.

Ainsi, le _HEAD_ passe du commit _0cfc1d2_ au commit _7639f4b_ qui se trouve dans le head of _master_ . Ainsi, rebase applique chaque commit que nous avons fait à notre branche `add_pierre`.

Pour être plus exact, ce que git fait après avoir renvoyé le _HEAD_ à l'ancêtre commun des branches, stocke des parties de chaque commit que vous avez fait sur la branche (les modifications `diff` , le texte du commit, l'auteur, etc.).

Après cela, il effectue un `checkout` des derniers commits de la branche sur laquelle vous êtes en train de restructurer, puis applique chacune des modifications stockées en tant **que nouveau commit** par-dessus.

Ainsi, dans notre vue simplifiée d'origine, nous supposerions qu'après la validation `rebase`  , _0cfc1d2_ ne pointe plus vers l'ancêtre commun dans son historique, mais pointe vers le head de _master_ . En fait, le commit _0cfc1d2_ n'existe plus, et la branche `add_pierre` commence par un nouveau commit _0ccaba8_ , qui a le commit le plus récent de _master_ comme ancêtre. Nous avons donné l'impression que la branche `add_pierre` était basée sur le _master_ actuel plutôt que sur une ancienne version, mais ce faisant, nous réécrivons l'historique de la branche. À la fin de ce didacticiel, nous en apprendrons un peu plus sur la façon de réécrire l'histoire et quand il est approprié et inapproprié de le faire.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/16.jpg)

`Rebase` est un outil incroyablement puissant lorsque vous travaillez sur votre propre branche de développement, qui est basée sur une branche partagée, par exemple _master_ .

En utilisant rebase, vous pouvez vous assurer que vous intégrez fréquemment les changements que d'autres personnes font et poussent à master , tout en maintenant un historique linéaire propre qui vous permet de faire une `fast-forward merge` fusion rapide ( ) quand vient le temps de mettre votre travail sur la branche partagée .

Garder un historique linéaire rend également la lecture ou la visualisation (en essayant `git log --graph` ou en jetant un coup d'œil à la vue de branche de _GitHub_ ou _GitLab_ ) du journal de validation beaucoup plus agréable que d'avoir un historique plein de validations de _fusion_ , en utilisant souvent le texte par défaut.

## Résoudre les conflits

Comme avec un `merge`, vous pouvez avoir des conflits si vous avez deux commits modifiant les mêmes parties d'un fichier.

Cependant, lorsque vous rencontrez un conflit au cours d'un conflit, vous ne le résolvez pas dans un _commit de fusion supplémentaire_ avec `rebase`  , mais vous pouvez simplement le résoudre dans le commit en cours d'application. Encore une fois, basez vos modifications directement sur l'état actuel de la branche d'origine.

La résolution des conflits pour `rebase` est très similaire à ce que vous feriez pour un `merge`, consultez donc la section si vous ne savez plus comment procéder.

La seule distinction est que, puisque vous n'introduisez pas de _commit de fusion_ , il n'est pas nécessaire de faire un `commit` de vos résolutions. Exécutez simplement `add` les modifications, poussez vers _Staging Environment_ , puis exécutez `git rebase --continue`. Le conflit sera résolu dans le commit qui était appliqué.

Comme pour la fusion, vous pouvez toujours arrêter et annuler tout ce que vous avez fait jusqu'à présent en exécutant `git rebase --abort`.

## Mise à jour de l' environnement de développement avec les modifications à distance

Jusqu'à présent, nous avons seulement appris à apporter et à partager des modifications.

Cela correspond à ce que vous ferez si vous travaillez seul, mais il y aura généralement beaucoup de gens qui feront la même chose et nous voulons que les modifications soient déplacées du référentiel distant vers notre environnement de développement d' une manière ou d'une autre.

Comme cela fait un moment, jetons un autre coup d'œil aux composants git :

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/1.png)

Tout comme votre _environnement de développement_ , tous ceux qui travaillent sur le même code source ont le leur.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/17.jpg)

Tous ces _environnements de développement_ ont leurs propres modifications de _travail_ et _mises en scène_ `committed` , qui sont à un moment mis dans le _référentiel local_ et enfin publié `pushed` vers le référentiel _distant_ .

Pour notre exemple, nous utiliserons les outils en ligne proposés par GitHub , pour simuler quelqu'un d'autre apportant des modifications à la _remote_ pendant que nous travaillons.

Accédez à votre dépôt fork sur [github.com](https://www.github.com) et ouvrez le fichier `Albert.txt`.

Trouvez le bouton d'édition et effectuez une modification et validez celle-ci via le site Web.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/18.png)

Dans ce référentiel, j'ai ajouté une modification à distance au fichier `Albert.txt` sur une branche appelée `fetching_changes_sample`, mais dans votre version du référentiel, vous pouvez bien sûr simplement modifier le fichier sur `master`.

## Récupération des modifications

Nous nous souvenons toujours que lorsque vous effectuez un `git push`, vous synchronisez les modifications apportées au _référentiel local_ dans le _référentiel distant_ .

Pour obtenir les modifications apportées à la _remote_  dans votre _référentiel local_ , vous utilisez `git fetch`.

Cela permet d'obtenir toutes les modifications sur le remote -donc les commits ainsi que les branches - dans votre _référentiel local_.

Notez qu'à ce stade, les modifications ne sont pas encore intégrées dans les branches locales et donc dans le répertoire de travail et la zone de transit.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/19.jpg)

Si vous exécutez `git status` maintenant, vous verrez un autre excellent exemple de commandes git vous indiquant exactement ce qui se passe :

```Shell
git status
On branch fetching_changes_sample
Your branch is behind 'origin/fetching_changes_sample' by 1 commit, and can be fast-forwarded.
(use "git pull" to update your local branch)
```

## Extraction des modifications

Étant donné que nous n'avons aucun changement dans _working_ ou _staged_ , nous pouvons exécuter `git pull` maintenant pour obtenir les modifications du _référentiel_ distant dans notre espace de travail.

> `Pulling` impliquera aussi implicitement le `fetch` de _Remote Repository_ , mais parfois c'est une bonne idée de faire `fetch` tout seul.
> Par exemple, lorsque vous souhaitez synchroniser de nouvelles branches distantes ou lorsque vous souhaitez vous assurer que votre _référentiel local_ est à jour avant d'en faire un `git rebase` sur quelque chose comme `origin/master`.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/20.jpg)

Avant de tirer ( `pull`), modifions un fichier localement pour voir ce qui se passe.

Modifions le fichier Albert.txt dans notre _répertoire de travail_ !

Maintenant, si vous essayez de créer un `git pull`, vous verrez l'erreur suivante :

```Shell
git pull
Updating df3ad1d..418e6f0
error: Your local changes to the following files would be overwritten by merge:
Albert.txt
Please commit your changes or stash them before you merge.
Aborting
```
Vous ne pouvez pas exécuter `pull` tant qu'il y a des modifications dans les fichiers du _répertoire de travail_ qui sont également modifiées par les validations que vous extrayez ( `pull`).

Bien qu'une solution consiste à les ajouter ( `add`) à l'_environnement de staging_ et à créer le `commit` , c'est le bon moment pour en savoir plus sur un autre excellent outil, le `git stash` .

## Masquer les modifications (Stash)

Si, à tout moment, vous avez des modifications locales que vous ne souhaitez pas encore valider ou si vous souhaitez les stocker quelque part tout en essayant de résoudre un problème d'une manière différente, vous pouvez masquer ces modifications.

Un `git stash` est essentiellement une pile de modifications sur laquelle vous stockez toutes les modifications apportées au répertoire de travail .

Les commandes que vous utiliserez le plus sont `git stash`, qui stocke toutes les modifications apportées au _répertoire de travail_ (masquées), et `git stash pop`, qui prend la dernière modification stockée et l'applique à nouveau au _répertoire de travail_ .

Tout comme les commandes de pile dont il porte le nom, `git stash pop` supprime la dernière modification stockée avant de l'appliquer à nouveau.
Si vous souhaitez conserver les modifications stockées, vous pouvez utiliser `git stash apply`, qui ne les supprime pas de la réserve avant de les appliquer.

Pour inspecter votre état actuel `stash`, vous pouvez utiliser `git stash list` pour répertorier les entrés individuelles et `git stash show` pour afficher les modifications apportées à la dernière entrée sur le `stash`.

> Une autre commande pratique est `git stash branch {BRANCH NAME}`, qui crée une branche, à partir de HEAD au moment où vous avez stocké les modifications, et applique les modifications stockées à cette branche.

maintenant que nous connaissons `git stash`, exécutons le pour supprimer nos modifications locales faites à `Albert.txt` du _répertoire de travail_, afin que nous puissions continuer et extraire ( `git pull` ) les modifications que nous avons apportées à partir de Github .

Après cela, exécutons `git stash pop` pour récupérer les modifications. Parce que le commit que nous récupérons et le changement que nous masquons ( `stash` ) modifient `Albert.txt`, vous devrez résoudre le conflit de la même manière que vous le feriez avec `merge` ou `rebase`. Une fois terminé, ajoutez ( `add` ) et _validez_ la modification.

## Tirer avec des conflits

Maintenant que nous comprenons comment récupérer ( `fetch`) et extraire ( `pull`) les modifications à distance dans _notre environnement de développement_ , il est temps de créer des conflits !

Ne faites pas `push` à partir du commit qui a changé `Albert.txt` et revenez à votre _référentiel distant_ sur [github.com](https://www.github.com/) .

Là, nous allons changer `Albert.txt` à nouveau et valider le changement.

Il y a maintenant deux conflits entre nos dépôts _locaux_ et _distants_ .

N'oubliez pas de faire un `git fetch` pour voir le remote changer sans la tirer ( `pull`) tout de suite.

Si vous exécutez `git status`, vous verrez que les deux branches ont un commit différent de l'autre.

```Shell
git status
On branch fetching_changes_sample
Your branch and 'origin/fetching_changes_sample' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
```
De plus, nous avons modifié le même fichier dans les deux commits pour introduire un conflit `merge` que nous devrons résoudre.

Lorsque vous exécutez `git pull`alors qu'il existe une différence entre _Local_ et _Remote Repository_ , la même chose se produit exactement lorsque vous exécutez `merge` à partir de 2 branches.

En outre, vous pouvez considérer la relation entre les branches dans _Remote_ et celle dans le _référentiel local_ comme un cas particulier de création d'une branche au-dessus d'une autre. Une branche locale est basée sur l'état d'une branche dans Remote depuis la dernière fois que vous l'avez récupérée ( `fetch`).

Dans cet esprit, les deux options dont vous disposez pour obtenir des modifications à distance ont beaucoup de sens :

Lorsque vous exécutez , les `git pull` versions _Locale_ et _Distante_ d'une branche seront fusionnées ( `merge`). Comme la fusion de branches, cela introduira un commit de _fusion_ .

Étant donné que toute branche locale est basée sur sa version distante respective , nous pouvons également l'exécuter avec `rebase`, de sorte que toutes les modifications que nous avons pu apporter localement apparaissent comme si elles étaient basées sur la dernière version disponible dans le _référentiel distant_ . Pour ce faire, nous pouvons utiliser `git pull --rebase` (ou l'abréviation `git pull -r`).

Comme détaillé dans la section [Rebasage](https://github.com/TICHANE-JM/EntrainementGIT#rebasage) , il y a un avantage à conserver un historique linéaire propre, c'est pourquoi je recommande fortement que chaque fois que vous exécutez `git pull`, exécutez en tant que `git pull -r`.

> Vous pouvez également indiquer à git d'utiliser à la place de `rebase` la stratégie par défaut `merge` lors de l'exécution `git pull` , en définissant le  `pull.rebase` avec une commande comme celle-ci : `git config --global pull.rebase true`.

Si vous n'avez pas déjà exécuté `git pull` lorsque je l'ai mentionné il y a quelques paragraphes, exécutons maintenant `git pull -r` pour obtenir les modifications à distance, ce qui donne l'impression que notre nouveau commit s'est produit après elles.

Évidemment, comme dans une situation `rebase` normale (ou `merge`), vous devrez résoudre le conflit que nous avons introduit pour que le `git pull` se termine.

## cueillette des cerises

> Toutes nos félicitations! Vous avez atteint les fonctionnalités les plus avancées !
> 
> Vous comprenez maintenant comment utiliser toutes les commandes git typiques et, plus important encore, comment elles fonctionnent.
> Nous espérons que cela rendra les concepts suivants beaucoup plus simples à comprendre que si je venais de vous dire quelles commandes taper.
> Alors-y pour apprendre à s'engager avec `cherry-pick` !
> Curiosité : La traduction de `cherry-pick` est cueillette de cerises.

Dans les sections précédentes, vous vous rappelez encore à peu près comment `commit` est fait , n'est-ce pas ?

Et comment vos commits sont-ils appliqués en tant que nouveaux commits, avec le même _ensemble de modifications_ et le même _message_ lorsque vous créez un `[Rebase](https://github.com/TICHANE-JM/EntrainementGIT#rebasage)` sur une branche ?

Chaque fois que vous souhaitez simplement apporter des modifications à partir d'une branche et les appliquer à une autre branche, vous devez effectuer ces validations et les mettre sur votre branche avec `cherry-pick` .

C'est exactement ce `git cherry-pick` qui vous permet de le faire avec des commits isolés ou avec un groupe de commits.

Tout comme lors d'un `rebase`, cela placera les modifications de ces commits dans un nouveau commit sur votre branche actuelle.

Examinons des exemples de chacun des  `cherry-pick` avec un ou plusieurs commits.

La figure ci-dessous montre trois branches avant de faire quoi que ce soit. Supposons que nous voulions vraiment obtenir des modifications de la branche `add_pierre` dans la branche `change_albert`. Malheureusement, ils ne sont pas encore entrés dans master, nous ne pouvons donc pas simplement exécuter `rebase` master pour obtenir ces modifications (ainsi que d'autres modifications sur l'autre branche, que nous ne souhaitons peut-être même pas).

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/21.jpg)

Faisons donc `git cherry-pick` commit _63fc421_ . La figure ci-dessous montre ce qui se passe lorsque nous exécutons `git cherry-pick 63fc421`

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/22.jpg)

Comme vous pouvez le voir, un nouveau commit avec les changements que nous voulions apparaît sur la branche.

> À ce stade, notez que, comme tout autre type de changement de branche que nous avons vu auparavant, tout conflit survenant lors d'un changement de branche `cherry-pick` devra être résolu par nous-même avant que la commande puisse être exécutée.
>
> Comme toutes les autres commandes, vous pouvez continuer ( `--continue`) un `cherry-pick` lors de la résolution de conflits, ou abandonner ( `--abort`) la commande complètement.

La figure ci-dessous montre un `cherry-pick` d'un ensemble de commits plutôt qu'un seul. Vous pouvez simplement le faire en appelant la commande au format `git cherry-pick <from>..<to>` ou, dans notre exemple ci-dessous, en tant que `git cherry-pick 0cfc1d2..41fbfa7`.

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/23.jpg)

## Réécrire l'histoire

> Je me répète maintenant, mais vous vous souvenez encore de `rebase` assez bien, n'est-ce pas ? Sinon, revenez rapidement à cette section, avant de continuer ici, car nous utiliserons ce que nous savons déjà pour apprendre comment changer l'histoire !

Comme vous le savez, un `commit` contient essentiellement vos modifications, un message et quelques autres choses.
L'historique d'une branche est constitué de tous ses commits.

Mais disons que vous venez de faire un `commit` et que vous avez ensuite remarqué que vous avez oublié d'ajouter un fichier ou que vous avez fait une faute de frappe et que le changement vous a laissé avec un code bogué.

Nous allons brièvement examiner deux choses que nous pourrions faire pour résoudre ce problème et donner l'impression que cela ne s'est jamais produit.

Passons à une nouvelle branche avec `git checkout -b rewrite_history`.

Maintenant, apportez quelques modifications à `Albert.txt` puis `Gilbert.txt` exécutez `git add Albert.txt`.

Ensuite, faites un `git commit` et utilisez un message comme "C'est l'histoire" et vous avez terminé.

Attends, j'ai dit qu'on avait fini ? Non, vous verrez clairement que nous avons fait quelques erreurs ici :
* Nous avons oublié d'ajouter les changements de Gilbert.txt
* Nous n'avons pas écrit un bon message de commit

## Changer le dernier commit (Amend)

Une façon de corriger les deux éléments à la fois serait de changer ( `amend`) le commit que nous venons de faire.

Changer le dernier commit fonctionne essentiellement comme pour en créer un nouveau.

Avant de faire quoi que ce soit, jetez un œil à votre dernier commit, avec `git show {COMMIT}`. Mettez le hash de validation (que vous verrez probablement encore sur votre ligne de commande lorsque vous aurez exécuté `git commit` ou un `git log`), ou simplement _HEAD_ .

Comme pour `git log`, vous verrez le message, l'auteur, la date et bien sûr les changements.

Changeons maintenant ( `amend`) ce que nous avons fait dans ce commit.

Exécutez `git add Gilbert.txt` pour pousser les modifications vers la _zone de transit_ , puis `git commit --amend`.

Ce qui se passe ensuite est le déploiement du commit, les nouvelles modifications de la _zone_ de préparation ajoutées au commit existant et l'ouverture de l'éditeur de message de commit.

Dans l'éditeur, vous verrez le message de validation précédent. N'hésitez pas à le changer pour quelque chose de mieux.

Une fois que vous avez terminé, jetez un œil au dernier commit avec `git show HEAD`.

Comme vous vous en doutez, le hachage de validation est différent. Le commit d'origine a disparu, et à sa place se trouve un nouveau, avec les modifications combinées et le nouveau message de commit.

> Notez que les autres données de validation, telles que l'auteur et la date, ne sont pas modifiées par rapport à la validation d'origine. Vous pouvez également jouer avec eux si vous le souhaitez vraiment, en utilisant les indicateurs supplémentaires `--author={AUTHOR}` et `--date={DATE}`lors du changement.

Toutes nos félicitations ! Vous venez de réécrire l'histoire pour la première fois !

## Rebasage interactif

Généralement, lorsque nous exécutons `git rebase`, nous faisons `rebase` sur une branche. Lorsque nous faisons quelque chose comme `git rebase origin/master`, ce qui se passe réellement est une rebase dans le _HEAD_ de cette branche.

En fait, si nous le voulions, nous pourrions faire un `rebase` sur n'importe quel commit.

> N'oubliez pas qu'un commit contient des informations sur l'historique qui l'a précédé.

Comme beaucoup d'autres commandes, `git rebase` a un mode interactif .

Contrairement à la plupart des autres, `rebase` _interactif_ est quelque chose que vous utiliserez probablement beaucoup, car il vous permet de modifier l'historique autant que vous le souhaitez.

Surtout si vous suivez un workflow faisant de nombreux petits commits de vos modifications, ce qui vous permettra de revenir facilement en arrière si vous faites une erreur, `rebase` interactif sera votre plus proche allié.

Assez parlé ! Agissons !

Retournez à votre branche principale et créez une nouvelle branche avec `git checkout` sur laquelle nous pourrons travailler.

Comme précédemment, nous allons apporter quelques modifications à `Albert.txt` puis `Gilbert.txt` exécuter `git add Albert.txt`.

Ensuite, faites un `git commit` utilisant un message comme "Ajouter du texte sur Albert".

Maintenant, au lieu de changer ce commit, exécutez `git add Gilbert.txt` et `git commit`. Comme message, j'ai utilisé "Ajouter Gilbert.txt".

Et pour rendre les choses plus intéressantes, nous allons faire un autre changement à `Albert.txt`, où nous ferons `git add` et `git commit`. Comme message, j'ai utilisé "Ajouter plus de texte à Albert".

Si nous analysons maintenant l'historique de la branche avec `git log` (ou juste un coup d'œil rapide, de préférence avec `git log --oneline` ), nous verrons nos trois commits au-dessus de tout ce qui se trouve dans votre _master_ .

Pour moi ça ressemble à ça :

```Shell
> git log --oneline
0b22064 (HEAD -> interactiveRebase) Ajouter plus de texte à Albert
062ef13 Ajouter Gilbert.txt
9e06fca Ajouter du texte dans Albert
df3ad1d (origin/master, origin/HEAD, master) Ajouter Alice
800a947 Ajouter le texte du tutoriel
```
Il y a deux choses que nous voudrions corriger à ce sujet, qui dans le but d'apprendre différentes choses seront un peu différentes que dans la section précédente sur `amend` :

* Mettez les deux modifications `Albert.txt` dans un seul commit
* Nommez les choses de manière cohérente et supprimez le _.txt_ du message à propos de `Gilbert.txt`

Pour changer les trois nouveaux commits, nous voulons rebaser le commit avant eux. Ce commit pour moi est `df3ad1d`, mais nous pouvons aussi le référencer comme le troisième commit du _HEAD_ actuel comme `HEAD~3`

Pour démarrer un `rebase` interactif , nous utilisons `git rebase -i {COMMIT}`, alors exécutons `git rebase -i HEAD~3`

Ce que vous verrez est l'éditeur de votre choix montrant quelque chose comme ceci :

```Shell
pick 9e06fca Ajouter du texte dans Albert
pick 062ef13 Ajouter Gilbert.txt
pick 0b22064 Ajouter plus de texte à Albert

# Rebase df3ad1d..0b22064 onto df3ad1d (3 commands)
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

Notez que `git` explique toujours tout ce que vous pouvez faire lorsque vous appelez la commande.

Les commandes ( _Commandes_) que vous êtes le plus susceptible d'utiliser sont `reword`, `squash` et `drop`. (Et `pick`, mais celui-ci est là par défaut)

Prenez un moment pour réfléchir à ce que vous voyez et à ce que nous allons utiliser pour atteindre nos deux objectifs ci-dessus. J'attends...
Vous avez un plan ? ... parfait !!

Avant de commencer à apporter des modifications, prenez note du fait que les commits sont répertoriés du plus ancien au plus récent, et donc dans le sens opposé de la sortie `git log`.

Je vais commencer par le changement facile et m'assurer que nous pouvons changer le message de validation du milieu.

```Shell
pick 9e06fca Ajouter du texte dans Albert
reword 062ef13 Ajouter Gilbert.txt
pick 0b22064 Ajouter plus de texte à Albert

# Rebase df3ad1d..0b22064 onto df3ad1d (3 commands)
[...]
```

Passons maintenant aux deux modifications `Albert.txt` en un seul commit.

Évidemment, ce que nous voulons faire est `squash`, de (compresser) le dernier des deux commits dans le premier, alors mettons cette commande à la place de `pick` du deuxième commit en changeant `Albert.txt`. Pour moi, dans l'exemple, il s'agit de _0b22064_ .

```Shell
pick 9e06fca Ajouter du texte dans Albert
reword 062ef13 Ajouter Gilbert.txt
squash 0b22064 Ajouter plus de texte à Albert

# Rebase df3ad1d..0b22064 onto df3ad1d (3 commands)
[...]
```
Nous avons terminé? Est ce cela que nous voulons?

Ce n'est pas le cas, n'est-ce pas ? Comme nous le disent les commentaires dans le fichier :

```Shell
# s, squash = use commit, but meld into previous commit
```
Donc, ce que nous avons fait jusqu'à présent fusionnera les modifications du deuxième commit d'Albert avec le commit de Gilbert. Ce n'est pas ce que nous voulons.

Une autre chose puissante que nous pouvons faire dans un `rebase` interactif est de changer l'ordre des commits.

Si vous avez lu attentivement ce que disaient les commentaires, vous savez déjà comment faire : Déplacez simplement les lignes !

Heureusement, vous êtes dans votre éditeur de texte préféré, alors allez-y et déplacez le deuxième commit Albert juste après le premier.

```Shell
pick 9e06fca Ajouter du texte dans Albert
squash 0b22064Ajouter plus de texte à Albert
reword 062ef13 Ajouter Gilbert.txt

# Rebase df3ad1d..0b22064 onto df3ad1d (3 commands)
[...]
```

Cela devrait fonctionner, alors fermez l'éditeur et dites à `git` de commencer à exécuter les commandes.

Ce qui se passe ensuite est un `rebase` normal : en commençant par le commit que vous avez référencé au début, chacun des commits que vous avez listés sera appliqué l'un après l'autre.

> À ce stade, cela ne se produira pas, mais lorsque vous réorganisez les modifications de code, vous pouvez entrer en conflit pendant le rebase. Après tout, vous avez peut-être mélangé les modifications que vous développiez.
>
> [Résolvez](https://github.com/TICHANE-JM/EntrainementGIT#Resoudre-les-conflits)-les simplement comme vous le feriez normalement.

Après avoir appliqué le premier commit, l'éditeur s'ouvrira et vous permettra de mettre un nouveau message pour le commit combinant les changements dans Albert.txt. J'ai jeté le texte des deux commits et mis "Ajouter plusieurs textes importants dans Albert".

Après avoir fermé l'éditeur pour terminer le commit, il s'ouvrira à nouveau pour vous permettre de modifier le message de commit `Ajouter Gilbert.txt`. Supprimez le ".txt" et continuez à fermer l'éditeur.

C'est ça! Vous avez encore réécrit l'histoire. Cette fois beaucoup plus substantiellement que lorsque nous l'utilisions `amend`!

Si vous regardez le `git log` à nouveau, vous verrez qu'il y a deux nouveaux commits au lieu des trois que nous avions auparavant. Mais maintenant vous êtes habitué à ce que les `rebase` font des commits et vous vous y attendiez.

```Shell
> git log --oneline
105177b (HEAD -> interactiveRebase) Ajouter Gilbert
ed78fa1 Ajouter plusieurs textes importants dans Albert
df3ad1d (origin/master, origin/HEAD, master) Ajouter Alice
800a947 Ajouter le texte du tutoriel
```

## L'histoire publique, pourquoi il ne faut pas la réécrire et comment le faire en toute sécurité

Comme indiqué précédemment, la modification de l'historique est une partie extrêmement utile de tout flux de travail qui implique de faire de nombreux petits commits pendant que vous travaillez.

Bien que tous les petits changements atomiques vous permettent, par exemple, de vérifier très facilement qu'à chaque changement, votre suite de tests passe toujours et si ce n'est pas le cas, supprimez ou modifiez uniquement ces changements spécifiques, les 100 commits que vous avez faits pour écrire `HelloWorld.py` sont probablement pas quelque chose que vous voulez partager avec les gens.

Ce que vous voulez probablement partager avec eux, ce sont des changements bien formés, avec de beaux messages de validation, indiquant à vos collègues ce que vous avez fait pour quelle raison.

Tant que tous ces petits commits n'existent que dans votre environnement de développement , vous pouvez parfaitement en créer un `git rebase -i`et modifier l'historique à votre guise.

Les choses deviennent problématiques lorsqu'il s'agit de changer l'_histoire publique_ . Cela signifie tout ce qui est déjà arrivé dans le _référentiel distant_ .

À ce moment-là, c'est devenu public et les branches d'autres personnes peuvent s'appuyer sur cette histoire. Cela vous donne vraiment envie de ne pas déranger.

Le conseil habituel est "ne jamais réécrire l'histoire publique!" et pendant que je le répète ici, je dois admettre qu'il existe un nombre décent de cas où vous pouvez encore réécrire l'_histoire publique_ .

Dans tous ces cas, l'histoire n'est pas « vraiment » publique. Vous ne voulez certainement pas réécrire l'historique dans la branche _master_ d'un projet open source, ou quelque chose comme la branche _release_ de votre entreprise .

Là où vous voudrez peut-être réécrire l'historique, ce sont les branches que vous avez poussées ( `push`) juste pour les partager avec quelques collègues.

Vous développez peut-être du tronc, mais vous voulez partager quelque chose qui n'est pas encore compilé, donc évidemment vous ne voulez pas le pousser consciemment dans la branche principale. Ou vous pouvez avoir un flux de travail dans lequel vous partagez une branche de fonctionnalité.

Surtout avec les branches de fonctionnalités, j'espère que vous ferez un `rebase` souvent dans le _master_ actuel . Mais, comme nous le savons, un `git rebase`ajoute les commits de nos branches car les nouveaux commits sont basés sur ce sur quoi nous les basons. Cela réécrit l'histoire. Et dans le cas d'une branche de fonctionnalité partagée, elle réécrit l' _histoire publique_ .

Alors, que devons-nous faire si nous suivons le mantra "Ne jamais réécrire l'histoire publique" ?

Ne jamais rebaser notre branche et s'attendre à ce qu'elle fusionne toujours avec _master_ à la fin ?

Vous n'utilisez pas les branches de fonctionnalités partagées ?

Certes, la seconde est en fait une réponse raisonnable, mais vous ne pouvez toujours pas le faire. Ainsi, la seule chose que vous pouvez faire est d'accepter de réécrire l' historique public et de pousser ( `push`) l'historique modifié vers le _référentiel distant_ .

Si vous faites un `git push`, vous serez averti que vous n'êtes pas autorisé à le faire, car votre succursale locale a divergé du _distant_ .

Vous devrez forcer ( `force`) pousser les modifications et remplacer le remote par votre version locale.

Comme je l'ai souligné de manière suggestive, vous êtes probablement prêt à l'essayer `git push --force` dès maintenant. Vous ne devriez vraiment pas faire cela si vous voulez réécrire l'histoire publique en toute sécurité !

Vous feriez bien mieux d'utiliser le frère plus prudent du `--force`, `--force-with-lease` !

`--force-with-lease` vérifiera que votre version locale de la branche distante et la version distante actuelle correspondent, avant de faire le `push`.

Avec cela, vous pouvez garantir que vous n'effacerez pas accidentellement les modifications que quelqu'un aurait pu apporter avec un `push` pendant que vous réécriviez l'historique !

![This is an image](https://github.com/TICHANE-JM/EntrainementGIT/blob/main/image/24.jpg)

Et sur cette note, je vous laisse avec un mantra légèrement modifié :

_Ne réécrivez pas l'histoire publique à moins d'être sûr de ce que vous faites. Et si vous le faites, soyez en sécurité et forcez-avec-bail._

## lire l'histoire

Connaissant les différences entre les zones de votre _environnement de développement_ - en particulier le _référentiel local_ - et le fonctionnement des commits et de l'historique, en créer un `rebase` ne devrait pas vous faire trop peur.

Pourtant, parfois, les choses tournent mal. Vous en avez peut-être créé un `rebase` et accepté accidentellement la mauvaise version du fichier lors de la résolution d'un conflit.

Désormais, au lieu de la fonctionnalité que vous avez ajoutée, seuls vos collègues ont ajouté la ligne de connexion à un fichier.

Heureusement `git` est de votre côté car il dispose d'une fonctionnalité de sécurité intégrée appelée _Journaux de référence_ , également connue sous le nom de `reflog`.

Chaque fois qu'une _référence_ telle que la pointe d'une branche est mise à jour dans votre _référentiel local_ , une entrée dans le _journal de référence_ est ajoutée.

Il y a donc un enregistrement à chaque fois que vous créez un `commit`, mais aussi lorsque vous réinitialisez ( `reset`) ou déplacez le `HEAD` etc.

Après avoir lu ce tutoriel jusqu'à présent, vous voyez à quel point cela peut être utile lorsque nous bousillons un `rebase` , n'est-ce pas ?

Nous savons qu'un `rebase` déplace le `HEAD` de notre branche au point où nous le basons et applique les modifications. Un `rebase` interactif fonctionne de la même manière, mais peut faire des choses avec ces commits comme les _écraser_ ou les _reformuler_ . 

Si vous n'êtes pas déjà sur la branche où nous [pratiquons le rebasage interactif](https://github.com/TICHANE-JM/EntrainementGIT#rebasage-interactif) , revenez-y car nous sommes sur le point de pratiquer un peu plus dessus.

Jetons un coup d'œil à `reflog` certaines des choses que nous avons faites dans cette branche - vous l'avez deviné comment - en cours d'exécution de `git reflog`.

Vous verrez probablement beaucoup d'informations dans la sortie, mais les premières lignes en haut devraient ressembler à ceci :

```Shell
> git reflog
105177b (HEAD -> interactiveRebase) HEAD@{0}: rebase -i (finish): returning to refs/heads/interactiveRebase
105177b (HEAD -> interactiveRebase) HEAD@{1}: rebase -i (reword): Ajouter GIlbert
ed78fa1 HEAD@{2}: rebase -i (squash): Ajouter plusieurs textes importants dans Albert
9e06fca HEAD@{3}: rebase -i (start): checkout HEAD~3
0b22064 HEAD@{4}: commit: Ajouter plus de texte à Albert
062ef13 HEAD@{5}: commit: Ajouter Gilbert.txt
9e06fca HEAD@{6}: commit: Ajouter du texte  Albert
df3ad1d (origin/master, origin/HEAD, master) HEAD@{7}: checkout: moving from master to interactiveRebase
```

C'est ici. Tout ce que nous avons fait, du passage à la branche à `rebase`.

C'est vraiment cool de voir tout ce qu'on a fait, mais inutile en soi si on s'est trompé quelque part, s'il n'y avait pas les références au début de chaque ligne.

Si vous comparez la sortie de `reflog` avec la dernière fois que nous avons examiné `log`, vous verrez ces points liés aux références de validation, et nous pouvons les utiliser de cette façon.

Disons que nous ne voulions vraiment pas faire le rebase. Comment se débarrasser des changements apportés ?

Nous déplaçons le `HEAD` au point avant `rebase` celui qui a commencé par un `git reset 0b22064`.

> `0b22064` est le commit avant `rebase` dans mon cas. Plus généralement, vous pouvez également vous y référer en tant que _HEAD_ si il y a quatre changements via `HEAD@{4}`. Notez que si vous avez basculé entre les branches ou fait autre chose qui crée une entrée de journal, vous pouvez avoir un nombre plus élevé ici.

Si vous regardez `log` maintenant, vous verrez l'état d'origine avec trois commits individuels restaurés.

Mais disons que maintenant nous nous rendons compte que ce n'est pas ce que nous voulions. C'est bien `rebase` mais nous n'aimons tout simplement pas la façon dont nous avons modifié le message de validation de Gilbert.

Nous pourrions simplement en faire un autre `rebase -i` dans l'état actuel, tout comme nous l'avons fait à l'origine.

Ou nous utilisons le reflog et revenons après le rebase et changeons le commit à partir de là avec `amend`.

Mais maintenant que vous savez comment faire cela, je vous laisse essayer par vous-même. De plus, vous savez également qu'il existe un moyen avec `reflog` d'annuler la plupart des choses que vous pourriez finir par faire par erreur.

J'espère que ce Wiki vous aura bien démontrer le fonctionnement de GIT !!