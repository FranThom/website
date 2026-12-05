---
layout: default
title: Subform
parent: "Form types"
nav_order: 4
---

# Subform
{: .no_toc }

A reusable form fragment for list fields, yaml fields and wizard pages
{: .fs-6 .fw-300 }

---

A subform is a reusable form fragment. It does not appear in the tile view and cannot be submitted directly. Instead, it is referenced by:

- A [`list`](../formfields/list.html) field: opens the subform as a drilldown editor for each row
- A [`yaml`](../formfields/yaml.html) field with the `subform` property: opens the subform as a drilldown editor for a single object
- A [`wizard`](wizard.html) step: renders the subform as one page of the wizard

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign type_prop = form_object.items | where: "name", "type" | first %}
{% assign subform_choice = type_prop.choices | where: "name", "subform" | first %}

{{ subform_choice.description | markdownify }}

{% if subform_choice.examples.size > 0 %}
{% for e in subform_choice.examples %}
**{{ e.name }}**
{% highlight yaml %}
{{ e.code }}
{% endhighlight %}
{% endfor %}
{% endif %}

---

## Properties

Subforms have **no type-specific properties**. They use only the [common form properties](common.html): `name`, `description`, `help`, `type`, and `fields`.

When a subform serves as a wizard page, its `description` and `help` provide the defaults for the step's `title` and `help`. It can also set `showHelp` to expand that help when the page loads.

Execution properties (`playbook`, `template`, `roles`, `inventory`, etc.) do not apply to subforms, because a subform is never submitted directly.

