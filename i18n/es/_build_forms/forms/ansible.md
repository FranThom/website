---
layout: default
title: Formularios de Ansible
parent: "Tipos de formulario"
nav_order: 2
translated_from: d0007470982977b708bc28f316637d91b1cf09dd
---

# Formularios de Ansible
{: .no_toc }

Formularios que ejecutan un playbook de Ansible local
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

## El repositorio desde el que se ejecuta un playbook

Desde 7.8.0 un formulario puede nombrar el repositorio desde el que se ejecuta su playbook, con `playbookRepository`. Sin él, el playbook se ejecuta desde el primer repositorio usado para playbooks, desde su carpeta `playbooks` (si no, su raíz), como antes. Con él, el playbook se ejecuta desde la raíz del repositorio nombrado, así que se aplican el `ansible.cfg`, los `roles/` y las rutas de inventario relativas de ese repositorio, y `playbook` se da desde la raíz (`playbooks/site.yml`). La estructura y un ejemplo completo están en [Un repositorio con la estructura propia de Ansible](../repositories/ansible-layout.html).

`playbookRepository: __self__` nombra el repositorio del que se lee el propio formulario, así que un formulario guardado con su playbook nunca nombra su repositorio. Un formulario que no está en ningún repositorio (la carpeta local de formularios) no puede usarlo: su lanzamiento se rechaza. Consulta [El repositorio en el que está el formulario](../repositories/ansible-layout.html#the-repository-the-form-is-in).

Desde la 7.9.0 el playbook recibe el nombre del formulario que lo inició como `__ansibleforms__.form.name`, así que un playbook compartido por varios formularios puede saber desde cuál se lanzó. Consulta [Información de AnsibleForms](../faq.html#ansibleforms-info) para ver qué más contiene `__ansibleforms__`. Está reservada: ningún campo de un formulario puede tomar ese nombre.

---

## Su entorno de ejecución

Desde la 7.9.0 un formulario ansible puede nombrar la imagen en la que se ejecutan sus trabajos, con `executionEnvironment` (**Entorno de ejecución** en el diseñador). Toma uno de estos nombres, que ofrece la lista desplegable del diseñador:

| Nombre | La imagen |
|---|---|
| `rte-full`, `rte-core` | La [imagen RTE](../rte/images.html) publicada de la versión mayor de la app, `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| Un entorno de ejecución del diseñador | La imagen de su última compilación correcta, descargada de su [registro](../registries.html) con el acceso de ese registro |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

Necesita un runner que ejecute cada trabajo en un contenedor propio, el [Runner](../rte/runner/) escrito en Go. El [runner de Node](../rte/run.html) ejecuta cada trabajo en su propia imagen: un trabajo que nombra una imagen allí falla, y lo dice, y bajo el campo el diseñador avisa `Runner <name> runs every job in its own image: name a runner written in Go.` Un nombre que no es una imagen en la que pueda ejecutarse un trabajo, como un entorno de ejecución nunca compilado, también hace fallar el trabajo.

Sin él, el trabajo se ejecuta en la **Imagen predeterminada** del runner, fijada en la pestaña Configuración de [su página](../runners/runner-page.html#the-settings-tab), o si no en el `RTE_IMAGE` del propio Runner. La página del trabajo muestra la imagen en la que se ejecutó, como **Imagen**. Un campo llamado `__executionEnvironment__` la fija al lanzar, y un paso ansible de un [formulario de varios pasos](multistep.html) puede nombrar la suya.

---

## Propiedades

Propiedades específicas de `type: ansible`, además de las [propiedades comunes de los formularios](common.html).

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
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / obligatorio</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">añadido en la versión {{ var.version }}</span>{% endif %}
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
          <strong>Opciones:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (por defecto)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>Por defecto:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>Ejemplos:</strong></p>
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
