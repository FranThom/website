---
layout: default
title: Enum
parent: Camps de formulari
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Camp Enum
{: .no_toc }

Un desplegable amb cerca, per a una o diverses opcions
{: .fs-6 .fw-300 }

---

## Propietats

Les propietats disponibles per a un camp `enum`, agrupades per finalitat:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Atribut</th>
      <th>Comentaris</th>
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
        {% if var.required==true %}<span class="af-required"> / obligatori</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / únic</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">afegit a la versió {{ var.version }}</span>{% endif %}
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
          <strong>Valor:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Opcions:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (per defecte)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Per defecte:</strong><br>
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

## Arbres

Les files poden contenir files pròpies: un grup amb els seus jobs, un centre de dades amb els seus clústers i els seus hosts. Indiqueu la clau que les conté a `childrenColumn` i l'enum mostra un arbre desplegable, tan profund com arribin les dades. Amb una columna sembla un arbre, amb diverses una taula les files de la qual es despleguen.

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

- Una fletxa desplega o plega una fila; les files comencen plegades.
- Les columnes són les de les files de tots els nivells: un job pot mostrar una columna que el seu grup no té. `columns` les continua triant i ordenant.
- Escriure al quadre de cerca mostra les files que coincideixen, amb les files de sobre desplegades.
- Una capçalera de columna ordena cada nivell per separat; els fills es queden sota el seu pare.
- Una fila seleccionada s'envia tal com és, amb els seus fills. Feu servir `valueColumn` o `model` per enviar-ne només una part.

Les files solen venir d'una expressió o d'una consulta, `jq` les pot donar forma, sempre que cada fila guardi els seus fills sota la mateixa clau.

### Quins nivells es poden seleccionar

`selectableLevels` llista els nivells que un usuari pot seleccionar: `0` és el nivell superior, `1` els seus fills, `2` els d'aquests. Per defecte és `[0]`. Una fila d'un altre nivell apareix atenuada, i un clic a sobre només la desplega o la plega.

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

Amb `multiple`, una fila que no es pot seleccionar rep una casella pròpia quan a sota hi ha files que sí que es poden: les selecciona totes, o cap quan ja ho estan totes, i mostra si n'hi ha totes, algunes o cap de seleccionades. A dalt, un clic a la casella de `nightly` selecciona tots els seus jobs; el valor conté els jobs, mai el grup. La casella de la capçalera selecciona totes les files seleccionables, desplegades o no.

Seleccionar una fila mai no selecciona els seus fills. Quan es poden seleccionar diversos nivells (`[0, 1]`), el valor pot contenir files de nivells diferents.

---

## Detalls

Una fila pot mostrar més que les seves columnes. `detailView` indica on:

- `row`: cada fila rep una icona d'informació al final, i un clic a sobre obre els detalls de la fila a sota d'ella.
- `split`: les files a l'esquerra, els detalls de l'última fila clicada a la dreta. Per a un enum `sticky`; una llista desplegable els mostra com amb `row`.

Sense res més, els detalls són la fila ajaguda: cada columna amb el seu valor. Una columna amb una llista d'objectes es mostra com una taula petita, així un grup mostra els seus jobs. `detailColumns` tria i ordena les columnes.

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

### Una plantilla

`detailTemplate` escriu els detalls en markdown, amb html permès. `$(column)` s'omple des de la fila; un camí va més endins, `$(owner.name)` o `$(disks[0].dev)`, i `$(.)` és la mateixa fila quan no és un objecte.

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

Els valors de la fila es codifiquen i el resultat es depura: les dades mai no es converteixen en html, i la plantilla només conserva el que és segur, sense scripts ni gestors d'esdeveniments.

Arbres i detalls van junts: amb `childrenColumn` i `detailView`, cada fila, a cada nivell, té els seus detalls.

---

## Exemples

Exemples de camps `enum`, en YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definició del camp, en YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
