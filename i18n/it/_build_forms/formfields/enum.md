---
layout: default
title: Enum
parent: Campi del modulo
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Campo Enum
{: .no_toc }

Un menu a tendina con ricerca, per scelte singole o multiple
{: .fs-6 .fw-300 }

---

## Proprietà

Le proprietà disponibili per un campo `enum`, raggruppate per scopo:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Attributo</th>
      <th>Commenti</th>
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
        {% if var.required==true %}<span class="af-required"> / obbligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / univoco</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">aggiunto nella versione {{ var.version }}</span>{% endif %}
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
          <strong>Valore:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Scelte:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinito)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Predefinito:</strong><br>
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

## Alberi

Le righe possono contenere righe proprie: un gruppo con i suoi job, un datacenter con i suoi cluster e i loro host. Indicate la chiave che le contiene in `childrenColumn` e l'enum mostra un albero espandibile, profondo quanto i dati. Con una colonna sembra un albero, con più colonne una tabella le cui righe si espandono.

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

- Una freccia espande o comprime una riga; le righe partono compresse.
- Le colonne sono quelle delle righe di tutti i livelli: un job può mostrare una colonna che il suo gruppo non ha. `columns` le sceglie e le ordina comunque.
- Digitare nella casella di ricerca mostra le righe corrispondenti, con le righe sopra di esse espanse.
- L'intestazione di una colonna ordina ogni livello separatamente; i figli restano sotto il loro genitore.
- Una riga selezionata viene inviata così com'è, figli compresi. Usate `valueColumn` o `model` per inviarne solo una parte.

Le righe arrivano di solito da un'espressione o da una query, `jq` può dar loro forma, purché ogni riga tenga i propri figli sotto la stessa chiave.

### Quali livelli si possono selezionare

`selectableLevels` elenca i livelli che un utente può selezionare: `0` è il livello superiore, `1` i suoi figli, `2` i loro. Il valore predefinito è `[0]`. Una riga di un altro livello è attenuata, e un clic su di essa la espande o la comprime soltanto.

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

Con `multiple`, una riga che non può essere selezionata riceve una propria casella quando sotto ci sono righe che possono esserlo: le seleziona tutte, o nessuna quando lo sono già tutte, e mostra se sono selezionate tutte, alcune o nessuna. Sopra, un clic sulla casella di `nightly` seleziona tutti i suoi job; il valore contiene i job, mai il gruppo. La casella nell'intestazione seleziona ogni riga selezionabile, espansa o no.

Selezionare una riga non seleziona mai i suoi figli. Quando si possono selezionare più livelli (`[0, 1]`), il valore può contenere righe di livelli diversi.

---

## Dettagli

Una riga può mostrare più delle sue colonne. `detailView` stabilisce dove:

- `row`: ogni riga riceve un'icona info alla fine, e un clic su di essa apre i dettagli della riga sotto di essa.
- `split`: le righe a sinistra, i dettagli dell'ultima riga cliccata a destra. Per un enum `sticky`; un menu a discesa li mostra come con `row`.

Senza altro, i dettagli sono la riga coricata: ogni colonna con il suo valore. Una colonna con una lista di oggetti appare come una piccola tabella, così un gruppo mostra i suoi job. `detailColumns` sceglie e ordina le colonne.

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

### Un modello

`detailTemplate` scrive i dettagli in markdown, con html ammesso. `$(column)` viene compilato dalla riga; un percorso va più in profondità, `$(owner.name)` o `$(disks[0].dev)`, e `$(.)` è la riga stessa quando non è un oggetto.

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

I valori della riga vengono codificati e il risultato viene ripulito: i dati non diventano mai html, e il modello conserva solo ciò che è sicuro, niente script né gestori di eventi.

Alberi e dettagli vanno insieme: con `childrenColumn` e `detailView`, ogni riga, a ogni livello, ha i suoi dettagli.

---

## Esempi

Esempi di campi `enum`, in YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definizione del campo, in YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
