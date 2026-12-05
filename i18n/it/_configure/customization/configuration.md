---
layout: default
title: Configurazione
parent: Variabili d'ambiente
nav_order: 5
translated_from: c5ae24cac00f4315479027bdbce09e17316219ea
---

# Configurazione
{: .no_toc }

Il config seed, dove si conserva la configurazione, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modificale per decidere da dove arriva la configurazione: un config seed, il database, git o template ytt.

---

## Esempio

Applica un config seed montato, controllalo ogni cinque minuti, e tieni la configurazione di base nel database. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ENABLE_CONFIG_IN_DATABASE=1
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Un seed non valido impedisce l'avvio del server. Vedi [Config seed](../seed/) per il formato del file.

---

## Da dove si legge la configurazione di base

I ruoli che nessun repository contiene arrivano dalla configurazione di base, il file in [`CONFIG_PATH`](paths.html#env_CONFIG_PATH) o la sua copia nel database, scelta in questo ordine:

1. [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE), quando è impostata, nell'ambiente o nella scheda **Configurazione** della pagina delle impostazioni: `1` legge il database, `0` legge il file.
2. Altrimenti, l'origine della configurazione salvata nel database (`file` o `database`), che le istanze configurate prima della 6.3.0 sceglievano nella pagina delle impostazioni.
3. Altrimenti, il file in [`CONFIG_PATH`](paths.html#env_CONFIG_PATH).

Dalla 7.8.0 una chiave contenuta in un repository si sovrappone a questa base: il repository con il tipo di utilizzo **Ruoli**, **Categorie** o **Costanti** dà quella chiave dal suo file che dà `controller_roles:`, `controller_categories:` o `controller_constants:`, altrimenti dal file combinato di prima alla sua radice (deprecato). Dalla 7.9.0 le categorie e le costanti che nessun repository contiene sono file di [`CATEGORIES_PATH`](./#env_CATEGORIES_PATH) e [`CONSTANTS_PATH`](./#env_CONSTANTS_PATH), dove quelle della base vengono spostate all'avvio. Vedi [Configurazione in git](../repositories/config-as-code.html#roles-categories-and-constants), [Ruoli](../repositories/roles.html), [Categorie](../repositories/categories.html) e [Costanti](../repositories/constants.html).

Una `ENABLE_CONFIG_IN_DATABASE` impostata esplicitamente vince sempre, anche `0` su un `database` salvato. Viene letta ogni volta che la configurazione si carica, quindi una modifica si applica senza riavvio. La pagina **Stato** mostra l'origine in uso nella sua scheda **Informazioni**.

La copia nel database è la colonna `config_yaml` della tabella `settings`, chiamata `forms_yaml` prima della 7.6.0: l'aggiornamento la rinomina e ne mantiene il contenuto. `GET /api/v2/settings/config` la restituisce come `config_yaml`, e anche come `forms_yaml`, deprecata.

---

## Variabili

Ogni variabile di questo gruppo, con il suo tipo, il valore predefinito e la descrizione:

{% include env_vars_table.html group="configuration" %}
