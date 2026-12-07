---
layout: default
title: Al Dissenyador
parent: Entorns d'execució
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Entorns d'execució al Dissenyador
{: .no_toc }

Defineix un entorn d'execució al Dissenyador, desa'l a git i compila'l
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a autors de formularis i administradors: descriu la imatge que necessiten els teus playbooks, i deixa que un builder la construeixi, des de la 7.9.0.

---

## Construeix-lo al Dissenyador

Des de 7.9.0 descrius un entorn d'execució al Dissenyador; un [builder](builder.html) construeix la seva imatge, la puja i la signa.

1. Dona a un repositori l'ús **Entorns d'execució** (Configuració > Repositoris); hi desa les definicions.
2. Obre **Entorns d'execució** al Dissenyador, fes clic a **Nou entorn d'execució**, i omple'l a **Visual** o a **YAML**.
3. **Desa**, després **Push** per fer-ne commit al repositori, i **Compila**: la compilació és una tasca a la pàgina **Tasques**, amb el seu log en directe.

Cada entorn d'execució es construeix a partir de `ansibleforms-rte-base` de la versió de l'app, de manera que un amb l'etiqueta `app` la imatge del qual es va construir per a una versió anterior es mostra així a la pàgina **Entorns d'execució**, amb **Recompila-los**.

Un formulari executa les seves tasques en un entorn d'execució amb una compilació correcta indicant-lo, `executionEnvironment: rte-netapp`, en un runner que executa cada tasca en un contenidor propi (vegeu [El seu entorn d'execució](../forms/ansible.html#its-execution-environment)).

---

## La definició

Cada entorn d'execució és una carpeta pròpia al repositori, amb el seu nom, que només conté la seva definició:

```text
rte-netapp/
  rte.yaml
```

El seu `rte.yaml` llista el que va a la imatge, sota `runner_execution_environments:`:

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

Totes les claus excepte el nom es poden ometre; la barra d'eines de la pestanya **YAML** ajusta cada part en un diàleg.

Abans de 7.10.0 la clau era `runner_rte:`, i encara es llegeix: el Designer la reanomena quan desa una entrada del fitxer.

| Clau | Què és |
|---|---|
| `name` | El nom de l'entorn d'execució, el de la seva carpeta i el de la seva imatge: lletres minúscules, dígits, punts, guions i guions baixos |
| `arch` | `all`, una imatge per a amd64 i arm64 com les publicades, o només `amd64` o `arm64`; `all` si s'omet. Una arquitectura diferent de la del host del builder necessita [QEMU en aquest host](builder.html#amd64-and-arm64) |
| `python` | El python que executa la imatge, de 3.11 a 3.15; 3.15 si s'omet |
| `ansible_core` | Una release d'ansible-core (`2.22`) o una versió (`2.22.0`) que funcioni amb aquest python; la més recent que ho faci si s'omet |
| `ansible_collections` | Les col·leccions, cadascuna amb el seu `name` (namespace.name) i una `version` opcional; l'última si s'omet. El que cada col·lecció necessita, el seu `requirements.txt` i `bindep.txt` (o el seu `meta/execution-environment.yml`), s'instal·la amb ella, com fa ansible-builder |
| `python_packages` | Paquets de python, com a línies d'un `requirements.txt` |
| `os_packages` | Paquets de Debian 13 (trixie) |
| `registry` | `name`: un registre de [Connexions > Registres](../registries.html), que en conté l'adreça, la comprovació TLS i el login; `path`: el camí de la imatge, el seu nom si s'omet; `tag`: `app`, la versió de l'app (`7.9.0`), perquè una recompilació segueixi cada actualització, o una etiqueta pròpia |
| `sbom` | `true` adjunta a la imatge una llista de materials de programari (SBOM) |
| `sign` | `credential`: una credencial de **Clau de signatura**, amb què el builder signa la imatge amb cosign 3; comprova-la amb `cosign verify --key <public key>` de cosign 3 (cosign 2 no llegeix les seves signatures) |

El Dockerfile, `ansible.cfg` i els fitxers de requisits es tornen a escriure a cada compilació, a partir de la definició i de la versió de l'app, de manera que mai no queden desfasats al repositori. La pestanya **Fitxers** els mostra tal com els rep el builder.

---

## La secció Entorns d'execució

La secció té l'explorador de fitxers i l'editor del Dissenyador, com les altres. L'explorador llista cada definició, amb **Nou entorn d'execució** a la seva capçalera. La pestanya **Visual** mostra la **Imatge base** sobre la qual es construeix l'entorn d'execució, la pestanya **YAML** té els botons de l'editor de text, i **Valida** comprova el YAML obert. L'historial d'un entorn d'execució és l'historial de git del seu fitxer, i cada versió mostra la seva entrada (vegeu [El Dissenyador](../designer/)).
