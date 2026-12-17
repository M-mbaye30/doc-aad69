# Documentation AAD69

Documentation de la réimplémentation en Python de l'analyse automatique du discours de Michel Pêcheux (AAD69). Le site est construit avec [Hugo](https://gohugo.io) et le thème [hugo-book](https://github.com/alex-shpak/hugo-book).

Le code du programme est dans un dépôt séparé : <https://github.com/HugoDumoulin0/AAD69_reloaded>.

## Prérequis

Hugo, édition **extended**, version **0.158 ou plus récente**.

| Système | Installation |
| --- | --- |
| macOS | `brew install hugo` |
| Windows | `winget install Hugo.Hugo.Extended` |
| Debian, Ubuntu | paquet `.deb` `hugo_extended_…_linux-amd64.deb` depuis les [versions publiées](https://github.com/gohugoio/hugo/releases) (la version d'`apt` est trop ancienne) |

Vérifier avec `hugo version`.

## Lancer le site en local

```bash
hugo server
```

Ouvrir <http://localhost:1313>. Le site se recharge à chaque modification d'un fichier.

## Organisation

```text
content/                pages du site, en Markdown
├── _index.md           page d'accueil
├── demarrer/           installation, lancement, préparation d'un corpus
├── methode/            notions de Pêcheux, formalisation, choix d'adaptation
├── etapes/             une page par étape (1 à 7)
├── outils/             Grew, linguiste LLM
├── interface/          pages de l'application, réglages, export
├── prolongements/      comparaison distributionnelle (à venir)
└── reference/          glossaire, notations, code, bibliographie
assets/
├── images/             captures et schémas
└── styles/custom.css   personnalisation de l'apparence
layouts/_markup/        rendu des formules (KaTeX)
themes/hugo-book/       thème (ne pas modifier)
hugo.toml               configuration du site
```

Chaque dossier de `content/` correspond à une section du menu. Son fichier `_index.md` donne le titre de la section et sa place dans le menu.

## Écrire une page

Chaque page commence par un en-tête :

```markdown
---
title: Titre dans le menu
weight: 3
---
```

`weight` fixe l'ordre dans le menu : les petits nombres passent en premier.

| Élément | Syntaxe |
| --- | --- |
| Lien vers une autre page | `[Étape 4](../etapes/4-comparaison.md)` |
| Formule dans le texte | `$P_1 + P_2 > 28$` |
| Formule centrée | `$$p(E_i, E_j) = \sum_c \pi_c \cdot w_c$$` |
| Image | `![Texte alternatif](images/interface/corpus.png)`, avec le fichier dans `assets/images/` |
| Encadré | `> [!NOTE]`, `> [!WARNING]` ou `> [!CAUTION]` en première ligne d'une citation |
| Étiquette de version | `<span class="v69">1969</span>`, `<span class="v72">1972</span>` |
| Schéma | bloc de code ` ```mermaid ` |

Les onglets s'écrivent avec les shortcodes du thème :

```markdown
{{% tabs %}}
{{% tab "1969" %}}
Contenu 1969
{{% /tab %}}
{{% tab "1972" %}}
Contenu 1972
{{% /tab %}}
{{% /tabs %}}
```

## Conventions de rédaction

- « p. X » renvoie au livre de 1969 ; « 1972, p. X » ou « 1972, § X » au manuel.
- Chaque choix de reconstruction porte un identifiant : D, C, T, R… pour les étapes ; V et RG pour les choix transversaux. La liste des préfixes est sur la page Notations.
- Un terme technique est défini avant d'être employé.

## Apparence

Le site garde la police et les tailles par défaut du thème. Pour les changer, modifier `assets/styles/custom.css` : `--font-size` dans `:root` pour la taille, `font-family` sur `body` pour la police.

## Construire le site

```bash
hugo --minify
```

Le site est produit dans `public/`. Ce dossier n'est pas versionné : il se régénère à chaque construction.

## Publication

Chaque push sur `main` construit et publie le site sur GitHub Pages via GitHub Actions. Dans les paramètres du dépôt, **Pages > Build and deployment > Source** doit être réglé sur **GitHub Actions**. Le workflow peut aussi être lancé manuellement depuis l'onglet Actions.
