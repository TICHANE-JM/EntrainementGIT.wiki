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

