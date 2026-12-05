---
layout: default
title: List
parent: Formfields
nav_order: 13
---

# List Formfield
{: .no_toc }

A table of rows, each edited in a subform
{: .fs-6 .fw-300 }

---

A list field displays a table of rows, each created and edited in a dedicated **subform** pane (a drilldown pattern). It replaces the `table` field, which was removed in 7.0.0.

---

## Key features

The list field offers the following capabilities:

- Each row is edited in a full-screen subform, giving access to every field type including nested lists.
- The subform is a form of its own, of type `subform`, and can be **reused across multiple list fields** in different forms (e.g. a single `Address` subform shared by customers, suppliers, orders…).
- Marker properties (`insertMarker`, `updateMarker`, `deleteMarker`) support idempotent playbook patterns.
- When `allowDelete: false`, pre-existing rows are protected; only rows added in the current session (carrying the `insertMarker`) can be deleted.
- The `columns` property controls which subform fields appear as columns in the summary table.
- From 7.6.0, `readonlyColumns` keeps chosen subform fields read only on existing rows, while new rows still fill them in.
- The output is always an array of objects. `model`, `output`, `outputObject` and `valueColumn` declared on subform fields are honored when the extravars are generated.

---

## Subform declaration

A subform is a form of its own with `type: subform`, in a file of the forms folder like any other form. It accepts the same `fields` array as any other form, but it never appears in the form tile list and is never submitted directly.

```yaml
- name: Address
  type: subform
  fields:
    - name: street
      type: text
      label: Street
      required: true
    - name: city
      type: text
      label: City
      required: true
    - name: country
      type: text
      label: Country
```

---

## Properties

The properties available to a `list` field, grouped by purpose:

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
    {% assign has_list_props = false %}
    {% for var in group_properties %}
      {%- assign item_types = var.with_types | split: ", " %}
      {%- if var.with_types == nil or item_types contains "list" %}
        {%- assign has_list_props = true %}
      {%- endif %}
    {% endfor %}
    {% if has_list_props %}
    <tr>
      <th id="formfield_{{ group }}_group" colspan="2" class="af-group-header">
        {{ group }}
      </th>
    </tr>
    {% for var in group_properties %}
      {%- assign item_types = var.with_types | split: ", " %}
      {%- assign type_match = false %}
      {%- if var.with_types %}
        {%- if item_types contains "list" %}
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
          <span>list</span>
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
        {% if var.examples.size > 0 %}
        <details>
          <summary>Examples</summary>
          {% for ex in var.examples %}
          <p><strong>{{ ex.name }}</strong></p>
          <pre><code class="language-yaml">{{ ex.code }}</code></pre>
          {% endfor %}
        </details>
        {% endif %}
      </td>
    </tr>
      {%- endif %}
    {% endfor %}
    {% endif %}
    {% endfor %}
  </tbody>
</table>

{%- endif %}

---

## Examples

### Shared address subform

One `Address` subform reused by two list fields of the same form:

```yaml
- name: Address
  type: subform
  fields:
    - name: street
      type: text
      label: Street
      required: true
    - name: city
      type: text
      label: City
      required: true
    - name: country
      type: text
      label: Country

- name: Create customer
  type: ansible
  playbook: customer.yaml
  roles: [default]
  fields:
    - name: name
      type: text
      label: Customer name
      required: true
    - name: addresses
      type: list
      label: Addresses
      subform: Address
      columns:
        - city
        - country
      titleAdd: Add address
      titleEdit: Edit address
      allowInsert: true
      allowDelete: true
```

### Marker tracking (idempotency-aware)

Preloaded rows are protected, and the markers tell the playbook which rows are new, changed or removed:

```yaml
- name: people
  type: list
  label: People
  subform: Person
  allowDelete: false       # preloaded rows are protected
  insertMarker: added      # session-added rows remain removable
  updateMarker: updated
  deleteMarker: removed
  columns:
    - name
    - email
```

### Read only columns on existing rows

From 7.6.0 a list names the subform fields that rows it already holds keep as they are, with `readonlyColumns`:

```yaml
- name: addresses
  type: list
  label: Addresses
  subform: Address
  readonlyColumns:
    - street
    - city
```

Editing an existing row shows those fields with a lock, disabled, and the row keeps their values; a new row fills them in like any other field, and validation still applies. The property sits on the list, not on the subform, so one subform can be read only in one list and editable in another. It replaces the `readonlyColumns` of the old `table` field.

### Pre-populating rows

A list can be pre-filled from three sources. In every case, the resulting rows must be objects whose keys match the field names of the referenced subform.

#### Static `default`

Rows written in the form itself:

```yaml
- name: addresses
  type: list
  label: Addresses
  subform: Address
  columns:
    - city
    - country
  default:
    - street: Main 1
      city: Brussels
      country: BE
    - street: Side 22
      city: Paris
      country: FR
```

#### From a REST API (`expression`)

Rows loaded from a REST API by a server-side expression:

```yaml
- name: users
  type: list
  label: Users
  subform: User
  columns:
    - username
    - email
  expression: fn.fnRestBasic('get','https://api.example.com/users','','my_api_cred','')
```

#### From a database query (`dbConfig` + `query`)

Rows loaded from a database query:

```yaml
- name: servers
  type: list
  label: Servers
  subform: Server
  columns:
    - hostname
    - role
  dbConfig: CMDB_CONN
  query: SELECT hostname, role FROM servers WHERE active = 1
```

`dbConfig` names a [database](../databases.html) of **Connections > Databases** (from 7.5.0), or else a credential of type database, as before (see [Databases in forms](../databases/in-forms.html)).

#### From a local expression (`runLocal`)

Rows computed in the browser by a local expression:

```yaml
- name: ports
  type: list
  label: Open ports
  subform: Port
  columns:
    - port
    - protocol
  runLocal: true
  expression: |
    [
      { port: 22,  protocol: 'tcp' },
      { port: 80,  protocol: 'tcp' },
      { port: 443, protocol: 'tcp' }
    ]
```

### Nested lists

A subform can hold a list field of its own, for a list inside each row:

```yaml
- name: Address
  type: subform
  fields:
    - name: street
      type: text
      label: Street
    - name: city
      type: text
      label: City

- name: Person
  type: subform
  fields:
    - name: name
      type: text
      label: Name
      required: true
    - name: addresses
      type: list
      label: Addresses
      subform: Address
      columns:
        - street
        - city

- name: My Form
  type: ansible
  playbook: people.yaml
  roles: [default]
  fields:
    - name: people
      type: list
      label: People
      subform: Person
      columns:
        - name
        - addresses
```

### Accessing parent form data via `__parent__`

When a subform row editor opens, AnsibleForms injects a `__parent__` variable into the subform. It holds a snapshot of **all parent form field values**, including constants and vars.

Reference it with the standard `$(...)` expression syntax in the field definitions of the subform:

```yaml
- name: NodeConfig
  type: subform
  fields:
    - name: node_name
      type: text
      label: Node name
      required: true

    - name: node_type
      type: enum
      # only offer gpu in production environments (parent field)
      expression: |
        '$(__parent__.environment)' === 'production'
          ? ['standard', 'high-memory', 'gpu']
          : ['standard', 'high-memory']
      runLocal: true
      default: __auto__

- name: Deploy cluster
  type: ansible
  playbook: deploy.yml
  roles: [default]
  fields:
    - name: environment
      type: enum
      values: [dev, staging, production]
      required: true

    - name: nodes
      type: list
      subform: NodeConfig
      columns: [node_name, node_type]
```

{: .note }
> `__parent__` is a **frontend-only** helper. It is stripped from the Ansible extravars and never sent to the playbook.

