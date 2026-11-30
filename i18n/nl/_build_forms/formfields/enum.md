---
layout: default
title: Enum
parent: Formuliervelden
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Veld Enum
{: .no_toc }

Een keuzelijst met zoekfunctie, voor één of meerdere keuzes
{: .fs-6 .fw-300 }

---

## Eigenschappen

De eigenschappen die beschikbaar zijn voor een `enum`-veld, gegroepeerd naar doel:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Attribuut</th>
      <th>Opmerkingen</th>
    </tr>
  </thead>
  <tbody>
    {% assign groups = formfield_object.items | map: "group" | compact | uniq | sort_natural %}
    {% for group in groups %}
    {% assign group_properties = formfield_object.items | where: "group", group %}
    <tr>
      <th id="formfield_{{ group }}_group" colspan="2" class="af-group-header">
        {{ group }}
      </th>
    </tr>
    {% for var in group_properties %}
      {%- assign item_types = var.with_types | split: ", " %}
      {%- assign type_match = false %}
      {%- if var.with_types %}
        {%- if item_types contains "enum" %}
          {%- assign type_match = true %}
        {%- endif %}
      {%- else %}
        {%- assign type_match = true %}
      {%- endif %}
      {%- if type_match %}
    <tr>
      <td>
        <span id="formfield_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required==true %}<span class="af-required"> / verplicht</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / uniek</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">toegevoegd in versie {{ var.version }}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{ var.short }}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
        {% if var.name == "type" %}
        <div>
          <strong>Waarde:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Keuzes:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (standaard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Standaard:</strong><br>
          <span>{{ var.default }}</span>
        </div>
        {% endif %}
      </td>
    </tr>
      {%- endif %}
    {% endfor %}
    {% endfor %}
  </tbody>
</table>

---

## Bomen

Rijen kunnen eigen rijen bevatten: een groep met zijn jobs, een datacenter met zijn clusters en hun hosts. Geef de sleutel die ze bevat op in `childrenColumn` en de enum toont een boom die openklapt, zo diep als de data gaat. Met één kolom ziet hij eruit als een boom, met meerdere als een tabel waarvan de rijen openklappen.

```yaml
- name: groups
  type: enum
  sticky: true
  multiple: true
  childrenColumn: jobs
  columns: [name, description, owner]
  valueColumn: name
  values:
  - name: nightly
    description: Nightly jobs
    jobs:
    - { name: backup-db, description: Back up the databases, owner: dba }
    - { name: rotate-logs, description: Rotate the logs, owner: ops }
  - name: weekly
    description: Weekly jobs
    jobs:
    - { name: patch, description: Patch the servers, owner: ops }
```

- Een pijltje klapt een rij open of dicht; de rijen beginnen dichtgeklapt.
- De kolommen zijn die van de rijen op alle niveaus: een job kan een kolom tonen die zijn groep niet heeft. `columns` kiest en ordent ze nog steeds.
- Typen in het zoekvak toont de rijen die overeenkomen, met de rijen erboven opengeklapt.
- Een kolomkop sorteert elk niveau apart; de kinderen blijven onder hun ouder.
- Een geselecteerde rij wordt verstuurd zoals ze is, met haar kinderen. Gebruik `valueColumn` of `model` om er maar een deel van te versturen.

De rijen komen meestal uit een expressie of een query, `jq` kan ze vormen, zolang elke rij haar kinderen onder dezelfde sleutel bevat.

### Welke niveaus geselecteerd kunnen worden

`selectableLevels` somt de niveaus op die een gebruiker kan selecteren: `0` is het bovenste niveau, `1` zijn kinderen, `2` die van hen. Standaard is het `[0]`. Een rij op een ander niveau is gedempt, en een klik erop klapt hem alleen open of dicht.

```yaml
- name: jobs
  type: enum
  sticky: true
  multiple: true
  childrenColumn: jobs
  selectableLevels: [1]
  columns: [name, description]
  valueColumn: name
  expression: "fn.fnReadJsonFile('/app/dist/persistent/jobgroups.json')"
```

Met `multiple` krijgt een rij die niet geselecteerd kan worden een eigen vakje wanneer er rijen onder staan die dat wel kunnen: het selecteert ze allemaal, of geen enkele wanneer ze dat allemaal al zijn, en toont of alle, sommige of geen ervan geselecteerd zijn. Hierboven selecteert een klik op het vakje van `nightly` al zijn jobs; de waarde bevat de jobs, nooit de groep. Het vakje in de kop selecteert elke rij die geselecteerd kan worden, opengeklapt of niet.

Een rij selecteren selecteert nooit haar kinderen. Wanneer meerdere niveaus geselecteerd kunnen worden (`[0, 1]`), kan de waarde rijen van verschillende niveaus bevatten.

---

## Details

Een rij kan meer tonen dan haar kolommen. `detailView` bepaalt waar:

- `row`: elke rij krijgt een info-icoon aan het einde, en een klik erop opent de details van de rij onder de rij.
- `split`: de rijen links, de details van de laatst aangeklikte rij rechts. Voor een `sticky` enum; een keuzelijst toont ze zoals bij `row`.

Zonder meer zijn de details de rij op haar zij: elke kolom met haar waarde. Een kolom met een lijst van objecten wordt een kleine tabel, zodat een groep haar jobs toont. `detailColumns` kiest en ordent de kolommen.

```yaml
- name: groups
  type: enum
  sticky: true
  columns: [name]
  valueColumn: name
  detailView: split
  detailColumns: [description, jobs]
  values: ...
```

### Een sjabloon

`detailTemplate` schrijft de details in markdown, html erin toegestaan. `$(column)` wordt ingevuld uit de rij; een pad gaat dieper, `$(owner.name)` of `$(disks[0].dev)`, en `$(.)` is de rij zelf wanneer ze geen object is.

```yaml
- name: servers
  type: enum
  sticky: true
  columns: [name, os]
  valueColumn: name
  detailView: split
  detailTemplate: |
    ### $(name)
    **OS**: $(os) - **owner**: $(owner.name)

    | disk | GB |
    |---|---|
    | $(disks[0].dev) | $(disks[0].gb) |

    _$(notes)_
  expression: "fn.fnReadJsonFile('/app/dist/persistent/servers.json')"
```

De waarden van de rij worden gecodeerd en het resultaat wordt opgeschoond: data wordt nooit html, en het sjabloon houdt alleen wat veilig is, geen scripts en geen event handlers.

Bomen en details gaan samen: met `childrenColumn` en `detailView` heeft elke rij, op elk niveau, haar details.

---

## Voorbeelden

Voorbeelden van `enum`-velden, in YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}De velddefinitie, in YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
