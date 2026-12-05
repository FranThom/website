---
layout: default
title: Moduli Ansible
parent: "Tipi di modulo"
nav_order: 2
translated_from: 337d5d13f232b208e5bd16b16e517e557bf77833
---

# Moduli Ansible
{: .no_toc }

Moduli che eseguono un playbook Ansible locale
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

## Il repository da cui gira un playbook

Dalla 7.8.0 un modulo può indicare il repository da cui gira il suo playbook, con `playbookRepository`. Senza, il playbook gira dal primo repository usato per i playbook, dalla sua cartella `playbooks` (altrimenti dalla radice), come prima. Con esso, il playbook gira dalla radice del repository indicato, quindi l'`ansible.cfg`, i `roles/` e i percorsi di inventario relativi di quel repository si applicano, e `playbook` si indica dalla radice (`playbooks/site.yml`). La struttura e un esempio completo sono in [Un repository nella struttura propria di Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` indica il repository da cui viene letto il modulo stesso, così un modulo tenuto insieme al suo playbook non indica mai il suo repository. Un modulo che non si trova in nessun repository (la cartella locale dei moduli) non può usarlo: il suo avvio viene rifiutato. Vedi [Il repository in cui si trova il modulo](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Dalla 7.9.0 il playbook riceve il nome del modulo che lo ha avviato come `__ansibleforms__.form.name`, così un playbook condiviso da più moduli può sapere da quale è stato lanciato. Vedi [Informazioni su AnsibleForms](../faq.html#ansibleforms-info) per cos'altro contiene `__ansibleforms__`. È riservato: nessun campo di un modulo può avere questo nome.

---

## Il suo ambiente di esecuzione

Dalla 7.9.0 un modulo ansible può indicare l'immagine in cui girano i suoi job, con `executionEnvironment` (**Ambiente di esecuzione** nel Designer). Accetta uno di questi nomi, che il menu a discesa del Designer offre:

| Nome | L'immagine |
|---|---|
| `rte-full`, `rte-core` | L'[immagine RTE](../rte/images.html) pubblicata della versione maggiore dell'app, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Un ambiente di esecuzione del Designer | L'immagine della sua ultima build riuscita, scaricata dal suo [registro](../registries.html) con l'accesso di quel registro |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Richiede un runner che esegue ogni job in un container a sé, il [Runner](../rte/runner/) scritto in Go. Il [runner Node](../rte/run.html) esegue ogni job nella propria immagine: un job che indica un'immagine lì fallisce, dicendolo, e sotto il campo il Designer avverte `Runner <name> runs every job in its own image: name a runner written in Go.` Anche un nome che non è un'immagine in cui un job può girare, come un ambiente di esecuzione mai costruito, fa fallire il job.

Senza, il job gira nell'**Immagine predefinita** del runner, impostata nella scheda Impostazioni della [sua pagina](../runners/runner-page.html#the-settings-tab), altrimenti nell'`RTE_IMAGE` del Runner stesso. La pagina del job mostra l'immagine in cui è girato, come **Immagine**. Un campo chiamato `__executionEnvironment__` la imposta all'avvio, e un passo ansible di un [modulo a più passi](multistep.html) può indicare la propria.

---

## Proprietà

Proprietà specifiche di `type: ansible`, in aggiunta alle [proprietà comuni dei moduli](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Attributo</th>
      <th>Commenti</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obbligatorio</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">aggiunto nella versione {{ var.version }}</span>{% endif %}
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
          <strong>Scelte:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinito)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Predefinito:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Esempi:</strong></p>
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
