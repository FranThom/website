---
layout: default
title: Enum
parent: 表单字段
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Enum 字段
{: .no_toc }

带搜索功能的下拉框，支持单选或多选
{: .fs-6 .fw-300 }

---

## 属性

`enum` 字段可用的属性，按用途分组：

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>说明</th>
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
        {% if var.required==true %}<span class="af-required"> / 必填</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / 唯一</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">在版本 {{ var.version }} 中添加</span>{% endif %}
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
          <strong>值：</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>选项：</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }}（默认）</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>默认值：</strong><br>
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

## 树

行可以包含自己的行:一个组及其作业,一个数据中心及其集群和主机。在 `childrenColumn` 中指定存放它们的键,enum 就会显示一棵可展开的树,数据有多深就有多深。只有一列时它看起来像树,有多列时像一张行可以展开的表格。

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

- 箭头用于展开或折叠一行;各行开始时是折叠的。
- 列来自所有层级的行:一个作业可以显示其组没有的列。`columns` 仍然负责选择和排序列。
- 在搜索框中输入会显示匹配的行,其上方的行会展开。
- 列标题对每个层级分别排序;子行留在其父行之下。
- 选中的行按原样发送,包括其子行。使用 `valueColumn` 或 `model` 只发送其中一部分。

行通常来自表达式或查询,`jq` 可以整理它们,只要每一行都把子行放在同一个键下。

### 可以选择哪些层级

`selectableLevels` 列出用户可以选择的层级:`0` 是最顶层,`1` 是它的子行,`2` 是子行的子行。默认是 `[0]`。其他层级的行显示为淡色,点击它只会展开或折叠。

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

使用 `multiple` 时,不能被选择的行如果下方有可以选择的行,就会有自己的复选框:它会选中所有这些行,如果它们都已选中则全部取消,并显示是全部、部分还是没有被选中。上例中,点击 `nightly` 的复选框会选中它的所有作业;值中包含的是作业,而不是组。表头中的复选框会选中所有可选择的行,无论是否展开。

选择一行永远不会选择它的子行。当可以选择多个层级时 (`[0, 1]`),值中可能包含不同层级的行。

---

## 详情

一行可以显示比其列更多的内容。`detailView` 决定显示位置:

- `row`:每一行末尾有一个信息图标,点击后会在该行下方打开其详情。
- `split`:左侧是各行,右侧是最后点击的那一行的详情。适用于 `sticky` 的 enum;下拉列表会像 `row` 一样显示。

不做其他设置时,详情就是把行横过来:每一列及其值。包含对象列表的列显示为一个小表格,因此组会显示它的作业。`detailColumns` 选择并排序这些列。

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

### 模板

`detailTemplate` 用 markdown 编写详情,其中允许使用 html。`$(column)` 由该行的值填充;路径可以更深入,如 `$(owner.name)` 或 `$(disks[0].dev)`;当行不是对象时,`$(.)` 就是行本身。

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

行的值会被编码,结果会被净化:数据永远不会变成 html,模板只保留安全的内容,不包含脚本和事件处理程序。

树和详情可以一起使用:同时设置 `childrenColumn` 和 `detailView` 时,每一层级的每一行都有其详情。

---

## 示例

`enum` 字段示例（YAML）：

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}字段定义（YAML）：{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
