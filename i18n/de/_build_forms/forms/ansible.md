---
layout: default
title: Ansible-Formulare
parent: "Formulartypen"
nav_order: 2
translated_from: d0007470982977b708bc28f316637d91b1cf09dd
---

# Ansible-Formulare
{: .no_toc }

Formulare, die ein lokales Ansible-Playbook ausführen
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

## Das Repository, aus dem ein Playbook läuft

Seit 7.8.0 kann ein Formular mit `playbookRepository` das Repository nennen, aus dem sein Playbook läuft. Ohne diesen Schlüssel läuft das Playbook wie bisher aus dem ersten für Playbooks verwendeten Repository, aus dessen Ordner `playbooks` (sonst aus dessen Stammverzeichnis). Mit ihm läuft das Playbook aus dem Stammverzeichnis des genannten Repositorys, sodass dessen `ansible.cfg`, `roles/` und relative Inventarpfade gelten, und `playbook` wird ab dem Stammverzeichnis angegeben (`playbooks/site.yml`). Der Aufbau und ein vollständiges Beispiel stehen unter [Ein Repository im Aufbau von Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` nennt das Repository, aus dem das Formular selbst gelesen wird, sodass ein Formular, das bei seinem Playbook liegt, sein Repository nie nennt. Ein Formular in keinem Repository (dem lokalen Formularordner) kann es nicht verwenden: sein Start wird abgelehnt. Siehe [Das Repository, in dem das Formular liegt](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Seit 7.9.0 erhält das Playbook den Namen des Formulars, das es gestartet hat, als `__ansibleforms__.form.name`, sodass ein Playbook, das mehrere Formulare gemeinsam nutzen, erkennen kann, von welchem es gestartet wurde. Was `__ansibleforms__` sonst noch enthält, steht unter [AnsibleForms-Info](../faq.html#ansibleforms-info). Der Name ist reserviert: Kein Feld eines Formulars darf ihn tragen.

---

## Seine Ausführungsumgebung

Seit 7.9.0 kann ein Ansible-Formular mit `executionEnvironment` das Image nennen, in dem seine Jobs laufen (**Ausführungsumgebung** im Designer). Es nimmt einen dieser Namen, die das Dropdown des Designers anbietet:

| Name | Das Image |
|---|---|
| `rte-full`, `rte-core` | Das veröffentlichte [EE-Image](../rte/images.html) des Hauptreleases der App, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Eine Ausführungsumgebung des Designers | Das Image ihres letzten erfolgreichen Builds, aus ihrer [Registry](../registries.html) mit deren Anmeldedaten geladen |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Es braucht einen Runner, der jeden Job in einem eigenen Container ausführt, den in Go geschriebenen [Runner](../rte/runner/). Der [Node-Runner](../rte/run.html) führt jeden Job in seinem eigenen Image aus: Ein Job, der dort ein Image nennt, schlägt fehl und sagt das, und unter dem Feld warnt der Designer `Runner <name> runs every job in its own image: name a runner written in Go.` Ein Name, der kein Image ist, in dem ein Job laufen darf, etwa eine nie gebaute Ausführungsumgebung, lässt den Job ebenfalls fehlschlagen.

Ohne ihn läuft der Job im **Standard-Image** des Runners, eingestellt im Tab Einstellungen [seiner Seite](../runners/runner-page.html#the-settings-tab), sonst in der eigenen `RTE_IMAGE` des Runners. Die Seite des Jobs zeigt das Image, in dem er lief, als **Image**. Ein Feld namens `__executionEnvironment__` setzt es beim Start, und ein Ansible-Schritt eines [mehrstufigen Formulars](multistep.html) kann ein eigenes nennen.

---

## Eigenschaften

Eigenschaften, die speziell für `type: ansible` gelten, zusätzlich zu den [gemeinsamen Formulareigenschaften](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Kommentare</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / erforderlich</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">hinzugefügt in Version {{ var.version }}</span>{% endif %}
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
          <strong>Auswahlmöglichkeiten:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (Standard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Standard:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Beispiele:</strong></p>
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
