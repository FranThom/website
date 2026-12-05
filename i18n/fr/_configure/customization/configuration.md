---
layout: default
title: Configuration
parent: Variables d'environnement
nav_order: 5
translated_from: c5ae24cac00f4315479027bdbce09e17316219ea
---

# Configuration
{: .no_toc }

Le seed de configuration, l'endroit où la configuration est conservée, git et ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modifiez-les pour décider d'où vient la configuration : un seed de configuration, la base de données, git ou des modèles ytt.

---

## Exemple

Appliquer un seed de configuration monté, le vérifier toutes les cinq minutes, et conserver la configuration de base dans la base de données. Dans `docker-compose.yml` :

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ENABLE_CONFIG_IN_DATABASE=1
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Un seed invalide empêche le serveur de démarrer. Voir [Seed de configuration](../seed/) pour le format du fichier.

---

## D'où la configuration de base est lue

Les rôles qu'aucun dépôt ne contient proviennent de la configuration de base, le fichier de [`CONFIG_PATH`](paths.html#env_CONFIG_PATH) ou sa copie dans la base de données, selon cet ordre :

1. [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE), quand elle est définie, dans l'environnement ou dans l'onglet **Configuration** de la page de paramètres : `1` lit la base de données, `0` lit le fichier.
2. Sinon, la source de configuration stockée dans la base de données (`file` ou `database`), que les instances mises en place avant la 6.3.0 choisissaient sur la page de paramètres.
3. Sinon, le fichier de [`CONFIG_PATH`](paths.html#env_CONFIG_PATH).

Depuis la 7.8.0, une clé que contient un dépôt se superpose à cette base : le dépôt ayant le type d'usage **Rôles**, **Catégories** ou **Constantes** donne cette clé depuis son fichier qui donne `controller_roles:`, `controller_categories:` ou `controller_constants:`, à défaut depuis le fichier combiné d'avant à sa racine (déprécié). Depuis la 7.9.0, les catégories et les constantes qu'aucun dépôt ne contient sont des fichiers de [`CATEGORIES_PATH`](./#env_CATEGORIES_PATH) et [`CONSTANTS_PATH`](./#env_CONSTANTS_PATH), où celles de la base sont déplacées au démarrage. Voir [Configuration dans git](../repositories/config-as-code.html#roles-categories-and-constants), [Rôles](../repositories/roles.html), [Catégories](../repositories/categories.html) et [Constantes](../repositories/constants.html).

Une `ENABLE_CONFIG_IN_DATABASE` définie explicitement l'emporte toujours, même `0` sur un `database` stocké. Elle est lue à chaque chargement de la configuration, si bien qu'une modification s'applique sans redémarrage. La page **Statut** montre la source utilisée dans son onglet **Informations**.

La copie en base de données est la colonne `config_yaml` de la table `settings`, nommée `forms_yaml` avant la 7.6.0 : la mise à jour la renomme et garde son contenu. `GET /api/v2/settings/config` la renvoie sous la forme `config_yaml`, et aussi sous la forme `forms_yaml`, dépréciée.

---

## Variables

Toutes les variables de ce groupe, avec leur type, leur valeur par défaut et leur description :

{% include env_vars_table.html group="configuration" %}
