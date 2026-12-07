---
layout: default
title: Formularis d'Ansible
parent: "Tipus de formulari"
nav_order: 2
translated_from: d0007470982977b708bc28f316637d91b1cf09dd
---

# Formularis d'Ansible
{: .no_toc }

Formularis que executen un playbook d'Ansible local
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

## El repositori des del qual s'executa un playbook

Des de la 7.8.0 un formulari pot indicar el repositori des del qual s'executa el seu playbook, amb `playbookRepository`. Sense aquesta clau, el playbook s'executa des del primer repositori utilitzat per als playbooks, des de la seva carpeta `playbooks` (si no, l'arrel), com abans. Amb ella, el playbook s'executa des de l'arrel del repositori indicat, de manera que s'apliquen l'`ansible.cfg`, els `roles/` i les rutes d'inventari relatives d'aquest repositori, i `playbook` s'indica des de l'arrel (`playbooks/site.yml`). L'estructura i un exemple complet són a [Un repositori amb l'estructura pròpia d'Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` indica el repositori des del qual es llegeix el mateix formulari, de manera que un formulari desat amb el seu playbook no indica mai el seu repositori. Un formulari que no és a cap repositori (la carpeta local de formularis) no el pot fer servir: el seu llançament es rebutja. Vegeu [El repositori on és el formulari](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Des de la 7.9.0 el playbook rep el nom del formulari que l'ha iniciat com a `__ansibleforms__.form.name`, de manera que un playbook compartit per diversos formularis pot saber des de quin s'ha llançat. Consulta [Informació d'AnsibleForms](../faq.html#ansibleforms-info) per veure què més conté `__ansibleforms__`. És reservat: cap camp d'un formulari pot tenir aquest nom.

---

## El seu entorn d'execució

Des de la 7.9.0 un formulari ansible pot indicar la imatge en què s'executen les seves tasques, amb `executionEnvironment` (**Entorn d'execució** al Designer). Accepta un d'aquests noms, que el desplegable del Designer ofereix:

| Nom | La imatge |
|---|---|
| `rte-full`, `rte-core` | La [imatge RTE](../rte/images.html) publicada de la versió major de l'app, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Un entorn d'execució del Designer | La imatge de la seva darrera compilació correcta, baixada del seu [registre](../registries.html) amb l'accés d'aquest registre |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Necessita un runner que executi cada tasca en un contenidor propi, el [Runner](../rte/runner/) escrit en Go. El [runner de Node](../rte/run.html) executa cada tasca en la seva pròpia imatge: una tasca que hi indica una imatge falla, i ho diu, i sota el camp el Designer avisa `Runner <name> runs every job in its own image: name a runner written in Go.` Un nom que no és cap imatge en què una tasca pugui executar-se, com ara un entorn d'execució que mai no s'ha compilat, també fa fallar la tasca.

Sense aquesta clau, la tasca s'executa a la **Imatge per defecte** del runner, definida a la pestanya Configuració de [la seva pàgina](../runners/runner-page.html#the-settings-tab), si no, a l'`RTE_IMAGE` del mateix Runner. La pàgina de la tasca mostra la imatge en què s'ha executat, com a **Imatge**. Un camp anomenat `__executionEnvironment__` la defineix en llançar, i un pas ansible d'un [formulari multipas](multistep.html) pot indicar-ne una de pròpia.

---

## Propietats

Propietats específiques de `type: ansible`, a més de les [propietats comunes dels formularis](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Atribut</th>
      <th>Comentaris</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obligatori</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">afegit a la versió {{ var.version }}</span>{% endif %}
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
          <strong>Opcions:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (per defecte)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Per defecte:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Exemples:</strong></p>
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
