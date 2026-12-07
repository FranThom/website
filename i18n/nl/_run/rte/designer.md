---
layout: default
title: In de Designer
parent: Uitvoeringsomgevingen
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Uitvoeringsomgevingen in de Designer
{: .no_toc }

Definieer een uitvoeringsomgeving in de Designer, bewaar haar in git, bouw haar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor formulierauteurs en beheerders: beschrijf het image dat je playbooks nodig hebben, en laat een builder het bouwen, vanaf 7.9.0.

---

## Bouw het in de Designer

Vanaf 7.9.0 beschrijf je een uitvoeringsomgeving in de Designer; een [builder](builder.html) bouwt het image, pusht en ondertekent het.

1. Geef een repository het gebruik **Uitvoeringsomgevingen** (Instellingen > Repositories); het bevat de definities.
2. Open in de Designer **Uitvoeringsomgevingen**, klik op **Nieuwe uitvoeringsomgeving**, en vul het in op **Visueel** of **YAML**.
3. **Opslaan**, dan **Push** om het in de repository te committen, en **Bouwen**: de build is een job op de pagina **Jobs**, met zijn log live.

Elke uitvoeringsomgeving wordt gebouwd op `ansibleforms-rte-base` van de release van de app, dus een met de tag `app` waarvan het image voor een oudere release is gebouwd, wordt als zodanig getoond op de pagina **Uitvoeringsomgevingen**, met **Opnieuw bouwen**.

Een formulier draait zijn jobs in een uitvoeringsomgeving met een geslaagde build door haar te noemen, `executionEnvironment: rte-netapp`, op een runner die elke job in een eigen container draait (zie [Zijn uitvoeringsomgeving](../forms/ansible.html#its-execution-environment)).

---

## De definitie

Elke uitvoeringsomgeving is een eigen map in de repository, naar haar genoemd, die alleen haar definitie bevat:

```text
rte-netapp/
  rte.yaml
```

Haar `rte.yaml` somt op wat er in het image gaat, onder `runner_execution_environments:`:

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

Elke sleutel behalve de naam mag ontbreken; de werkbalk van het tabblad **YAML** stelt elk deel in een dialoog in.

Vóór 7.10.0 was de sleutel `runner_rte:`, en die wordt nog steeds gelezen: de Designer hernoemt hem wanneer hij een item van het bestand opslaat.

| Sleutel | Wat het is |
|---|---|
| `name` | De naam van de uitvoeringsomgeving, van haar map en van haar image: kleine letters, cijfers, punten, streepjes en underscores |
| `arch` | `all`, één image voor amd64 en arm64 zoals de gepubliceerde, of alleen `amd64` of `arm64`; `all` als hij ontbreekt. Een andere architectuur dan die van de host van de builder vraagt [QEMU op die host](builder.html#amd64-and-arm64) |
| `python` | De python van het image, van 3.11 tot 3.15; 3.15 als hij ontbreekt |
| `ansible_core` | Een ansible-core-release (`2.22`) of -versie (`2.22.0`) die op die python draait; de nieuwste die dat doet als hij ontbreekt |
| `ansible_collections` | De collections, elk met zijn `name` (namespace.name) en een optionele `version`; de nieuwste als die ontbreekt. Wat elke collection zelf nodig heeft, zijn `requirements.txt` en `bindep.txt` (of zijn `meta/execution-environment.yml`), wordt ermee geïnstalleerd, zoals ansible-builder doet |
| `python_packages` | Python-pakketten, als regels van een `requirements.txt` |
| `os_packages` | Pakketten van Debian 13 (trixie) |
| `registry` | `name`: een registry uit [Verbindingen > Registries](../registries.html), met haar adres, haar TLS-controle en haar login; `path`: het pad van het image daarin, zijn naam als het ontbreekt; `tag`: `app`, de release van de app (`7.9.0`), zodat een nieuwe build elke upgrade volgt, of een eigen tag |
| `sbom` | `true` voegt een software-stuklijst (SBOM) aan het image toe |
| `sign` | `credential`: een referentie van het type **Ondertekeningssleutel**, waarmee de builder het image ondertekent met cosign 3; controleer het met `cosign verify --key <publieke sleutel>` van cosign 3 (cosign 2 leest zijn handtekeningen niet) |

Het Dockerfile, `ansible.cfg` en de requirements-bestanden worden bij elke build opnieuw geschreven, uit de definitie en de release van de app, dus ze raken in de repository nooit verouderd. Het tabblad **Bestanden** toont ze zoals de builder ze krijgt.

---

## De sectie Uitvoeringsomgevingen

De sectie heeft de bestandsverkenner en de editor van de Designer, zoals de andere secties. De verkenner toont elke definitie, met **Nieuwe uitvoeringsomgeving** in de kop. Het tabblad **Visueel** toont het **Basis-image** waarop de uitvoeringsomgeving wordt gebouwd, het tabblad **YAML** heeft de knoppen van de teksteditor, en **Valideren** controleert de geopende YAML. De geschiedenis van een uitvoeringsomgeving is de git-geschiedenis van haar bestand, waarbij elke versie haar item toont (zie [De Designer](../designer/)).
