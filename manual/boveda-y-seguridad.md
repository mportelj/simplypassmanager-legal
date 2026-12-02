---
title: Bóveda y seguridad
lang: es
translation_key: manual-vault-security
permalink: /manual/boveda-y-seguridad/
---

{% include language-switcher.html %}

# Bóveda y seguridad

SimplyPassManager guarda las credenciales y otros datos de acceso dentro de una bóveda cifrada bajo el control del usuario.

## 1. Qué es la bóveda

La bóveda es el espacio protegido donde SimplyPassManager guarda:

- nombres de usuario;
- contraseñas y PIN;
- sitios web y dominios asociados;
- aplicaciones Android vinculadas;
- notas y campos personalizados;
- secretos TOTP;
- passkeys y sus datos asociados;
- categorías y favoritos;
- configuraciones necesarias para utilizar las credenciales.

La copia de trabajo de la bóveda se guarda en el almacenamiento privado de SimplyPassManager dentro del dispositivo.

Mientras la bóveda está bloqueada, su contenido no está disponible para la interfaz ni para el servicio de autorrelleno.

## 2. La contraseña maestra

La contraseña maestra es la llave principal de la bóveda.

SimplyPassManager la utiliza para obtener el material criptográfico necesario para cifrar o descifrar el contenido, pero:

- no conserva una copia legible;
- no puede mostrarla posteriormente;
- no puede enviarla por correo;
- no puede reconstruirla si se olvida;
- no dispone de una puerta trasera para abrir la bóveda.

> **Aviso esencial:** si olvidas la contraseña maestra y no puedes desbloquear la bóveda por otro medio autorizado, es posible que pierdas definitivamente el acceso a su contenido.

## 3. Elegir una contraseña maestra

Utiliza una contraseña que sea:

- larga;
- única;
- diferente de las contraseñas guardadas en la bóveda;
- difícil de adivinar;
- posible de conservar de forma segura.

No reutilices como contraseña maestra la contraseña de:

- tu correo electrónico;
- tu cuenta de Google;
- tu cuenta de Microsoft;
- una red social;
- una tienda;
- cualquier otra cuenta guardada en SPM.

No compartas la contraseña maestra ni la introduzcas en sitios web o aplicaciones externas.

## 4. Cómo se protege la bóveda

SimplyPassManager combina la contraseña maestra con un valor aleatorio y aplica una función de derivación de claves.

La clave resultante se utiliza para cifrar la información de la bóveda y comprobar su integridad.

La aplicación guarda los datos necesarios para realizar este proceso, pero no una copia legible de la contraseña maestra.

El cifrado protege el contenido almacenado, pero la seguridad completa también depende de:

- la fortaleza de la contraseña maestra;
- la protección del dispositivo;
- el bloqueo de pantalla de Android;
- las actualizaciones del sistema;
- las aplicaciones instaladas;
- las copias de seguridad;
- las decisiones del usuario.

## 5. Bloquear la bóveda

Puedes bloquear la bóveda inmediatamente desde el icono de bloqueo de la pantalla principal.

También puedes configurar el bloqueo automático desde **Ajustes**.

Cuando la bóveda se bloquea:

- las entradas dejan de estar visibles;
- el autorrelleno deja de tener acceso a las credenciales;
- las operaciones protegidas requieren una nueva autenticación;
- el usuario debe volver a desbloquear la bóveda.

Utiliza un tiempo de bloqueo automático adecuado al uso del dispositivo.

## 6. Desbloquear la bóveda

La bóveda puede desbloquearse con:

- la contraseña maestra;
- biometría fuerte, si está disponible y se ha configurado correctamente.

La contraseña maestra sigue siendo el método principal. La biometría facilita el acceso diario, pero no sustituye la necesidad de conservar la contraseña maestra.

## 7. Biometría

SimplyPassManager utiliza los mecanismos biométricos que proporciona Android.

La comprobación biométrica la realiza el sistema operativo. SimplyPassManager no recibe ni guarda:

- imágenes de huellas;
- imágenes del rostro;
- plantillas biométricas;
- copias de los datos biométricos originales.

Para activar la biometría:

1. Desbloquea la bóveda con la contraseña maestra.
2. Abre **Ajustes**.
3. Activa **Desbloqueo biométrico**.
4. Introduce la contraseña maestra cuando se solicite.
5. Completa la autenticación biométrica de Android.

## 8. Cambios en la biometría del dispositivo

Android puede invalidar el acceso biométrico protegido cuando:

- se añade una huella;
- se elimina una huella;
- cambia el método de bloqueo de pantalla;
- se restablece la configuración biométrica;
- el sistema considera que la clave protegida ya no es válida.

Si ocurre:

1. Desbloquea la bóveda con la contraseña maestra.
2. Abre **Ajustes**.
3. Desactiva y vuelve a activar el desbloqueo biométrico.
4. Completa nuevamente la autenticación de Android.

## 9. Bóveda local y copias

Conviene distinguir tres elementos:

### Bóveda local

Es la copia de trabajo guardada en el almacenamiento privado de SimplyPassManager.

Android puede eliminarla al:

- desinstalar la aplicación;
- borrar los datos de la aplicación;
- restablecer el dispositivo;
- producirse una pérdida o avería del teléfono.

### Copia local cifrada

Es un archivo creado por el usuario y guardado en una ubicación elegida.

El usuario debe conservar:

- el archivo;
- la contraseña utilizada para protegerlo;
- acceso a la carpeta o dispositivo donde se guardó.

### Copia cifrada en la nube

Es la copia que SPM mantiene en Google Drive o OneDrive cuando se configura uno de esos proveedores.

La cuenta externa, la conexión, la autorización y la disponibilidad del proveedor también influyen en el acceso a la copia.

## 10. Antes de desinstalar o cambiar de dispositivo

Antes de desinstalar SimplyPassManager, borrar sus datos o cambiar de teléfono:

1. Crea una copia cifrada reciente.
2. Comprueba su fecha y hora.
3. Confirma dónde está guardada.
4. Conserva la contraseña necesaria para restaurarla.
5. Verifica que puedes acceder a la cuenta de Google o Microsoft utilizada, si corresponde.
6. Conserva los métodos de recuperación de las cuentas importantes.

No desinstales la aplicación confiando únicamente en que una copia debería existir.

## 11. Qué no debes enviar a soporte

No envíes por correo ni mediante formularios públicos:

- la contraseña maestra;
- contraseñas reales;
- secretos TOTP;
- códigos de recuperación;
- claves privadas;
- tokens de autenticación;
- archivos de bóveda sin protección;
- capturas que muestren credenciales reales.

SimplyPassManager no necesita conocer esos datos para investigar un problema general.

## 12. Recomendaciones básicas

- Mantén Android actualizado.
- Utiliza un bloqueo de pantalla seguro.
- Evita instalar aplicaciones de fuentes desconocidas.
- Bloquea la bóveda cuando no la necesites.
- Conserva más de una copia cuando la información sea especialmente importante.
- Comprueba periódicamente la fecha de la última copia.
- Guarda los códigos de recuperación fuera de la bóveda cuando sea necesario.
- No apruebes solicitudes de acceso que no reconozcas.

---

[Volver a Primeros pasos]({{ "/manual/primeros-pasos/" | relative_url }})

[Volver al índice del manual]({{ "/manual/" | relative_url }})

[Siguiente: Entradas y contraseñas]({{ "/manual/entradas/" | relative_url }})
