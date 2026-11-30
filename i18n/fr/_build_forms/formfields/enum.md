---
layout: default
title: Enum
parent: Champs de formulaire
nav_order: 10
translated_from: 84d09243e587caa9e71730d228d20c92de9c93aa
---

# Champ Enum
{: .no_toc }

Une liste déroulante avec recherche, pour un choix simple ou multiple
{: .fs-6 .fw-300 }

---

## Propriétés

Les propriétés disponibles pour un champ `enum`, regroupées par usage :

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign formfield_object = form_object.help | where: "name", "Formfield" | first %}

{%- if formfield_object and formfield_object.items %}

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Commentaires</th>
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
        {% if var.required==true %}<span class="af-required"> / obligatoire</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">ajouté dans la version {{ var.version }}</span>{% endif %}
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
          <strong>Valeur :</strong><br>
          <span>{{ page.title | downcase }}</span>
        </div>
        {% elsif var.choices.size > 0 %}
        <div>
          <strong>Choix :</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (par défaut)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Par défaut :</strong><br>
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

Des lignes peuvent contenir leurs propres lignes : un groupe et ses jobs, un datacenter avec ses clusters et leurs hôtes. Indiquez la clé qui les contient dans `childrenColumn` et l'enum affiche un arbre dépliable, aussi profond que les données. Avec une colonne il ressemble à un arbre, avec plusieurs à un tableau dont les lignes se déplient.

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

- Un triangle déplie ou replie une ligne ; les lignes sont repliées au départ.
- Les colonnes sont celles des lignes de tous les niveaux : un job peut afficher une colonne que son groupe n'a pas. `columns` les choisit et les ordonne toujours.
- Saisir dans la zone de recherche affiche les lignes correspondantes, avec les lignes au-dessus d'elles dépliées.
- Un en-tête de colonne trie chaque niveau séparément ; les enfants restent sous leur parent.
- Une ligne sélectionnée est envoyée telle quelle, ses enfants compris. Utilisez `valueColumn` ou `model` pour n'en envoyer qu'une partie.

Les lignes viennent en général d'une expression ou d'une requête, `jq` peut les mettre en forme, tant que chaque ligne garde ses enfants sous la même clé.

### Quels niveaux peuvent être sélectionnés

`selectableLevels` liste les niveaux qu'un utilisateur peut sélectionner : `0` est le niveau supérieur, `1` ses enfants, `2` les leurs. Par défaut `[0]`. Une ligne d'un autre niveau est atténuée, et un clic dessus ne fait que la déplier ou la replier.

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

Avec `multiple`, une ligne qui ne peut pas être sélectionnée reçoit sa propre case lorsqu'il y a en dessous des lignes qui le peuvent : elle les sélectionne toutes, ou aucune lorsqu'elles le sont toutes, et indique si toutes, certaines ou aucune sont sélectionnées. Ci-dessus, un clic sur la case de `nightly` sélectionne tous ses jobs ; la valeur contient les jobs, jamais le groupe. La case de l'en-tête sélectionne toutes les lignes sélectionnables, dépliées ou non.

Sélectionner une ligne ne sélectionne jamais ses enfants. Lorsque plusieurs niveaux peuvent être sélectionnés (`[0, 1]`), la valeur peut contenir des lignes de niveaux différents.

---

## Détails

Une ligne peut montrer plus que ses colonnes. `detailView` indique où :

- `row` : chaque ligne reçoit une icône info à sa fin, et un clic dessus ouvre les détails de la ligne sous celle-ci.
- `split` : les lignes à gauche, les détails de la dernière ligne cliquée à droite. Pour un enum `sticky` ; une liste déroulante les affiche comme avec `row`.

Sans rien d'autre, les détails sont la ligne couchée : chaque colonne avec sa valeur. Une colonne contenant une liste d'objets s'affiche en petit tableau, ainsi un groupe montre ses jobs. `detailColumns` choisit et ordonne les colonnes.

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

### Un modèle

`detailTemplate` écrit les détails en markdown, html autorisé. `$(column)` est rempli depuis la ligne ; un chemin va plus loin, `$(owner.name)` ou `$(disks[0].dev)`, et `$(.)` est la ligne elle-même lorsqu'elle n'est pas un objet.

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

Les valeurs de la ligne sont encodées et le résultat est assaini : les données ne deviennent jamais du html, et le modèle ne garde que ce qui est sûr, sans scripts ni gestionnaires d'événements.

Arbres et détails vont ensemble : avec `childrenColumn` et `detailView`, chaque ligne, à chaque niveau, a ses détails.

---

## Exemples

Exemples de champs `enum`, en YAML :

{%- assign type_choice = formfield_object.items | where: "name", "type" | first %}
{%- if type_choice.choices %}
  {%- assign enum_type = type_choice.choices | where: "name", "enum" | first %}
  {%- if enum_type.examples %}
    {%- for example in enum_type.examples %}

### {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La définition du champ, en YAML :{% endif %}

```yaml
{{ example.code }}
```
    {%- endfor %}
  {%- endif %}
{%- endif %}

{%- endif %}
