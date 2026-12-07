---
layout: default
title: Ansible forms
parent: "Form types"
nav_order: 2
---

# Ansible Forms
{: .no_toc }

Forms that run a local Ansible playbook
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

## The repository a playbook runs from

Since 7.8.0 a form may name the repository its playbook runs from, with `playbookRepository`. Without it, the playbook runs from the first repository used for playbooks, from its `playbooks` folder (else its root), as before. With it, the playbook runs from the root of the repository named, so that repository's `ansible.cfg`, `roles/` and relative inventory paths apply, and `playbook` is given from the root (`playbooks/site.yml`). The layout and a full example are in [A repository in Ansible's own layout](../repositories/ansible-layout.html).

`playbookRepository: __self__` names the repository the form itself is read from, so a form kept with its playbook never names its repository. A form in no repository (the local forms folder) cannot use it: its launch is refused. See [The repository the form is in](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Since 7.9.0 the playbook receives the name of the form that started it as `__ansibleforms__.form.name`, so a playbook shared by several forms can tell which one it was launched from. See [AnsibleForms info](../faq.html#ansibleforms-info) for what else `__ansibleforms__` holds. It is reserved: no field of a form may take that name.

---

## Its execution environment

Since 7.9.0 an ansible form may name the image its jobs run in, with `executionEnvironment` (**Execution environment** in the Designer). It takes one of these names, which the Designer's dropdown offers:

| Name | The image |
|---|---|
| `rte-full`, `rte-core` | The published [EE image](../rte/images.html) of the app's major release, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| An execution environment of the Designer | The image of its latest successful build, pulled from its [registry](../registries.html) with that registry's login |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

It needs a runner that runs each job in a container of its own, the [Runner](../rte/runner/) written in Go. The [Node runner](../rte/run.html) runs every job in its own image: a job that names an image there fails, saying so, and under the field the Designer warns `Runner <name> runs every job in its own image: name a runner written in Go.` A name that is no image a job may run in, such as an execution environment never built, fails the job too.

Without it, the job runs in the runner's **Default image**, set on the Settings tab of [its page](../runners/runner-page.html#the-settings-tab), else in the Runner's own `RTE_IMAGE`. The job's page shows the image it ran in, as **Image**. A field named `__executionEnvironment__` sets it at launch, and an ansible step of a [multistep form](multistep.html) may name its own.

---

## Properties

Properties specific to `type: ansible`, in addition to the [common form properties](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / required</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{ var.version }}</span>{% endif %}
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
          <strong>Choices:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (default)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Default:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Examples:</strong></p>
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
