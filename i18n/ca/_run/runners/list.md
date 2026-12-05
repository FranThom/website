---
layout: default
title: Afegir un runner
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Afegir un runner
{: .no_toc }

Qui pot afegir un runner, la llista, i aprovar-ne un que demana unir-se
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qui en pot afegir un

Un runner rep les credencials de totes les tasques que executa, així que només el rol **admin** gestiona els runners. Un admin afegeix, canvia, activa o desactiva i suprimeix runners, i aprova o rebutja un runner que ha demanat unir-se. Els usuaris amb accés a la configuració els veuen i els poden provar, però no els poden canviar. Un runner declarat a la [llavor de configuració](../seed/) és només de lectura a la seva pàgina: canvia'l al fitxer de la llavor.

---

## La llista

La pàgina de **Connexions > Runners** llista tots els runners amb aquestes columnes:

| Columna | Significat |
|---|---|
| Activat | Si rep tasques. Un runner desactivat no rep cap tasca, ni tan sols com a predeterminat del seu tipus. |
| Nom | Com el nomenen els formularis, amb `runner: <name>`. |
| Tipus | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck o Jenkins. El runner predeterminat del seu tipus té una etiqueta **Predeterminat** al darrere. |
| Descripció | Per a què serveix. |

**Columnes** n'afegeix dues més, desactivades per defecte: **Mode**, el mode d'un runner d'AnsibleForms (Sortint, Entrant o Base de dades (obsolet), vegeu [Modes](../rte/modes.html)), i **Connexió**, si un node del controlador té un sòcol amb un runner en un mode de sòcol: **Connectat** o **No connectat**.

Des de la 7.3.0 els runners pendents d'aprovació no són a la llista sinó en un avís damunt seu, vegeu [Aprovar un runner](#approving-a-runner). **Afegeix un runner** obre un diàleg per passos: **Runner** (nom i descripció), **Tipus** i **Credencials**. Un runner d'AnsibleForms en té dos més després de **Tipus**: **Mode** (Sortint, el predeterminat per a un de nou, Entrant o Base de dades (obsolet)) i **Imatge**, la imatge que executa el seu contenidor, per iniciar-lo. Al pas **Tipus** cada producte té una pista: la d'AnsibleForms diu *El runner propi d'AnsibleForms, per a playbooks i workflows*. Una fila obre la pàgina pròpia del runner, i el seu menú ofereix:

| Acció | Què fa |
|---|---|
| Edita | Obre la seva pàgina |
| Prova la connexió | Comprova que respon i que accepta la seva credencial, vegeu [Prova la connexió](runner-page.html#test-connection) |
| Activa, Desactiva | L'activa o el desactiva, segons el que no estigui |
| Canvia les credencials | Obre la pestanya Credencials de la seva pàgina |
| Suprimeix | L'elimina |

---

## Predeterminat i Activat

El predeterminat de cada tipus és on s'executen els formularis d'aquest tipus quan no nomenen cap runner:

| Predeterminat per a | On s'executen aquests formularis quan no nomenen cap runner |
|---|---|
| Formularis de playbook i workflows | Els formularis `ansible` i els workflows, en un runner d'AnsibleForms |
| Formularis AWX, AAP i Ascender | Els formularis `awx`, `aap` i `ascender`, en un runner AWX |
| Formularis Semaphore | Els formularis `semaphore` |
| Formularis Rundeck | Els formularis `rundeck` |
| Formularis Jenkins | Els formularis `jenkins` |

El primer runner d'un tipus passa a ser-ne el predeterminat, de manera que un sol runner per tipus no necessita cap pas addicional. Per fer que un altre runner sigui el predeterminat, activa l'interruptor **És el predeterminat** a la seva pàgina (vegeu [Configuració d'un runner](runner-page.html)).

Un runner desactivat continua llistat amb els seus ajustos, però no hi va cap tasca, tampoc com a predeterminat del seu tipus. Una tasca per a ell falla amb *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Activa'l o desactiva'l amb **Activa** o **Desactiva** al menú de la seva fila, o amb l'interruptor **Activat** a la seva pàgina. Un runner nou està activat, i els runners que existien abans de la 7.3.0 estan activats després de l'actualització. La [llavor de configuració](../seed/example.html) en pot desactivar un amb `enabled: false`.

---

## Demanar unir-se

Des de la 7.3.0, un runner d'AnsibleForms en un mode de sòcol (`outbound` o `inbound`) que el controlador encara no coneix demana unir-se. Es presenta amb el seu propi `RTE_TOKEN` i el seu `RTE_NAME`: un runner sortint quan truca per primer cop al controlador, un d'entrant en la seva única crida de registre. Sense token d'unió, el controlador llavors:

1. Desa l'`RTE_TOKEN` del runner en una credencial nova de tipus AnsibleForms anomenada `<name>-rte` (amb un número afegit quan aquest nom ja està agafat), i per a un runner entrant la seva adreça, `RTE_URL`
2. Afegeix un runner amb el nom de l'`RTE_NAME`, de tipus AnsibleForms, en el seu mode, que inicia sessió amb aquesta credencial, marcat com a **Pendent d'aprovació** i desactivat. La seva descripció indica l'host des d'on ho ha demanat

Un runner sortint es manté connectat mentre espera, però no rep cap tasca. El controlador no truca a un d'entrant fins que no està aprovat. Tots dos registren que esperen que un admin els aprovi a **Connexions > Runners**, amb l'empremta del seu token.

Un runner entrant amb un `RTE_URL` `https://` també envia el seu certificat quan demana unir-se, i el controlador el fixa: a partir d'aleshores el controlador només truca a aquest runner quan presenta el mateix certificat, de manera que un d'autosignat funciona sense CA (vegeu [Entrant](../rte/modes.html#inbound)).

Com a màxim hi pot haver 20 runners esperant aprovació alhora: els altres es rebutgen fins que se n'aprovin o rebutgin alguns. Una sol·licitud que ningú no gestiona en 24 hores l'elimina el worker, juntament amb la seva credencial.

Un runner amb el nom d'un que el controlador ja coneix, però amb un altre token, es rebutja i no demana unir-se. Dona-li el token d'aquell runner, o suprimeix el runner perquè demani unir-se. Un [token d'unió](#join-tokens) només ajuda mentre aquell runner encara espera aprovació.

---

## Aprovar un runner

Els runners pendents d'aprovació surten de la llista de **Connexions > Runners** i passen a un avís taronja damunt seu, com ara **2 Runners esperen aprovació**, amb una línia per runner: el seu nom, host, adreça IP, mode, adreça i empremta. La campana de la capçalera els compta, per als usuaris que poden veure els runners (vegeu [la campana](../jobs/#the-jobs-page)). Un clic a l'avís obre el diàleg **Revisar l'aprovació** per a cada runner, un rere l'altre; un clic en un nom obre només aquell. La seva pàgina mostra les mateixes dades en un requadre groc, **Aquest runner ha demanat unir-se**. Comprova que és un que has iniciat tu abans d'aprovar-lo:

| Camp | Què mostra |
|---|---|
| Empremta | Els 8 primers dígits hexadecimals del SHA-256 del seu `RTE_TOKEN`, com a `abcd-ef12`. El runner la registra en arrencar, i l'[instal·lador](../installation/installer.html#a-runner) la mostra al final. Ha de ser la mateixa |
| Empremta del certificat | Al diàleg, per a un runner entrant per HTTPS: els 8 primers dígits hexadecimals del SHA-256 del certificat que fixa el controlador (els seus bytes DER), com a `abcd-ef12`. El runner la registra en arrencar i l'[instal·lador](../installation/installer.html#a-runner) la mostra al final. Ha de ser la mateixa |
| Host | L'host on s'executa |
| Adreça IP | L'adreça des d'on ha trucat al controlador |
| Mode | Sortint o Entrant |
| URI | L'adreça d'un runner entrant, on hi truca el controlador |
| Versió | La seva versió |
| Sol·licitat el | Quan ha demanat unir-se |

**Aprova** i **Rebutja**, al diàleg o al requadre de la seva pàgina, decideixen:

| Acció | Què passa |
|---|---|
| Aprova | El runner s'activa i rep tasques a partir d'ara. Passa a ser el predeterminat del seu tipus quan no n'hi ha cap |
| Rebutja | El runner s'elimina juntament amb la seva credencial, i el seu sòcol es tanca. Pot tornar a demanar unir-se; llavors torna a esperar aprovació |

Només un admin aprova o rebutja un runner.

---

## Tokens d'unió

Un token d'unió aprova un runner a l'instant, per a instal·lacions desateses: un runner iniciat amb [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), o instal·lat amb el `--join` de l'instal·lador, el presenta una vegada i s'afegeix activat, sense esperar. Els tokens d'unió no tenen cap pàgina a la interfície: un admin els crea a través de l'[API REST](../api/), sota `/api/v2/runner`:

| Crida | Què fa |
|---|---|
| `POST /api/v2/runner/jointoken` | Crea un token d'unió. El cos conté el seu `name`, i opcionalment `expiresInHours` (cap: no caduca mai) i `maxUses` (cap: qualsevol nombre de runners) |
| `GET /api/v2/runner/jointoken` | Llista els tokens d'unió, el més nou primer, amb els seus usos i si encara es poden fer servir; mai els tokens en si |
| `POST /api/v2/runner/jointoken/<id>/revoke` | El revoca: ja no afegeix cap runner, i es queda a la llista |
| `DELETE /api/v2/runner/jointoken/<id>` | El suprimeix |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

La resposta conté el token, que comença per `afj_`, aquesta única vegada: només se'n desa el SHA-256. Un runner que el presenta rep la mateixa credencial i el mateix runner que un que [demana unir-se](#asking-to-join), activat, i la seva descripció nomena el token d'unió. A partir d'aleshores el runner inicia sessió amb el seu propi token, de manera que el token d'unió pot caducar o revocar-se sense afectar-lo. Revocar o suprimir un token d'unió no elimina els runners que ha afegit.

Un token d'unió mai no dona un token nou a un runner aprovat. Quan ja existeix un runner d'AnsibleForms amb aquest nom:

| El runner | Què passa |
|---|---|
| Espera aprovació | Rep el token nou a la seva credencial, i continua esperant l'aprovació d'un admin |
| Està aprovat | Es rebutja amb `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. El token d'unió no es gasta |
| Ve de la [llavor de configuració](../seed/) | Es rebutja: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Per tant, un runner que s'ha tornat a instal·lar amb un token nou inicia sessió amb el token de la seva credencial, o bé un admin canvia aquest token a **Connexions > Credencials**, o suprimeix el runner perquè s'uneixi com a nou.

---

## Registre en mode base de dades

Un runner de Node en mode base de dades, obsolet des de la 7.3.0, es registra ell mateix per defecte, al seu `RTE_URL` o, si no, a la seva pròpia adreça i port. El worker elimina un runner d'aquests quan fa 10 minuts que no escriu cap heartbeat. Un runner afegit a mà, per la llavor de configuració o per un runner en un mode de sòcol no s'elimina mai d'aquesta manera. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), que activa o desactiva aquest registre, és obsolet a la 7.3.0 juntament amb el mode base de dades: un runner en un mode de sòcol demana unir-se, o s'uneix amb un token d'unió. Per gestionar tu mateix aquests runners mentrestant, inicia el runner amb `RTE_REGISTER=0` i afegeix-lo aquí amb el tipus AnsibleForms, el mode **Base de dades (obsolet)**, i una credencial AnsibleForms amb la seva adreça i el mateix token. Per passar-lo a un mode de sòcol, vegeu [Modes](../rte/modes.html#database-deprecated).
