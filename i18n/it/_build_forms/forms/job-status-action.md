---
layout: default
title: Azioni sullo stato del job
parent: "Tipi di modulo"
nav_order: 10
translated_from: 2a331b8d77b209d1cf4a425d78febedd99584cc5
---

# Azioni sullo stato del job
{: .no_toc }

Agire sul modulo quando il suo job viene inviato, riesce, fallisce o termina
{: .fs-6 .fw-300 }

---

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign jobstatus_object = form_object.help | where: "name", "Job Status Action" | first %}

{{ jobstatus_object.description | markdownify }}

Sono disponibili i seguenti hook:

- `onSubmit`: scatta quando il modulo viene inviato
- `onSuccess`: scatta quando il job termina con successo
- `onFailure`: scatta quando il job fallisce
- `onFinish`: scatta quando il job termina, qualunque sia il suo stato
- `onAbort`: scatta quando il job viene interrotto

---

## Attributi

Gli attributi di un'azione sullo stato del job:

<table>
  <thead>
    <tr>
      <th>Attributo</th>
      <th>Commenti</th>
    </tr>
  </thead>
  <tbody>
    {% for var in jobstatus_object.items %}
    <tr>
      <td>
        <span id="jobstatus_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obbligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / univoco</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">aggiunto nella versione {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Esempi

Esempi di azioni sullo stato del job, in YAML:

{% for example in jobstatus_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definizione, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
