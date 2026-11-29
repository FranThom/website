---
layout: default
title: De pagina Registries
parent: Registries
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# De pagina Registries
{: .no_toc }

De lijst met registries, de kolommen, en er een toevoegen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De lijst

De pagina onder **Verbindingen > Registries** toont elke registry met deze kolommen:

| Kolom | Betekenis |
|---|---|
| Ingeschakeld | Of builds en jobs haar mogen gebruiken, zie [Een registry uitschakelen](../registries.html#turning-a-registry-off) |
| Naam | Hoe een runtime-omgeving ernaar verwijst, met `registry: { name: <name> }` |
| Adres | Haar host, met haar poort en pad als die er zijn |
| Beschrijving | Waarvoor ze dient |

**Kolommen** voegt **Gebruikt door** toe, standaard uit: hoeveel runtime-omgevingen haar noemen (zie [Gebruikt door](registry-page.html#used-by)).
Geen enkele kolom toont een gebruiker of een wachtwoord: de aanmelding is die van haar referentie, onder **Verbindingen > Inloggegevens**.

---

## Een registry toevoegen

**Registry toevoegen** opent een dialoogvenster in drie stappen, zoals dat van een runner.

| Stap | Velden |
|---|---|
| Registry | **Naam** en **Beschrijving**. De naam is verplicht, en uniek |
| Verbinding | **Adres**, verplicht: `registry.example.com`, `ghcr.io/myorg`. **TLS-controle**, aan: zet haar uit voor een zelfondertekend certificaat |
| Referenties | **Inloggegevens**, optioneel: een referentie van het type **Container-registry**. Alleen die worden aangeboden; geen voor een openbare registry |

In de stap **Referenties** opent **Referentie toevoegen** het dialoogvenster van een nieuwe referentie van het type **Container-registry** (zie
[De pagina met inloggegevens](../credentials/list.html)) en kiest die zodra ze is opgeslagen, zodat een registry en haar aanmelding in één keer kunnen worden toegevoegd.
Die referentie vraagt een gebruiker en zijn **Wachtwoord of token**, en geen adres.

---

## Het rijmenu

Een rij opent de eigen pagina van de registry, en het menu biedt:

| Actie | Wat het doet |
|---|---|
| Bewerken | Opent haar pagina |
| Verbinding testen | Meldt zich aan bij de v2 API van de registry met de aanmelding van haar referentie, en zegt of het lukte |
| Inschakelen of Uitschakelen | Zet haar meteen aan of uit, wat van toepassing is |
| Verwijderen | Verwijdert de registry, na een bevestiging. Geweigerd zolang een runtime-omgeving haar noemt; haar referentie blijft |
