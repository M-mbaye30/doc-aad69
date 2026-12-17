---
title: Installation
weight: 1
---

# Installation

L'installation se fait en trois temps : un environnement Python, les bibliothèques Python, puis le moteur de Grew. Le dernier temps n'est nécessaire que pour analyser des textes.

**Prérequis** : Python 3.10 ou une version plus récente.

## 1. Environnement virtuel

Un **environnement virtuel** est un dossier qui contient une installation de Python propre au projet. Les bibliothèques installées pour AAD69 y restent, sans toucher au reste de la machine.

Depuis la racine du dépôt :

{{% tabs %}}
{{% tab "macOS et Linux" %}}
```bash
python3 -m venv .venv
source .venv/bin/activate
```
{{% /tab %}}
{{% tab "Windows (PowerShell)" %}}
```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```
{{% /tab %}}
{{% /tabs %}}

L'environnement doit être activé (deuxième commande) à chaque nouveau terminal.

## 2. Bibliothèques Python

Les calculs de la méthode (dossier `AAD69/modules/`) n'utilisent aucune bibliothèque externe. Les dépendances servent aux outils autour du calcul. Elles sont regroupées par usage dans `pyproject.toml` :

| Groupe | Bibliothèque | Nécessaire pour |
| --- | --- | --- |
| `interface` | Flask | l'interface web |
| `analyse` | Stanza | analyser des textes bruts (étape 1) |
| `grew` | grewpy | extraire les énoncés (étape 2) |
| `llm` | python-dotenv | lire la clé d'API du [linguiste LLM](../outils/linguiste-llm.md) |
| `tests` | pytest | lancer les tests |

Pour le parcours complet :

```bash
python -m pip install -e ".[interface,analyse,grew,llm]"
```

Pour travailler seulement à partir de tableaux CSV, `interface` suffit :

```bash
python -m pip install -e ".[interface]"
```

Le modèle français de Stanza se télécharge une seule fois :

```bash
python -c "import stanza; stanza.download('fr')"
```

## 3. Moteur Grew

Le paquet Python `grewpy` ne fait pas les calculs lui-même : il appelle un moteur écrit en OCaml, `grewpy_backend`. Ce moteur s'installe avec **opam**, le gestionnaire de paquets d'OCaml.

{{% tabs %}}
{{% tab "Debian, Ubuntu" %}}
```bash
sudo apt install opam
```
{{% /tab %}}
{{% tab "macOS" %}}
```bash
brew install opam
```
{{% /tab %}}
{{% tab "Windows" %}}
Installer un environnement Linux avec WSL, puis suivre les commandes Debian.
{{% /tab %}}
{{% /tabs %}}

Initialiser opam une première fois :

```bash
opam init
eval "$(opam env)"
```

Ajouter le dépôt de paquets de Grew et installer le moteur :

```bash
opam remote add grew https://opam.grew.fr
opam install grewpy_backend "conll<1.20"
```

> [!WARNING]
> La contrainte `"conll<1.20"` est volontaire : la version 1.20 de `conll` ne compile pas avec OCaml 4.14.

Si opam n'a pas modifié `~/.profile`, la commande `eval "$(opam env)"` doit être relancée dans chaque nouveau terminal avant d'utiliser Grew.

## Vérifier l'installation

| Vérification | Commande | Résultat attendu |
| --- | --- | --- |
| Stanza et son modèle | `python -c "import stanza; stanza.Pipeline('fr')"` | aucune erreur |
| Grew | `python -c "import grewpy"` | aucune erreur |
| Interface | `python AAD69/interface/app.py` | le serveur démarre sur le port 5000 |

Si Grew est absent, l'interface le signale par une page dédiée au lieu de l'extraction.
