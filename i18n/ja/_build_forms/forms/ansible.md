---
layout: default
title: Ansible フォーム
parent: "フォームの種類"
nav_order: 2
translated_from: 337d5d13f232b208e5bd16b16e517e557bf77833
---

# Ansible フォーム
{: .no_toc }

ローカルの Ansible playbook を実行するフォーム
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

## playbook を実行するリポジトリ

7.8.0 以降、フォームは `playbookRepository` で playbook を実行するリポジトリを指定できます。指定しない場合、playbook はこれまでどおり、playbook に使用する最初のリポジトリの `playbooks` フォルダー (なければルート) から実行されます。指定した場合、playbook は指定したリポジトリのルートから実行されるため、そのリポジトリの `ansible.cfg`、 `roles/`、相対パスのインベントリが適用され、 `playbook` はルートから指定します (`playbooks/site.yml`)。レイアウトと完全な例は [Ansible 標準のレイアウトのリポジトリ](../repositories/ansible-layout.html) にあります。

`playbookRepository: __self__` はフォーム自身の読み込み元のリポジトリを指すため、playbook と一緒に置かれたフォームはリポジトリを名前で指定する必要がありません。どのリポジトリにもないフォーム (ローカルのフォームフォルダー) では使えず、起動は拒否されます。[フォームがあるリポジトリ](../repositories/ansible-layout.html#the-repository-the-form-is-in) を参照してください。

7.9.0 からは、playbook は起動したフォームの名前を `__ansibleforms__.form.name` として受け取るため、複数のフォームで共有している playbook でも、どのフォームから起動されたかを判別できます。 `__ansibleforms__` にほかに何が入っているかは [AnsibleForms 情報](../faq.html#ansibleforms-info) を参照してください。この名前は予約されており、フォームのフィールドには使えません。

---

## ランタイム環境

7.9.0 からは、ansible フォームで `executionEnvironment` （デザイナーでは **ランタイム環境** ）を使って、ジョブを実行するイメージを指定できます。指定できるのは次のいずれかの名前で、デザイナーのドロップダウンにも表示されます。

| 名前 | イメージ |
|---|---|
| `rte-full` 、 `rte-core` | アプリのメジャーリリースの、公開されている [RTE イメージ](../rte/images.html) 、 `ghcr.io/ansibleforms/ansibleforms-rte-full:7` |
| デザイナーのランタイム環境 | 最新の成功したビルドのイメージ。その [レジストリ](../registries.html) から、そのレジストリのログインで取得されます |

```yaml
name: Create a volume
type: ansible
playbook: netapp/create-volume.yml
runner: zone-a
executionEnvironment: rte-netapp
```

各ジョブを専用のコンテナーで実行するランナー、つまり Go で書かれた [Runner](../rte/runner/) が必要です。 [Node ランナー](../rte/run.html) はすべてのジョブを自身のイメージで実行するため、そこでイメージを指定したジョブはその旨を示して失敗し、デザイナーはフィールドの下に `Runner <name> runs every job in its own image: name a runner written in Go.` と警告します。ビルドされていないランタイム環境のように、ジョブが実行できるイメージではない名前を指定した場合も、ジョブは失敗します。

指定しない場合、ジョブはランナーの **既定のイメージ** （ [ランナーのページ](../runners/runner-page.html#the-settings-tab) の設定タブで設定）で実行され、それもなければ Runner 自身の `RTE_IMAGE` で実行されます。ジョブのページには、実行したイメージが **イメージ** として表示されます。`__executionEnvironment__` という名前のフィールドで起動時に指定でき、 [マルチステップフォーム](multistep.html) の ansible ステップはそれぞれ独自に指定できます。

---

## プロパティ

[フォームの共通プロパティ](common.html) に加えて、 `type: ansible` に固有のプロパティです。

{% assign ansible_props = form_object.items | where_exp: "p", "p.with_types contains 'ansible'" %}
{% assign ansible_groups = ansible_props | map: "group" | uniq | sort_natural %}
{% for group in ansible_groups %}
{% assign group_props = ansible_props | where: "group", group %}

---

## {{ group | capitalize }}

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    {% for var in group_props %}
    <tr>
      <td>
        <span id="ansible_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type }}</span>
        {% if var.required == true %}<span class="af-required"> / 必須</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">バージョン {{ var.version }} で追加</span>{% endif %}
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
          <strong>選択肢:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (既定)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}
        <div>
          <strong>既定値:</strong> {{ var.default }}
        </div>
        {% endif %}
        {% if var.examples %}
        <p><strong>例:</strong></p>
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
