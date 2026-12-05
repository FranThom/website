---
layout: default
title: Categorieën
parent: Git-repositories
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Categorieën
{: .no_toc }

De formulieren groeperen op de pagina Formulieren, onder controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en ontwerpers: de categorieën vormen de boom van het menu van de pagina Formulieren, elk met zijn pictogram, en een formulier noemt die waartoe het behoort.

---

## De categorieën in een repository

De categorieën zijn een lijst onder `controller_categories:`, gelezen uit de repository met het gebruikstype **Categorieën**, hoogstens één repository.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # verplicht, precies zo
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategorieën
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

Het gebruikstype **Categorieën** staat onder **Designer** in de stap **Gebruik** van een repository (zie [De gebruikstypen](config-as-code.html#the-usage-types)). Elk YAML-bestand van de repository, met elke naam en in elke map, dat `controller_categories:` op het hoogste niveau geeft, bevat categorieën: één bestand kan ze allemaal bevatten, of ze kunnen over meerdere zijn verspreid, waarbij elke categorie één keer wordt gegeven. Een repository die er nog geen bevat, krijgt haar eerste in `categories/categories.yaml`.

Zonder repository ervoor zijn de categorieën vanaf 7.9.0 bestanden van de lokale map [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH), in hetzelfde formaat, en een **Push** in de Designer verplaatst ze naar een repository (zie [Lokale inhoud pushen](designer.html#pushing-local-content)).

---

## Velden van een categorie

Elk item van `controller_categories:`, en van de `items` van een categorie, heeft deze velden:

| Veld | Wat het bevat |
|---|---|
| `name` | De naam van de categorie, 2 tot 50 tekens zonder `/`, uniek onder de categorieën van hetzelfde niveau. Verplicht |
| `icon` | Een gratis [Font Awesome 6](https://fontawesome.com/search?ic=free)-pictogram, op zijn naam: `bars`, `database`, `server`. Verplicht |
| `items` | De subcategorieën, elk een categorie met dezelfde velden (vanaf 3.1.0) |

De categorie `Default` is verplicht, op het hoogste niveau en precies als `name: Default` met `icon: bars`: ze mag niet worden hernoemd, een ander pictogram krijgen, worden verplaatst of `items` krijgen, anders mislukt elke opslag. Ze bevat de formulieren die geen categorie noemen.

---

## Hoe formulieren ze gebruiken

Een formulier noemt zijn categorieën in zijn `categories`, elk met zijn pad: een subcategorie is de naam van haar ouder, een `/`, en dan haar eigen naam.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Een formulier verschijnt onder elke categorie die het noemt, en altijd onder **Alle formulieren**. Een formulier zonder `categories` verschijnt onder **Default**. Een categorie verplaatsen of hernoemen wijzigt haar pad en de paden van haar subcategorieën: de formulieren die nog het oude pad noemen, verschijnen er niet meer onder, en de Designer waarschuwt en noemt die paden.

---

## Ze bewerken in de Designer

De sectie **Categorieën** van de Designer bewerkt de categorieën, met de [rolinstelling](roles.html#role-options) `allowFormDesign`; zonder die instelling zijn ze alleen-lezen. Haar bestandsverkenner toont de bestanden die `controller_categories:` geven, waar **Nieuwe map** en **Nieuw bestand** er een toevoegen en het rode × op een rij er een verwijdert. Het geopende bestand wordt getoond in drie tabbladen:

| Tabblad | Wat het toont |
|---|---|
| **Visueel** | De categorieën als tabel: **Categorie toevoegen**, **Subcategorie toevoegen**, omhoog of omlaag verplaatsen, onder de categorie erboven nesten of uit de ouder halen |
| **YAML** | Het bestand zoals het is, met behoud van de commentaren, met alleen `controller_categories:` als bovenste sleutel |
| **Voorbeeld** | Het menu van de pagina Formulieren, daaruit opgebouwd |

**Opslaan** schrijft het bestand, en met een repository wacht de wijziging op haar **Push**, zoals bij elke opslag in de Designer (zie [Ontwerper en push](designer.html)). Meer over de secties, hun werkbalken en hun verkenners staat in [De designer](../designer/).
