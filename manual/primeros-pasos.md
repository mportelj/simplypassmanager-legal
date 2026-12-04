---
title: Primeros pasos con SimplyPassManager
lang: es
translation_key: manual-getting-started
permalink: /manual/primeros-pasos/
---

{% include language-switcher.html %}

# Primeros pasos con SimplyPassManager

Esta guía resume las primeras decisiones y configuraciones recomendadas para empezar a utilizar SimplyPassManager.

## 1. Antes de empezar

SimplyPassManager guarda contraseñas, passkeys, códigos TOTP y otros datos de acceso dentro de una bóveda cifrada.

La bóveda local es la copia de trabajo guardada en el almacenamiento privado de la aplicación.

> **Importante:** Android elimina los datos privados de una aplicación cuando se desinstala. Conserva una copia cifrada actualizada antes de desinstalar SimplyPassManager, borrar sus datos o cambiar de dispositivo.

## 2. Seleccionar el idioma
{% include manual-image.html
   src="/assets/manual/es/antes-de-crear-boveda.webp"
   alt="Aviso de seguridad antes de crear la bóveda"
   width="240px"
   position="right"
   margin="24px"
%}

Durante la configuración inicial:

1. Selecciona el idioma.
2. Pulsa **Continuar**.
3. Lee el aviso de seguridad.
4. Pulsa **He entendido. Continuar**.

El idioma puede modificarse posteriormente desde **Ajustes**.


## 3. Crear una bóveda

Si utilizas SimplyPassManager por primera vez:

1. Pulsa **Crear bóveda nueva**.
2. Introduce una contraseña maestra larga y única.
3. Repite la contraseña maestra.
4. Completa la creación de la bóveda.

También puedes recuperar una bóveda existente mediante una copia compatible de Google Drive, OneDrive o un archivo local.

## 4. Proteger la contraseña maestra

**La contraseña maestra es la llave principal de la bóveda.**

SimplyPassManager:

- no guarda una copia legible de la contraseña maestra;
- no puede mostrarla ni reconstruirla;
- no puede abrir la bóveda si se pierde la información necesaria para descifrarla.

**Utiliza una contraseña maestra larga, única y que puedas conservar de forma segura. ¡NO LA OLVIDES!** 

No confundas:

- la contraseña maestra de la bóveda;
- las contraseñas guardadas dentro de las entradas;
- la contraseña utilizada para proteger una copia local exportada.

## 5. Crear una copia cifrada

Después de crear la bóveda y añadir los primeros datos:

1. Abre **Ajustes**.
2. Configura Google Drive, OneDrive o crea una copia local cifrada.
3. Comprueba la fecha de la copia.
4. Conserva la contraseña necesaria para restaurarla.
5. Asegúrate de que sabes dónde encontrarla.

La existencia de una copia no garantiza por sí sola que puedas restaurarla. Debes conservar también la contraseña correcta y el acceso al lugar donde está guardada.

## 6. Configurar el proveedor de credenciales

![Métodos de autenticación compatibles con SimplyPassManager]({{ "/assets/manual/es/metodos-autenticacion.webp" | relative_url }})

El proveedor de credenciales responde a solicitudes de inicio de sesión realizadas expresamente por aplicaciones compatibles y permite ofrecer contraseñas y passkeys guardadas en SimplyPassManager.

Para configurarlo:

1. Abre **Ajustes** en SimplyPassManager.
2. Entra en **Proveedor de credenciales**.
3. Pulsa **Configurar o cambiar proveedor**.
4. Activa "SimplyPassManager Autorrelleno".
5. Regresa a la aplicación.

Activar este proveedor no entrega toda la bóveda a Android ni a otras aplicaciones. SimplyPassManager ofrece la credencial aplicable cuando se produce una solicitud compatible y autorizas su uso.

## 7. Configurar el proveedor de autorrelleno

El proveedor de autorrelleno reconoce y completa campos de formularios, como usuario y contraseña y determinados campos TOTP.

Para configurarlo:

1. Abre **Ajustes**.
2. Entra en **Proveedor de autorrelleno**.
3. Pulsa **Configurar autorrelleno**.
4. Selecciona "SimplyPassManager autorrelleno" como proveedor de Android.
5. Regresa a la aplicación.

El proveedor de credenciales y el proveedor de autorrelleno resuelven flujos diferentes. Para obtener la mayor compatibilidad, configura ambos.

## 8. Completar la configuración de Chrome

Chrome puede utilizar su propio gestor aunque SimplyPassManager esté seleccionado como proveedor de Android.

Si SimplyPassManager detecta que falta este paso, mostrará el aviso:

> **Completa la configuración de Chrome**

Pulsa **Configurar Chrome** y selecciona:

> **Autocompletar utilizando otro servicio**

Cuando Chrome ya esté configurado de esa forma, SimplyPassManager no mostrará el aviso.

## 9. Configuración de Microsoft Edge

Microsoft Edge puede requerir una configuración adicional.

Desde **Ajustes > Proveedor de autorrelleno**, pulsa **Configurar Edge**. SimplyPassManager mostrará una explicación antes de abrir el navegador.

Selecciona en Edge:

> **Autorrellenar utilizando otro servicio**

Edge puede mostrar un diálogo que menciona incorrectamente a Chrome. Ese diálogo pertenece a Edge, no a SimplyPassManager.

Si la opción no permanece activada después del reinicio:

- mantén Edge actualizado;
- vuelve a comprobar que SimplyPassManager sigue seleccionado como proveedor de Android;
- informa del problema mediante **Ayuda y comentarios** de Edge.

## 10. Crear la primera entrada
{% include manual-image.html
   src="/assets/manual/es/pantalla-principal.webp"
   alt="Pantalla principal de la bóveda de SimplyPassManager"
   width="240px"
   height="auto"
   position="right"
   margin="24px"
%}

En la pantalla principal:

1. Pulsa el botón **+**.
2. Escribe un título reconocible.
3. Añade el usuario o correo electrónico.
4. Introduce una contraseña o utiliza el generador.
5. Añade el sitio web relacionado.
6. Selecciona una categoría si lo deseas.
7. Guarda la entrada.

Puedes añadir posteriormente:

- códigos TOTP;
- passkeys;
- PIN;
- notas;
- campo personalizado;
- dominios adicionales;
- aplicaciones Android vinculadas.

## 11. Comprobar el autorrelleno

Para realizar una primera prueba:

1. Abre el sitio o la aplicación correspondiente.
2. Pulsa el campo de usuario o contraseña.
3. Selecciona la sugerencia de SimplyPassManager.
4. Desbloquea la bóveda si se solicita.
5. Comprueba el dominio o la aplicación antes de aceptar.
6. Selecciona la entrada correcta.

SimplyPassManager no debe rellenar credenciales en un destino que no reconozcas.

## 12. Lista de comprobación

Antes de empezar a utilizar la bóveda habitualmente, comprueba:

- [ ] Recuerdo o conservo de forma segura la contraseña maestra.
- [ ] He creado una copia cifrada reciente.
- [ ] Sé dónde está guardada la copia.
- [ ] Conozco la contraseña necesaria para restaurarla.
- [ ] SimplyPassManager está activado como proveedor de credenciales.
- [ ] SimplyPassManager está activado como proveedor de autorrelleno.
- [ ] He revisado la configuración de los navegadores que utilizo.
- [ ] He creado y probado una primera entrada.

---

[Volver al índice del manual]({{ "/manual/" | relative_url }})

[Siguiente: Bóveda y seguridad]({{ "/manual/boveda-y-seguridad/" | relative_url }})
