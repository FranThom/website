---
layout: default
title: Typen von Anmeldedaten
parent: Anmeldedaten
nav_order: 1
translated_from: 67d992c5000a6b45e49070a0892e14c9f93f6ae2
---

# Typen von Anmeldedaten
{: .no_toc }

Was jeder Typ enthält und wo er gewählt werden kann
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Typen

Der Typ sagt, wofür Anmeldedaten sind. Er bestimmt, welche Felder der Dialog abfragt und wo sie gewählt werden können:

| Typ | Was er enthält | Verwendet von |
|---|---|---|
| Benutzer und Passwort | Benutzer und Passwort für eine beliebige Anmeldung: eine REST-API mit Basic Auth, ein Dienst und mehr, mit optionalem Host und Port. Der Standard | Playbooks, über die `credentials` eines Formulars oder ein Anmeldedaten-Feld; [REST-Ausdrücke](../expressions/credentials.html) |
| SSH | Ein Benutzer mit Passwort oder privatem Schlüssel für SSH zu einem Server, mit seinem Host und Port | Playbooks, über die `credentials` oder `ansibleCredentials` eines Formulars oder ein Anmeldedaten-Feld, und die Anmeldung eines Workflow-Knotens |
| Git | Ein Token, oder Benutzer und Passwort, für Git-Repositories | [Repositories](../repositories/authentication.html) |
| API | Benutzer und Passwort oder Token für eine REST-API, mit optionalem Host und Port | [REST-Ausdrücke](../expressions/credentials.html), ein Telegram-Bot-Token, das Bearer-Token eines Webhooks, der API-Schlüssel des Chat-Assistenten |
| Datenbank | Eine Datenbankanmeldung, mit Typ, Host, Port und Datenbankname | Eine [Datenbank](../databases.html), die Formulare abfragen (`dbConfig`), ab 7.5.0, oder direkt die `dbConfig` eines Formulars; `fnCredentials`; lässt sich testen |
| CyberArk | Die Adresse des CyberArk Central Credential Provider (CCP) und sein TLS sowie AppID, Client-Zertifikat und Schlüssel, mit denen sich ein CyberArk-Store anmeldet | Ein [CyberArk](../secret-stores/cyberark.html)-Secret-Store |
| SMTP | Ein Mailserver, sein Port und TLS und seine optionale Anmeldung (keine für ein Relay) | Ein Mail-[Benachrichtigungskanal](../notification-channels.html) |
| LDAP | Server, Port, TLS und Zertifikate eines Verzeichnisses sowie sein Bind-DN und Passwort | Ein [LDAP-Verzeichnis](../authentication/ldap.html) |
| Microsoft Entra ID | Eine App-Registrierung: Tenant-ID, Client-ID, Client-Secret oder Zertifikat und Umleitungs-URI | Ein [Entra ID-Anbieter](../authentication/entra-id.html); ein Mail-Kanal, der über [Microsoft 365](../notification-channels/microsoft-365.html) sendet |
| Open ID | Der Client eines Anbieters: Issuer, Client-ID, Client-Secret und Umleitungs-URI | Ein [OIDC-Anbieter](../authentication/oidc.html) |
| AnsibleForms | Das Token (`RTE_TOKEN`) und die Adresse eines AnsibleForms-Runners | Ein AnsibleForms-[Runner](../runners.html) |
| AWX, AAP, Ascender | Das Token oder die Anmeldung und die Adresse dieser Plattform | Ein Runner dieses Typs |
| Semaphore, Rundeck | Das API-Token und die Adresse dieses Produkts | Ein Runner dieses Typs |
| Jenkins | Ein Benutzer, sein API-Token und die Adresse eines Jenkins | Ein Jenkins-Runner |
| HashiCorp Vault | Das Token und die Adresse, mit denen sich ein Vault-Store anmeldet | Ein [HashiCorp Vault](../secret-stores/hashicorp-vault.html)-Secret-Store |
| Container-Registry | Ein Benutzer und sein Passwort oder Token, ohne Adresse: Die Registry hält sie. Ab 7.9.0 | Eine [Registry](../registries.html), in die ein Builder die Ausführungsumgebungen pusht und aus der ein Runner sie lädt |
| Signaturschlüssel | Ein privater cosign-Schlüssel und sein Passwort. Ab 7.9.0 | Das `sign` einer Ausführungsumgebung, mit dem ein [Builder](../rte/builder.html) sein Image signiert |

Datenbank-Anmeldedaten können vom Typ MySQL, MSSQL, PostgreSQL, Oracle oder MongoDB sein. Ab 7.5.0 wählt sie eine Datenbank unter [Verbindungen > Datenbanken](../databases.html), und das Upgrade auf 7.5.0 legt für jeden Eintrag eine Datenbank mit demselben Namen an.

In der API und im [Config-Seed](../seed/) heißen die Typen `userpass`, `ssh`, `git`, `api`, `database`, `cyberark`, `smtp`, `ldap`, `entraid`, `oidc`, `rte` (AnsibleForms), `awx`, `aap`, `ascender`, `semaphore`, `rundeck`, `jenkins`, `vault`, und ab 7.9.0 `registry` und `signing_key`. Das Upgrade von 6 gibt allen Anmeldedaten den Typ `userpass`, oder `database` für Datenbank-Anmeldedaten: Ein Formular verwendet sie wie in 6. Ändern Sie ihn auf SSH für eine Anmeldung, mit der sich das Playbook eines Workflow-Knotens verbindet, oder auf API für eine REST-API.

---

## Wie sich Anmeldedaten anmelden

Ab 7.6.0 fragt der Schritt **Anmeldung** dieser Typen zuerst, wie sich die Anmeldedaten anmelden, und zeigt dann nur die nötigen Felder:

| Typ | Auswahl | Felder |
|---|---|---|
| SSH | **Anmelden mit**: **Passwort** oder **Privater Schlüssel** | Passwort: der Benutzer und sein Passwort. Privater Schlüssel: der Benutzer, der PEM- oder OpenSSH-**Privater Schlüssel** und eine optionale **Passphrase** |
| AWX, AAP, Ascender | **Anmelden mit**: **Token** oder **Passwort** | Token: das **Token**, kein Benutzer. Passwort: der Benutzer und sein Passwort |
| Git | **Anmelden mit**: **Token** oder **Passwort** | Token: das **Token**, kein Benutzer (git sendet dann den Benutzer `oauth2`). Passwort: der Benutzer und sein Passwort |
| SMTP | **Anmelden mit**: **Keine Anmeldung** oder **Anmeldung** | Keine Anmeldung, für ein Relay: nur **Mail-Server**, **Mail-Port** und **TLS verwenden**. Anmeldung: diese, dazu der Benutzer und sein Passwort |
| Microsoft Entra ID | **Anmelden mit**: **Geheimnis** oder **Zertifikat** | Geheimnis: das **Client-Secret**. Zertifikat: das PEM-**Zertifikat** und sein privater Schlüssel, für Mail über Microsoft 365, und ein optionales **Client-Secret**, das für die SSO-Anmeldung erhalten bleibt |

Anmeldedaten behalten nur, was ihre Auswahl braucht: SSH-Anmeldedaten halten nie Passwort und Schlüssel zugleich, das andere wird beim Speichern entfernt. Mit **In einen Schlüssel schreiben** im Schritt **Speicher** gibt es nur die Auswahlen mit Passwort, nicht **Privater Schlüssel**, **Keine Anmeldung** oder **Zertifikat**.

Die anderen Typen melden sich auf eine Weise an. Anmeldedaten vom Typ Benutzer und Passwort oder API haben nach dem Passwort den Schalter **Host und Port hinzufügen**, siehe [Host und Port einer Anmeldung](#host-and-port-of-a-login). Der Dialog nennt das LDAP-Bind-Passwort **Passwort**, das Token des AnsibleForms-Runners **Token** und den Typ einer Datenbank **Engine**.

---

## Adressen in Anmeldedaten

Ab 7.3.0 trägt eine Anmeldung, die auf einem Server funktioniert, diesen Server mit sich, sodass der Datensatz, der sie verwendet, nur die Anmeldedaten nennt:

| Datensatz | Was in seine Anmeldedaten verschoben wurde |
|---|---|
| Ein LDAP-Verzeichnis | Server, Port, TLS, Zertifikate und Bind-Konto, in `ldap`-Anmeldedaten namens `<directory>-ldap` |
| Ein SSO-Anbieter | Client-ID und Secret, Tenant oder Issuer sowie Umleitungs-URI, in `entraid`- oder `oidc`-Anmeldedaten namens `<provider>-sso` |
| Ein Runner | Adresse und TLS sowie Token oder Anmeldung, in Anmeldedaten seines Typs, `<runner>-token` oder `<runner>-login` |
| Ein Secret Store | Adresse und TLS sowie Token (`<store>-token`) oder CyberArk-AppID und Zertifikat (`<store>-appid`) |
| Ein Mail-Kanal | Server, Port und TLS, in seine `smtp`-Anmeldedaten oder neue namens `<channel>-smtp` |

Das Upgrade auf 7.3.0 nimmt diese Verschiebungen einmal vor. Ein Datensatz, der bereits Anmeldedaten nannte, behält sie und erhält eine Kopie davon, wenn ein anderer Datensatz dieselbe Anmeldung mit einem anderen Server verwendete. Im [Config-Seed](../seed/) deklarierte Datensätze bleiben so, wie der Seed sie hat. Die Anmeldedaten der Verbindungen und Anmeldungen können nur von einem Admin geändert werden, siehe [Wer Anmeldedaten ändern darf](../credentials.html#who-may-change-a-credential).

---

## Host und Port einer Anmeldung

Ab 7.6.0 können Anmeldedaten vom Typ Benutzer und Passwort oder API auch einen optionalen **Host** und **Port** halten: Im Schritt **Anmeldung** zeigt sie der Schalter **Host und Port hinzufügen** nach dem Passwort. Sie erreichen das Playbook und die Ausdrücke mit den Anmeldedaten, als `host` und `port`, neben `user` und `password`: über die `credentials` eines Formulars und [`fn.fnCredentials`](../expressions/credentials.html). Aus einem Secret Store gelesene Anmeldedaten behalten ihren eigenen Host und Port und übernehmen die des Secrets nur dort, wo sie leer sind. SSH- und Datenbank-Anmeldedaten hatten sie schon immer.

---

## Der private Schlüssel von SSH-Anmeldedaten

Ab 7.6.0 können sich SSH-Anmeldedaten mit einem privaten Schlüssel statt mit ihrem Passwort anmelden: **Anmelden mit** auf **Privater Schlüssel** fragt nach:

| Feld | Bedeutung |
|---|---|
| Privater Schlüssel | Der private PEM- oder OpenSSH-Schlüssel, mit dem sich das Playbook anmeldet. Verschlüsselt gespeichert, nie wieder angezeigt: leer gelassen, bleibt der gespeicherte. |
| Passphrase | Die Passphrase des Schlüssels, falls er eine hat. Verschlüsselt gespeichert. |

Sie melden sich mit dem einen oder dem anderen an, nie mit beidem: Beim Speichern entfernt ein Schlüssel das gespeicherte Passwort, und **Passwort** entfernt den gespeicherten Schlüssel samt Passphrase, wie die Seite der Anmeldedaten sagt. Die API gibt beide nie zurück, und die Job-Ausgabe maskiert sie.

Nennt ein Formular die Anmeldedaten in `ansibleCredentials`, schreibt der Runner den Schlüssel im Container, in dem das Playbook läuft, in eine private temporäre Datei (in einem eigenen Ordner, nur für ihren Benutzer lesbar) und übergibt sie dem Playbook als `ansible_ssh_private_key_file`. Ein Schlüssel mit Passphrase wird in einen nur für diesen Job gestarteten `ssh-agent` geladen, und die Datei wird entfernt, sobald er geladen ist. Datei und Agent verschwinden, wenn der Job endet, auch fehlgeschlagene oder abgebrochene, sodass kein Schlüssel zurückbleibt.

Die [EE-Images](../rte/images.html) haben `ssh-agent` und `ssh-add`; ein eigenes Image ohne sie lässt einen Job, dessen Schlüssel eine Passphrase hat, mit einer entsprechenden Meldung scheitern, die genau das nennt.

Die `credentials` eines Formulars, die SSH-Anmeldedaten nennen, übergeben dem Playbook den Schlüssel als `private_key` und seine Passphrase als `private_key_passphrase`. Im [Config-Seed](../seed/) ist der Schlüssel das `client_key` der Anmeldedaten und seine Passphrase `key_passphrase`.
