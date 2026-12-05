---
layout: default
title: Categorie
parent: Repository Git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Categorie
{: .no_toc }

Raggruppa i moduli nella pagina Moduli, tenute sotto controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per admin e designer: le categorie formano l'albero del menu della pagina Moduli, ciascuna con la sua icona, e un modulo indica quelle a cui appartiene.

---

## Le categorie in un repository

Le categorie sono una lista sotto `controller_categories:`, letta dal repository con il tipo di utilizzo **Categorie**, un repository al massimo.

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

Il tipo di utilizzo **Categorie** si trova sotto **Designer** nel passo **Utilizzo** di un repository (vedi [I tipi di utilizzo](config-as-code.html#the-usage-types)). Ogni file YAML del repository, con qualsiasi nome e in qualsiasi cartella, che dà `controller_categories:` al primo livello contiene delle categorie: un solo file può contenerle tutte, oppure possono essere distribuite su più file, con ogni categoria data una sola volta. Un repository che non ne contiene ancora riceve le prime in `categories/categories.yaml`.

Senza un repository per loro, le categorie sono file della cartella locale [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) dalla 7.9.0, nello stesso formato, e un **Push** nel Designer le sposta in un repository (vedi [Inviare il contenuto locale](designer.html#pushing-local-content)).

---

## Campi di una categoria

Ogni voce di `controller_categories:`, e degli `items` di una categoria, ha questi campi:

| Campo | Cosa contiene |
|---|---|
| `name` | Il nome della categoria, da 2 a 50 caratteri senza `/`, unico tra le categorie dello stesso livello. Obbligatorio |
| `icon` | Un'icona gratuita di [Font Awesome 6](https://fontawesome.com/search?ic=free), con il suo nome: `bars`, `database`, `server`. Obbligatoria |
| `items` | Le sottocategorie, ciascuna una categoria con gli stessi campi (dalla 3.1.0) |

La categoria `Default` è obbligatoria, al primo livello ed esattamente come `name: Default` con `icon: bars`: non può essere rinominata, ricevere un'altra icona, essere spostata o ricevere `items`, altrimenti ogni salvataggio fallisce. Contiene i moduli che non indicano nessuna categoria.

---

## Come le usano i moduli

Un modulo elenca le sue categorie nelle sue `categories`, ciascuna con il suo percorso: una sottocategoria è il nome del genitore, una `/`, poi il proprio.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Un modulo compare sotto ogni categoria che indica, e sempre sotto **Tutti i moduli**. Un modulo senza `categories` compare sotto **Default**. Spostare o rinominare una categoria cambia il suo percorso e i percorsi delle sue sottocategorie: i moduli che indicano ancora il vecchio percorso non compaiono più sotto di essa, e il Designer avvisa, indicando quei percorsi.

---

## Modificarle nel Designer

La sezione **Categorie** del Designer modifica le categorie, con l'[opzione di ruolo](roles.html#role-options) `allowFormDesign`; senza, sono in sola lettura. Il suo esploratore dei file elenca i file che danno `controller_categories:`, dove **Nuova cartella** e **Nuovo file** ne aggiungono uno e la × rossa su una riga ne elimina uno. Il file aperto si mostra in tre schede:

| Scheda | Cosa mostra |
|---|---|
| **Visuale** | Le categorie come tabella: **Aggiungi categoria**, **Aggiungi sottocategoria**, sposta su o giù, annida sotto la categoria sopra o esci dal suo genitore |
| **YAML** | Il file così com'è, con i suoi commenti, con la sola chiave principale `controller_categories:` |
| **Anteprima** | Il menu della pagina Moduli, costruito a partire da esse |

**Salva** scrive il file, e con un repository la modifica attende il suo **Push**, come ogni salvataggio del Designer (vedi [Designer e push](designer.html)). Altro sulle sezioni, le loro barre degli strumenti e i loro esploratori dei file si trova in [Il designer](../designer/).
