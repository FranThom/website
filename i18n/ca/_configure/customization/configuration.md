---
layout: default
title: Configuració
parent: Variables d'entorn
nav_order: 5
translated_from: c5ae24cac00f4315479027bdbce09e17316219ea
---

# Configuració
{: .no_toc }

La llavor de configuració, on es desa la configuració, git i ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Canvia aquestes variables per decidir d'on surt la configuració: una llavor de configuració, la base de dades, git o plantilles ytt.

---

## Exemple

Aplica una llavor de configuració muntada, comprova-la cada cinc minuts i desa la configuració base a la base de dades. A `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ENABLE_CONFIG_IN_DATABASE=1
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Una llavor no vàlida impedeix que el servidor arrenqui. Vegeu [Llavor de configuració](../seed/) per al format del fitxer.

---

## D'on es llegeix la configuració base

Els rols que cap repositori no conté surten de la configuració base, el fitxer de [`CONFIG_PATH`](paths.html#env_CONFIG_PATH) o la seva còpia a la base de dades, decidit en aquest ordre:

1. [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE), quan està definida, a l'entorn o a la pestanya **Configuració** de la pàgina de configuració: `1` llegeix la base de dades, `0` llegeix el fitxer.
2. Si no, l'origen de configuració desat a la base de dades (`file` o `database`), que les instàncies configurades abans de la 6.3.0 van triar a la pàgina de configuració.
3. Si no, el fitxer de [`CONFIG_PATH`](paths.html#env_CONFIG_PATH).

Des de la 7.8.0 una clau que conté un repositori se superposa a aquesta base: el repositori amb el tipus d'ús **Rols**, **Categories** o **Constants** dona aquesta clau des del seu fitxer que dona `controller_roles:`, `controller_categories:` o `controller_constants:`, i si no des del fitxer combinat d'abans a la seva arrel (obsolet). Des de la 7.9.0 les categories i les constants que cap repositori no conté són fitxers de [`CATEGORIES_PATH`](./#env_CATEGORIES_PATH) i [`CONSTANTS_PATH`](./#env_CONSTANTS_PATH), on es mouen les de la base en arrencar. Vegeu [Configuració a git](../repositories/config-as-code.html#roles-categories-and-constants), [Rols](../repositories/roles.html), [Categories](../repositories/categories.html) i [Constants](../repositories/constants.html).

Un `ENABLE_CONFIG_IN_DATABASE` definit explícitament sempre guanya, fins i tot `0` davant d'un `database` desat. Es llegeix cada vegada que es carrega la configuració, així que un canvi s'aplica sense reiniciar. La pàgina **Estat** mostra l'origen en ús a la seva pestanya **Informació**.

La còpia de la base de dades és la columna `config_yaml` de la taula `settings`, anomenada `forms_yaml` abans de la 7.6.0: l'actualització la reanomena i en conserva el contingut. `GET /api/v2/settings/config` la retorna com a `config_yaml`, i també com a `forms_yaml`, obsolet.

---

## Variables

Totes les variables d'aquest grup, amb el seu tipus, el seu valor predeterminat i la seva descripció:

{% include env_vars_table.html group="configuration" %}
