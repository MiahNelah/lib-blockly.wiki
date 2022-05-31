Certes, ce module va vous permettre d'écrire des macros sans rien connaître au Javascript, mais il reste nécessaire de comprendre quelques concepts. Heureusement, l'éditeur visuel vous simplifie grandement la tâche. C'est un peu comme faire un puzzle !

Pour vous aider à créer une macro, vous allez donc avoir accès à des blocs. Je vous conseille de vous concentrer sur les blocs présents dans la catégorie "Foundry". Les autres catégories sont utiles pour des opérations d'algorithmie classique : condition, algèbre, gestion des listes, etc. C'est toujours utile, donc à votre disposition.

## Créer une macro "Blockly"

Tout est fait dans ce module pour ne pas altérer les macros classiques. Pour pouvoir utiliser ce module, il faut expressément déclarer une macro comme étant une macro "Blockly". Ceci se fait très simplement en sélectionnant la valeur "Blockly" dans la liste déroulante "Type" de la fenêtre des macros : 

![image](https://user-images.githubusercontent.com/1334405/171282628-b7d84f3a-d669-4f50-8d99-004177931e48.png)

Vous pouvez construire votre macro à partir de là.

# C'est quoi un bloc ?

Avant d'aller plus loin, il est nécessaire d'expliquer ce qu'est un bloc. Un bloc représente une action particulière de tout type. Cela peut être une action dans Foundry (ex: "Jouer un liste de lecture"), une valeur ("Jetons sélectionnés") ou toute logique vous permettant de construire une macro à minima intelligente ("Si ... Alors ...").

## Les encoches

Tout bloc possède une ou plusieurs encoches, comme sur une pièce de puzzle. Pour que deux blocs s'unissent, il faut logiquement que les blocs aient des encoches qui correspondent. Il existe quatre type d'encoches : 
 * l'encoche supérieure indique que le bloc peut (ce n'est pas une obligation) avoir un autre bloc avant lui qui réalise une autre opération
 * l'encoche inférieure indique que le bloc peut (ce n'est pas une obligation) avoir un autre bloc après lui qui réalise une autre opération
 * l'encoche à gauche indique que le bloc retourne une valeur. Cela peut être du texte (ex: le nom d'une scène), un nombre (ex: le résultat d'un jet de dé) un objet, une liste de valeurs (ex: le résultat d'une table aléatoire), etc. Cette valeur pourra ensuite être réutilisée en le reliant à une encoche droite.
 * l'encoche droite indique que le bloc a besoin d'une valeur pour fonctionner. Un bloc masquant un jeton sur la scène a par exemple besoin de savoir quel jeton il doit masquer.

Les encoches verticales traduisent donc un enchainement d'action, là où les encoches horizontales traduisent des passages de valeurs. À noter que les encoches ne sont pas forcement sur les côtés du bloc, mais peuvent aussi être à l'intérieur de celles-ci. Prenons l'exemple suivant : 

![image](https://user-images.githubusercontent.com/1334405/171278876-1ba762f2-c517-4893-bcae-f3050de4bc3c.png)

On peut voir deux trous dans ce bloc. Toutefois, la forme de ces trous indique que le bloc attend des valeurs car on distingue bien que la présence d'une encoche gauche. Sur cet exemple, nous pourrions donc imaginer mettre un premier bloc dans le premier trou donnant un utilisateur, et un autre bloc indiquant la scène sur laquelle nous souhaitons amener les joueurs. L'exemple suivant montre comment amener tous les joueurs sur la scène active : 

![image](https://user-images.githubusercontent.com/1334405/171279489-42baaa60-bdd4-4284-933f-bb68e11ba03a.png)


## Les types de valeurs

Maintenant que vous comprenez comment les blocs s'imbriquent entre eux, il est temps de voir les conditions dans lesquels l'imbrication est possible.
Il arrivera en effet que vous remarquiez qu'un jeton ne s'imbrique pas malgré que vous respectiez les encoches. 

Pour vous expliquez ça, voici un jeu auquel vous êtes certainement très forts 👍 

![image](https://user-images.githubusercontent.com/1334405/171280107-8ea5a2e3-9c64-4988-941a-e8699ce4b63e.png)

Et bien c'est exactement la même chose pour les blocs ! Voici un petit exemple dans Foundry : 

![image](https://user-images.githubusercontent.com/1334405/171280499-7deefc9c-261e-4fc6-88f5-d93c43a45961.png)

Nous avons trois opérations à gauche ("Afficher les jetons", "Voir la scène" et "Bannir le joueur") et trois valeurs à droite ("Scène actuelle", "Récupérer le joueur 'GameMaster'" et "Jetons sélectionnés"). Essayez-vous même en tentant de relier le bloc "Afficher la scène" et "Jetons sélectionnés" : Blockly ne reliera pas les blocs.

De par l'intitulé de chaque bloc, il devient assez clair qu'il n'est pas possible de bannir les jetons ou la scène actuelle : cela n'aurait aucun sens. 

Gardez à l'esprit que ces limitations ne sont pas là pour vous embêter, mais simplement pour indiquer que vous souhaitez réaliser une opération non valide afin d'éviter une erreur à l'exécution. Mais au final, comment être sûr du type de valeur dont nous avons besoin ? Il faut s'en remettre à la documentation du bloc en cas de doute afin de vous dépanner.

## La documentation

⚠️ Le module étant en travaux, la documentation n'est pas à jour. 

Blockly est une technologie intéressante car elle intègre nativement la documentation. Il suffit de laisser la souris quelques secondes sur un bloc pour afficher une description de celui-ci : 

![image](https://user-images.githubusercontent.com/1334405/171282041-739d1ab7-932c-4b12-bdee-3be876aa568a.png)

Vous pouvez également accéder à une documentation plus complète de ce bloc en faisant un clic droit dessus puis en cliquant sur "Aide" dans le menu contextuel.

# Présentation de l'éditeur

L'éditeur se présente en deux grandes sections : 
 * le grand espace blanc à droite représente votre espace de travail. C'est sur celui-ci que vous allez manipuler tous vos blocs.
 * le volet à gauche permet d'accéder à tous les blocs actuellement disponibles et que vous pouvez utiliser

Il suffit de glisser un bloc du volet gauche sur l'espace de travail pour l'utiliser. Si le bloc existe déjà sur l'espace de travail, vous pouvez aussi le dupliquer un faisant un clic droit dessus. Le menu contextuel permet également de désactiver un bloc si vous souhaitez qu'une opération ne soit plus réaliser sans complètement la supprimer de votre espace de travail.

## Présentation des catégories

### Variables

Cette catégorie spéciale contient toutes les variables déclarées dans votre espace de travail. Elle contient également les opérations usuelles pour modifier la valeur d'une variable, mais également des blocs permettant de récupérer la valeur de cette variable.

### Fonctions

⚠️ Cette section sera rédigée plus tard, l'intérêt de cette catégorie étant encore trop fable.

Cette catégorie spéciale contient toutes les fonctions déclarées dans votre espace de travail. 

### Math

Cette section contient toutes les opérations mathématiques usuelles. La première, très utile, permet notamment de définir une constante numérique.

### Text

Cette section contient toues les opérations textuelles usuelles. La première, très utile, permet notamment de définir une constante textuelle.

### Control

Cette section est petite mais contient un bloc très important : le bloc conditionnel "Si". Celui-ci permet de ne réaliser certaines actions seulement si une condition est remplie. Les conditions sont quant à elles plutôt à chercher dans la catégorie Logic.

### Logic

Cette section contient toutes les opérations de logiques usuels : comparaison de valeur, négation, etc. Ces blocs sont à utiliser en conjonction avec les blocs de contrôle.

### Loops

Cette section contient tous les blocs permettant de réaliser une ou plusieurs actions de manières itératives sur plusieurs valeurs. À l'intérieur de chacun de ces blocs, nous pouvons insérer de nouveaux blocs avec des encoches verticales.

### List

Cette section contient les blocs permettant de travailler avec les listes de valeurs. Très utile, cela permet par exemple de trier une liste, vérifier qu'une valeur est présente, etc. Ces blocs sont souvent très utilisés avec les blocs itératifs (voir Loops).

### Foundry

Cette section spéciale contient tout un tas de blocs dédiés à des fonctionnalités propres à Foundry. Vous trouverez donc plusieurs sous-catégories, chacune correspondant à un élément du logiciel : les acteurs, les jetons, les scènes, etc. Dans la mesure du possible, il est recommandé d'utiliser un maximum les blocs de cette section et de ces sous-sections pour vos macros.

