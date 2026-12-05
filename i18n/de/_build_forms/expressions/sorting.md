---
layout: default
title: Sortierung
parent: Ausdrücke
nav_order: 5
translated_from: 0194441d064058d6a4d9d607d1dd54bc279ecfd6
---

# Sortierung
{: .no_toc }

Arrays mit einem Sortierobjekt sortieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ein Array sortieren

Sortieren Sie ein Array aus einem Ausdruck, einer REST-API oder einer Datenbank mit einem Sortierobjekt:

```javascript
fn.fnSort(['a','b','z','q','c'],{'':{direction:'asc'}})

// output : sorts the flat array

// fn.fnSort(arrayinput,sort-object)
// - array, coming from expression or rest or database
// - sort-object : a sorting object to order the results
```

---

## Das Sortierobjekt

Die REST-Funktionen (`fn.fnRestBasic`, `fn.fnRestAdvanced`, `fn.fnRestJwt`, `fn.fnRestJwtSecure`) nehmen dieses Sortierobjekt als Argument. Jedes andere Ergebnis, etwa von `fn.fnJq` oder einem Dateizugriff, umschließen Sie mit `fn.fnSort`.

```javascript
// The sorting object can have multiple forms, for example :

'name' // will sort ascending on property name
['name','email'] // will first sort on name, then on email
{name:{direction:'desc'}} // will sort on name descending
{name:{ignoreCase:true}} // will sort on name ascending, ignoring case
['name',{email:{ignoreCase:true,direction:'asc'}}] // will sort on name first, then on email, ignoring case
{'':{}} // a special case for sorting a flat array which has no headername (properties)
{'':{direction:'desc'}} // sort a flat array descending
```
