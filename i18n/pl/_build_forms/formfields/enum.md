---
layout: default
title: Enum
parent: Pola formularza
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Pole Enum
{: .no_toc }

Lista rozwijana z wyszukiwaniem, do wyboru jednej lub wielu opcji
{: .fs-6 .fw-300 }

---

## Właściwości

Właściwości dostępne dla pola `enum`, pogrupowane według przeznaczenia:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Atrybut</th>
      <th>Komentarze</th>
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
        {% if var.required==true %}<span class="af-required"> / wymagane</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unikalne</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">dodano w wersji {{ var.version }}</span>{% endif %}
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
          <strong>Wartość:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Opcje:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (domyślnie)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Domyślnie:</strong><br>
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

## Drzewa

Wiersze mogą zawierać własne wiersze: grupa ze swoimi zadaniami, centrum danych z klastrami i ich hostami. Podaj klucz, który je przechowuje, w `childrenColumn`, a enum pokaże rozwijane drzewo, tak głębokie, jak sięgają dane. Z jedną kolumną wygląda jak drzewo, z kilkoma jak tabela, której wiersze się rozwijają.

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

- Strzałka rozwija lub zwija wiersz; wiersze są na początku zwinięte.
- Kolumny to kolumny wierszy wszystkich poziomów: zadanie może pokazać kolumnę, której nie ma jego grupa. `columns` nadal je wybiera i porządkuje.
- Wpisanie tekstu w pole wyszukiwania pokazuje pasujące wiersze, z rozwiniętymi wierszami nad nimi.
- Nagłówek kolumny sortuje każdy poziom osobno; dzieci zostają pod swoim rodzicem.
- Wybrany wiersz jest wysyłany taki, jaki jest, razem z dziećmi. Użyj `valueColumn` lub `model`, aby wysłać tylko jego część.

Wiersze zwykle pochodzą z wyrażenia lub zapytania, `jq` może nadać im kształt, o ile każdy wiersz trzyma swoje dzieci pod tym samym kluczem.

### Które poziomy można wybrać

`selectableLevels` wymienia poziomy, które użytkownik może wybrać: `0` to poziom najwyższy, `1` jego dzieci, `2` ich dzieci. Domyślnie `[0]`. Wiersz na innym poziomie jest wyszarzony, a kliknięcie go tylko go rozwija lub zwija.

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

Przy `multiple` wiersz, którego nie można wybrać, dostaje własne pole, gdy pod nim są wiersze, które można: zaznacza je wszystkie, albo żadnego, gdy wszystkie już są zaznaczone, i pokazuje, czy zaznaczone są wszystkie, niektóre czy żadne. Powyżej kliknięcie pola `nightly` zaznacza wszystkie jego zadania; wartość zawiera zadania, nigdy grupę. Pole w nagłówku zaznacza każdy wiersz, który można wybrać, rozwinięty czy nie.

Wybranie wiersza nigdy nie wybiera jego dzieci. Gdy można wybrać kilka poziomów (`[0, 1]`), wartość może zawierać wiersze różnych poziomów.

---

## Szczegóły

Wiersz może pokazać więcej niż swoje kolumny. `detailView` określa gdzie:

- `row`: każdy wiersz dostaje na końcu ikonę informacji, a kliknięcie jej otwiera szczegóły wiersza pod nim.
- `split`: wiersze po lewej, szczegóły ostatnio klikniętego wiersza po prawej. Dla enuma `sticky`; lista rozwijana pokazuje je jak przy `row`.

Bez niczego więcej szczegóły to wiersz położony na boku: każda kolumna ze swoją wartością. Kolumna z listą obiektów pokazuje się jako mała tabela, więc grupa pokazuje swoje zadania. `detailColumns` wybiera i porządkuje kolumny.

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

### Szablon

`detailTemplate` zapisuje szczegóły w markdown, html jest dozwolony. `$(column)` jest wypełniane z wiersza; ścieżka sięga głębiej, `$(owner.name)` lub `$(disks[0].dev)`, a `$(.)` to sam wiersz, gdy nie jest obiektem.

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

Wartości wiersza są kodowane, a wynik oczyszczany: dane nigdy nie stają się html, a szablon zachowuje tylko to, co bezpieczne, bez skryptów i obsługi zdarzeń.

Drzewa i szczegóły działają razem: z `childrenColumn` i `detailView` każdy wiersz na każdym poziomie ma swoje szczegóły.

---

## Przykłady

Przykładowe pola `enum` w YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Definicja pola w YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
