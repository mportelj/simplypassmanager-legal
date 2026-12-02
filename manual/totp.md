---
title: Códigos TOTP y verificación en dos pasos
lang: es
translation_key: manual-totp
permalink: /manual/totp/
---

{% include language-switcher.html %}

# Códigos TOTP y verificación en dos pasos

Los códigos TOTP cambian periódicamente y se calculan a partir de un secreto compartido con el servicio.

## Añadir un TOTP

Puedes introducir manualmente el secreto compatible o escanear el código QR de configuración proporcionado por el servicio. Comprueba el nombre de la cuenta y el emisor antes de guardar.

## Utilizar el código

Abre la entrada y consulta el código temporal. También puede estar disponible durante un flujo compatible. Los códigos dependen de que la hora del dispositivo sea correcta.

## Recuperación

Guarda los códigos de recuperación que proporcione el servicio. No dependas únicamente del TOTP de la bóveda para recuperar una cuenta importante.

## Diferencia con SMS

TOTP y SMS son métodos distintos. Un código QR de passkey tampoco es necesariamente una configuración TOTP.

## Seguridad

No compartas el secreto TOTP ni códigos temporales. Si sospechas que se han expuesto, desactiva y configura de nuevo la verificación en dos pasos desde el servicio.

---

{{ "/manual/passkeys/" | relative_url }}

{{ "/manual/" | relative_url }}

{{ "/manual/copias-y-restauracion/" | relative_url }}
