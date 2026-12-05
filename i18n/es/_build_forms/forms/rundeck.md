---
layout: default
title: Formularios de Rundeck
parent: "Tipos de formulario"
nav_order: 3.2
translated_from: ae6299446d10766a5de191773413648d760bee93
---

# Formularios de Rundeck
{: .no_toc }

Formularios que ejecutan un job de Rundeck
{: .fs-6 .fw-300 }

---

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign type_prop = form_object.items | where: "name", "type" | first %}
{% assign rundeck_choice = type_prop.choices | where: "name", "rundeck" | first %}

{{ rundeck_choice.description | markdownify }}

{% if rundeck_choice.examples.size > 0 %}
{% for e in rundeck_choice.examples %}
**{{ e.name }}**
{% highlight yaml %}
{{ e.code }}
{% endhighlight %}
{% endfor %}
{% endif %}

---

## Propiedades

Propiedades específicas de `type: rundeck`, además de las [propiedades comunes de los formularios](common.html).

{% assign rundeck_props = form_object.items | where_exp: "p", "p.with_types contains 'rundeck'" %}
{% assign rundeck_groups = rundeck_props | map: "group" | uniq | sort_natural %}
{% for group in rundeck_groups %}
{% assign group_props = rundeck_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="rundeck_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obligatorio</span>{% endif %}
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
        <p>{{ var.description | markdownify }}</p>
        {% if var.choices.size > 0 %}
        <div>
          <strong>Opciones:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predeterminado)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Valor predeterminado:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Ejemplos:</strong></p>
        {% for e in var.examples %}
        <div>
          <p><strong>{{ forloop.index }}) {{ e.name }}</strong></p>
{% highlight yaml %}
{{ e.code }}
{% endhighlight %}
        </div>
        {% endfor %}
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% endfor %}
