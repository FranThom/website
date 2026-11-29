---
layout: default
title: Concepteur
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 15ee9e7ed707905ec0b9c4004cd241952e1afcb9
---

# Concepteur
{: .no_toc }

Modifier des formulaires, des playbooks, des inventaires et des workflows dans le navigateur
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les auteurs de formulaires : les sections du concepteur, et ce que montre chacun de leurs onglets.

Le concepteur nécessite l'[option de rôle](../config/roles.html#role-options) `showDesigner`. Il modifie un élément à la fois, un
formulaire, un playbook ou un fichier de workflow, avec ses sections dans le menu de gauche. Chaque type de fichier nécessite aussi sa propre option, toutes
activées par défaut : `allowPlaybookDesign` pour les **Playbooks**, `allowWorkflowDesign` pour les **Workflows**,
`allowInventoryDesign` pour les **Inventaires** et `allowVarsFileDesign` pour les **Fichiers de variables**. Sans elle, sa section est
en lecture seule et le serveur refuse d'enregistrer, créer, supprimer ou pousser ses fichiers ; les formulaires et les workflows peuvent toujours les choisir. Les sections
**Formulaires**, **Catégories** et **Constantes** nécessitent de la même façon `allowFormDesign` : sans elle, elles sont en lecture seule, et le serveur
refuse de les enregistrer, de les tirer ou de les pousser. Une seule personne modifie à la fois : voir [Le verrou du concepteur](lock.html).
Un rôle peut aussi masquer les formulaires, playbooks et workflows des autres équipes : voir [Concepteurs limités](#limited-designers).

---

## Ses sections

Chaque section modifie un type de fichier, conservé localement ou dans un [dépôt](../repositories/) :

| Section | Ce qu'elle modifie |
|---|---|
| **Formulaires** | Les fichiers de formulaires |
| **Catégories** | Les catégories, dans un fichier ou réparties sur plusieurs (voir [Rôles, catégories et constantes](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constantes** | Les constantes, dans un fichier ou réparties sur plusieurs, comme les catégories |
| **Fichiers de variables** | Les fichiers de variables que chargent les formulaires |
| **Playbooks** | Les playbooks qu'exécutent les formulaires et les workflows : ceux du premier dépôt de playbooks, puis chaque autre dans un dossier à son nom |
| **Inventaires** | Les inventaires : `inventory.yaml`, `group_vars` et `host_vars` |
| **Workflows** | Les fichiers de [workflow](../workflows/) |
| **Environnements d'exécution** | Les [environnements d'exécution](../rte/images.html#build-it-in-the-designer) qu'un builder construit, depuis la 7.9.0 |

Chaque section liste ses fichiers dans un explorateur de fichiers à côté de son éditeur et ouvre le premier ; une section qui n'a pas encore de fichiers l'indique.

---

## Les explorateurs de fichiers

Depuis la 7.9.0, l'explorateur de fichiers de chaque section fonctionne de la même façon, avec les mêmes boutons dans son en-tête.

| Bouton | Ce qu'il fait |
|---|---|
| **>** | Replie l'explorateur pour laisser la place à l'éditeur ; le même bouton le ramène |
| **Tout réduire** | Replie tous les dossiers, et les déplie tous de nouveau une fois qu'ils sont tous repliés |
| **Rechercher** | La loupe ouvre une zone qui filtre les fichiers par nom |
| **Nouveau dossier**, **Nouveau fichier** | Un dossier ou un fichier au chemin que vous saisissez. Dans Formulaires, Catégories, Constantes, Playbooks, Fichiers de variables et Workflows |

Le fichier cliqué est celui que l'éditeur ouvre, et un fichier se supprime avec la croix rouge **×** de sa ligne, après une question qui le nomme. Un
dossier est conservé une fois qu'un fichier y est enregistré. Les Inventaires listent chaque inventaire avec ses fichiers `group_vars` et `host_vars`, et les
Environnements d'exécution chaque définition, avec **Nouvel environnement d'exécution** dans l'en-tête.

La zone de recherche de la ligne de titre trouve un texte dans le YAML ouvert : elle marque chaque endroit où il apparaît. Elle fonctionne dans
l'onglet **YAML**, une fois que le verrou du concepteur est à vous.

---

## Ses onglets

Chaque section a les trois mêmes onglets, tous sur le même YAML : une modification dans l'un apparaît dans les autres, et **Enregistrer** l'enregistre.

- **YAML** est le fichier tel qu'il est écrit.
- **Visuel** le modifie avec des champs. Seules les clés touchées par une modification changent : les commentaires et le reste restent tels qu'ils sont écrits.
- **Aperçu** montre ce qu'il fait, et ne modifie rien.

Ce que montrent les onglets Visuel et Aperçu, section par section :

| Section | Visuel | Aperçu |
|---|---|---|
| **Formulaires** | Les réglages du formulaire et ses champs, avec des listes des playbooks (et de leur dépôt), inventaires et workflows du concepteur | Le formulaire tel qu'il est maintenant, modifications non enregistrées comprises ; sa soumission n'exécute rien |
| **Catégories** | Les catégories sous forme de tableau, modifiable | Le menu de la page Formulaires, construit à partir d'elles |
| **Constantes** | Les constantes sous forme d'arborescence, modifiable (une clé se déplace avec les touches fléchées) | Chaque constante avec sa référence, `$(NAME)`, à copier, et les formulaires qui l'utilisent |
| **Fichiers de variables** | Les variables, modifiables | Chaque variable avec sa référence dans un playbook, {% raw %}`{{ name }}`{% endraw %}, à copier, et les formulaires qui chargent le fichier |
| **Playbooks** | Les plays : le nom, les hosts, **Become**, **Collecter les facts** et les rôles de chaque play, et ses tâches, chacune avec son module et ses arguments | Le plan du playbook : ses plays, avec leurs hosts, rôles et tâches, et les playbooks qu'il importe |
| **Inventaires** | Les groupes, leurs groupes enfants, leurs hôtes, et les variables que chacun définit | L'inventaire sous forme d'arbre, avec ses `group_vars` et `host_vars` |
| **Workflows** | Le graphe du workflow, pour le [modifier](../workflows/designer.html) | Une [exécution à blanc](../workflows/designer.html#trying-it-out) : cliquez sur un nœud pour le faire échouer |

Quand le YAML ne peut pas être lu, les onglets Visuel et Aperçu en indiquent la raison, avec **Voir en YAML** pour ouvrir le YAML à la ligne concernée.

---

## La barre d'outils

Depuis la 7.9.0, chaque section a la même barre d'outils : la même action a la même icône, au même endroit, dans chaque section.

Un bouton qu'une section possède est toujours affiché, et grisé tant qu'il ne peut pas agir, comme **Pousser** avant qu'il y ait quelque chose à pousser.

| Bouton | Ce qu'il fait |
|---|---|
| **Nouveau fichier** | En premier dans chaque barre d'outils : un nouveau fichier de formulaires, un nouveau fichier de catégories ou de constantes, un playbook, un fichier de variables. Dans les Inventaires c'est **Nouvel inventaire**, dans les Workflows **Nouveau workflow**, dans les Environnements d'exécution **Nouvel environnement d'exécution** |
| **Importer** | Apporte du contenu depuis un fichier de votre ordinateur, voir [Importer](#import) |
| **Valider** | Vérifie ce qui est ouvert. Dans Formulaires, Catégories et Constantes la configuration entière, comme avant ; dans chaque fichier YAML (playbooks, fichiers de variables, inventaires, workflows, environnements d'exécution) son YAML : `The YAML is valid.`, ou pourquoi il ne l'est pas |
| **Enregistrer** | Écrit les modifications ; **Enregistrer (local)** dans une section avec un dépôt |
| **Pousser** | Committe et pousse le dépôt, en orange tant que des modifications enregistrées l'attendent. Un contenu qui n'est encore dans aucun dépôt demande où il va, voir [Pousser un contenu local](../repositories/designer.html#pushing-local-content) |
| **Restaurer** | Remet une version antérieure, voir [Restaurer une version antérieure](#restore-an-earlier-version) |
| **Ajouter** | Dans l'onglet Visuel : un champ, une catégorie, une constante, ou une variable du fichier de variables ouvert |
| **Recharger** | Un dans chaque section. Formulaires, Catégories et Constantes font d'abord un pull de leurs dépôts quand il y en a (**Charger (dépôt)**), sinon sont relus ; les autres sections relisent leurs fichiers |
| **Revenir** | Au fichier tel qu'il a été enregistré en dernier |

L'onglet YAML ajoute les boutons de l'éditeur de texte dans chaque section, Environnements d'exécution compris : annuler, rétablir, couper, copier, coller,
formater, chercher et remplacer, les modifications depuis le dernier enregistrement, et **Télécharger YAML**.

---

## Importer

Depuis la 7.9.0, chaque section a un bouton **Importer**, grisé tant que la section ne peut pas écrire.

| Section | Ce qu'elle importe |
|---|---|
| **Formulaires** | Les formulaires d'un fichier YAML, cochés dans une liste, dans le fichier de formulaires choisi ; un nom déjà pris est importé sous un nouveau nom |
| **Catégories**, **Constantes**, **Environnements d'exécution** | Les entrées d'un fichier YAML, cochées dans une liste. Les catégories et les constantes vont dans le fichier ouvert, un environnement d'exécution est enregistré comme un nouveau ; un nom déjà là est marqué **déjà présent** et ignoré |
| **Playbooks**, **Fichiers de variables**, **Workflows** | Un fichier de votre ordinateur comme nouveau fichier, au chemin que vous donnez, vérifié pendant la saisie. Un fichier de variables ou de workflow doit être du YAML |
| **Inventaires** | Un fichier YAML ou INI comme nouvel [inventaire local](#local-inventories) : son `inventory.yaml` ou `inventory.ini`, sous le nom que vous donnez, vérifié comme le vérifie **Nouvel inventaire** |

---

## Restaurer une version antérieure

Depuis la 7.9.0, chaque section peut remettre une version antérieure de ce qui est ouvert, dans une seule boîte de dialogue.

| Section | Les versions listées |
|---|---|
| **Playbooks**, **Fichiers de variables**, **Inventaires**, **Workflows** | Un fichier dans un dépôt : son historique git, les 30 derniers commits, renommages suivis. Un fichier local : un instantané de chaque enregistrement, le texte que l'enregistrement a remplacé, les 10 derniers par fichier |
| **Environnements d'exécution** | L'historique git du fichier qui contient la définition, chaque version montrant l'entrée de cette définition |
| **Formulaires**, **Catégories**, **Constantes** | Les sauvegardes de la configuration, comme avant (seulement sans dépôt de formulaires, ou avec la configuration en base de données) |

**Restaurer une version antérieure** liste les versions, la plus récente d'abord. Une version choisie montre en quoi elle diffère du texte ouvert, sous
**Ce que Restaurer change** ; **Restaurer** la met dans l'éditeur, non enregistrée, si bien qu'**Enregistrer** la garde et **Revenir** l'abandonne. Une version du fichier d'un
environnement d'exécution sans son entrée montre le fichier entier, et ne peut pas être restaurée. Les instantanés locaux sont gardés dans un
dossier caché de [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Les inventaires locaux

Depuis la 7.9.0, **Nouvel inventaire** crée l'inventaire d'abord dans le dossier des inventaires locaux, si bien qu'aucun dépôt n'est nécessaire pour en commencer un.

Il demande d'abord le nom de l'inventaire, vérifié pendant la saisie : lettres, chiffres, points, tirets et tirets bas, et aucun inventaire de ce
nom pour l'instant. L'inventaire est alors un dossier de [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) avec son
`inventory.yaml` et son `group_vars/all.yaml`, et un formulaire le nomme avec `inventory:` comme n'importe quel autre.

Son bouton **Pousser**, orange une fois qu'il est enregistré, l'enregistre dans git : chaque dépôt d'inventaires est un inventaire, il va donc toujours dans un nouveau
dépôt. La boîte de dialogue **Nouveau** des dépôts s'ouvre, nommée d'après l'inventaire et avec l'usage **Inventaires** coché ; une fois le
dépôt cloné, l'inventaire y est déplacé et poussé. Cela demande `allowInventoryDesign` et l'accès à
**Paramètres > Dépôts**.

---

## Concepteurs limités

Depuis la 7.5.0, trois options de rôle limitent les formulaires, playbooks et workflows que montre le concepteur, pour que chaque équipe conçoive les siens.
Toutes trois sont activées par défaut et toujours activées pour les admins :

| Option | Désactivée, le concepteur ne montre que |
|---|---|
| `designAllForms` (**Modifier Tous les Formulaires**) | Les formulaires dont les `roles` contiennent un des rôles de l'utilisateur, et les sous-formulaires qu'aucun formulaire masqué n'utilise |
| `designAllPlaybooks` (**Modifier Tous les Playbooks**) | Les playbooks qu'exécutent les formulaires de l'utilisateur, et ceux qu'aucun formulaire n'utilise encore |
| `designAllWorkflows` (**Modifier Tous les Workflows**) | Les fichiers de workflow qu'exécutent les formulaires de l'utilisateur, imbriqués compris, et ceux qu'aucun formulaire n'utilise encore |

Un formulaire exécute un playbook par son `playbook`, ses étapes ansible et les workflows qu'il exécute, compté avec le dépôt
qu'il nomme (`playbookRepository`, depuis 7.8.0, `__self__` étant celui où se trouve le formulaire) : `playbooks/site.yml` d'un dépôt n'est pas `site.yml` d'un autre. Voir
[Un dépôt dans la structure propre à Ansible](../repositories/ansible-layout.html). Ce qu'un concepteur limité ne peut pas faire :

- **Voir un fichier masqué.** Il n'est jamais listé ni nommé : en ouvrir un répond comme un fichier absent, et un nouveau fichier portant son
  nom comme un fichier déjà présent.
- **Y faire référence.** Un formulaire qui nomme un formulaire masqué comme sous-formulaire n'en montre rien, et un formulaire ou un fichier de
  workflow qui nomme un playbook ou un workflow masqué est refusé.
- **Changer un sous-formulaire partagé.** Un sous-formulaire qu'utilise aussi un formulaire masqué est en lecture seule, et un formulaire
  enregistré doit garder un des rôles de l'utilisateur.
- **Toucher aux formulaires masqués d'un fichier.** Un fichier qui contient plusieurs formulaires garde les masqués tels quels à
  l'enregistrement, et la restauration d'une sauvegarde des formulaires est refusée.
- **Ajouter du code que le serveur exécute.** Un formulaire enregistré ne peut gagner ni expression ni requête que le serveur exécute, et
  l'aperçu d'un formulaire pas encore enregistré n'exécute aucune expression à lui.
- **Lire des noms de fichiers dans la sortie de git.** La sortie d'un pull ou d'un push omet les lignes qui nomment des fichiers.

`allowFormDesign`, `allowPlaybookDesign` et `allowWorkflowDesign` décident toujours si les fichiers montrés peuvent être modifiés.
Les inventaires, fichiers de variables, catégories et constantes restent visibles pour tout concepteur. Un utilisateur qui n'a qu'une partie
des paramètres ne voit que ses propres formulaires et fichiers de workflow dans les onglets **Formulaires** des pages de paramètres et dans
l'onglet **Utilisé par** d'un identifiant.
