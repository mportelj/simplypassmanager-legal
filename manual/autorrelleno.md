---
title: Autorrelleno
lang: es
translation_key: manual-autofill
permalink: /manual/autorrelleno/
---

{% include language-switcher.html %}

# Autorrelleno

SimplyPassManager puede completar formularios de acceso en aplicaciones y navegadores compatibles.

## Proveedor de autorrelleno de Android

1. Abre **Ajustes > Proveedor de autorrelleno**.
2. Pulsa **Configurar autorrelleno**.
3. Selecciona SimplyPassManager como proveedor de Android.
4. Regresa a SPM.

El proveedor de autorrelleno completa formularios tradicionales. El proveedor de credenciales gestiona además solicitudes modernas de contraseñas y passkeys. Conviene configurar ambos.

## Chrome

Chrome requiere seleccionar **Autocompletar utilizando otro servicio**. SPM consulta el estado de Chrome y muestra un aviso únicamente cuando falta ese paso.

## Microsoft Edge

Edge puede requerir una configuración adicional. Desde **Ajustes > Proveedor de autorrelleno**, pulsa **Configurar Edge** y lee el aviso antes de continuar. Algunas versiones pueden mostrar un diálogo que menciona incorrectamente a Chrome o no conservar la selección. Ese comportamiento pertenece a Edge.

## Usar una credencial

1. Abre el sitio o la aplicación.
2. Pulsa el campo de usuario o contraseña.
3. Revisa el dominio o la aplicación mostrados.
4. Selecciona la entrada correcta.
5. Desbloquea la bóveda si se solicita.

## Asociaciones

SPM compara el dominio o paquete de la aplicación con las asociaciones guardadas. Vincula únicamente destinos que reconozcas.

## Si no aparece una sugerencia

- Comprueba que SPM sigue seleccionado como proveedor.
- Desbloquea la bóveda.
- Revisa Chrome o Edge.
- Comprueba los dominios y aplicaciones vinculados.
- Cierra y vuelve a abrir el formulario.

---

{{ "/manual/entradas/" | relative_url }}

{{ "/manual/" | relative_url }}

{{ "/manual/passkeys/" | relative_url }}
