---
layout: default
title: Formularze Ansible
parent: "Typy formularzy"
nav_order: 2
translated_from: 337d5d13f232b208e5bd16b16e517e557bf77833
---

# Formularze Ansible
{: .no_toc }

Formularze, które uruchamiają lokalny playbook Ansible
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

## Repozytorium, z którego działa playbook

Od 7.8.0 formularz może wskazać repozytorium, z którego uruchamia się jego playbook, przez `playbookRepository`. Bez niego playbook działa z pierwszego repozytorium używanego do playbooków, z jego folderu `playbooks` (a w przeciwnym razie z katalogu głównego), jak wcześniej. Z nim playbook działa z katalogu głównego wskazanego repozytorium, więc obowiązują `ansible.cfg`, `roles/` i względne ścieżki inwentarzy tego repozytorium, a `playbook` podaje się od katalogu głównego (`playbooks/site.yml`). Układ i pełny przykład opisuje [Repozytorium we własnym układzie Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` wskazuje repozytorium, z którego czytany jest sam formularz, więc formularz trzymany razem ze swoim playbookiem nigdy nie podaje nazwy repozytorium. Formularz spoza repozytoriów (z lokalnego folderu formularzy) nie może go użyć: jego uruchomienie jest odrzucane. Zobacz [Repozytorium, w którym jest formularz](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Od wersji 7.9.0 playbook otrzymuje nazwę formularza, który go uruchomił, jako `__ansibleforms__.form.name`, więc playbook współdzielony przez kilka formularzy może rozpoznać, z którego został uruchomiony. Zobacz [Informacje o AnsibleForms](../faq.html#ansibleforms-info), aby dowiedzieć się, co jeszcze zawiera `__ansibleforms__`. Nazwa jest zarezerwowana: żadne pole formularza nie może jej przyjąć.

---

## Środowisko uruchomieniowe

Od wersji 7.9.0 formularz ansible może wskazać obraz, w którym działają jego zadania, przez `executionEnvironment` (**Środowisko uruchomieniowe** w Projektancie). Przyjmuje jedną z tych nazw, które oferuje lista rozwijana Projektanta:

| Nazwa | Obraz |
|---|---|
| `rte-full`, `rte-core` | Opublikowany [obraz RTE](../rte/images.html) głównego wydania aplikacji, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Środowisko uruchomieniowe Projektanta | Obraz jego ostatniego udanego builda, pobrany z jego [rejestru](../registries.html) z logowaniem tego rejestru |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Wymaga runnera, który uruchamia każde zadanie w osobnym kontenerze, czyli [Runnera](../rte/runner/) napisanego w Go. [Runner Node](../rte/run.html) uruchamia każde zadanie we własnym obrazie: zadanie, które tam wskazuje obraz, kończy się błędem z tą informacją, a pod polem Projektant ostrzega `Runner <name> runs every job in its own image: name a runner written in Go.` Nazwa, która nie jest obrazem, w którym zadanie może działać, np. środowisko uruchomieniowe, którego nigdy nie zbudowano, też kończy zadanie błędem.

Bez niego zadanie działa w **Obrazie domyślnym** runnera, ustawionym na karcie Ustawienia [jego strony](../runners/runner-page.html#the-settings-tab), a w przeciwnym razie we własnym `RTE_IMAGE` Runnera. Strona zadania pokazuje obraz, w którym działało, jako **Obraz**. Pole o nazwie `__executionEnvironment__` ustawia go przy uruchomieniu, a krok ansible [formularza wieloetapowego](multistep.html) może wskazać własny.

---

## Właściwości

Właściwości specyficzne dla `type: ansible`, oprócz [wspólnych właściwości formularzy](common.html).

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>Atrybut</th>
      <th>Komentarze</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / wymagane</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">dodano w wersji {{ var.version }}</span>{% endif %}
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
          <strong>Opcje:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (domyślnie)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Domyślnie:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Przykłady:</strong></p>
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
