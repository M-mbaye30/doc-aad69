---
title: Les pages
weight: 1
---

# Les pages de l'interface

Les captures de cette page ont été faites sur deux corpus : le texte d'Alice de l'annexe I du livre (pages Corpus à Relations), puis un corpus de deux récits (pages Comparaison à Journal).

## Organisation de l'écran

| Zone | Contenu |
| --- | --- |
| **Bandeau du haut** | nom du corpus chargé ; choix de la version affichée (**1969**, **1972**, **Les deux**) ; lien **Réglages modifiés (n)**, qui ouvre le panneau des [réglages](reglages.md) |
| **Menu de gauche** | les étapes, numérotées. Le chiffre à droite d'une étape donne son résultat principal (nombre d'énoncés, de zones, de domaines…). Quand les deux versions sont affichées, les deux nombres sont séparés par une barre : `5 \| 4` = 5 domaines en 1969, 4 en 1972. Au survol, une infobulle indique l'état de l'étape (voir ci-dessous). |
| **Contenu** | l'étape courante. Avec « Les deux », la version 1969 est à gauche et la version 1972 à droite. |
| **Bas de page** | étape précédente, **Télécharger l'analyse (ZIP)** (voir [Export](export.md)), étape suivante |

### État des étapes

Le chiffre à droite d'une étape donne son résultat principal ; au survol, une infobulle indique son état :

| État | Sens |
| --- | --- |
| prêt | l'étape est calculée et a un résultat |
| vide | l'étape est calculée, mais ne donne rien (par exemple aucune zone) |
| à venir | l'étape n'est pas encore calculée |
| à lancer | l'étape attend une action : lancer le linguiste LLM |
| erreur | le linguiste LLM a été lancé et a échoué |
| non calculé | aucun corpus n'est chargé |
| non disponible | l'outil nécessaire n'est pas installé, ou le corpus vient de tableaux CSV |

Les boutons en bas de page mènent à l'étape précédente et à l'étape suivante.

### Liste des pages

La version affichée (1969, 1972 ou les deux) se choisit dans le bandeau du haut, sur toutes les pages.

| Page | Étape | Ce qu'on y fait |
| --- | --- | --- |
| **Corpus** | 1 | charger les textes, les fichiers CoNLL-U ou les tableaux CSV ; télécharger le CoNLL-U |
| **Linguiste** | 2 | lancer le linguiste LLM ; relire ses suggestions, déjà appliquées, et refuser ou corriger celles qui ne conviennent pas |
| **Propositions** | 1-2 | consulter les phrases analysées |
| **Énoncés** | 2 | consulter et corriger les énoncés ; trancher les anaphores ambiguës |
| **Relations** | 3 | voir le graphe des relations de chaque réalisation, en deux vues (boîtes ou numéros) |
| **Comparaison** | 4 | voir les zones de similitude, avec $P_1$, $P_2$ et le score |
| **Domaines** | 5 | voir les chaînes et les domaines (1969), les domaines et le coefficient d'homogénéité (1972) |
| **Regroupements** | 5 bis | regroupement hiérarchique, dendrogramme, accord avec les domaines |
| **Entre domaines** | 6 | voir les relations entre domaines |
| **Hyperdomaines** | 7 | voir et nommer les hyperdomaines |
| **Journal** | | voir les réglages appliqués, les écarts aux réglages du livre et les corrections |

Les pages **Linguiste** et **Propositions** n'apparaissent que si le corpus vient de textes ou de fichiers CoNLL-U. Le parcours complet compte alors onze pages, et le parcours par tableaux CSV en compte neuf.

## 1. Corpus

Trois onglets correspondent aux trois [formats d'entrée](../demarrer/corpus.md) : **Saisir ou ajouter des textes**, **Corpus déjà analysé (CoNLL-U)** et **Tables CSV**.

Pour des textes, chaque réalisation (appelée « discours » dans l'interface, voir [Préparer un corpus](../demarrer/corpus.md)) a un nom et un texte. On peut coller le texte ou déposer des fichiers `.txt` ou `.md`. Le bouton **Ajouter un discours** ouvre un nouveau champ. **Analyser avec Stanza et charger** lance l'[étape 1](../etapes/1-analyse.md).

![Saisie d'une réalisation](images/interface/corpus-saisie.png)

Une fois le corpus chargé, la page résume le nombre de réalisations et de phrases. Si le corpus ne contient qu'une réalisation, un avertissement rappelle qu'aucune zone de similitude ne pourra être formée.

![Corpus chargé](images/interface/corpus-charge.png)

## 2. Linguiste

Le bouton de lancement envoie le texte et l'analyse de Stanza au [linguiste LLM](../outils/linguiste-llm.md). Les suggestions sont **appliquées automatiquement**. Pour chaque phrase concernée, un volet **suggestion : afficher** permet de lire chaque suggestion et sa raison, puis de la **refuser** ou de la **modifier**.

La ligne de résumé donne le nombre de suggestions appliquées et refusées, le modèle et la version de la consigne. Le volet **Suggestions écartées automatiquement** liste celles que les contrôles du code ont rejetées, avec leur motif. La case **Seulement les phrases avec suggestions** masque les autres phrases.

![Page Linguiste](images/interface/linguiste.png)

## 3. Propositions

Cette page est descriptive : elle ne modifie ni les énoncés ni les scores. Elle montre les prédicats repérés dans l'arbre de Stanza, une fois les rattachements du linguiste appliqués.

À gauche, la liste des prédicats de chaque réalisation. À droite, pour le prédicat sélectionné : la phrase, son arbre de dépendances (arcs étiquetés avec les relations UD), sa position dans l'arbre, son sujet et les prédicats qui lui sont liés.

![Page Propositions](images/interface/propositions.png)

## 4. Énoncés

Les énoncés à huit cases, discours par discours, avec 1969 et 1972 côte à côte. Le numéro d'un énoncé est un lien vers sa page de **correction** (voir [Corrections](#corrections)).

![Page Énoncés](images/interface/enonces.png)

Plus bas, le tableau **Anaphores rétablies** liste chaque pronom examiné : sa phrase, l'antécédent retenu, la règle appliquée (règle du programme ou linguiste LLM) et le statut (résolue, ambiguë, sans candidat). Un clic sur une ligne affiche le contexte du pronom et les énoncés extraits de sa phrase. Le rétablissement vaut pour les deux versions ; seul le déterminant change (L ou LS en 1969, R en 1972).

![Anaphores rétablies](images/interface/anaphores.png)

## 5. Relations

Chaque discours est dessiné comme un graphe : les nœuds sont les énoncés, les arêtes les relations. L'étiquette d'une arête est le code de la relation. Les arêtes $\varphi_\alpha$ sont en pointillés, car elles marquent un ordre et non une dépendance. La page **Glossaire**, accessible depuis cette page (lien « glossaire des relations », ouverte dans un nouvel onglet), donne le sens de chaque code (voir [Glossaire des relations](../reference/glossaire-relations.md)).

Deux vues du même graphe, choisies en haut de la page :

| Vue | Aspect |
| --- | --- |
| **Boîtes (libellé)** | chaque énoncé est une boîte avec son libellé ; les relations sont des flèches étiquetées entre boîtes |
| **Numéros (livre 1969, p. 116)** | chaque énoncé est un cercle portant son numéro ; survol = libellé de l'énoncé (infobulle) |

La vue « Numéros » reprend la figure « Représentation graphique de $B_x$ » du livre (p. 116) : un seul cercle par énoncé, et une flèche étiquetée par opérateur pour chaque relation « $a\ \psi\ b$ » du tableau p. 115, disposées en graphe. Les opérateurs sont colorés sur le graphe ($\delta$ en vert, $\varphi$ en bleu, $\alpha$ en orange en 1969 ; violet en 1972).

Depuis le graphe : des cases à cocher filtrent les arêtes par opérateur, et un clic sur une arête affiche les phrases concernées.

![Vue Boîtes](images/interface/relations.png)

![Vue Numéros](images/interface/relations-numeros.png)

## 6. Comparaison

Le résumé donne le nombre de zones (quadruplets en 1972), la borne et la règle (somme ou moyenne). Le tableau liste chaque zone : énoncés de gauche, opérateur, énoncés de droite, $P_1$, $P_2$ et score. Voir l'[étape 4](../etapes/4-comparaison.md).

![Page Comparaison](images/interface/comparaison.png)

## 7. Domaines

Chaque domaine est présenté **par positions**, comme Pêcheux l'écrit dans l'annexe III (p. 125) : les termes rangés dans une même colonne, entre barres verticales, se substituent les uns aux autres d'une réalisation à l'autre. Les flèches portent les opérateurs. Les énoncés identiques sont regroupés sur une ligne, suivis de leur nombre (×2, ×6).

En 1969, la page donne aussi le nombre de chaînes. En 1972, elle donne le coefficient d'homogénéité $h$. Voir l'[étape 5](../etapes/5-domaines.md).

![Page Domaines](images/interface/domaines.png)

## 8. Regroupements

Les groupes du regroupement hiérarchique (G1, G2…), présentés comme les domaines, avec une couleur par groupe. Le volet **Comparer avec les domaines de Pêcheux** donne l'accord entre les deux regroupements.

![Page Regroupements](images/interface/regroupements.png)

Le volet **Voir comment les groupes se forment** affiche le dendrogramme. La ligne pointillée verticale marque le seuil de coupure.

![Dendrogramme](images/interface/dendrogramme.png)

## 9. Entre domaines

Une matrice par version : la case à l'intersection de la ligne $D_x$ et de la colonne $D_y$ donne la relation de $D_x$ vers $D_y$. La légende sous chaque matrice rappelle les symboles. Voir l'[étape 6](../etapes/6-relations-domaines.md).

![Page Entre domaines](images/interface/entre-domaines.png)

## 10. Hyperdomaines

Chaque hyperdomaine est listé avec ses domaines et leurs origines communes. Un champ permet de lui donner un nom, enregistré avec **Enregistrer les noms** et repris dans l'export. En 1972, la page rappelle que les hyperdomaines sont une extension. Voir l'[étape 7](../etapes/7-hyperdomaines.md).

![Page Hyperdomaines](images/interface/hyperdomaines.png)

## 11. Journal

Pour chaque version : les écarts aux réglages du livre (en couleur, avec leur explication), puis le tableau de tous les réglages appliqués avec les choix de reconstruction qui les justifient.

![Page Journal](images/interface/journal.png)

## Corrections

Un énoncé se corrige case par case, depuis la page **Énoncés**.

- La correction est gardée **à part** de l'énoncé produit automatiquement. La valeur d'origine reste visible, et la correction peut être annulée.
- Une case laissée vide devient `Ø`.
- Une correction vaut pour **une seule version** : F et les déterminants ne se codent pas de la même façon en 1969 et en 1972.
- Les relations ne changent pas : les numéros d'énoncés restent les mêmes.

Toute correction relance le calcul des étapes 4 à 7, et figure dans le journal et dans l'export.
