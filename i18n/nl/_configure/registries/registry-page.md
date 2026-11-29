---
layout: default
title: "De pagina van een registry"
parent: Registries
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# De pagina van een registry
{: .no_toc }

De tabbladen, de runtime-omgevingen die haar noemen, en haar test
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabbladen

De pagina van een registry toont de stappen van haar dialoogvenster als tabbladen, plus de runtime-omgevingen die haar noemen:

| Tabblad | Wat het bevat |
|---|---|
| Details | De **Naam**, die de `registry` van een runtime-omgeving opgeeft, de **Beschrijving**, het **Adres** en **TLS-controle**, dan **Ingeschakeld** |
| Referenties | De **Inloggegevens** waarmee ze zich aanmeldt, een referentie uit Verbindingen > Inloggegevens van het type **Container-registry**, of geen voor een openbare registry |
| Gebruikt door | De runtime-omgevingen die ernaartoe gepusht worden, met het aantal op het tabblad, zie [Gebruikt door](#used-by) |

Elk tabblad heeft een eigen adres, zoals `/settings/registries/<id>/used-by`, zodat een link of een bladwijzer het opent. De zoekfunctie van de
titelregel filtert alle tabbladen tegelijk. Een registry die in een [git-repository](../repositories/config-as-code.html) wordt bewaard, toont die
repository bovenaan haar tabblad **Details**.

**Ingeschakeld** en **TLS-controle** zijn velden zoals de andere: ze markeren de pagina als gewijzigd en worden door **Opslaan** weggeschreven. Op
het tabblad **Referenties** maakt **Referentie toevoegen** een nieuwe referentie van het type **Container-registry** en kiest die. Een wachtwoord of
token wordt na het opslaan nooit meer getoond: wijzig het op de referentie.

---

## Gebruikt door

Het tabblad **Gebruikt door** toont de runtime-omgevingen van de Designer waarvan de `registry` deze registry noemt.

Een rij opent die runtime-omgeving in de Designer. Als er geen is, zegt het tabblad
**Geen runtime-omgeving wordt naar deze registry gepusht**. Zolang het er een toont, kan de registry niet worden verwijderd.

---

## Verbinding testen en Verwijderen

De knoppen rechtsboven werken op de registry zoals ze is opgeslagen.

**Verbinding testen** stuurt een verzoek naar de v2 API van de registry, `https://<host>/v2/`, met de gebruiker en het wachtwoord of token van haar referentie.
Aan een registry die om een token vraagt, wordt dat eerst met die aanmelding gevraagd. Zonder referentie volstaat een registry die
op haar API antwoordt. Het bericht zegt **&lt;name&gt; verbinding ok**, of waarom het mislukte: `the registry refused the login`, of
`the registry needs a login: choose its credential`. Met **TLS-controle** uit wordt het certificaat niet gecontroleerd.

**Verwijderen** vraagt eerst, verwijdert dan de registry en gaat terug naar de lijst. Het wordt geweigerd zolang een runtime-omgeving haar noemt,
en noemt elk ervan. Haar referentie blijft onder **Verbindingen > Inloggegevens**. Ernaast slaat **Opslaan** de tabbladen Details en Referenties op.
