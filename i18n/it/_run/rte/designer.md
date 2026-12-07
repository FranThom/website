---
layout: default
title: Nel Designer
parent: Ambienti di esecuzione
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Ambienti di esecuzione nel Designer
{: .no_toc }

Definire un ambiente di esecuzione nel Designer, tenerlo in git, costruirlo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli autori dei moduli e gli amministratori: descrivi l'immagine di cui hanno bisogno i tuoi playbook, e lascia che un builder la costruisca, dalla 7.9.0.

---

## Costruirlo nel Designer

Dalla 7.9.0 descrivi un ambiente di esecuzione nel Designer; un [builder](builder.html) ne costruisce l'immagine, la pubblica e la firma.

1. Dai a un repository l'uso **Ambienti di esecuzione** (Impostazioni > Repository); contiene le definizioni.
2. Apri **Ambienti di esecuzione** nel Designer, fai clic su **Nuovo ambiente di esecuzione**, e compilalo in **Visuale** o **YAML**.
3. **Salva**, poi **Push** per farne il commit nel repository, e **Build**: la build è un job nella pagina **Job**, con il suo log in diretta.

Ogni ambiente di esecuzione è costruito da `ansibleforms-rte-base` della release dell'app, quindi uno con il tag `app` la cui immagine è stata costruita per una release precedente è indicato come tale nella pagina **Ambienti di esecuzione**, con **Ricreali**.

Un modulo esegue i suoi job in un ambiente di esecuzione con una build riuscita indicandolo, `executionEnvironment: rte-netapp`, su un runner che esegue ogni job in un container a sé (vedi [Il suo ambiente di esecuzione](../forms/ansible.html#its-execution-environment)).

---

## La definizione

Ogni ambiente di esecuzione è una cartella propria nel repository, con il suo nome, che contiene solo la sua definizione:

```text
rte-netapp/
  rte.yaml
```

Il suo `rte.yaml` elenca ciò che va nell'immagine, sotto `runner_execution_environments:`:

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

Ogni chiave tranne il nome si può omettere; la barra degli strumenti della scheda **YAML** imposta ogni parte in una finestra di dialogo.

Prima di 7.10.0 la chiave era `runner_rte:`, ed è ancora letta: il Designer la rinomina quando salva una voce del file.

| Chiave | Cos'è |
|---|---|
| `name` | Il nome dell'ambiente di esecuzione, della sua cartella e della sua immagine: lettere minuscole, cifre, punti, trattini e trattini bassi |
| `arch` | `all`, un'immagine per amd64 e arm64 come quelle pubblicate, o solo `amd64` o `arm64`; `all` se omessa. Un'architettura diversa da quella dell'host del builder richiede [QEMU su quell'host](builder.html#amd64-and-arm64) |
| `python` | Il python dell'immagine, da 3.11 a 3.15; 3.15 se omessa |
| `ansible_core` | Una release di ansible-core (`2.22`) o una versione (`2.22.0`) che giri su quel python; la più recente che lo fa se omessa |
| `ansible_collections` | Le collection, ognuna con il suo `name` (namespace.name) e una `version` facoltativa; l'ultima se omessa. Ciò che ogni collection richiede, il suo `requirements.txt` e `bindep.txt` (o il suo `meta/execution-environment.yml`), viene installato con essa, come fa ansible-builder |
| `python_packages` | Pacchetti python, come righe di un `requirements.txt` |
| `os_packages` | Pacchetti di Debian 13 (trixie) |
| `registry` | `name`: un registro di [Connessioni > Registri](../registries.html), con il suo indirizzo, il suo controllo TLS e il suo login; `path`: il percorso dell'immagine al suo interno, il suo nome se omesso; `tag`: `app`, la release dell'app (`7.9.0`), così una nuova build segue ogni aggiornamento, o un tag tuo |
| `sbom` | `true` allega all'immagine una distinta base del software (SBOM) |
| `sign` | `credential`: una credenziale **Chiave di firma**, con cui il builder firma l'immagine con cosign 3; verificala con `cosign verify --key <chiave pubblica>` di cosign 3 (cosign 2 non legge le sue firme) |

Il Dockerfile, `ansible.cfg` e i file dei requisiti vengono riscritti a ogni build, a partire dalla definizione e dalla release dell'app, quindi non sono mai superati nel repository. La scheda **File** li mostra come li riceve il builder.

---

## La sezione Ambienti di esecuzione

La sezione ha l'esploratore di file e l'editor del Designer, come le altre. L'esploratore elenca ogni definizione, con **Nuovo ambiente di esecuzione** nella sua intestazione. La scheda **Visuale** mostra l'**Immagine di base** su cui è costruito l'ambiente di esecuzione, la scheda **YAML** ha i pulsanti dell'editor di testo, e **Valida** controlla lo YAML aperto. La cronologia di un ambiente di esecuzione è la cronologia git del suo file, ogni versione con la sua voce (vedi [Il Designer](../designer/)).
