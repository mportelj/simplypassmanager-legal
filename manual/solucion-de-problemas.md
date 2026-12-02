---
title: Solución de problemas
lang: es
translation_key: manual-troubleshooting
permalink: /manual/solucion-de-problemas/
---

{% include language-switcher.html %}

# Solución de problemas

## No puedo desbloquear la bóveda

Comprueba el idioma del teclado, mayúsculas y espacios. Prueba la contraseña maestra completa. SPM no puede reconstruir una contraseña olvidada.

## El autorrelleno no aparece

Comprueba que SPM sea el proveedor de Android, que la bóveda esté desbloqueada y que el dominio o la aplicación estén vinculados. Revisa también la configuración de Chrome o Edge.

## Chrome no usa SPM

Selecciona **Autocompletar utilizando otro servicio** en Chrome. SPM muestra un aviso si detecta que falta este paso.

## Edge no conserva el cambio

Mantén Edge actualizado. Comprueba que SPM sigue siendo el proveedor de Android. Si la opción vuelve al gestor de Microsoft, informa desde **Ayuda y comentarios** de Edge.

## TOTP incorrecto

Activa la fecha y hora automáticas del dispositivo y revisa que el secreto corresponda a la cuenta correcta.

## La biometría dejó de funcionar

Desbloquea con la contraseña maestra y vuelve a activar la biometría desde Ajustes.

## No encuentro una copia

Revisa la cuenta, carpeta, proveedor y fecha. No borres la instalación actual hasta verificar una copia restaurable.

## Antes de solicitar ayuda

Anota versión de SPM, Android, dispositivo y pasos para reproducir el problema. No envíes contraseñas, TOTP, códigos de recuperación ni bóvedas sin protección.

---

{{ "/manual/copias-y-restauracion/" | relative_url }}

{{ "/manual/" | relative_url }}

{{ "/manual/" | relative_url }}
