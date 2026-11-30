---
layout: default
title: Enum
parent: Campos de formulário
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Campo Enum
{: .no_toc }

Uma lista pendente com pesquisa, para uma ou várias opções
{: .fs-6 .fw-300 }

---

## Propriedades

As propriedades disponíveis para um campo `enum`, agrupadas por finalidade:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentários</th>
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
        {% if var.required==true %}<span class="af-required"> / obrigatório</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / único</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">adicionado na versão {{ var.version }}</span>{% endif %}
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
          <strong>Opções:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinido)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Predefinição:</strong><br>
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

## Árvores

As linhas podem conter linhas próprias: um grupo com os seus jobs, um datacenter com os seus clusters e os respetivos hosts. Indique a chave que as contém em `childrenColumn` e o enum mostra uma árvore expansível, tão funda quanto os dados. Com uma coluna parece uma árvore, com várias uma tabela cujas linhas se expandem.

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

- Uma seta expande ou recolhe uma linha; as linhas começam recolhidas.
- As colunas são as das linhas de todos os níveis: um job pode mostrar uma coluna que o seu grupo não tem. `columns` continua a escolhê-las e ordená-las.
- Escrever na caixa de pesquisa mostra as linhas correspondentes, com as linhas acima delas expandidas.
- Um cabeçalho de coluna ordena cada nível separadamente; os filhos ficam sob o seu pai.
- Uma linha selecionada é enviada tal como está, com os seus filhos. Use `valueColumn` ou `model` para enviar só uma parte.

As linhas vêm normalmente de uma expressão ou de uma consulta, o `jq` pode dar-lhes forma, desde que cada linha guarde os seus filhos sob a mesma chave.

### Que níveis podem ser selecionados

`selectableLevels` lista os níveis que um utilizador pode selecionar: `0` é o nível superior, `1` os seus filhos, `2` os destes. Por omissão é `[0]`. Uma linha de outro nível aparece atenuada, e um clique nela apenas a expande ou recolhe.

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

Com `multiple`, uma linha que não pode ser selecionada recebe uma caixa própria quando há linhas abaixo dela que podem: seleciona-as todas, ou nenhuma quando já estão todas, e mostra se estão selecionadas todas, algumas ou nenhuma. Acima, um clique na caixa de `nightly` seleciona todos os seus jobs; o valor contém os jobs, nunca o grupo. A caixa do cabeçalho seleciona todas as linhas selecionáveis, expandidas ou não.

Selecionar uma linha nunca seleciona os seus filhos. Quando vários níveis podem ser selecionados (`[0, 1]`), o valor pode conter linhas de níveis diferentes.

---

## Detalhes

Uma linha pode mostrar mais do que as suas colunas. `detailView` define onde:

- `row`: cada linha recebe um ícone de informação no fim, e um clique nele abre os detalhes da linha por baixo dela.
- `split`: as linhas à esquerda, os detalhes da última linha clicada à direita. Para um enum `sticky`; uma lista pendente mostra-os como com `row`.

Sem mais nada, os detalhes são a linha deitada: cada coluna com o seu valor. Uma coluna com uma lista de objetos aparece como uma pequena tabela, assim um grupo mostra os seus jobs. `detailColumns` escolhe e ordena as colunas.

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

### Um modelo

`detailTemplate` escreve os detalhes em markdown, com html permitido. `$(column)` é preenchido a partir da linha; um caminho vai mais fundo, `$(owner.name)` ou `$(disks[0].dev)`, e `$(.)` é a própria linha quando não é um objeto.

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

Os valores da linha são codificados e o resultado é limpo: os dados nunca se tornam html, e o modelo só guarda o que é seguro, sem scripts nem manipuladores de eventos.

Árvores e detalhes andam juntos: com `childrenColumn` e `detailView`, cada linha, em cada nível, tem os seus detalhes.

---

## Exemplos

Exemplos de campos `enum`, em YAML:

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}A definição do campo, em YAML:{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
