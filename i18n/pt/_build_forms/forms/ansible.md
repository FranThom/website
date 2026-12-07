---
layout: default
title: Formulários de Ansible
parent: "Tipos de formulário"
nav_order: 2
translated_from: d0007470982977b708bc28f316637d91b1cf09dd
---

# Formulários de Ansible
{: .no_toc }

Formulários que executam um playbook de Ansible local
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

## O repositório a partir do qual corre um playbook

Desde 7.8.0 um formulário pode indicar o repositório a partir do qual corre o seu playbook, com `playbookRepository`. Sem ele, o playbook corre a partir do primeiro repositório usado para playbooks, da sua pasta `playbooks` (senão da sua raiz), como antes. Com ele, o playbook corre a partir da raiz do repositório indicado, pelo que o `ansible.cfg`, as `roles/` e os caminhos de inventário relativos desse repositório se aplicam, e o `playbook` é dado a partir da raiz (`playbooks/site.yml`). A estrutura e um exemplo completo estão em [Um repositório na estrutura própria do Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` indica o repositório a partir do qual o próprio formulário é lido, por isso um formulário guardado com o seu playbook nunca indica o seu repositório. Um formulário que não está em nenhum repositório (a pasta local de formulários) não o pode usar: o seu início é recusado. Ver [O repositório em que está o formulário](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Desde 7.9.0 o playbook recebe o nome do formulário que o iniciou como `__ansibleforms__.form.name`, pelo que um playbook partilhado por vários formulários sabe a partir de qual foi lançado. Consulte [Informação do AnsibleForms](../faq.html#ansibleforms-info) para saber o que mais contém `__ansibleforms__`. É reservado: nenhum campo de um formulário pode ter esse nome.

---

## O seu ambiente de execução

Desde 7.9.0 um formulário ansible pode indicar a imagem em que correm as suas tarefas, com `executionEnvironment` (**Ambiente de execução** no Designer). Aceita um destes nomes, que o dropdown do Designer oferece:

| Nome | A imagem |
|---|---|
| `rte-full`, `rte-core` | A [imagem RTE](../rte/images.html) publicada da versão principal da aplicação, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Um ambiente de execução do Designer | A imagem da sua última compilação bem-sucedida, obtida do seu [registo](../registries.html) com o login desse registo |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Precisa de um runner que execute cada tarefa num contentor próprio, o [Runner](../rte/runner/) escrito em Go. O [runner Node](../rte/run.html) executa cada tarefa na sua própria imagem: uma tarefa que indique uma imagem aí falha, dizendo-o, e sob o campo o Designer avisa `Runner <name> runs every job in its own image: name a runner written in Go.` Um nome que não é uma imagem em que uma tarefa possa correr, como um ambiente de execução nunca compilado, também faz a tarefa falhar.

Sem ele, a tarefa corre na **Imagem predefinida** do runner, definida no separador Definições da [sua página](../runners/runner-page.html#the-settings-tab), senão no `RTE_IMAGE` do próprio Runner. A página da tarefa mostra a imagem em que correu, como **Imagem**. Um campo chamado `__executionEnvironment__` define-a no lançamento, e um passo ansible de um [formulário multistep](multistep.html) pode indicar o seu.

---

## Propriedades

Propriedades específicas de `type: ansible`, além das [propriedades comuns dos formulários](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentários</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obrigatório</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">adicionado na versão {{ var.version }}</span>{% endif %}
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
          <strong>Opções:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinido)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Predefinição:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Exemplos:</strong></p>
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
