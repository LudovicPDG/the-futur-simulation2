# Description 

j'aimerais faire un projet de simulation / jeu du futur pour aider les différent acteur de la vie publique (entreprise, association, état etc...) A avoir une meilleur vision du futur et a prendre de meilleur décision, dans le but d'essayer de faire en sorte que le plus grand nombre de personne soit heureuse dans le monde. 

## Détail

mon application se présenterais sous la forme d'un graph non orienté.

ou chaque noeud du graph serait un élément de la simulation.

et ou chaque arc représenterais les lien qu'il existe entre les différent élément.

chaque élément  peut avoir une ou plusieur valeur.

Chaque lien peut avoir une ou plusieur relation qui décrit comment les différente valeur de deux noeud s'influence.

Un élément est un composant abstrait, l'utilisateur peut créer n'importe quelle type d'élément, en lui assignant différent type de valeur.

Comme type de valeur il existe:

les valeur simple:

- valeur textuelle

- valeur numérique

les valeur composer / complexe:

- liste

- classement

- classement avec score

- proportion

Chaque valeur doit posséder un système de preuve, ayant une ou des preuve:

pour chaque preuve l'utilsateur doit assigné la valeur qu'il souhaite (et pour les preuve numérique deux incertitude une uncertitude haute et basse).

chaque preuve doit etre noté par une IA nommé le génie.

cette IA doit assigné différent parametre a chaque preuve qui sont:

- la véracité: a quelle point ce que dit l'utilisateur est vrai
- la relevance: a quelle point ce qu'écrit l'utilisateur est relevant en ce qui concerne le contexte
- l'originalité: A quelle point ce qu'écrit l'utilisateur est original et aporte quelle que chose de nouveau.
- la forme (seulement pour les valeur textuelle): A quelle point ce qu'écrit l'utilisateur respect certaine norme. Est que le texte soit bien écrit.

Chaque valeur aura une véracité et une forme

les valeur faisant partie d'un élément qui n'est pas préxistant ou d'une valeur composé d'un élément préxistant aura une originalité et une relevence

Chaque élément possdera une originalité et une véracité.

chaque élément devra pouvoir évoluer dans le temps.

Donc les valeur numérique seront des fonction ayant au moins un parametre t.

pour aider l'utilisateur a créer plus facilement une fonction, il pourras placer différent point d'interpolation sur la courbe. ensuite une fonction d'interpolation viendra tracer la courbe qu'il veut.

Par défaut meme si l'utilisateur peut créer n'importe quelle type d'élément. La simulation comportera des type d'élément préexistant comme:

- des personnage:
    - des groupe d'interet
    - des organisation:
        - des assocation
        - des entreprise
        - des partie politique
    - des personne:
        - politique
- des action
- des évenement:
    - des évolution
    - éléction politique
- des ressource

(tous devra etre créable, c'est un dire je pourrais créer un élement abstrait personnage, groupe d'intéret, organisation etc...)

Chaque personnage possédera un ou plusieur objectif ayant chacun un niveau d'importance dans le tout vaudra 100.

L'acomplissement ou non de ces objectif déterminera le niveau de bonheur sur 100 de chaque personnage.

l'objectif est de maximiser la satisfaction global de tout les groupe d'interet.

Les groupe d'intéret est un type d'abstrait permettant de regrouper toute les personne ayant les meme objectif pour éviter de faire des  doublon.

Chaque element de la simulation possedera un impact qui est un nombre qui détermine a quelle point chaque element de la simulation, impact la satifaction d'un grand nombre de personnage.

Les ressource et les personnage peuve posseder 0 ou des pouvoir. chaque pouvoir possède une force.

chaque ressource possede une force qui dépend de la force de ces pouvoir

Chaque personnage possède une force qu'il dépend de la force de ces pouvoir et du pouvoir des ressource.

Chaque action dans la simulation pour etre accomplie devra necessité des pouvoir qui seront consomé ou non.

En haut a gauche de l'écrant il devrait il y avoir un petit bouton en forme de plus, qui permettrait a l'utilisateur de créer n'importe quelle élément ou n'importe quelle lien.

Quand il clique sur par exemple créer un personnage cela devrait affiché un petit composant modal lui permettant de créer un personnage.

Le génie dont je parle serais un model de décision comme  GPT-6 Luna Decisions.

a droite il devrait avoir un slider avec un curseur de cabine a voyager dans le temps (un peu ayant la forme de celle dans doctor who).

chaque element devrait etre facilement reconnaissable par exemple en les élément de la meme famille devrait avoir la meme forme géométrique. 

les différent parametre d'un élément ou lien devrait etre facilement visible. Par exemple son impact porrait etre vue par sa couleur.

quand en clique sur un élément ou un lien cela devraie ouvrir ubn panneau d'information détaillant toute ses valeur.
