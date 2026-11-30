---
layout: default
title: Enum
parent: Formfields
nav_order: 10
---

# Enum Formfield
{: .no_toc }

A dropdown with search, for single or multiple choices
{: .fs-6 .fw-300 }

---

## Properties

The properties available to a `enum` field, grouped by purpose:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Comments</th>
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
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{ var.version }}</span>{% endif %}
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
          <strong>Value:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Choices:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (default)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Default:</strong><br>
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

## Trees

Rows can hold rows of their own: a group with its jobs, a datacenter with its clusters and their hosts. Name the key that holds them in `childrenColumn` and the enum shows a tree that folds open, as deep as the data goes. With one column it looks like a tree, with several like a table whose rows fold open.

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

- A caret folds a row open or closed; the rows start folded.
- The columns are those of the rows on every level: a job can show a column its group lacks. `columns` still picks and orders them.
- Typing in the search box shows the rows that match, with the rows above them unfolded.
- A column header sorts each level on its own; the children stay under their parent.
- A selected row is sent as it is, its children included. Use `valueColumn` or `model` to send only part of it.

The rows usually come from an expression or a query, `jq` can shape them, as long as each row holds its children under the same key.

### Which levels can be selected

`selectableLevels` lists the levels a user can select: `0` is the top level, `1` its children, `2` theirs. It is `[0]` by default. A row on another level is muted, and a click on it only folds it open or closed.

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

With `multiple`, a row that cannot be selected gets a box of its own when there are rows below it that can: it selects all of them, or none when they all are, and shows whether all, some or none are selected. Above, a click on the box of `nightly` selects all its jobs; the value holds the jobs, never the group. The box in the header selects every row that can be selected, folded or not.

Selecting a row never selects its children. When several levels can be selected (`[0, 1]`), the value can hold rows of different levels.

---

## Details

A row can show more than its columns. `detailView` sets where:

- `row`: each row gets an info icon at its end, and a click on it opens the row's details under the row.
- `split`: the rows on the left, the details of the row clicked last on the right. For a `sticky` enum; a dropdown shows them as with `row`.

Without anything else, the details are the row on its side: each column with its value. A column holding a list of objects shows as a small table, so a group shows its jobs. `detailColumns` picks and orders the columns.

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

### A template

`detailTemplate` writes the details in markdown, html inside it allowed. `$(column)` is filled from the row; a path goes deeper, `$(owner.name)` or `$(disks[0].dev)`, and `$(.)` is the row itself when it is not an object.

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

The values of the row are encoded and the result is sanitized: data never becomes html, and the template keeps only what is safe, no scripts and no event handlers.

Trees and details go together: with `childrenColumn` and `detailView`, every row, on every level, has its details.

---

## Examples

Example `enum` fields, in YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The field definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
