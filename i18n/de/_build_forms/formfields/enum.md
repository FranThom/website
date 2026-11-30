---
layout: default
title: Enum
parent: Formularfelder
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Enum-Feld
{: .no_toc }

Eine Dropdown-Liste mit Suche, für eine oder mehrere Auswahlen
{: .fs-6 .fw-300 }

---

## Eigenschaften

Die für ein `enum`-Feld verfügbaren Eigenschaften, nach Zweck gruppiert:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Kommentare</th>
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
        {% if var.required==true %}<span class="af-required"> / erforderlich</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / eindeutig</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">hinzugefügt in Version {{ var.version }}</span>{% endif %}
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
          <strong>Wert:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Auswahlmöglichkeiten:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (Standard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Standard:</strong><br>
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

## Bäume

Zeilen können eigene Zeilen enthalten: eine Gruppe mit ihren Jobs, ein Rechenzentrum mit seinen Clustern und deren Hosts. Geben Sie den Schlüssel, der sie enthält, in `childrenColumn` an, und das Enum zeigt einen aufklappbaren Baum, so tief wie die Daten reichen. Mit einer Spalte sieht er wie ein Baum aus, mit mehreren wie eine Tabelle, deren Zeilen aufklappen.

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

- Ein Pfeil klappt eine Zeile auf oder zu; die Zeilen beginnen zugeklappt.
- Die Spalten sind die der Zeilen aller Ebenen: ein Job kann eine Spalte zeigen, die seine Gruppe nicht hat. `columns` wählt und ordnet sie weiterhin.
- Eine Eingabe im Suchfeld zeigt die passenden Zeilen, mit den Zeilen darüber aufgeklappt.
- Ein Spaltenkopf sortiert jede Ebene für sich; die Kinder bleiben unter ihrem Elternteil.
- Eine ausgewählte Zeile wird so gesendet, wie sie ist, mitsamt ihren Kindern. Verwenden Sie `valueColumn` oder `model`, um nur einen Teil davon zu senden.

Die Zeilen kommen meist aus einem Ausdruck oder einer Abfrage, `jq` kann sie formen, solange jede Zeile ihre Kinder unter demselben Schlüssel hält.

### Welche Ebenen ausgewählt werden können

`selectableLevels` listet die Ebenen, die ein Benutzer auswählen kann: `0` ist die oberste Ebene, `1` ihre Kinder, `2` deren Kinder. Standard ist `[0]`. Eine Zeile auf einer anderen Ebene ist abgeschwächt, und ein Klick darauf klappt sie nur auf oder zu.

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

Mit `multiple` erhält eine Zeile, die nicht ausgewählt werden kann, ein eigenes Kästchen, wenn darunter Zeilen liegen, die es können: es wählt sie alle aus, oder keine, wenn schon alle ausgewählt sind, und zeigt, ob alle, einige oder keine ausgewählt sind. Oben wählt ein Klick auf das Kästchen von `nightly` alle seine Jobs aus; der Wert enthält die Jobs, nie die Gruppe. Das Kästchen im Kopf wählt jede auswählbare Zeile aus, aufgeklappt oder nicht.

Eine Zeile auszuwählen wählt nie ihre Kinder aus. Wenn mehrere Ebenen ausgewählt werden können (`[0, 1]`), kann der Wert Zeilen verschiedener Ebenen enthalten.

---

## Details

Eine Zeile kann mehr als ihre Spalten zeigen. `detailView` legt fest, wo:

- `row`: jede Zeile erhält am Ende ein Info-Symbol, und ein Klick darauf öffnet die Details der Zeile unter ihr.
- `split`: die Zeilen links, die Details der zuletzt angeklickten Zeile rechts. Für ein `sticky` Enum; eine Dropdown-Liste zeigt sie wie bei `row`.

Ohne Weiteres sind die Details die Zeile auf der Seite liegend: jede Spalte mit ihrem Wert. Eine Spalte mit einer Liste von Objekten wird als kleine Tabelle gezeigt, so zeigt eine Gruppe ihre Jobs. `detailColumns` wählt und ordnet die Spalten.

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

### Eine Vorlage

`detailTemplate` schreibt die Details in Markdown, HTML darin erlaubt. `$(column)` wird aus der Zeile gefüllt; ein Pfad geht tiefer, `$(owner.name)` oder `$(disks[0].dev)`, und `$(.)` ist die Zeile selbst, wenn sie kein Objekt ist.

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

Die Werte der Zeile werden kodiert und das Ergebnis bereinigt: Daten werden nie zu HTML, und die Vorlage behält nur, was sicher ist, keine Skripte und keine Event-Handler.

Bäume und Details passen zusammen: mit `childrenColumn` und `detailView` hat jede Zeile auf jeder Ebene ihre Details.

---

## Beispiele

Beispiele für `enum`-Felder, in YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Die Felddefinition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
