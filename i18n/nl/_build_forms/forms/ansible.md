---
layout: default
title: Ansible-formulieren
parent: "Formuliertypen"
nav_order: 2
translated_from: d0007470982977b708bc28f316637d91b1cf09dd
---

# Ansible-formulieren
{: .no_toc }

Formulieren die een lokaal Ansible-playbook uitvoeren
{: .fs-6 .fw-300 }

---

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign type_prop = form_object.items | where: "name", "type" | first %}
{% assign ansible_choice = type_prop.choices | where: "name", "ansible" | first %}

{{ ansible_choice.description | markdownify }}

{% if ansible_choice.examples.size > 0 %}
{% for e in ansible_choice.examples %}
**{{ e.name }}**
{% highlight yaml %}
{{ e.code }}
{% endhighlight %}
{% endfor %}
{% endif %}

---

## De repository waaruit een playbook draait

Sinds 7.8.0 kan een formulier met `playbookRepository` de repository noemen waaruit zijn playbook draait. Zonder deze sleutel draait het playbook zoals voorheen uit de eerste repository die voor playbooks wordt gebruikt, uit de map `playbooks` daarvan (anders uit de root). Met deze sleutel draait het playbook uit de root van de genoemde repository, zodat de `ansible.cfg`, `roles/` en relatieve inventarispaden van die repository gelden, en `playbook` geef je vanaf de root op (`playbooks/site.yml`). De indeling en een volledig voorbeeld staan in [Een repository in de eigen indeling van Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` noemt de repository waaruit het formulier zelf wordt gelezen, zodat een formulier dat bij zijn playbook staat zijn repository nooit noemt. Een formulier in geen enkele repository (de lokale formulierenmap) kan het niet gebruiken: zijn start wordt geweigerd. Zie [De repository waarin het formulier staat](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Sinds 7.9.0 ontvangt het playbook de naam van het formulier dat het startte als `__ansibleforms__.form.name`, zodat een playbook dat door meerdere formulieren wordt gedeeld kan zien vanuit welk formulier het is gestart. Zie [AnsibleForms-informatie](../faq.html#ansibleforms-info) voor wat `__ansibleforms__` nog meer bevat. De naam is gereserveerd: geen veld van een formulier mag zo heten.

---

## Zijn uitvoeringsomgeving

Sinds 7.9.0 mag een ansible-formulier met `executionEnvironment` (**Uitvoeringsomgeving** in de Designer) het image noemen waarin zijn jobs draaien. Het neemt een van deze namen, die het dropdownmenu van de Designer aanbiedt:

| Naam | Het image |
|---|---|
| `rte-full`, `rte-core` | Het gepubliceerde [EE-image](../rte/images.html) van de hoofdrelease van de app, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Een uitvoeringsomgeving van de Designer | Het image van haar laatste geslaagde build, gepulld uit haar [registry](../registries.html) met de login van die registry |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Het vraagt een runner die elke job in een eigen container draait, de [Runner](../rte/runner/) in Go. De [Node-runner](../rte/run.html) draait elke job in zijn eigen image: een job die daar een image noemt mislukt en zegt dat, en onder het veld waarschuwt de Designer `Runner <name> runs every job in its own image: name a runner written in Go.` Een naam die geen image is waarin een job mag draaien, zoals een uitvoeringsomgeving die nooit is gebouwd, laat de job ook mislukken.

Zonder deze sleutel draait de job in het **Standaardimage** van de runner, ingesteld op het tabblad Instellingen van [zijn pagina](../runners/runner-page.html#the-settings-tab), anders in de eigen `RTE_IMAGE` van de Runner. De pagina van de job toont het image waarin hij draaide, als **Image**. Een veld met de naam `__executionEnvironment__` stelt het in bij het starten, en een ansible-stap van een [multistep-formulier](multistep.html) mag zijn eigen noemen.

---

## Eigenschappen

Eigenschappen specifiek voor `type: ansible`, naast de [gemeenschappelijke eigenschappen van formulieren](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Attribuut</th>
      <th>Opmerkingen</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / verplicht</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">toegevoegd in versie {{ var.version }}</span>{% endif %}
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
          <strong>Keuzes:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (standaard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Standaard:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Voorbeelden:</strong></p>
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
