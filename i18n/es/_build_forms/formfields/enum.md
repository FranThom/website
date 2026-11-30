---
layout: default
title: Enum
parent: Campos de formulario
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Campo Enum
{: .no_toc }

Un desplegable con búsqueda, para una o varias opciones
{: .fs-6 .fw-300 }

---

## Propiedades

Las propiedades disponibles para un campo `enum`, agrupadas por finalidad:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentarios</th>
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
        {% if var.required==true %}<span class="af-required"> / obligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / único</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">añadido en la versión {{ var.version }}</span>{% endif %}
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
          <strong>Opciones:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (por defecto)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Por defecto:</strong><br>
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

## Árboles

Las filas pueden contener sus propias filas: un grupo con sus jobs, un centro de datos con sus clústeres y sus hosts. Indique la clave que las contiene en `childrenColumn` y el enum muestra un árbol desplegable, tan profundo como lleguen los datos. Con una columna parece un árbol, con varias una tabla cuyas filas se despliegan.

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

- Una flecha despliega o pliega una fila; las filas empiezan plegadas.
- Las columnas son las de las filas de todos los niveles: un job puede mostrar una columna que su grupo no tiene. `columns` sigue eligiéndolas y ordenándolas.
- Escribir en el cuadro de búsqueda muestra las filas que coinciden, con las filas superiores desplegadas.
- Una cabecera de columna ordena cada nivel por separado; los hijos permanecen bajo su padre.
- Una fila seleccionada se envía tal cual, con sus hijos. Use `valueColumn` o `model` para enviar solo una parte.

Las filas suelen venir de una expresión o una consulta, `jq` puede darles forma, siempre que cada fila guarde sus hijos bajo la misma clave.

### Qué niveles se pueden seleccionar

`selectableLevels` enumera los niveles que un usuario puede seleccionar: `0` es el nivel superior, `1` sus hijos, `2` los de estos. Por defecto es `[0]`. Una fila de otro nivel aparece atenuada, y un clic en ella solo la despliega o la pliega.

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

Con `multiple`, una fila que no se puede seleccionar recibe su propia casilla cuando debajo hay filas que sí se pueden: las selecciona todas, o ninguna cuando ya lo están todas, y muestra si están seleccionadas todas, algunas o ninguna. Arriba, un clic en la casilla de `nightly` selecciona todos sus jobs; el valor contiene los jobs, nunca el grupo. La casilla de la cabecera selecciona todas las filas seleccionables, desplegadas o no.

Seleccionar una fila nunca selecciona sus hijos. Cuando se pueden seleccionar varios niveles (`[0, 1]`), el valor puede contener filas de distintos niveles.

---

## Detalles

Una fila puede mostrar más que sus columnas. `detailView` indica dónde:

- `row`: cada fila recibe un icono de información al final, y un clic en él abre los detalles de la fila debajo de ella.
- `split`: las filas a la izquierda, los detalles de la última fila pulsada a la derecha. Para un enum `sticky`; una lista desplegable los muestra como con `row`.

Sin nada más, los detalles son la fila tumbada: cada columna con su valor. Una columna con una lista de objetos se muestra como una pequeña tabla, así un grupo muestra sus jobs. `detailColumns` elige y ordena las columnas.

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

`detailTemplate` escribe los detalles en markdown, con html permitido. `$(column)` se rellena desde la fila; una ruta va más hondo, `$(owner.name)` o `$(disks[0].dev)`, y `$(.)` es la propia fila cuando no es un objeto.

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

Los valores de la fila se codifican y el resultado se sanea: los datos nunca se convierten en html, y la plantilla solo conserva lo seguro, sin scripts ni manejadores de eventos.

Árboles y detalles van juntos: con `childrenColumn` y `detailView`, cada fila, en cada nivel, tiene sus detalles.

---

## Ejemplos

Ejemplos de campos `enum`, en YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definición del campo, en YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
