---
title: Glossaire des relations
weight: 1
---

# Glossaire des relations

Codes des relations binaires, avec leur sens, le mot du texte qui les signale et un exemple. Ce sont les étiquettes des arêtes sur la page **Relations** de l'interface.

- [Codage 1969](#codage-1969) : opérateurs grecs, livre de Pêcheux, annexe I, p. 115
- [Codage 1972](#codage-1972) : connecteurs numérotés, manuel, annexe 2, p. 54

## Lire les exemples

Une relation relie un énoncé **dominant** (à gauche) à un énoncé **dépendant** (à droite) : $E_i\ \psi\ E_j$. Dans les exemples, chaque énoncé est écrit en abrégé, entre parenthèses : sujet, verbe, préposition (`*` pour un complément direct), complément, réduits à leur lemme. La forme F et la plupart des déterminants sont omis. Ainsi, « Le facteur perdit une lettre » s'écrit *(facteur perdre \* lettre)*.

Les exemples viennent du texte d'Alice, le corpus de l'annexe I du livre, sauf ceux qui portent sur le facteur et la lettre : ceux-là sont construits pour l'illustration.

## Codage 1969

Pêcheux, *Analyse automatique du discours* (1969), annexe I, p. 115. L'ensemble des relations binaires est $\psi = \{\alpha, \delta_1, \delta_2, \varphi_1 \ldots \varphi_n, \varphi_\alpha\}$ (p. 95).

### Adjonctions : un énoncé précise un nom d'un autre énoncé

Un adjectif, un complément du nom ou une relative forment un énoncé à part, qui se rattache au nom qu'ils précisent (transformation T2, p. 48-50). L'opérateur dit **quel nom** de l'énoncé dominant est précisé : le sujet ($\delta_1$) ou le complément ($\delta_2$).

| Code | Sens | Marqueur dans le texte | Exemple : phrase | Exemple : relation | Source |
| --- | --- | --- | --- | --- | --- |
| **δ1** | l'énoncé dépendant précise le **sujet** (N1) de l'énoncé dominant | adjectif, complément du nom ou relative qui porte sur le sujet | Le facteur **pressé** perdit une lettre. | (facteur perdre \* lettre) δ1 (facteur ε \* pressé) | annexe I, p. 115 (1 δ1 2, 9 δ1 12…) |
| **δ2** | l'énoncé dépendant précise le **complément** (N2/3) de l'énoncé dominant | adjectif, complément du nom ou relative qui porte sur le complément | Le facteur perdit une lettre **importante**. | (facteur perdre \* lettre) δ2 (lettre ε \* important) | annexe I, p. 115 (23 δ2 24) |

La même règle vaut pour un complément du nom (« le Valet **de Cœur** » donne *(valet ε de Cœur)*) et pour une relative (« le facteur **qui était pressé** » donne *(facteur être \* pressé)*) : seul compte le nom précisé.

Le livre emploie aussi δ1 pour un complément circonstanciel, rattaché comme un énoncé à part : « il avait une trompette **dans une main** » donne *(lapin avoir \* trompette)* δ1 *(lapin avoir dans main)* (annexe I, 20 δ1 21).

### Liaisons : deux propositions sont reliées par un mot ou une ponctuation

| Code | Sens | Marqueur dans le texte | Exemple : phrase | Exemple : relation | Source |
| --- | --- | --- | --- | --- | --- |
| **φ1** | simultanéité temporelle | lorsque, quand | **Quand** ils arrivèrent, le Roi et la Reine étaient assis sur des trônes. | (ils arriver) φ1 (roi asseoir sur trône) | annexe I, p. 115 (1 φ1 4) |
| **φ2** | enchaînement simple de deux phrases | point (.) | …assis sur des trônes**.** Une grande foule les entourait. | (roi asseoir sur trône) φ2 (foule entourer \* roi) | annexe I, p. 115 |
| **φ3** | coordination | et | Le Roi **et** la Reine étaient assis. | (roi asseoir) φ3 (reine asseoir) | annexe I, p. 115 |
| **φ4** | explication, développement | deux-points (:) | Près du Roi se tenait le Lapin Blanc **:** il avait une trompette. | (lapin se tenir près de roi) φ4 (lapin avoir \* trompette) | annexe I, p. 115 |
| **φ5** | conséquence | si… que, au point que | Elles étaient **si** appétissantes **qu'**Alice eut une envie folle. | (tarte être \* appétissant) φ5 (Alice avoir \* envie) | annexe I, p. 115 |

### Autres opérateurs

| Code | Sens | Marqueur dans le texte | Exemple : phrase | Exemple : relation | Source |
| --- | --- | --- | --- | --- | --- |
| **φ6** | un nom recouvre un prédicat : le nom est rétabli sous forme de verbe | nom suivi d'un infinitif ou d'un complément (« envie de… ») | Alice eut une **envie** folle **de les manger**. | (Alice avoir \* envie) φ6 (Alice manger \* tarte) | p. 115 (32 φ6 34) ; non défini dans la liste de l'annexe I, voir ci-dessous |
| **α** | double écriture d'un verbe à trois arguments : le troisième argument forme un second énoncé | complément indirect d'un verbe qui a déjà un complément direct | Ève donne une pomme **à Adam**. | (Ève donner \* pomme) α (Ève donner à Adam) | p. 82 ; pp. 94-95 |
| **φα** | **ordre** : l'énoncé de gauche vient avant celui de droite parmi les énoncés qui dépendent d'un même énoncé | aucun : relation ajoutée par **saturation** | voir ci-dessous | | pp. 60-63 |

**φ6.** Le livre l'emploie dans la table des relations (32 φ6 34), sans le définir. La lecture retenue, d'après les énoncés 32 et 34, est celle d'un nom qui recouvre un prédicat. Son équivalent en 1972 est le connecteur 11 (que). Voir [Choix d'adaptation et limites](../methode/choix-et-limites.md).

### φα, la relation d'ordre

Les autres opérateurs disent **ce qui relie** deux énoncés. φα dit seulement **dans quel ordre** viennent deux énoncés qui dépendent du même énoncé.

Exemple : « Le facteur qui était pressé perdit une lettre qui venait de loin. »

| Énoncé | Contenu | Relation |
| --- | --- | --- |
| $E_1$ | (facteur perdre \* lettre) | dominant |
| $E_2$ | (facteur être \* pressé) | $E_1$ δ1 $E_2$ |
| $E_3$ | (lettre venir de loin) | $E_1$ δ2 $E_3$ |

$E_2$ et $E_3$ dépendent tous deux de $E_1$. La saturation ajoute $E_2$ φα $E_3$ : « pressé » vient avant « venir de loin » dans la phrase. Sans cette relation, rien n'indiquerait l'ordre des deux dépendants : l'ensemble des relations binaires n'est pas ordonné. Voir [La saturation](../methode/relations.md#relations-ajoutées-par-saturation).

Comme φα n'est pas une dépendance, il est dessiné en pointillés dans le graphe, ne forme pas de zone de similitude (choix D8) et n'entre pas dans le calcul des dépendances entre domaines (choix R2). Il n'existe pas en 1972.

## Codage 1972

Haroche & Pêcheux, *Manuel pour l'utilisation de la méthode AAD* (T.A. Informations, 1972, n° 1), annexe 2, p. 54 : tableau des connecteurs. Le manuel remplace les lettres grecques par des nombres à deux chiffres, regroupés par familles.

### Détermination des noms (annexe 1, étape 10)

| Code | Équivalent 1969 | Sens |
| --- | --- | --- |
| **01** | δ1 | l'énoncé dépendant précise le sujet |
| **02** | δ2 | l'énoncé dépendant précise le complément |

### Constructions entre énoncés d'un même prédicat (annexe 1, étapes 5 à 8)

Ces connecteurs n'ont pas d'équivalent dans l'annexe I du livre : ils ne sont donc **pas notés en 1969** (voir [Étape 3](../etapes/3-relations.md)). Le symbole S marque, dans l'énoncé dominant, la place de l'énoncé qui en dépend ; X marque un sujet non exprimé.

| Code | Abréviation | Nom | Quand | Exemple | Source |
| --- | --- | --- | --- | --- | --- |
| **05** | IMP | construction impersonnelle | un verbe ou un adjectif impersonnel commande une proposition | « Il convient de décider » : (S CONVENIR Ø Ø) IMP (X DÉCIDER Ø Ø) | § 3.14221 |
| **06** | PRG1 | modalité de premier type | le sujet de l'infinitif est **le sujet** du verbe modalisant (pouvoir, devoir…) | « Jules peut venir à Paris » : (JULES POUVOIR Ø Ø) PRG1 (JULES VENIR À PARIS) | § 3.1422221, p. 27-28 |
| **07** | PRG2 | modalité de second type | le sujet de l'infinitif est **le complément** du verbe modalisant (écouter, faire, laisser…) | « Pierre écoute le train passer » : (PIERRE ÉCOUTER \* L TRAIN) PRG2 (L TRAIN PASSER Ø Ø) | § 3.1422222 |
| **08** | SPE | prédicat à plus de deux arguments | le verbe a un troisième argument (équivalent de α en 1969) | (ARTHUR DONNER \* U FLEUR) SPE (ARTHUR DONNER À CAMILLE) | annexe 2 ; p. 33 |
| **09** | CIRC | construction circonstancielle | complément de lieu, de temps, de manière… rattaché au verbe | « il avait une trompette dans une main » : (lapin avoir \* trompette) CIRC (lapin avoir dans main) | annexe 2 |

### Complétives (annexe 1, étape 5)

Une proposition complète un verbe, ou un nom qui recouvre un prédicat. Le connecteur est le mot qui l'introduit.

| Code | Connecteur | Exemple |
| --- | --- | --- |
| **11** | que | « Jean assure que… » : (JEAN ASSURER \* S) QUE (…) (§ 3.142221) ; « Pierre attend la venue de Jean » (§ 3.1425, p. 33) |
| **12** | comme | |
| **13** | si | |
| **14** | comment | |
| **15** | combien | |
| **16** | pourquoi | |

### Relation temporelle

| Code | Connecteurs |
| --- | --- |
| **20** | et, pendant que, tandis que, cependant que, en |
| **21** | tant que |
| **22** | lorsque, comme, alors que, quand |
| **23** | puis, et puis |
| **24** | sitôt que, aussitôt que, dès que |
| **25** | depuis que |
| **26** | en attendant que, jusqu'à ce que |
| **27** | tantôt… tantôt |
| **28** | avant que |
| **29** | après que |
| **30** | enfin |

### Rapprochement, opposition, disposition

| Code | Connecteurs |
| --- | --- |
| **40** | et, VIRGULE |
| **41** | que (comparatif), comme, ainsi, de même que |
| **42** | plus que |
| **43** | autant que |
| **44** | moins que |
| **45** | comme si |
| **46** | loin que |
| **47** | mais, cependant, néanmoins, par contre, après tout, pourtant, au contraire, en revanche, toutefois, encore que, alors que, si ce n'est que, à la vérité, il reste que, tandis que |
| **48** | plutôt que |
| **49** | ou, ou bien, au lieu que |

### Enchaînement, explicitation

| Code | Connecteurs |
| --- | --- |
| **60** | VIRGULE, marque d'arrêt non qualifiée, et, et puis |
| **61** | au reste, du reste, d'ailleurs, bien plus, en surplus, et de plus |
| **62** | enfin |
| **63** | c'est-à-dire que |

### Causalité, finalité

| Code | Connecteurs |
| --- | --- |
| **70** | or |
| **71** | en effet, car, parce que |
| **72** | d'autant plus que, vu que, étant donné que, attendu que, puisque |
| **73** | de sorte que, de façon que, de manière que, afin que, pour que |
| **74** | au point que |
| **75** | aussi, donc, ainsi, c'est pourquoi, par conséquent |
| **76** | de crainte que, de peur que |

### Condition, concession

| Code | Connecteurs |
| --- | --- |
| **80** | si, supposé que, à condition que, en cas que |
| **81** | suivant que |
| **82** | même si, quand même |
| **83** | sans que |
| **84** | à moins que, sauf que, excepté que |
| **85** | bien que, quoique |

### Énoncé vide

| Code | Connecteurs |
| --- | --- |
| **99** | connexion à un énoncé vide |

### Réécritures prévues par le manuel (p. 54)

- `outre que A, B → B et de plus A (61)`
- `ni A, ni B → NEG (A) et NEG (B) (40)`
- `A sinon B → B si NEG (A) (80)`
- `soit A soit B → A ou B (49)`

Un mot de liaison absent de ce tableau est noté `?[mot]` par le programme, pour être repéré.
