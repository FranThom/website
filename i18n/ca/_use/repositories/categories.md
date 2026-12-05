---
layout: default
title: Categories
parent: Repositoris Git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Categories
{: .no_toc }

Agrupa els formularis a la pàgina Formularis, desats sota controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors i dissenyadors: les categories formen l'arbre del menú de la pàgina Formularis, cadascuna amb la seva icona, i un formulari nomena les que li corresponen.

---

## Les categories en un repositori

Les categories són una llista sota `controller_categories:`, que es llegeix del repositori amb el tipus d'ús **Categories**, com a màxim un repositori.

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

El tipus d'ús **Categories** és sota **Dissenyador** al pas **Ús** d'un repositori (vegeu [Els tipus d'ús](config-as-code.html#the-usage-types)). Qualsevol fitxer YAML del repositori, amb qualsevol nom i a qualsevol carpeta, que dona `controller_categories:` al nivell superior conté categories: un fitxer les pot contenir totes, o es poden repartir en diversos, amb cada categoria donada una sola vegada. Un repositori que encara no en conté cap rep les primeres a `categories/categories.yaml`.

Sense un repositori per a elles, les categories són fitxers de la carpeta local [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) des de la 7.9.0, amb el mateix format, i un **Push** al Dissenyador les mou a un repositori (vegeu [Enviar contingut local](designer.html#pushing-local-content)).

---

## Camps d'una categoria

Cada entrada de `controller_categories:`, i dels `items` d'una categoria, té aquests camps:

| Camp | Què conté |
|---|---|
| `name` | El nom de la categoria, de 2 a 50 caràcters sense `/`, únic entre les categories del mateix nivell. Obligatori |
| `icon` | Una icona gratuïta de [Font Awesome 6](https://fontawesome.com/search?ic=free), pel seu nom: `bars`, `database`, `server`. Obligatori |
| `items` | Les subcategories, cadascuna una categoria amb els mateixos camps (des de la 3.1.0) |

La categoria `Default` és obligatòria, al nivell superior i exactament com a `name: Default` amb `icon: bars`: no es pot reanomenar, ni canviar-li la icona, ni moure-la, ni donar-li `items`, o tots els desaments fallen. Conté els formularis que no nomenen cap categoria.

---

## Com les fan servir els formularis

Un formulari llista les seves categories al seu `categories`, cadascuna pel seu camí: una subcategoria és el nom de la seva mare, una `/` i després el seu propi nom.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Un formulari apareix a cada categoria que nomena, i sempre a **Tots els formularis**. Un formulari sense `categories` apareix a **Default**. Moure o reanomenar una categoria canvia el seu camí i els camins de les seves subcategories: els formularis que encara nomenen el camí antic ja no hi apareixen, i el Dissenyador avisa i indica aquests camins.

---

## Editar-les al Dissenyador

La secció **Categories** del Dissenyador edita les categories, amb l'[opció de rol](roles.html#role-options) `allowFormDesign`; sense aquesta opció són de només lectura. El seu explorador de fitxers llista els fitxers que donen `controller_categories:`, on **Carpeta nova** i **Fitxer nou** n'afegeixen un i la × vermella d'una fila en suprimeix un. El fitxer obert es mostra en tres pestanyes:

| Pestanya | Què mostra |
|---|---|
| **Visual** | Les categories com a taula: **Afegeix una categoria**, **Afegeix una subcategoria**, moure amunt o avall, posar sota la categoria de dalt o treure de la seva mare |
| **YAML** | El fitxer tal com és, amb els comentaris conservats, i només la clau superior `controller_categories:` |
| **Previsualització** | El menú de la pàgina Formularis, construït a partir d'elles |

**Desa** escriu el fitxer, i amb un repositori el canvi espera el seu **Push**, com tots els desaments del Dissenyador (vegeu [Dissenyador i push](designer.html)). Trobaràs més informació sobre les seccions, les seves barres d'eines i els seus exploradors a [El dissenyador](../designer/).
