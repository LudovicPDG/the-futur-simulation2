# Simulateur du futur : description de l'application

## 1. Vision

L'application est un **jeu sérieux** de simulation, ouvert à tous : citoyens, associations, entreprises, élus, États. Elle aide chacun à mieux voir les conséquences de ses choix et à prendre de meilleures décisions.

On y construit ensemble un modèle du monde, et la simulation en déduit **le futur le plus probable**. On peut ensuite se demander « et si… ? » pour voir ce qui changerait si une action ou un événement se produisait.

Le jeu a deux buts :

- **individuel** : rendre son personnage le plus satisfait possible ;
- **collectif** : améliorer le bonheur dans le monde, sans sacrifier les minorités.

Il n'y a pour l'instant qu'**un seul monde, commun à tous les joueurs**.

### La boucle de jeu

1. **Explorer** le monde sous forme de graphe.
2. **Contribuer** : ajouter des éléments, des liens et des preuves.
3. **Débattre** : contester une preuve ou une note.
4. **Voyager dans le temps** pour voir le futur le plus probable.
5. **Essayer** : « et si cette action ou cet événement se produisait ? »

---

## 2. Le monde sous forme de graphe

- Chaque **nœud** est un élément de la simulation.
- Chaque **arête** est un lien entre deux éléments.

Le graphe est **non orienté** : un lien indique seulement que deux éléments sont en relation. Le sens se définit **dans chaque relation** portée par le lien, car un même lien peut agir dans les deux directions.

> Exemple : entre une usine et une rivière, une relation va de l'usine vers la rivière (elle la pollue) et une autre de la rivière vers l'usine (elle lui fournit de l'eau).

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

### 2.3 Les liens et les relations

Un lien porte une ou plusieurs **relations**. Chacune décrit comment une valeur d'un élément influence une valeur de l'autre :

- **direction** : quelle valeur influence quelle valeur ;
- **effet** : positif (augmente) ou négatif (diminue) ;
- **intensité** : une formule, simple (« +1 % donne −0,3 % ») ou libre ;
- **délai** : l'effet peut être immédiat ou apparaître après des mois ;
- **preuves** : une relation se justifie comme une valeur.

---

## 3. Les preuves

Rien n'est vrai par défaut : chaque valeur et chaque relation s'appuie sur une ou plusieurs preuves.

Une preuve contient :

- la **valeur proposée** par l'utilisateur ;
- pour un nombre, une **incertitude haute** et une **incertitude basse** ;
- une **source** (lien, document, étude) ou la mention « opinion personnelle » ;
- un **auteur** et une **date**.

### 3.1 Le Génie

Le Génie est l'IA qui note chaque preuve.

| Critère     | Question posée                             | S'applique à              |
| ----------- | ------------------------------------------ | ------------------------- |
| Véracité    | Est-ce vrai ?                              | Toutes les preuves        |
| Forme       | Est-ce bien écrit et conforme aux normes ? | Valeurs textuelles        |
| Pertinence  | Est-ce utile dans ce contexte ?            | Contributions nouvelles\* |
| Originalité | Est-ce que cela apporte du neuf ?          | Contributions nouvelles\* |

\* Valeurs d'un élément créé par un utilisateur, ou ajouts à une valeur composée d'un élément préexistant.

Chaque élément reçoit aussi une note globale de **véracité** et d'**originalité**.

Le Génie réunit deux modèles aux rôles distincts :

| Rôle                  | Modèle                                                     | Ce qu'il fait                                                           |
| --------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Noter**             | Un modèle de décision (par exemple GPT-6 Luna Decisions)   | Donne les notes et son niveau de certitude                              |
| **Lire et expliquer** | Un modèle capable d'écrire et de consulter des documents   | Vérifie les sources, résume ce qu'elles disent et justifie chaque note |

Le premier ne sait pas rédiger, d'où le second. La justification peut n'être rédigée que lorsqu'un utilisateur la demande, pour limiter les coûts.

Règles pour que le Génie reste digne de confiance :

- sa note de véracité s'appuie sur les **sources**, pas sur sa seule mémoire ;
- il indique son **niveau de certitude** et peut répondre « je ne sais pas » ;
- chaque note peut être **justifiée** et **contestée** ;
- chacun des deux modèles peut être **remplacé** sans refaire l'application.

### 3.2 Contester : les sous-preuves

**Tout le monde** peut contester une preuve ou la note que le Génie lui a donnée, en déposant une **sous-preuve** (un argument, une source contraire).

1. Le Génie note la sous-preuve.
2. Selon cette note, la sous-preuve pèse plus ou moins sur la preuve contestée.
3. Le Génie réévalue la preuve en tenant compte de ses sous-preuves.

Une sous-preuve bien notée peut donc changer sa décision, alors qu'une sous-preuve faible n'a presque aucun effet. Une sous-preuve peut elle-même être contestée de la même manière.

### 3.3 De plusieurs preuves à une seule valeur

Quand des preuves se contredisent, la valeur affichée est une **moyenne pondérée** par la véracité et la pertinence. Le désaccord élargit la zone d'incertitude. L'utilisateur voit toujours les preuves qui ont produit le résultat.

---

## 4. Le temps

Chaque élément peut évoluer. Le temps est **continu**.

- Une **valeur numérique** est une fonction d'au moins un paramètre `t`.
- Les **autres valeurs** changent à des dates précises (un parti modifie son programme un jour donné).

Pour créer une courbe sans écrire de formule, l'utilisateur **place des points** ; une interpolation trace la courbe. La méthode par défaut ne doit pas inventer de pics entre deux points (interpolation cubique monotone, par exemple).

### 4.1 Le futur le plus probable

La simulation montre **un seul futur** : le plus probable au vu des preuves.

- Chaque événement ou action à venir a une **probabilité**, qui se justifie et se conteste comme toute autre valeur.
- Il figure dans le futur affiché s'il est plus probable qu'improbable.
- Quand les preuves changent, ce futur est recalculé.

Ce futur reste une estimation. À l'écran, on distingue toujours :

- le **passé observé** (trait plein) ;
- le **futur estimé** (pointillés, avec une marge d'incertitude qui s'élargit avec le temps).

### 4.2 Le mode « Et si… ? »

L'utilisateur choisit une action ou un événement et une date, et voit ce qui se passerait. Il peut en combiner plusieurs.

Cet essai est **personnel et temporaire** : il ne modifie pas le monde commun. Un bandeau rappelle qu'on est dans ce mode, les éléments qui changent sont mis en évidence, et un bouton ramène au futur le plus probable.

---

## 5. Les personnages et leur bonheur

### 5.1 Objectifs

Chaque personnage possède un ou plusieurs objectifs. Chacun a une importance, et **le total des importances vaut 100**. Chaque objectif a un **taux d'accomplissement** entre 0 et 1.

Ce taux est une valeur comme les autres : il se prouve et se débat. Les utilisateurs peuvent s'appuyer sur les valeurs du graphe, mais aussi invoquer des éléments qui **ne figurent pas dans le graphe**.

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
│ [+]  Recherche      Moi : 55/100    Monde : 62/100       │
│                                                     ┌──┐ │
│         ▲ ─────── ●          ┌──────────────┐       │  │ │
│         │         │          │ Panneau      │       │▓▓│ │
│         │         │          │ d'information│       │  │ │
│         ■ ─────── ◆          └──────────────┘       └──┘ │
│                                        12/03/2035 14:30  │
└──────────────────────────────────────────────────────────┘
```

### 7.1 Créer

En haut à gauche, un bouton **+** permet de créer n'importe quel élément ou lien. Le choix d'un type ouvre une petite fenêtre (modale) avec les champs adaptés. On peut aussi tirer un trait d'un nœud à un autre pour créer un lien.

### 7.2 Voyager dans le temps

À droite, un grand **levier temporel**, inspiré des commandes d'une machine à voyager dans le temps (comme dans _Doctor Who_). Le déplacer fait évoluer le graphe en direct. Un bouton lecture anime le temps.

Sous le levier, un champ permet de saisir une date précise : **année, mois, jour, heure et minute**.

### 7.3 Lire le graphe d'un coup d'œil

| Information                             | Représentation                                   |
| --------------------------------------- | ------------------------------------------------ |
| Famille de l'élément                    | Forme géométrique                                |
| Impact d'un élément                     | Couleur du nœud, du pâle au vif                  |
| Importance de l'effectif ou de la force | Taille du nœud                                   |
| Véracité faible                         | Contour en pointillés                            |
| Intensité d'un lien                     | Épaisseur du trait                               |
| Effet positif, négatif ou mixte         | Couleur du trait : bleu, orange ou gris          |
| Direction des relations                 | Flèches affichées quand le lien est sélectionné  |

La couleur n'est jamais le seul indice, pour rester lisible par les personnes daltoniennes : un signe **+**, **−** ou **±** apparaît au survol du lien.

### 7.4 Comprendre

Un clic sur un élément ou un lien ouvre un **panneau d'information** : valeurs, courbes, preuves, sous-preuves, notes du Génie et éléments les plus influencés.

Quand le graphe devient grand, la **recherche**, les **filtres** et le **regroupement** par famille évitent l'effet « plat de spaghettis ».

---

## 8. Confiance et responsabilité

- **Données personnelles** : les opinions politiques sont des données sensibles (RGPD). Les citoyens ordinaires ne sont représentés que par des groupes anonymes ; les personnes nommées sont des figures publiques, pour leur rôle public.
- **Manipulation** : toute contribution est signée et datée, avec un historique. Une masse de preuves ou de sous-preuves identiques ne doit pas peser plus qu'une seule preuve solide.
- **Transparence** : on peut toujours demander « pourquoi ce résultat ? » et remonter jusqu'aux preuves.

---

## 9. Périmètre de la version

Toutes les fonctionnalités sont réalisées **en une seule version** :

- le graphe, les types d'éléments (fournis et personnalisés) et toutes les familles de valeurs ;
- les liens et leurs relations ;
- les preuves, les sous-preuves et le Génie ;
- le temps continu, le futur le plus probable et le mode « Et si… ? » ;
- les objectifs, les groupes d'intérêt, le bonheur et l'impact ;
- les pouvoirs, les ressources, les actions et les élections ;
- le travail à plusieurs sur le monde commun.

Un monde d'exemple sur un sujet précis (le logement dans une ville) permet de tester l'ensemble.

---

## 10. Questions à trancher

- Comment un joueur obtient-il son personnage : il le crée, ou il choisit un groupe d'intérêt existant ?
- Un joueur peut-il faire agir son personnage dans le monde commun, ou seulement essayer des actions en mode « Et si… ? »
