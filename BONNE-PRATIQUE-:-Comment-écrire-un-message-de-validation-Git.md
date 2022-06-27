# Les messages de validation sont importants. Voici comment bien les rédiger.

Le succès à long terme d'un projet repose (entre autres) sur sa maintenabilité, et un mainteneur dispose de peu d'outils plus puissants que le journal de son projet. Cela vaut la peine de prendre le temps d'apprendre à en prendre soin correctement. Ce qui peut être un problème au début devient vite une habitude, et finalement une source de fierté et de productivité pour toutes les personnes impliquées.

Ici, je n'aborde que l'élément le plus fondamental pour conserver un historique de validation sain : comment écrire un message de validation individuel.

La plupart des langages de programmation ont des conventions bien établies quant à ce qui constitue le style idiomatique, c'est-à-dire le nommage, le formatage, etc. Il existe bien sûr des variantes de ces conventions, mais la plupart des développeurs s'accordent à dire qu'en choisir une et s'y tenir est bien meilleur que le chaos qui s'ensuit lorsque chacun fait son propre truc.

L'approche d'une équipe vis-à-vis de son journal de validation ne devrait pas être différente. Afin de créer un historique des révisions utile, les équipes doivent d'abord convenir d'une convention de message de validation qui définit au moins les trois éléments suivants :

* **Style**. Syntaxe de balisage, marges d'habillage, grammaire, capitalisation, ponctuation. Énoncez ces choses, supprimez les conjectures et rendez tout aussi simple que possible. Le résultat final sera un journal remarquablement cohérent qui n'est pas seulement un plaisir à lire, mais qui est en fait lu régulièrement.
* **Contenu** . Quel type d'informations le corps du message de validation (le cas échéant) doit-il contenir ? Que ne doit-il _pas_ contenir ?
* **Métadonnées**. Comment les identifiants de suivi des émissions, les numéros de demande d'extraction, etc. doivent-ils être référencés ?

Heureusement, il existe des conventions bien établies quant à ce qui fait un message de commit Git idiomatique. En effet, nombre d'entre eux sont assumés dans le fonctionnement de certaines commandes Git. Vous n'avez rien à réinventer. Suivez simplement **les sept règles** ci-dessous et vous êtes sur la bonne voie pour vous engager comme un pro.

## Les sept règles d'un bon message de commit Git

### 1. Séparez le sujet du corps avec une ligne vide.

Depuis la page de `git commit` [manuel](https://www.kernel.org/pub/software/scm/git/docs/git-commit.html#_discussion) :

> Bien que ce ne soit pas obligatoire, c'est une bonne idée de commencer le message de validation par une seule ligne courte (moins de 50 caractères) résumant la modification, suivie d'une ligne vide, puis d'une description plus détaillée. Le texte jusqu'à la première ligne vide d'un message de validation est traité comme le titre de la validation, et ce titre est utilisé dans Git. Par exemple, Git-format-patch(1) transforme un commit en e-mail et utilise le titre sur la ligne Objet et le reste du commit dans le corps.

Tout d'abord, tous les commits ne nécessitent pas à la fois un sujet et un corps. Parfois, une seule ligne suffit, surtout lorsque le changement est si simple qu'aucun contexte supplémentaire n'est nécessaire. Par exemple:

```Shell
Correction d'une faute de frappe dans l'introduction au guide de l'utilisateur
```
Rien de plus n'a besoin d'être dit; si le lecteur se demande quelle était la faute de frappe, il peut simplement jeter un œil au changement lui-même, c'est-à-dire utiliser `git show` ou `git diff` ou `git log -p`.

Si vous commitez quelque chose comme ça en ligne de commande, il est facile d'utiliser l'option `-m` pour `git commit`:

```Shell
$ git commit -m"Corriger la faute de frappe dans l'introduction au guide de l'utilisateur"
```
Cependant, lorsqu'un commit mérite un peu d'explication et de contexte, vous devez écrire un corps. Par exemple:

```Shell
Toto le programme de contrôle principal

MCP s'est avéré être le mal et était devenu déterminé à dominer le monde.
Ce commit lance le disque de Tron dans MCP (provoquant sa dérésolution)
et le transforme en un jeu d'échecs.
```

Les messages de validation avec corps ne sont pas si faciles à écrire avec l'option `-m`. Vous feriez mieux d'écrire le message dans un éditeur de texte approprié. Si vous n'avez pas encore configuré d'éditeur pour une utilisation avec Git en ligne de commande, lisez _cette section_.

Dans tous les cas, la séparation du sujet du corps est payante lors de la navigation dans le journal. Voici l'entrée complète du journal :
```Shell
$ git log
commit 42e769bdf4894310333942ffc5a15151222a87be
Author: Tichane Jean-Michel <tichane.jeanmichel@gmail.com>
Date:   Lun Jun 27 11:42:27 2022 -0200

 Toto le programme de contrôle principal

MCP s'est avéré être le mal et était devenu déterminé à dominer le monde.
Ce commit lance le disque de Tron dans MCP (provoquant sa dérésolution)
et le transforme en un jeu d'échecs.
```

Et maintenant `git log --oneline`, qui imprime uniquement la ligne d'objet :

```Shell
$ git log --oneline
42e769 Toto le programme de contrôle principal
```

Ou, `git shortlog`, qui regroupe les commits par utilisateur, en affichant à nouveau uniquement la ligne d'objet pour plus de concision :

```Shell
$ git shortlog
Tichane Jean-Michel (1):
      Toto le programme de contrôle principal

Alain Deloin (1):
      Introduire le programme de sécurité "Tron"

Abra Racourcix (3):
      Renommer le programme d'échecs en "MCP"
      Modifier le programme d'échecs
      Améliorer le programme d'échecs

Walt Disney (1):
      Introduire le programme d'échecs prototype
```

Il existe un certain nombre d'autres contextes dans Git où la distinction entre la ligne d'objet et le corps entre en jeu, mais aucun d'entre eux ne fonctionne correctement sans la ligne vide entre les deux.

### 2. Limitez la ligne d'objet à 50 caractères.

50 caractères n'est pas une limite stricte, juste une règle de base. Garder les lignes d'objet à cette longueur garantit pour qu'elles soient lisibles et oblige l'auteur à réfléchir un instant à la manière la plus concise d'expliquer ce qui se passe.

> Conseil : si vous avez du mal à résumer, vous appliquez peut-être trop de modifications à la fois. Efforcez-vous d'obtenir des commits atomiques.
>
> **gardez vos engagements « atomiques »**
> Le contrôle de code source est le meilleur ami du développeur. La possibilité de partager du code avec plusieurs développeurs, de suivre les modifications et de revenir facilement en arrière lorsque des problèmes surviennent est indispensable dans ce monde distribué.
> Une question qui se pose souvent lors de la première utilisation du contrôle de code source  est : "Qu'est-ce que je vérifie et à quelle fréquence le fais-je ?" Ma réponse est de rendre vos modifications aussi petites et "atomiques" que possible. J'expliquerai plus ci-dessous.
> Un changement « atomique » tourne autour d'une tâche ou d'un correctif.
>
> imaginons, vous recevez un e-mail avec une liste de modifications de mise en page et une correction de bogue à apporter à une application Web sur laquelle vous travaillez. Tous ces changements sont très simples. Une approche à cela est de simplement apporter toutes les modifications/corrections, de les valider dans le référentiel et d'en finir. Cependant, que se passe-t-il si la correction du bogue introduit une autre erreur ou ne résout pas le problème ?
> La meilleure pratique générale indique que vous annulez votre récent commit, faites le bon correctif et recommitez les choses à nouveau. Cependant, si vous le faites, vous perdez tous les changements de mise en page (qui fonctionnent très bien) et vous ferez un travail supplémentaire pour réappliquer les changements de mise en page. De plus, créer un autre commit pour "réparer le bogue" n'est pas non plus une bonne approche.
> Au lieu de cela, validez le correctif de bogue en tant que modification unique et la mise en page change en tant que modification distincte. De cette façon, vous pouvez facilement annuler le correctif de bogue sans affecter le changement de mise en page. Je dirais même de valider chaque modification de mise en page séparément, car cela facilite la modification de la mise en page à la volée ou l'annulation d'un simple changement de couleur sans affecter les autres mises à jour impliquées.
> Lorsque vous travaillez avec de nouvelles fonctionnalités, une validation atomique se compose souvent de plusieurs fichiers, car un fichier de mise en page, un code sous-jacent et des ressources supplémentaires peuvent avoir été ajoutés/modifiés. Vous ne voulez pas valider tous ces éléments séparément, car si vous deviez restaurer l'application à un état antérieur à l'ajout de la fonctionnalité, cela impliquerait plusieurs entrées de validation, ce qui pourrait prêter à confusion. Cela aide également lors de la fusion de fonctionnalités avec d'autres branches, car vous pouvez facilement sélectionner cette seule entrée de validation à fusionner, et tous les fichiers appropriés seront fusionnés.
> La pensée commune avec ceux qui découvrent le contrôle des sources est de s'engager "à la fin de la journée de travail", ou "chaque fois que j'en ai envie", ou chaque fois qu'un lot de correctifs est terminé. Évitez ces pièges et considérez ce qu'est un bloc de travail «atomique» et ne vous engagez que lorsque cela est terminé. Cela peut rendre votre historique de validation plus détaillé, mais au final, cela rendra votre projet global beaucoup plus flexible pour les corrections de bogues, les migrations de fonctionnalités et les restaurations.
>
> **Approche atomique**
> * Valider chaque correctif ou tâche en tant que modification distincte
> * Valider uniquement lorsqu'un bloc de travail est terminé
> * Valider chaque modification de mise en page séparément
> * Validation conjointe pour le fichier de mise en page, le code derrière le fichier et les ressources supplémentaires
>
> **Avantages**
> * Facile à restaurer sans affecter les autres modifications
> * Facile à apporter d'autres modifications à la volée
> * Fusion facile des fonctionnalités avec d'autres branches
>
> **Ressources additionnelles**
> Si vous souhaitez en savoir plus sur le problème et voir d'excellents exemples, consultez  [cet article](https://sandofsky.com/blog/git-workflow.html)  de Benjamin Sandofsky consacré à Git. Si vous êtes dans le camp SVN, Apache a quelques bonnes  [directives de bonnes pratiques](https://svn.apache.org/repos/asf/subversion/trunk/doc/user/svn-best-practices.html)  et il y a toujours le « [bean book](https://svnbook.red-bean.com/en/1.7/svn.branchmerge.commonpatterns.html) ».

L'interface utilisateur de GitHub est pleinement consciente de ces conventions. Il vous avertira si vous dépassez la limite de 50 caractères. Et tronquera toute ligne d'objet de plus de 72 caractères avec des points de suspension.

Alors écrivez pour 50 caractères, mais considérez 72 comme la limite stricte.

### 3. Mettez une majuscule dans la ligne d'objet.

C'est aussi simple que cela puisse paraître. Commencez toutes les lignes d'objet par une majuscule.

Par exemple : 
* Accélérer à 90 kilomètres par heure

A la place de
* accélérer à 90 kilomètres par heure.

### 4. Ne terminez pas la ligne d'objet par un point

La ponctuation de fin n'est pas nécessaire dans les lignes d'objet. De plus, l'espace est précieux lorsque vous essayez de les limiter à 50 caractères ou moins .

Exemple: 
* Ouvrez les portes de l'accès internet des modules

A la place de : 
* Ouvrez les portes de l'accès internet des modules.

### 5. Utilisez le mode impératif dans la ligne d'objet.

Le mode impératif signifie simplement "parlé ou écrit comme s'il donnait une commande ou une instruction". Quelques exemples : 
* Range ton bureau
* Ferme la fenêtre
* Sort le dossier

Chacune des sept règles que vous lisez en ce moment est écrite à l'impératif ("Ecrire le corps à 72 caractères", etc.).

L'impératif peut sembler un peu grossier ; c'est pourquoi nous ne l'utilisons pas souvent. Mais c'est parfait pour les lignes d'objet de commit Git. Une des raisons à cela est que **Git lui-même utilise l'impératif chaque fois qu'il crée un commit en votre nom** .

Par exemple, le message par défaut créé lors de l'utilisation `git merge` indique :

```Shell
Merge branch 'myfeature'
```

Et lors de l'utilisation `git revert`:

```Shell
Revert "Ajouter la chose avec la substance"

This reverts commit cc87791524aedd593cff5a74532befe7ab69ce9d.
```

Ou lorsque vous cliquez sur le bouton "Merge" sur une pull request GitHub :

```Shell
Merge pull request #123 from someuser/somebranch
```
Ainsi, lorsque vous écrivez vos messages de validation à l'impératif, vous suivez les propres conventions intégrées de Git. Par exemple:

* Refactoriser le sous-système X pour la lisibilité
* Mettre à jour la documentation de démarrage
* Supprimer les méthodes obsolètes
* Version 1.0.0

Écrire de cette façon peut être un peu gênant au début. Nous sommes plus habitués à parler à l' _indicatif_ , qui consiste à rapporter des faits. C'est pourquoi les messages de commit finissent souvent par se lire comme ceci :

* Correction d'un bug avec Y
* Modification du comportement de X

Et parfois, les messages de commit sont écrits comme une description de leur contenu :
* Plus de correctifs pour les choses cassées
* Nouvelles méthodes API douces

Pour éliminer toute confusion, voici une règle simple pour bien faire les choses à chaque fois.
 
**Une ligne d'objet de commit Git correctement formée doit toujours pouvoir compléter la phrase suivante :**

* S'il est appliqué, ce commit sera _votre ligne d'objet ici_

Par exemple:
* S'il est appliqué, ce commit _refactorisera le sous-système X pour plus de lisibilité_
* S'il est appliqué, ce commit _mettra à jour la documentation de démarrage_
* S'il est appliqué, ce commit _supprimera les méthodes obsolètes_
* S'il est appliqué, ce commit _publiera la version 1.0.0_
* S'il est appliqué, ce commit _fusionnera la pull request #123 de l'utilisateur/de la branche_

Remarquez que cela ne fonctionne pas pour les autres formes non impératives :
* S'il est appliqué, ce commit _corrigera le bogue avec Y_
* S'il est appliqué, ce commit _changera le comportement de X_
* S'il est appliqué, ce commit _apportera plus de correctifs pour les éléments cassés_
* S'il est appliqué, ce commit _ajoutera de nouvelles méthodes d'API_

> N'oubliez pas : l'utilisation de l'impératif n'est importante que dans la ligne d'objet; Vous pouvez assouplir cette restriction lorsque vous écrivez le corps.

### 6. Enveloppez le corps à 72 caractères.

Git n'enveloppe jamais le texte automatiquement. Lorsque vous écrivez le corps d'un message de validation, vous devez faire attention à sa marge droite et inscrire le texte manuellement.

La recommandation est de le faire à 72 caractères, afin que Git ait suffisamment de place pour indenter le texte tout en gardant tout sous 80 caractères au total.
Un bon éditeur de texte peut aider ici. Il est facile de configurer Vim, par exemple, pour envelopper du texte à 72 caractères lorsque vous écrivez un commit Git. traditionnellement, les IDE ont beaucoup évolué pour fournir un support intelligent pour l'habillage du texte dans les messages de validation (bien que dans les versions récentes, ItelliJ IDE s'est finalement amélioré à ce sujet).

### 7. utilisez le corps pour expliquer quoi et pourquoi et comment.

Ce [commit de Bitcoin Core](https://github.com/bitcoin/bitcoin/commit/eb0b56b19017ab5c16c745e6da39c53126924ed6) est un excellent exemple d'explication de ce qui a changé et pourquoi :

Jetez un coup d'œil au [diff complet](https://github.com/bitcoin/bitcoin/commit/eb0b56b19017ab5c16c745e6da39c53126924ed6) et pensez simplement au temps que l'auteur fait gagner à ses collègues et futurs committers en prenant le temps de fournir ce contexte ici et maintenant. S'il ne le faisait pas, il serait probablement perdu à jamais.

Dans la plupart des cas, vous pouvez omettre des détails sur la manière dont une modification a été apportée. Le code est généralement explicite à cet égard (et si le code est si complexe qu'il doit être expliqué en prose, c'est à cela que servent les commentaires de la source). Concentrez-vous simplement sur la clarification des raisons pour lesquelles vous avez fait le changement en premier lieu - la façon dont les choses fonctionnaient avant le changement (et ce qui n'allait pas avec cela), la façon dont elles fonctionnent maintenant et pourquoi vous avez décidé de le résoudre comme vous l'avez fait .

Le futur mainteneur qui vous remercie est peut-être vous même !!