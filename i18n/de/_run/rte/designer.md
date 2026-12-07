---
layout: default
title: Im Designer
parent: Ausführungsumgebungen
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Ausführungsumgebungen im Designer
{: .no_toc }

Eine Ausführungsumgebung im Designer definieren, in git aufbewahren, bauen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Formularautoren und Administratoren: Beschreiben Sie das Image, das Ihre Playbooks brauchen, und lassen Sie es ab 7.9.0 von einem Builder bauen.

---

## Im Designer bauen

Ab 7.9.0 beschreiben Sie eine Ausführungsumgebung im Designer; ein [Builder](builder.html) baut ihr Image, pusht und signiert es.

1. Geben Sie einem Repository die Verwendung **Ausführungsumgebungen** (Einstellungen > Repositories); es enthält die Definitionen.
2. Öffnen Sie im Designer **Ausführungsumgebungen**, klicken Sie auf **Neue Ausführungsumgebung** und füllen Sie sie unter **Visuell** oder **YAML** aus.
3. **Speichern**, dann **Push**, um sie ins Repository zu committen, und **Bauen**: der Build ist ein Job auf der Seite **Jobs**, mit Live-Log.

Jede Ausführungsumgebung wird aus `ansibleforms-rte-base` des Releases der App gebaut. Eine mit dem Tag `app`, deren Image für ein älteres Release gebaut wurde, wird daher auf der Seite **Ausführungsumgebungen** als solche angezeigt, mit **Neu bauen**.

Ein Formular lässt seine Jobs in einer Ausführungsumgebung mit erfolgreichem Build laufen, indem es sie nennt, `executionEnvironment: rte-netapp`, auf einem Runner, der jeden Job in einem eigenen Container ausführt (siehe [Seine Ausführungsumgebung](../forms/ansible.html#its-execution-environment)).

---

## Die Definition

Jede Ausführungsumgebung ist ein eigener Ordner im Repository, nach ihr benannt, der nur ihre Definition enthält:

```text
rte-netapp/
  rte.yaml
```

Ihre `rte.yaml` listet unter `runner_execution_environments:` auf, was ins Image kommt:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Jeder Schlüssel außer dem Namen kann entfallen; die Werkzeugleiste des Tabs **YAML** setzt jeden Teil in einem Dialog.

Vor 7.10.0 hieß der Schlüssel `runner_rte:`, und er wird weiter gelesen: Der Designer benennt ihn um, wenn er einen Eintrag der Datei speichert.

| Schlüssel | Was er ist |
|---|---|
| `name` | Der Name der Ausführungsumgebung, ihres Ordners und ihres Images: Kleinbuchstaben, Ziffern, Punkte, Bindestriche und Unterstriche |
| `arch` | `all`, ein Image für amd64 und arm64 wie die veröffentlichten, oder nur `amd64` oder `arm64`; `all`, wenn er fehlt. Eine andere Architektur als die des Builder-Hosts braucht [QEMU auf diesem Host](builder.html#amd64-and-arm64) |
| `python` | Das python des Images, von 3.11 bis 3.15; 3.15, wenn er fehlt |
| `ansible_core` | Ein ansible-core-Release (`2.22`) oder eine Version (`2.22.0`), die auf diesem python läuft; das neueste passende, wenn er fehlt |
| `ansible_collections` | Die Collections, jede mit ihrem `name` (namespace.name) und einer optionalen `version`; die neueste, wenn sie fehlt. Was jede Collection selbst braucht, ihre `requirements.txt` und `bindep.txt` (oder ihre `meta/execution-environment.yml`), wird mit ihr installiert, wie ansible-builder es tut |
| `python_packages` | Python-Pakete, als Zeilen einer `requirements.txt` |
| `os_packages` | Pakete von Debian 13 (trixie) |
| `registry` | `name`: eine Registry unter [Verbindungen > Registries](../registries.html) mit ihrer Adresse, ihrer TLS-Prüfung und ihrem Login; `path`: der Pfad des Images darin, sein Name, wenn er fehlt; `tag`: `app`, das Release der App (`7.9.0`), damit ein neuer Build jedem Upgrade folgt, oder ein eigener Tag |
| `sbom` | `true` hängt dem Image eine Software-Stückliste (SBOM) an |
| `sign` | `credential`: Anmeldedaten vom Typ **Signaturschlüssel**, mit denen der Builder das Image mit cosign 3 signiert; prüfen Sie es mit `cosign verify --key <public key>` von cosign 3 (cosign 2 liest seine Signaturen nicht) |

Das Dockerfile, `ansible.cfg` und die Requirements-Dateien werden bei jedem Build neu geschrieben, aus der Definition und dem Release der App, und veralten im Repository daher nie. Der Tab **Dateien** zeigt sie so, wie der Builder sie erhält.

---

## Der Abschnitt Ausführungsumgebungen

Der Abschnitt hat den Datei-Explorer und den Editor des Designers, wie die anderen. Der Explorer listet jede Definition auf, mit **Neue Ausführungsumgebung** in seiner Kopfzeile. Der Tab **Visuell** zeigt das **Basis-Image**, auf dem die Ausführungsumgebung gebaut wird, der Tab **YAML** hat die Schaltflächen des Texteditors, und **Validieren** prüft das geöffnete YAML. Die Historie einer Ausführungsumgebung ist die git-Historie ihrer Datei, jede Version mit ihrem Eintrag (siehe [Der Designer](../designer/)).
