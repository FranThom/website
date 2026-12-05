---
layout: default
title: Catégories
parent: Dépôts git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Catégories
{: .no_toc }

Regrouper les formulaires de la page Formulaires, sous controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins et les concepteurs : les catégories forment l'arborescence du menu de la page Formulaires, chacune avec son icône, et un formulaire nomme celles auxquelles il appartient.

---

## Les catégories dans un dépôt

Les catégories sont une liste sous `controller_categories:`, lue depuis le dépôt qui a le type d'usage **Catégories**, un dépôt au plus.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # required, exactly so
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategories
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

Le type d'usage **Catégories** se trouve sous **Designer** dans l'étape **Utilisation** d'un dépôt (voir [Les types d'usage](config-as-code.html#the-usage-types)). Tout fichier YAML du dépôt, de n'importe quel nom et dans n'importe quel dossier, qui donne `controller_categories:` au premier niveau contient des catégories : un seul fichier peut toutes les contenir, ou elles peuvent être réparties sur plusieurs, chaque catégorie n'étant donnée qu'une fois. Un dépôt qui n'en contient encore aucune reçoit les premières dans `categories/categories.yaml`.

Sans dépôt pour elles, les catégories sont depuis la 7.9.0 des fichiers du dossier local [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH), dans le même format, et un **Pousser** dans le concepteur les déplace dans un dépôt (voir [Pousser un contenu local](designer.html#pushing-local-content)).

---

## Champs d'une catégorie

Chaque entrée de `controller_categories:`, et des `items` d'une catégorie, a ces champs :

| Champ | Ce qu'il contient |
|---|---|
| `name` | Le nom de la catégorie, de 2 à 50 caractères sans `/`, unique parmi les catégories du même niveau. Obligatoire |
| `icon` | Une icône gratuite de [Font Awesome 6](https://fontawesome.com/search?ic=free), par son nom : `bars`, `database`, `server`. Obligatoire |
| `items` | Les sous-catégories, chacune une catégorie avec les mêmes champs (depuis la 3.1.0) |

La catégorie `Default` est obligatoire, au premier niveau et exactement sous la forme `name: Default` avec `icon: bars` : elle ne peut être ni renommée, ni recevoir une autre icône, ni être déplacée, ni recevoir des `items`, sinon chaque enregistrement échoue. Elle contient les formulaires qui ne nomment aucune catégorie.

---

## Comment les formulaires les utilisent

Un formulaire liste ses catégories dans ses `categories`, chacune par son chemin : une sous-catégorie est le nom de son parent, un `/`, puis le sien.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Un formulaire apparaît sous chaque catégorie qu'il nomme, et toujours sous **Tous les formulaires**. Un formulaire sans `categories` apparaît sous **Default**. Déplacer ou renommer une catégorie change son chemin et ceux de ses sous-catégories : les formulaires qui nomment encore l'ancien chemin n'apparaissent plus dessous, et le concepteur avertit en nommant ces chemins.

---

## Les modifier dans le concepteur

La section **Catégories** du concepteur modifie les catégories, avec l'[option de rôle](roles.html#role-options) `allowFormDesign` ; sans elle, elles sont en lecture seule. Son explorateur de fichiers liste les fichiers qui donnent `controller_categories:`, où **Nouveau dossier** et **Nouveau fichier** en ajoutent un et le × rouge d'une ligne en supprime un. Le fichier ouvert s'affiche dans trois onglets :

| Onglet | Ce qu'il montre |
|---|---|
| **Visuel** | Les catégories sous forme de tableau : **Ajouter une catégorie**, **Ajouter une sous-catégorie**, monter ou descendre, imbriquer sous la catégorie du dessus ou sortir de son parent |
| **YAML** | Le fichier tel qu'il est, ses commentaires gardés, avec sa seule clé de premier niveau `controller_categories:` |
| **Aperçu** | Le menu de la page Formulaires, construit à partir d'elles |

**Enregistrer** écrit le fichier, et avec un dépôt la modification attend son **Pousser**, comme tout enregistrement du concepteur (voir [Concepteur et push](designer.html)). Pour en savoir plus sur les sections, leurs barres d'outils et leurs explorateurs, voir [Le concepteur](../designer/).
