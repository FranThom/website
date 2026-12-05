---
layout: default
title: Constanten
parent: Git-repositories
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# Constanten
{: .no_toc }

Waarden die elk formulier kan hergebruiken, onder controller_constants: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor ontwerpers: de constanten bevatten de waarden die veel formulieren delen, het adres van een server of een lijst datacenters, één keer geschreven en in elk formulier te noemen.

---

## De constanten in een repository

De constanten zijn één map onder `controller_constants:`, gelezen uit de repository met het gebruikstype **Constanten**, hoogstens één repository.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

Het gebruikstype **Constanten** staat onder **Designer** in de stap **Gebruik** van een repository (zie [De gebruikstypen](config-as-code.html#the-usage-types)). Elk YAML-bestand van de repository, met elke naam en in elke map, dat `controller_constants:` op het hoogste niveau geeft, bevat constanten: één bestand kan ze allemaal bevatten, of ze kunnen over meerdere zijn verspreid, waarbij elke constante één keer wordt gegeven. Een repository die er nog geen bevat, krijgt haar eerste in `constants/constants.yaml`.

De waarde van een constante is vrij: een tekst, een getal, een boolean, een lijst of een map, zo diep genest als je wilt. Haar sleutel is haar naam, uniek onder de sleutels van hetzelfde niveau.

Zonder repository ervoor zijn de constanten vanaf 7.9.0 bestanden van de lokale map [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH), in hetzelfde formaat, en een **Push** in de Designer verplaatst ze naar een repository (zie [Lokale inhoud pushen](designer.html#pushing-local-content)).

---

## Hoe formulieren ze gebruiken

Elk formulier kent elke constante, genoemd zoals een veld wordt genoemd, in een [placeholder](../expressions/placeholders.html): `$(SERVERX)`, of een deel ervan met `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Een placeholder reikt in een constante zoals in een expressieveld: `$(VCENTER)` geeft de hele map, `$(VCENTER.fqdn)` een van haar waarden, `$(DATACENTERS[0])` het eerste item van een lijst. Een waarde uit de `varsFiles` van het formulier wordt op dezelfde manier genoemd, dus houd hun namen gescheiden van die van de constanten.

Een constante is op zichzelf geen extravar: het playbook krijgt de velden van het formulier, niet zijn constanten. Om er een door te geven, geef je haar aan een veld, zoals het `local_out`-veld `vcenter` hierboven doet (zie [Lokale expressies](../expressions/local.html)). Een herstart en een opgeslagen job bewaren nooit een constante, en lezen die van het moment.

---

## Ze bewerken in de Designer

De sectie **Constanten** van de Designer bewerkt de constanten, met de [rolinstelling](roles.html#role-options) `allowFormDesign`; zonder die instelling zijn ze alleen-lezen. Haar bestandsverkenner toont de bestanden die `controller_constants:` geven, waar **Nieuwe map** en **Nieuw bestand** er een toevoegen en het rode × op een rij er een verwijdert. Het geopende bestand wordt getoond in drie tabbladen:

| Tabblad | Wat het toont |
|---|---|
| **Visueel** | De constanten als overzicht: **Constante toevoegen**, **Subsleutel toevoegen**, een sleutel onder de sleutel erboven zetten of onder haar sleutel uit halen |
| **YAML** | Het bestand zoals het is, met behoud van de commentaren, met alleen `controller_constants:` als bovenste sleutel |
| **Voorbeeld** | Elke constante met haar verwijzing, `$(NAME)`, om te kopiëren, en de formulieren die haar gebruiken |

**Opslaan** schrijft het bestand, en met een repository wacht de wijziging op haar **Push**, zoals bij elke opslag in de Designer (zie [Ontwerper en push](designer.html)). In de sectie Formulieren zet **Constante invoegen** op de werkbalk de verwijzing van een constante op de cursor van de YAML.
