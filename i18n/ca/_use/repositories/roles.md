---
layout: default
title: Rols
parent: Repositoris Git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: b6a5c3fe7f0d92a2a145b917f721929c9c38f34c
---

# Rols
{: .no_toc }

Assigna usuaris i grups a rols, desats sota controller_roles: a git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: els rols diuen qui pot iniciar sessió, quins formularis veu i executa cada usuari, i què més pot fer a l'aplicació.

---

## Els rols en un repositori

Els rols són una llista sota `controller_roles:`, que es llegeix del repositori amb el tipus d'ús **Rols**, com a màxim un repositori.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

El tipus d'ús **Rols** és sota **Accés** al pas **Ús** d'un repositori (vegeu [Els tipus d'ús](config-as-code.html#the-usage-types)). Qualsevol fitxer YAML del repositori, amb qualsevol nom i a qualsevol carpeta, que dona `controller_roles:` al nivell superior conté rols: un fitxer els pot contenir tots, o es poden repartir en diversos, servits en l'ordre dels seus fitxers. Un rol es troba pel seu nom, així que es dona una sola vegada, en un sol fitxer.

Cada rol es comprova per separat: un que no és vàlid es rebutja sol, mentrestant se serveix l'última versió llegida, i els altres se serveixen. Un rol que nomena un grup o un usuari local, un runner o un magatzem de secrets que no existeix se serveix tal com és, i el nom s'indica a la pàgina del repositori i a la sortida del seu pull, perquè un error tipogràfic no passi desapercebut. Els rols `admin` i `default` hi són sempre: el que un pull ja no dona conserva la seva última versió, i si no, `admin` conté `local/admins` i `default` només els valors predeterminats de l'aplicació.

Sense un repositori per a ells, els rols són els de la configuració base: la seva còpia a la base de dades, o el fitxer de [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (vegeu [D'on es llegeix la configuració base](../customization/configuration.html#where-the-base-configuration-is-read-from)). Activar **Rols** per a un repositori els hi escriu, a l'espera del seu **Push** (vegeu [Activar o desactivar un ús](config-as-code.html#turning-a-usage-on-or-off)).

---

## Camps d'un rol

Cada entrada de `controller_roles:` té aquests camps; un rol nomena almenys un grup o un usuari, tret del rol `default`.

| Camp | Què conté |
|---|---|
| `name` | El nom del rol, únic entre els rols; un formulari l'inclou als seus `roles` |
| `description` | Per a què serveix el rol, es mostra a la llista de rols |
| `groups` | Els grups els membres dels quals reben el rol, cadascun amb el seu prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | Els usuaris que reben el rol, cadascun amb el seu prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Què poden fer els usuaris del rol, vegeu [Opcions de rol](#role-options) |
| `credentials` | Les credencials que poden fer servir els usuaris del rol, com a expressions regulars que coincideixen amb el nom sencer (des de la 7.0.0) |
| `secretStores` | Els magatzems de secrets que els usuaris del rol poden llegir directament, pel nom (des de la 7.0.0) |
| `runners` | Els runners on es poden executar les tasques del rol, pel nom (des de la 7.0.0) |

Un usuari que no té cap rol que inclogui `credentials` pot fer servir totes les credencials. Quan un dels seus rols les inclou, pot fer servir el que permet qualsevol dels rols que les inclouen, i el rol `admin` no està mai limitat; `__self__` és la base de dades pròpia d'AnsibleForms. Un llançament que necessita una credencial que els rols no permeten es rebutja abans de crear la tasca. `secretStores` i `runners` es combinen entre rols de la mateixa manera: `runners` limita el `runner` del formulari, o el runner predeterminat quan no n'indica cap.

---

## Qui rep un rol

Un rol nomena els seus membres pel seu origen i el seu nom, i un usuari rep tots els rols que el nomenen a ell o a un dels seus grups.

| Prefix | Nomena | Assignació |
|---|---|---|
| `local/` | Un usuari o un grup local | [Comptes locals](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un usuari LDAP pel seu nom d'usuari, un grup pel seu CN, tots dos distingeixen majúscules i minúscules | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un usuari de Microsoft Entra ID pel seu UPN, un grup pel seu object id (preferit) o pel seu nom de visualització | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un usuari OIDC pel seu `preferred_username`, un grup tal com el dona el claim de grups del proveïdor | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, el prefix d'Entra ID d'abans de la 7.3, continua funcionant igual que `entraid/`, obsolet i eliminat a la 8.0; l'aplicació escriu `entraid/`. Un token bearer [JWT](../authentication/jwt.html) es compara com un inici de sessió OIDC. Com troba un inici de sessió els grups d'un usuari es descriu a [De l'usuari als rols](../authentication/#from-user-to-roles), i les vistes [Compte](../profile/account.html) i [Permisos](../profile/permissions.html) del perfil mostren a cada usuari què ha rebut.

---

## Els rols admin i default

Cada conjunt de rols té un rol `admin` i un rol `default`, i la pàgina de rols mostra tots dos com a **Obligatori**: es rebutja desar sense algun dels dos. Els membres d'`admin` són administradors: tots els formularis, el dissenyador, la configuració i els usuaris. Un rol amb un altre nom també fa administradors els seus membres amb l'[opció `admin`](#role-options), de manera que un equip conserva la seva nomenclatura (`platformAdmins`, `infra_admins`). Quan els rols no es poden llegir de cap manera, els membres de `local/admins` continuen rebent el rol `admin`, de manera que poden iniciar sessió i corregir-los.

Tots els usuaris que han iniciat sessió tenen el rol `default`, de manera que un formulari amb `roles: [default]` està obert a tothom qui pot iniciar sessió. No hi ha accés anònim: ningú no rep aquest rol sense iniciar sessió. No nomena cap grup ni cap usuari, perquè ja s'aplica a tothom, i les seves `options` són els valors predeterminats de tothom, tal com es descriu a [Opcions de rol](#role-options).

`default` es deia `public` abans de la 7.0.0, i el nom antic continua funcionant:

- **En un formulari**, `roles: [public]` continua coincidint amb tots els usuaris, així que els formularis dels teus repositoris no necessiten cap canvi.
- **A la configuració base**, un rol anomenat `public` es reanomena `default` quan es carrega, després de fer una còpia de seguretat.
- **En una plantilla ytt**, el rol només es reanomena en el que produeix, amb un avís; la 8.0 hi rebutja `public`.

Es rebutja un conjunt de rols que té alhora un rol `default` i un rol `public`, perquè són el mateix rol.

---

## Editar els rols a l'aplicació

Els rols també s'editen a **Configuració > Accés > Rols**, i un desament els torna a escriure allà d'on es llegeixen. **Afegeix un rol** obre l'assistent **Rol nou**, en quatre passos des de la 7.8.0:

| Pas | Què demana |
|---|---|
| **Detalls** | El nom, únic entre els rols, i la descripció. **Següent** espera un nom que no tingui cap altre rol |
| **Permisos** | Les [opcions de rol](#role-options), en els seus quatre grups, partint dels valors predeterminats de tothom |
| **Usuaris** | Els usuaris que nomena el rol, cadascun triat amb **Afegeix un usuari** |
| **Grups** | Els grups que nomena el rol, cadascun triat amb **Afegeix un grup** |

**Desa**, a l'últim pas, afegeix el rol i desa els rols; quan es rebutja el desament, l'assistent continua obert i no s'afegeix res. Una fila de la llista obre la pàgina del rol, amb les pestanyes **Detalls** (nom, descripció i permisos), **Usuaris**, **Grups** i **Formularis**. **Afegeix un rol** està desactivat mentre els rols no es poden desar des de la pàgina, per exemple quan provenen d'una plantilla ytt.

Un usuari amb accés a la configuració canvia els rols, però només un administrador canvia a qui fa administrador el rol `admin`, i cap desament no pot treure l'administració a l'administrador que desa. Es rebutja un desament mentre algú té el [bloqueig del dissenyador](../designer/lock.html).

Amb un repositori per als rols, un desament només escriu els rols que ha canviat, cadascun al seu fitxer, conservant els comentaris i les altres entrades, i el canvi espera el **Push** del repositori. Es rebutja mentre el repositori no està clonat, mentre els seus rols són una plantilla ytt, o mentre git conté un rol que l'aplicació rebutja: corregeix-lo primer a git.

---

## Opcions de rol

Les `options` d'un rol activen o desactiven funcions per als seus membres. La pàgina del rol les mostra en quatre grups, cada opció amb una (i) que explica què dona, el mateix text que mostra la vista **Permisos** del perfil:

| Opció | Permet a l'usuari | Predeterminat |
|---|---|---|
| **Configuració** | | |
| `showSettings` | Veure i canviar totes les pàgines de configuració; el registre del servidor i les còpies de seguretat tenen les seves pròpies opcions | Només admins |
| `showAppearanceSettings` | Canviar la configuració d'aparença, sense la resta de la configuració (des de la 7.3.0) | Desactivat |
| `showConnectionsSettings` | Gestionar la configuració de connexions (credencials, runners i més), sense la resta de la configuració (des de la 7.3.0) | Desactivat |
| `showLogs` | Veure el registre del servidor | Només admins |
| `showAuditLog` | Veure el registre d'auditoria, sense la resta de la configuració (des de la 7.3.0) | Només admins |
| `allowBackupOps` | Fer còpies de seguretat de la base de dades i restaurar-la | Només admins |
| **Dissenyador** | | |
| `showDesigner` | Veure i utilitzar el dissenyador | Només admins |
| `allowFormDesign` | Editar els formularis, les categories i les constants al dissenyador. Sense aquesta opció, només lectura (des de la 7.3.0) | Activat |
| `designAllForms` | Veure i editar tots els formularis al dissenyador. Sense aquesta opció, només els formularis dels rols de l'usuari (des de la 7.5.0) | Activat |
| `allowPlaybookDesign` | Editar els playbooks al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `designAllPlaybooks` | Veure i editar tots els playbooks al dissenyador. Sense aquesta opció, només els que fan servir els formularis de l'usuari o que cap formulari fa servir encara (des de la 7.5.0) | Activat |
| `allowWorkflowDesign` | Editar els workflows al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `designAllWorkflows` | Veure i editar tots els workflows al dissenyador. Sense aquesta opció, només els que fan servir els formularis de l'usuari o que cap formulari fa servir encara (des de la 7.5.0) | Activat |
| `allowInventoryDesign` | Editar els inventaris al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `allowVarsFileDesign` | Editar els fitxers de variables al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `allowRteDesign` | Editar els [entorns d'execució](../rte/designer.html) al dissenyador. Sense aquesta opció, només lectura (des de la 7.8.0) | Activat |
| `allowRteBuild` | Construir els entorns d'execució en un [builder](../rte/builder.html) (des de la 7.8.0) | Només admins |
| `manageBuilders` | Afegir, aprovar, rebutjar i treure els builders (des de la 7.8.0) | Només admins |
| **Tasques** | | |
| `showJobs` | Veure la pàgina de tasques | Activat |
| `showAllJobLogs` | Veure les tasques de tots els usuaris, no només les seves | Només admins |
| `manageAllJobs` | Avortar, suprimir i tornar a llançar les tasques de tots els usuaris; suprimir i tornar a llançar també necessiten les dues opcions següents (des de la 7.3.0) | Només admins |
| `showExtravars` | Veure les extravars d'un formulari i d'una tasca | Activat |
| `showDebugButtons` | Veure els botons de depuració d'un formulari | Activat |
| `showArtifacts` | Veure els artefactes d'una tasca: el que retorna una tasca d'AWX, o el que un playbook ha recollit amb `set_stats` | Activat |
| `allowVerboseMode` | Executar tasques en mode detallat | Activat |
| `allowJobRelaunch` | Tornar a llançar una tasca amb les dades del formulari d'una execució anterior | Només admins |
| `allowJobDeletion` | Suprimir tasques: les seves, o les de tots els usuaris amb `manageAllJobs`. Sense aquesta opció, l'historial de tasques es conserva sencer (des de la 7.3.0) | Activat |
| `allowScheduledJobs` | Crear i gestionar programacions recurrents i puntuals, a la pàgina **Programacions** (vegeu l'avís més avall) | Només admins |
| `allowPlannedJobs` | Planificar una tasca perquè s'executi una vegada a una hora fixada (**Executa més tard**) | Activat |
| `allowStoredJobs` | Desar les dades d'un formulari i tornar-les a carregar més tard | Activat |
| `allowStoredJobsShare` | Compartir una [tasca desada](../jobs/stored-jobs.html) amb altres usuaris, que la carreguen des del formulari; continua sent seva (des de la 7.5.0) | Només admins |
| `allowStoredJobsViewAll` | Veure i carregar les tasques desades que han compartit altres usuaris (des de la 7.5.0) | Només admins |
| `allowFileUploads` | Pujar fitxers mitjançant els camps de fitxer d'un formulari (des de la 7.3.0) | Activat |
| **Accés i integracions** | | |
| `admin` | Ser administrador, com els membres del rol `admin`: tots els formularis, el dissenyador, la configuració i els usuaris (des de la 7.6.0) | Desactivat; sempre activat per a `admin`, mai per a `default` |
| `allowLogin` | Iniciar sessió a AnsibleForms | Activat |
| `allowChat` | Utilitzar l'[assistent de xat](../chat/), quan està activat | Activat |
| `allowMcp` | Utilitzar el [servidor MCP](../mcp/) des d'un agent d'IA, quan està activat | L'`allowChat` del rol |
| `allowApiTokens` | Crear [tokens d'API](../profile/api-token.html) per a scripts, fins a la durada màxima que permet la instància (des de la 7.3.0) | Només admins |
| `extendedTokenExpiration` | Crear també tokens d'API que no caduquen mai; necessita `allowApiTokens` | Desactivat |

Algunes opcions n'inclouen d'altres, i la pàgina del rol mostra les incloses activades i en gris:

- **`showSettings`** també dona `showAppearanceSettings`, `showConnectionsSettings` i `showAuditLog`.
- **`manageAllJobs`** també dona `showAllJobLogs`, ja que actuar sobre les tasques de tots els usuaris vol dir veure-les.
- **Les opcions de disseny** només compten amb `showDesigner`, i `extendedTokenExpiration` només amb `allowApiTokens`.

Fins a la 7.2.0, `showAllJobLogs` també permetia a l'usuari avortar i suprimir les tasques que mostrava; des de la 7.3.0 això requereix `manageAllJobs`. Un rol d'abans de la 7.3.0 amb `extendedTokenExpiration` i sense `allowApiTokens` rep `allowApiTokens`, de manera que conserva els seus tokens.

`designAllForms`, `designAllPlaybooks` i `designAllWorkflows` estan sempre activades per als admins, i el que el dissenyador mostra a un usuari sense aquestes opcions es descriu a [Dissenyadors limitats](../designer/#limited-designers).

`admin` fa administradors els usuaris d'un rol sigui quin sigui el seu nom: reben el rol `admin` en iniciar sessió, amb els seus valors predeterminats. Només un administrador l'activa en un rol que té membres, o afegeix membres a un rol així, i es rebutja desar uns rols que traurien l'administració a l'administrador que els desa.

**Només admins** vol dir activat per als usuaris que tenen el rol `admin`, i desactivat per a tota la resta. Quan un usuari coincideix amb diversos rols, les opcions es combinen així:

- **Entre els rols de l'usuari**, una opció només està activada quan tots els rols que la defineixen hi estan d'acord: un `false` explícit guanya.
- **El rol `default`** completa les opcions que no defineix cap dels altres rols de l'usuari, de manera que pot contenir valors predeterminats per a tothom.
- **Les opcions que no es defineixen enlloc** prenen el valor predeterminat de la taula.

`showExtraVars`, amb V majúscula, s'accepta com una altra grafia de `showExtravars`; quan qualsevol de les dues és `false`, l'opció està desactivada.

{: .warning }
> Tracta `allowScheduledJobs` com una opció de nivell d'admin. Les programacions no pertanyen a l'usuari que les ha creat: tots els usuaris amb l'opció veuen i poden canviar totes les programacions. A més, una programació s'executa amb drets d'admin, per a qualsevol formulari, sigui quin sigui l'accés del creador. Concedeix-la només a rols en què confiaries com a admins.

{: .warning }
> `allowLogin: false` al rol `default` deixa fora tots els usuaris els altres rols dels quals no defineixen `allowLogin: true`, inclosos els admins. Torna-la a concedir als rols que han de poder iniciar sessió abans de desar.
