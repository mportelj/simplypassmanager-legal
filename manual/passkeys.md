---
title: Passkeys
lang: es
translation_key: manual-passkeys
permalink: /manual/passkeys/
---

{% include language-switcher.html %}

# Passkeys

Una passkey es una credencial criptográfica vinculada a un servicio compatible.

## Configuración previa

Activa SimplyPassManager como proveedor de credenciales de Android desde **Ajustes > Proveedor de credenciales**.

## Crear una passkey

1. Inicia el proceso desde la configuración de seguridad del servicio.
2. Selecciona SimplyPassManager cuando Android muestre los proveedores disponibles.
3. Desbloquea la bóveda si se solicita.
4. Confirma la creación.

## Utilizar una passkey

Cuando un servicio solicite una passkey, Android mostrará las credenciales aplicables. Revisa el dominio y el usuario antes de seleccionar una.

## Eliminar o revocar

Eliminar una passkey de SPM no garantiza que el servicio externo elimine su registro público. Revócala también desde la seguridad de la cuenta externa.

## Recuperación

Conserva métodos alternativos: códigos de recuperación, correo, teléfono o un segundo dispositivo. Una passkey guardada en otro proveedor no se importa automáticamente a SPM.

## Seguridad

No apruebes solicitudes inesperadas. Una passkey protege frente a muchos ataques de suplantación, pero debes comprobar siempre el servicio que solicita acceso.

---

{{ "/manual/autorrelleno/" | relative_url }}

{{ "/manual/" | relative_url }}

{{ "/manual/totp/" | relative_url }}
