# Simulateur de futurs : description de l'application

## 1. Vision

L'application est un simulateur, présenté comme un jeu, qui aide les acteurs de la vie publique (États, entreprises, associations, citoyens) à mieux voir les conséquences de leurs choix.

On y construit un modèle du monde, on le fait avancer dans le temps, on teste des décisions et on compare les futurs obtenus.

**Objectif : trouver les décisions qui rendent le plus grand nombre de personnes heureuses, sans sacrifier les minorités.**

L'application ne prédit pas l'avenir. Elle montre des futurs **possibles**, avec leur degré d'incertitude et les hypothèses sur lesquelles ils reposent. // non je veux qu'un seul futur possible, le futur le plus probable. Après j'aimerais que les utilisateur puissent chosir de voir qu'est ce qu'il se passerait si telle action ou événement se produirait

### La boucle d'utilisation

1. **Explorer** le monde sous forme de graphe.
2. **Contribuer** : ajouter des éléments, des liens et des preuves.
3. **Évaluer** : une IA, le Génie, note chaque contribution.
4. **Simuler** : avancer dans le temps avec le levier temporel.
5. **Décider** : créer des scénarios et comparer leur effet sur le bonheur. // ducoup ca dépend ce que tu veux dire, mais non.

---

## 2. Le monde sous forme de graphe

- Chaque **nœud** est un élément de la simulation.
- Chaque **arc** est un lien entre deux éléments.

Le graphe est **orienté** : « une usine pollue une rivière » ne signifie pas « la rivière pollue l'usine ». Une relation réciproque se représente par un arc à double sens. // Je ne pense pas que cela soit une bonne chose d'orienté le graph car chaque lien possède différente relation et que c'est a ce niveau que l'on devrait choisir l'orientation.

### 2.1 Les éléments

Un élément est un composant abstrait. L'utilisateur peut créer n'importe quel **type** d'élément en choisissant les valeurs qui le composent. Un type peut hériter d'un autre : une entreprise est une organisation, qui est un personnage.

Types fournis par défaut (tous pourraient aussi être créés à la main) :

```
Élément
├── Personnage
│   ├── Groupe d'intérêt
│   ├── Organisation
│   │   ├── Association
│   │   ├── Entreprise
│   │   └── Parti politique
│   └── Personne
│       └── Personnalité politique
├── Action
├── Événement
│   ├── Évolution
│   └── Élection politique
├── Ressource
└── Pouvoir
```

### 2.2 Les valeurs

Un élément possède une ou plusieurs valeurs.

| Famille  | Type                  | Exemple                         |
| -------- | --------------------- | ------------------------------- |
| Simple   | Texte                 | Programme d'un parti            |
| Simple   | Nombre                | Taux de chômage                 |
| Composée | Liste                 | Membres d'une association       |
| Composée | Classement            | Priorités d'un gouvernement     |
| Composée | Classement avec score | Candidats et intentions de vote |
| Composée | Proportion            | Répartition d'un budget         |

### 2.3 Les liens

Un lien porte une ou plusieurs **relations**. Chacune décrit comment une valeur de l'élément source influence une valeur de l'élément cible :

- **sens** : augmente ou diminue ;
- **intensité** : une formule, simple (« +1 % donne −0,3 % ») ou libre ;
- **délai** : l'effet peut être immédiat ou apparaître après des mois ;
- **preuves** : un lien se justifie comme une valeur.

---

## 3. Les preuves

Rien n'est vrai par défaut : chaque valeur et chaque relation s'appuie sur une ou plusieurs preuves.

Une preuve contient :

- la **valeur proposée** par l'utilisateur ;
- pour un nombre, une **incertitude haute** et une **incertitude basse** ;
- une **source** (lien, document, étude) ou la mention « opinion personnelle » ;
- un **auteur** et une **date**.

### 3.1 Le Génie

Le Génie est un modèle de décision (par exemple GPT-6 Luna Decisions) qui note chaque preuve.

| Critère     | Question posée                             | S'applique à              |
| ----------- | ------------------------------------------ | ------------------------- |
| Véracité    | Est-ce vrai ?                              | Toutes les preuves        |
| Forme       | Est-ce bien écrit et conforme aux normes ? | Valeurs textuelles        |
| Pertinence  | Est-ce utile dans ce contexte ?            | Contributions nouvelles\* |
| Originalité | Est-ce que cela apporte du neuf ?          | Contributions nouvelles\* |

\* Valeurs d'un élément créé par un utilisateur, ou ajouts à une valeur composée d'un élément préexistant.

Chaque élément reçoit aussi une note globale de **véracité** et d'**originalité**.

Règles pour que le Génie reste digne de confiance :

- il **justifie** chaque note en quelques phrases ; // cela peut etre bien mais ducoup, il ne faudrait pas mettre un modèle de décision, car de telle modèle ne peuve pas écrire.
- il indique son **niveau de certitude** et peut répondre « je ne sais pas » ;
- ses notes sont **contestables** par les utilisateurs ;
- sa véracité s'appuie sur les **sources**, pas sur sa seule mémoire ; // meme remarque que au dssus
- le modèle utilisé doit pouvoir être **remplacé** sans refaire l'application. // oui, c'est important

### 3.2 De plusieurs preuves à une seule valeur

Quand des preuves se contredisent, la valeur affichée est une **moyenne pondérée** par la véracité et la pertinence. Le désaccord élargit la zone d'incertitude. L'utilisateur voit toujours les preuves qui ont produit le résultat.

---

## 4. Le temps

Chaque élément peut évoluer.

- Une **valeur numérique** est une fonction d'au moins un paramètre `t`.
- Les **autres valeurs** changent par étapes (un parti modifie son programme à une date donnée).

Pour créer une courbe sans écrire de formule, l'utilisateur **place des points** ; une interpolation trace la courbe. La méthode par défaut ne doit pas inventer de pics entre deux points (interpolation cubique monotone, par exemple).

À l'écran, on distingue toujours :

- le **passé observé** (trait plein) ;
- le **futur projeté** (pointillés, avec une bande d'incertitude qui s'élargit).

### 4.1 Les scénarios

Un **scénario** est une branche du futur : « et si cette loi passait ? ». On le crée à partir d'une date, on y ajoute des actions ou des événements, puis on le compare au scénario de référence. C'est le cœur de l'aide à la décision.

// comme je l'ai déja dit, je ne verrai pas mon application comme cela

---

## 5. Les personnages et leur bonheur

### 5.1 Objectifs

Chaque personnage possède un ou plusieurs objectifs. Chacun a une importance, et **le total des importances vaut 100**. Chaque objectif se mesure à partir de valeurs du graphe (non pas que les utilisateur pourrait avoir le droit de débattre se chiffre comme les autre valeur en montionnant certaine chose qui ne sont pas dans le graph) et a un taux d'accomplissement entre 0 et 1.

**Bonheur d'un personnage** (sur 100) = somme des (importance × accomplissement).

> Exemple : « se loger » (importance 60, accompli à 50 %) et « avoir du temps libre » (importance 40, accompli à 80 %) donnent un bonheur de 30 + 32 = **62/100**.

### 5.2 Groupes d'intérêt

Un groupe d'intérêt réunit les personnes qui ont les mêmes objectifs, pour éviter les doublons. Il possède un **effectif**, et chaque personne ne doit être comptée qu'une fois dans le calcul global.

### 5.3 Bonheur global

La simulation affiche trois indicateurs côte à côte :

1. le **bonheur moyen**, pondéré par l'effectif des groupes ;
2. la **part de la population heureuse** (au-dessus d'un seuil, par exemple 60/100) ;
3. le **bonheur du groupe le plus malheureux**.

Un seul chiffre pourrait cacher qu'une décision profite à beaucoup en écrasant quelques-uns.

### 5.4 Impact

L'impact mesure à quel point un élément influence le bonheur d'un grand nombre de personnages. Il est **calculé**, pas saisi : on fait varier l'élément et on observe ce que devient le bonheur global.

---

## 6. Pouvoirs, ressources et actions

- Un **pouvoir** a une **force** (exemples : voter une loi, financer, mobiliser).
- Les **ressources** et les **personnages** possèdent zéro, un ou plusieurs pouvoirs.
- La **force d'une ressource** dépend de la force de ses pouvoirs.
- La **force d'un personnage** dépend de ses pouvoirs et de ceux de ses ressources.

Une **action** précise :

- les pouvoirs nécessaires et la force minimale requise ;
- pour chacun, s'il est **consommé** ou non ;
- sa durée et ses effets sur le graphe ;
- éventuellement, une probabilité de réussite.

Plusieurs personnages peuvent **unir leurs pouvoirs** pour accomplir une action.

---

## 7. Interface

```
┌──────────────────────────────────────────────────────────┐
│ [+]  Recherche, filtres              Bonheur : 62/100    │
│                                                     ┌──┐ │
│         ▲ ──────► ●          ┌──────────────┐       │  │ │
│         │         │          │ Panneau      │       │▓▓│ │
│         ▼         ▼          │ d'information│       │  │ │
│         ■ ◄────── ◆          └──────────────┘       └──┘ │
│                                                    2035  │
└──────────────────────────────────────────────────────────┘
```

### 7.1 Créer

En haut à gauche, un bouton **+** permet de créer n'importe quel élément ou lien. Le choix d'un type ouvre une petite fenêtre (modale) avec les champs adaptés. On peut aussi tirer un trait d'un nœud à un autre pour créer un lien.

### 7.2 Voyager dans le temps

À droite, un grand **levier temporel**, inspiré des commandes d'une machine à voyager dans le temps (comme dans _Doctor Who_). Le déplacer fait évoluer le graphe en direct. Un bouton lecture anime le temps.

### 7.3 Lire le graphe d'un coup d'œil

| Information                             | Représentation             |
| --------------------------------------- | -------------------------- | --------------------------------------------------------------------- |
| Famille de l'élément                    | Forme géométrique          |
| Impact                                  | Couleur, du pâle au vif    |
| Importance de l'effectif ou de la force | Taille                     |
| Véracité faible                         | Contour en pointillés      |
| Sens et intensité d'un lien             | Flèche et épaisseur        |
| Effet positif ou négatif                | Signe + ou − sur la flèche | (je pense que mettre des couleur comme pour l'impact est plus simple) |

La couleur n'est jamais le seul indice, pour rester lisible par les personnes daltoniennes.

### 7.4 Comprendre

Un clic sur un élément ou un lien ouvre un **panneau d'information** : valeurs, courbes, preuves, notes du Génie et éléments les plus influencés.

Quand le graphe devient grand, la **recherche**, les **filtres** et le **regroupement** par famille évitent l'effet « plat de spaghettis ».

---

## 8. Confiance et responsabilité

- **Données personnelles** : les opinions politiques sont des données sensibles (RGPD). Les citoyens ordinaires ne sont représentés que par des groupes anonymes ; les personnes nommées sont des figures publiques, pour leur rôle public.
- **Manipulation** : toute contribution est signée et datée, avec un historique. Une masse de preuves identiques ne doit pas peser plus qu'une preuve solide.
- **Transparence** : on peut toujours demander « pourquoi ce résultat ? » et remonter jusqu'aux preuves.

---

## 9. Première version

Commencer petit, sur un seul sujet (par exemple le logement dans une ville).

1. **Le graphe** : créer, relier et consulter des éléments à valeurs numériques.
2. **Le temps** : courbes par points, levier temporel, propagation des effets.
3. **Le bonheur** : objectifs, groupes d'intérêt, trois indicateurs.
4. **Les preuves** : saisie avec sources et notation par le Génie.
5. **Les scénarios** : comparer deux futurs.
6. **Ensuite** : pouvoirs, actions, élections, types personnalisés, valeurs composées, travail à plusieurs.

(j'aimerais que tu fasse tout d'un coup, car je sais que tu on est largement capable)

---

## 10. Questions à trancher

- Qui est le premier public visé : élus, associations, entreprises ou grand public ? un peut tout le monde, je vois cela comme un jux sérieux
- Est-ce d'abord un outil sérieux ou un jeu ? Y a-t-il des rôles, des défis, des scores ? ducoup un jeux sérieux. Le but d'un point de vue individuel et de maximiser la satisfaction d'un personnage, et d'un point de vue collectif d'améliorer le bonheur dans le monde.
- Le monde est-il commun à tous, ou chacun a-t-il le sien ? commun a tous, pour l'instant
- La simulation avance-t-elle par jour, par mois ou par année ? Son évolution est continue en peut la faire évoluer a l'aide d'un slider, aussi je ne l'ai pas mis mais cela pourrais etre utile de mettre une date en année, mois, jour, heure, minute pour que l'utilisateur puisse choisir plus précisement la date que a l'aide du slider
- Qui peut contester une note du Génie, et qui tranche ? tous le monde peut contesté une preuve, aibsi que la note du génie. On appelle ca une sous preuve, chaque sous preuve est noté par le génie est en fonction de cette note la sous preuve influence la preuve aisi que la décision du génie.
