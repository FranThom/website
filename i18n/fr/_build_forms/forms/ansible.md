---
layout: default
title: Formulaires Ansible
parent: "Types de formulaire"
nav_order: 2
translated_from: 337d5d13f232b208e5bd16b16e517e557bf77833
---

# Formulaires Ansible
{: .no_toc }

Des formulaires qui exécutent un playbook Ansible local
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

## Le dépôt depuis lequel s'exécute un playbook

Depuis 7.8.0, un formulaire peut nommer le dépôt depuis lequel son playbook s'exécute, avec `playbookRepository`. Sans lui, le playbook s'exécute depuis le premier dépôt utilisé pour les playbooks, depuis son dossier `playbooks` (sinon sa racine), comme avant. Avec lui, le playbook s'exécute depuis la racine du dépôt nommé : le `ansible.cfg`, les `roles/` et les chemins d'inventaire relatifs de ce dépôt s'appliquent, et `playbook` se donne depuis la racine (`playbooks/site.yml`). La structure et un exemple complet sont dans [Un dépôt dans la structure propre à Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` nomme le dépôt depuis lequel le formulaire lui-même est lu, de sorte qu'un formulaire gardé avec son playbook ne nomme jamais son dépôt. Un formulaire qui n'est dans aucun dépôt (le dossier local des formulaires) ne peut pas l'utiliser : son lancement est refusé. Voir [Le dépôt où se trouve le formulaire](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Depuis la 7.9.0, le playbook reçoit le nom du formulaire qui l'a lancé dans `__ansibleforms__.form.name`, de sorte qu'un playbook partagé par plusieurs formulaires sait depuis lequel il a été lancé. Voir [AnsibleForms info](../faq.html#ansibleforms-info) pour ce que `__ansibleforms__` contient d'autre. Il est réservé : aucun champ d'un formulaire ne peut prendre ce nom.

---

## Son environnement d'exécution

Depuis la 7.9.0, un formulaire ansible peut nommer l'image dans laquelle ses tâches s'exécutent, avec `executionEnvironment` (**Environnement d'exécution** dans le Designer). Il prend l'un de ces noms, que propose la liste déroulante du Designer :

| Nom | L'image |
|---|---|
| `rte-full`, `rte-core` | L'[image RTE](../rte/images.html) publiée de la version majeure de l'application, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Un environnement d'exécution du Designer | L'image de sa dernière construction réussie, tirée de son [registre](../registries.html) avec la connexion de ce registre |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Il faut un runner qui exécute chaque tâche dans un conteneur à part, le [Runner](../rte/runner/) écrit en Go. Le [runner Node](../rte/run.html) exécute chaque tâche dans sa propre image : une tâche qui y nomme une image échoue, en le disant, et sous le champ le Designer avertit `Runner <name> runs every job in its own image: name a runner written in Go.` Un nom qui n'est pas une image où une tâche peut s'exécuter, comme un environnement d'exécution jamais construit, fait aussi échouer la tâche.

Sans lui, la tâche s'exécute dans l'**Image par défaut** du runner, définie dans l'onglet Paramètres de [sa page](../runners/runner-page.html#the-settings-tab), sinon dans le `RTE_IMAGE` du Runner lui-même. La page de la tâche affiche l'image dans laquelle elle s'est exécutée, comme **Image**. Un champ nommé `__executionEnvironment__` la définit au lancement, et une étape ansible d'un [formulaire multi-étapes](multistep.html) peut nommer la sienne.

---

## Propriétés

Propriétés propres à `type: ansible`, en plus des [propriétés communes des formulaires](common.html).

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
      <th>Commentaires</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obligatoire</span>{% endif %}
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
        <p>{{ var.description | markdownify }}</p>
        {% if var.choices.size > 0 %}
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
          <strong>Par défaut :</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Exemples :</strong></p>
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
