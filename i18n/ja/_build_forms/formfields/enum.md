---
layout: default
title: Enum
parent: フォームフィールド
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Enum フィールド
{: .no_toc }

検索付きのドロップダウンで、単一選択にも複数選択にも使えます
{: .fs-6 .fw-300 }

---

## プロパティ

`enum` フィールドで使用できるプロパティを、用途別にまとめています。

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>説明</th>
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
        {% if var.required==true %}<span class="af-required"> / 必須</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / 一意</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">バージョン {{ var.version }} で追加</span>{% endif %}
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
          <strong>値:</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>選択肢:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (既定)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>既定値:</strong><br>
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

## ツリー

行は自分の行を含むことができます。ジョブを持つグループ、クラスターとそのホストを持つデータセンターなどです。それらを含むキーを `childrenColumn` に指定すると、enum はデータの深さまで展開できるツリーを表示します。列が 1 つならツリーのように、複数なら行が展開する表のように見えます。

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

- 矢印で行を展開・折りたたみます。行は最初は折りたたまれています。
- 列はすべての階層の行の列です。ジョブはグループにない列を表示できます。`columns` は引き続き列を選び、並べます。
- 検索ボックスに入力すると、一致する行が、その上の行を展開した状態で表示されます。
- 列見出しは各階層を個別に並べ替えます。子は親の下に残ります。
- 選択した行は子を含めてそのまま送信されます。一部だけを送るには `valueColumn` または `model` を使います。

行は通常、式やクエリから来ます。各行が同じキーの下に子を持っていれば、`jq` で形を整えられます。

### 選択できる階層

`selectableLevels` はユーザーが選択できる階層を列挙します。`0` が最上位、`1` がその子、`2` がさらにその子です。既定は `[0]` です。ほかの階層の行は薄く表示され、クリックしても展開・折りたたみだけが行われます。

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

`multiple` のとき、選択できない行の下に選択できる行がある場合、その行に専用のチェックボックスが付きます。下の行をすべて選択し、すでにすべて選択されていればすべて解除し、すべて・一部・なしのどれが選択されているかを示します。上の例では `nightly` のボックスをクリックするとそのジョブがすべて選択されます。値にはジョブが入り、グループは入りません。見出しのボックスは、展開の有無にかかわらず選択できるすべての行を選択します。

行を選択してもその子は選択されません。複数の階層を選択できる場合 (`[0, 1]`)、値に異なる階層の行が含まれることがあります。

---

## 詳細

行は列以上の情報を表示できます。`detailView` で表示場所を決めます。

- `row`: 各行の末尾に情報アイコンが付き、クリックするとその行の下に詳細が開きます。
- `split`: 左に行、右に最後にクリックした行の詳細を表示します。`sticky` の enum 向けで、ドロップダウンでは `row` と同じように表示されます。

ほかに何も指定しなければ、詳細は行を横に倒したもの、つまり各列とその値です。オブジェクトのリストを持つ列は小さな表として表示されるので、グループはそのジョブを表示します。`detailColumns` で列を選び、並べます。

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

### テンプレート

`detailTemplate` は詳細を markdown で記述します (html も使えます)。`$(column)` は行の値で埋められます。パスでさらに深くたどれ (`$(owner.name)` や `$(disks[0].dev)`)、行がオブジェクトでないときは `$(.)` が行そのものです。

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

行の値はエンコードされ、結果はサニタイズされます。データが html になることはなく、テンプレートは安全なものだけを残します (スクリプトやイベントハンドラーは残りません)。

ツリーと詳細は組み合わせられます。`childrenColumn` と `detailView` を使うと、どの階層のどの行にも詳細があります。

---

## 例

`enum` フィールドの YAML での例です。

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}YAML でのフィールド定義です。{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
