---
layout: default
title: Autenticación JWT
parent: Autenticación
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Autenticación JWT
{: .no_toc }

Que la API acepte los tokens OpenID Connect de tus usuarios
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cuándo usarla

Desde la 7.10.0, una integración que inicia la sesión de sus usuarios a través de un proveedor OpenID Connect puede
llamar a la API como cada uno de ellos.

Un [servidor MCP](../mcp/setup.html), un portal o un pipeline suele tener ya el token de acceso de su usuario: un JWT
firmado por el proveedor. Con un proveedor **Autenticación JWT**, la integración envía ese token tal cual, en una cabecera
`Authorization: Bearer <token>`, y cada lanzamiento, programación o lectura de un trabajo es del propio usuario:
auditado con su nombre y limitado por sus roles. No hay ninguna cuenta de servicio compartida, ni ningún
[token de API](../profile/api-token.html) que crear para cada usuario.

Un proveedor Autenticación JWT no inicia la sesión de nadie en la página de inicio de sesión: no tiene botón, ni
redirección, ni secreto de cliente. Para iniciar sesión en el navegador con el mismo proveedor, añade también un
proveedor [OIDC](oidc.html).

---

## Cómo se comprueba un token

Cada petición a la API prueba primero el token propio de AnsibleForms, y después los proveedores Autenticación JWT:

1. Un token de AnsibleForms (el de una sesión o un [token de API](../profile/api-token.html)) se comprueba como antes.
   Uno caducado o revocado se rechaza, y nunca se prueba contra un proveedor.
2. Solo se prueba un token firmado con un algoritmo asimétrico: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 o
   ES512. Un token firmado con un secreto compartido (HS256) o sin firma (`none`) se rechaza.
3. El claim `iss` del token elige los proveedores activados cuya **URL del emisor** es; una `/` final no cambia nada.
4. Las claves de firma vienen del documento de descubrimiento del proveedor, `<issuer>/.well-known/openid-configuration`,
   a través de su `jwks_uri`. Las claves se guardan en caché, y se vuelven a leer cuando un token nombra una clave que la
   caché no tiene (una rotación de claves).
5. Se verifican la firma, el emisor, la audiencia (`aud` debe contener la **Audiencia** del proveedor) y la caducidad,
   con 30 segundos de tolerancia para relojes que difieren.

A un token que ningún proveedor acepta se le responde `401 Unauthorized`, como a una petición sin token. El servidor
registra el motivo en el nivel debug, con el nombre del proveedor y nunca el token.

---

## Añadir el proveedor

Añade el proveedor en **Acceso > SSO**, con **Autenticación JWT** en el paso **Tipo** del asistente:

| Paso | Campo | Significado |
|---|---|---|
| Detalles | Nombre, Descripción | Un nombre único para el proveedor y una descripción opcional |
| Tipo | Proveedor | **Autenticación JWT**; se fija al crearlo y no cambia |
| Credenciales | URL del emisor | Obligatorio. El claim `iss` de los tokens, p. ej. `https://keycloak.example.com/realms/example` |
| Credenciales | Audiencia | Obligatorio. Un valor que debe contener el claim `aud` de los tokens; varios se separan con comas |
| Credenciales | Claim del usuario | El claim que nombra al usuario, p. ej. `email` o `preferred_username`. Vacío: `email` |
| Credenciales | Claim de grupos | El claim que lista los grupos del usuario, p. ej. `groups` o `realm_access.roles`. Vacío: sin grupos |
| Grupos | Filtro de grupo | Expresión regular; solo se conservan los grupos que coinciden. Vacío conserva todos los grupos |

Un nombre de claim con puntos lee dentro de un claim de tipo objeto: `realm_access.roles` es la lista `roles` del claim
`realm_access`. La URL del emisor debe usar HTTPS; HTTP sin cifrar solo se acepta para `localhost`. No debe contener
usuario, contraseña, query ni fragmento, y el `jwks_uri` de su documento de descubrimiento sigue la misma regla.

Se pueden activar varios proveedores Autenticación JWT a la vez, uno por emisor, o varios para un mismo emisor con
audiencias distintas: un token lo acepta el primero para el que es válido. El interruptor **Activado** de un proveedor
activa o desactiva sus tokens. Guardar un proveedor lo aplica de inmediato en ese servidor; los demás servidores de un
clúster lo leen en menos de un minuto.

---

## El usuario

El usuario de un token se resuelve como en un inicio de sesión [OIDC](oidc.html), así que se aplican los mismos roles y
bloqueos:

- El tipo del usuario es `oidc`, y el nombre de usuario es el valor del **Claim del usuario**: un token sin él se
  rechaza.
- Cada valor del **Claim de grupos** que pasa el **Filtro de grupo** se convierte en un grupo `oidc/<value>`.
- Los [roles](../config/roles.html) de config.yaml comparan esos grupos y `oidc/<username>`, como en un inicio de sesión
  OIDC.
- Un usuario cuyos roles ponen `allowLogin` a `false`, o al que un admin ha bloqueado en **Acceso > Usuarios**, se
  rechaza.
- El usuario aparece en **Acceso > Usuarios** tras su primera petición, con los grupos y roles de su token.

Los roles del usuario de un token se vuelven a resolver como mucho cada 30 segundos, así que un cambio de rol o un
bloqueo llega a la integración dentro de ese tiempo. Cada entrada de auditoría de una petición así nombra al usuario,
con `via: jwt` y el nombre del proveedor en su detalle. Como un token de API, un token de un proveedor se salta el
[aviso legal](../disclaimer.html), y no puede crear un token de API de AnsibleForms.

---

## Ejemplo con Keycloak

Este ejemplo acepta los tokens del realm `example` en `https://keycloak.example.com`, emitidos para el cliente
`ansibleforms-api`:

1. En Keycloak, añade un mapper **Audience** al client scope del cliente de la integración, con **Included Client
   Audience** `ansibleforms-api` y **Add to access token** activado.
2. Añade un mapper **Group Membership** con **Token Claim Name** `groups`, **Full group path** desactivado y **Add to
   access token** activado.
3. En AnsibleForms, añade un proveedor Autenticación JWT con el emisor `https://keycloak.example.com/realms/example`, la
   audiencia `ansibleforms-api`, el claim del usuario `preferred_username` y el claim de grupos `groups`.

La integración llama entonces a la API con el token de acceso del usuario:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Un rol concede el grupo de Keycloak `af-operators` como `oidc/af-operators`. Con el claim del usuario
`preferred_username`, un usuario tiene el mismo nombre de usuario a través de la API que con el inicio de sesión OIDC,
y el mismo registro en **Acceso > Usuarios**.
