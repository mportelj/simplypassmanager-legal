---
title: Política de privacidad de SimplyPassManager
lang: es
translation_key: privacy-policy
permalink: /privacy-policy/
---

{% include language-switcher.html %}

# Política de privacidad de SimplyPassManager

**Última actualización:** 29 de noviembre de 2026
## 1. Responsable

SimplyPassManager es una aplicación desarrollada y distribuida por:

**Responsable:** Manuel Portela Jelusich  
**Nombre del desarrollador:** SimplyPassManager  
**País:** España  
**Correo electrónico:** [simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)  
**Sitio web:** [Información legal y de privacidad de SimplyPassManager](https://mportelj.github.io/simplypassmanager-legal/)

En adelante, el responsable podrá denominarse «el desarrollador».

## 2. Alcance de esta política

Esta Política de privacidad explica cómo SimplyPassManager accede, utiliza, almacena y protege la información cuando una persona instala o utiliza la aplicación.

SimplyPassManager es un gestor de credenciales para Android. Su función principal consiste en permitir que la persona usuaria almacene y organice información de acceso dentro de una bóveda cifrada que permanece bajo su control.

Según el dispositivo, la versión de Android y las funciones activadas, SimplyPassManager puede gestionar:

- nombres de usuario;
- contraseñas y PIN;
- direcciones web y dominios;
- asociaciones con aplicaciones Android;
- notas y otros campos añadidos por la persona usuaria;
- categorías y favoritos;
- secretos y configuraciones de códigos TOTP;
- passkeys y sus metadatos asociados;
- configuraciones de seguridad;
- copias cifradas de la bóveda;
- información necesaria para importar, exportar, restaurar o sincronizar la bóveda.

Esta política se aplica a la aplicación SimplyPassManager y a la información tratada directamente por el desarrollador.

Los servicios externos que la persona usuaria decida conectar están sujetos también a sus propias condiciones y políticas de privacidad.

## 3. Principios generales

SimplyPassManager está diseñado conforme a los siguientes principios:

- almacenamiento local de la bóveda;
- cifrado de la información sensible;
- minimización del acceso a datos;
- uso opcional de servicios externos;
- control de la persona usuaria sobre las funciones conectadas;
- ausencia de publicidad;
- ausencia de venta de datos personales;
- ausencia de cuentas propias de SimplyPassManager;
- transparencia sobre las conexiones realizadas a servicios externos.

El desarrollador no dispone de un servidor propio que reciba o almacene el contenido de la bóveda.

El desarrollador no puede acceder a las contraseñas, secretos TOTP, passkeys, notas u otros datos guardados dentro de la bóveda.

## 4. Información almacenada localmente

La bóveda y las preferencias necesarias para el funcionamiento de SimplyPassManager se almacenan en el dispositivo.

La información guardada puede incluir:

- credenciales introducidas por la persona usuaria;
- nombres de usuario;
- contraseñas y PIN;
- direcciones web;
- identificadores de aplicaciones;
- notas;
- categorías;
- favoritos;
- secretos TOTP;
- passkeys y metadatos relacionados;
- preferencias de seguridad;
- estado y configuración de sincronización;
- información sobre copias de seguridad;
- ajustes de autorrelleno;
- ajustes del proveedor de credenciales;
- idioma y preferencias de funcionamiento.

Estos datos se utilizan exclusivamente para proporcionar las funciones solicitadas por la persona usuaria.

La información local permanece en el dispositivo salvo cuando la persona usuaria decide expresamente:

- exportarla;
- copiarla al portapapeles;
- compartirla;
- utilizarla para completar un formulario;
- comprobar una contraseña mediante un servicio externo;
- crear una copia;
- sincronizar una copia cifrada;
- utilizar una passkey o credencial en un servicio compatible.

## 5. Contraseña maestra y cifrado

La contraseña maestra se utiliza para proteger el acceso a la bóveda y derivar los elementos criptográficos necesarios para cifrar o descifrar su contenido.

SimplyPassManager no almacena la contraseña maestra en texto legible ni dispone de un sistema de recuperación que permita al desarrollador conocerla, mostrársela a la persona usuaria o reconstruirla si se pierde u olvida.

La aplicación utiliza mecanismos criptográficos para proteger la bóveda, las copias y determinada información de autenticación. Estos mecanismos incluyen, entre otros:

- derivación de claves mediante PBKDF2;
- cifrado autenticado mediante AES-GCM;
- almacenamiento protegido de claves mediante los mecanismos de Android;
- parámetros aleatorios necesarios para el cifrado;
- verificación de la integridad de la información cifrada.

La pérdida de la contraseña maestra puede impedir permanentemente el acceso a la bóveda y a las copias cifradas protegidas con ella.

La persona usuaria es responsable de:

- conservar la contraseña maestra;
- elegir una contraseña suficientemente resistente;
- no compartirla;
- mantener copias cifradas actualizadas;
- comprobar periódicamente que las copias pueden localizarse y restaurarse;
- conservar los medios alternativos de recuperación proporcionados por los servicios externos.

## 6. Autenticación biométrica

Cuando la persona usuaria activa el desbloqueo biométrico, SimplyPassManager utiliza los mecanismos de autenticación proporcionados por Android y por el hardware del dispositivo.

SimplyPassManager no recibe ni almacena:

- imágenes de huellas dactilares;
- imágenes faciales;
- plantillas biométricas;
- datos biométricos originales.

Android comunica a la aplicación el resultado del proceso de autenticación.

El material criptográfico utilizado para facilitar el desbloqueo se protege mediante los mecanismos de seguridad y almacenamiento de claves del sistema operativo.

La disponibilidad y seguridad de esta función dependen del dispositivo, de Android y del método de bloqueo configurado.

## 7. Autorrelleno

SimplyPassManager puede funcionar como servicio de autorrelleno de Android.

Para ofrecer credenciales relevantes, la aplicación puede recibir y analizar información contextual facilitada por Android, como:

- identificadores y tipos de campos;
- dominio o dirección del sitio web;
- identificador del paquete de la aplicación solicitante;
- estructura del formulario;
- indicaciones sobre usuario, contraseña u otros campos compatibles.

Esta información se utiliza para identificar entradas compatibles y mostrar sugerencias de autorrelleno.

SimplyPassManager no utiliza la información contextual del autorrelleno para:

- publicidad;
- elaboración de perfiles comerciales;
- seguimiento entre aplicaciones;
- venta de información;
- finalidades distintas de la prestación del servicio solicitado.

La persona usuaria debe comprobar el dominio, la aplicación y la entrada seleccionada antes de autorizar un autorrelleno.

La coincidencia entre una entrada y una aplicación o sitio web no constituye una garantía sobre la legitimidad o seguridad del servicio de destino.

## 8. Passkeys y proveedor de credenciales

SimplyPassManager puede actuar como proveedor de credenciales de Android para crear, guardar, consultar y utilizar passkeys en servicios compatibles.

Durante estas operaciones, la aplicación puede procesar:

- identificador del servicio solicitante;
- dominio o identificador de la parte de confianza;
- identificador de usuario facilitado por el servicio;
- identificador de la credencial;
- clave pública;
- material criptográfico privado protegido;
- nombre o etiqueta asociados;
- metadatos necesarios para localizar y utilizar la passkey.

La clave privada correspondiente a una passkey se conserva protegida dentro de la bóveda y no se envía al desarrollador.

Al utilizar una passkey, el servicio de destino recibe la respuesta criptográfica necesaria para verificar la autenticación. El servicio externo conserva la clave pública y los datos de cuenta conforme a su propia política.

Eliminar una passkey de SimplyPassManager no implica necesariamente que el servicio externo elimine automáticamente el registro asociado.

La revocación completa puede requerir eliminarla también desde la configuración de seguridad del servicio correspondiente.

## 9. Códigos TOTP

SimplyPassManager puede almacenar secretos TOTP y generar códigos temporales de verificación.

La configuración TOTP puede introducirse:

- manualmente;
- mediante un código compatible;
- mediante un código QR compatible con el formato `otpauth`.

El secreto TOTP se guarda dentro de la bóveda cifrada.

La generación del código se realiza en el dispositivo utilizando el secreto almacenado, la configuración correspondiente y la hora del sistema.

El desarrollador no recibe:

- el secreto TOTP;
- los códigos temporales generados;
- los códigos de recuperación;
- información sobre las cuentas en las que se utilizan.

La persona usuaria debe conservar los códigos de recuperación proporcionados por cada servicio.

La pérdida de la bóveda, de la contraseña maestra o del secreto TOTP puede impedir el acceso a la cuenta protegida.

## 10. Cámara y lectura de códigos QR

SimplyPassManager puede solicitar acceso a la cámara cuando la persona usuaria inicia una función que requiere escanear un código QR, por ejemplo, para importar una configuración TOTP compatible.

Las imágenes captadas para reconocer el código se procesan con la finalidad de interpretar su contenido.

SimplyPassManager no utiliza las imágenes para:

- publicidad;
- reconocimiento de identidad;
- seguimiento;
- elaboración de perfiles;
- venta de información.

La aplicación no conserva una fotografía del código QR una vez interpretado.

El permiso de cámara puede denegarse o revocarse desde los ajustes de Android. Si se deniega, las funciones de escaneo no estarán disponibles, pero la persona usuaria podrá seguir utilizando las funciones que no dependan de la cámara.

Los códigos QR relacionados con passkeys no contienen necesariamente una configuración TOTP y deben tratarse mediante el flujo de credenciales correspondiente.

## 11. Portapapeles

Cuando la persona usuaria copia un nombre de usuario, contraseña, código TOTP u otra información, SimplyPassManager coloca temporalmente ese contenido en el portapapeles de Android.

La aplicación puede intentar limpiar el contenido copiado después del periodo configurado o previsto por la función.

No obstante, el comportamiento efectivo del portapapeles depende de:

- Android;
- el fabricante del dispositivo;
- la configuración del teléfono;
- las aplicaciones instaladas;
- las funciones de sincronización entre dispositivos;
- las restricciones y permisos del sistema operativo.

Otras aplicaciones o componentes del sistema podrían acceder al contenido del portapapeles antes de que sea eliminado, conforme a sus permisos y al comportamiento del sistema operativo.

La persona usuaria debe utilizar las funciones de copia con precaución y evitar copiar información sensible cuando no sea necesario.

## 12. Copias de seguridad, importación y exportación

SimplyPassManager permite realizar operaciones como:

- crear copias cifradas;
- exportar la bóveda;
- restaurar una copia;
- importar datos compatibles;
- importar bases de datos KeePass compatibles;
- guardar archivos mediante el selector de documentos de Android;
- exportar datos en formatos identificados por la aplicación.

Cuando la persona usuaria exporta o guarda un archivo, decide su ubicación y es responsable de protegerlo.

Algunas exportaciones pueden ofrecer menor protección que la bóveda cifrada.

Cuando una exportación pueda contener información legible o menos protegida, SimplyPassManager puede mostrar una advertencia antes de continuar.

El desarrollador no recibe los archivos exportados o importados.

Los archivos pueden quedar accesibles para:

- el proveedor de almacenamiento elegido;
- la aplicación seleccionada para compartirlos;
- otras aplicaciones con acceso a la ubicación;
- cualquier persona con acceso al dispositivo o al destino elegido.

La existencia de una copia local o remota no garantiza por sí sola que pueda restaurarse. La persona usuaria debe conservar la contraseña necesaria, comprobar el estado de sincronización y verificar periódicamente el procedimiento de restauración.

## 13. Sincronización opcional con Google Drive

La conexión con Google Drive es opcional y solo se inicia cuando la persona usuaria la configura.

SimplyPassManager utiliza la autorización de Google para acceder al espacio necesario para gestionar la copia o sincronización solicitada.

La aplicación puede procesar:

- información técnica de autenticación;
- tokens de autorización;
- identificadores técnicos de archivos;
- metadatos necesarios para localizar y actualizar la copia;
- el archivo cifrado de la bóveda;
- estado, fecha y resultado de la sincronización.

El desarrollador no recibe la contraseña de la cuenta de Google.

SimplyPassManager utiliza el acceso concedido para:

- crear la copia correspondiente;
- localizarla;
- descargarla;
- actualizarla;
- restaurarla;
- eliminarla cuando la función y la autorización lo permitan.

SimplyPassManager no utiliza los datos de Google Drive para:

- publicidad;
- elaboración de perfiles;
- marketing;
- venta de información;
- seguimiento entre aplicaciones.

Los archivos almacenados en Google Drive están sujetos al tratamiento y a las condiciones de Google.

La persona usuaria puede desconectar Google Drive desde SimplyPassManager y puede gestionar o revocar las autorizaciones desde su Cuenta de Google.

Más información:

- [Política de privacidad de Google](https://policies.google.com/privacy?hl=es)
- [Información sobre privacidad y control de los datos en Google Drive](https://support.google.com/drive/answer/10375054?hl=en)

## 14. Sincronización opcional con Microsoft OneDrive

La conexión con Microsoft OneDrive es opcional y solo se inicia cuando la persona usuaria la configura.

SimplyPassManager utiliza los mecanismos de autenticación y autorización de Microsoft para acceder al almacenamiento necesario a través de Microsoft Graph.

La aplicación puede procesar:

- información técnica de autenticación;
- identificadores básicos de la cuenta necesarios para la sesión;
- tokens de autorización;
- identificadores y metadatos técnicos de archivos;
- el archivo cifrado de la bóveda;
- estado, fecha y resultado de la sincronización.

El desarrollador no recibe la contraseña de la cuenta Microsoft.

Los tokens necesarios para mantener la sesión o solicitar acceso al archivo se gestionan mediante las bibliotecas y mecanismos de autenticación de Microsoft utilizados por la aplicación.

SimplyPassManager utiliza el acceso concedido para:

- crear la copia correspondiente;
- localizarla;
- descargarla;
- actualizarla;
- restaurarla;
- eliminarla cuando la función y la autorización lo permitan.

SimplyPassManager no utiliza los datos de OneDrive para:

- publicidad;
- elaboración de perfiles;
- marketing;
- venta de información;
- seguimiento entre aplicaciones.

Los archivos almacenados en OneDrive están sujetos a las condiciones y políticas de Microsoft.

La persona usuaria puede desconectar OneDrive desde SimplyPassManager y puede gestionar o revocar las autorizaciones desde su cuenta Microsoft.

Más información:

- [Declaración de privacidad de Microsoft](https://www.microsoft.com/es-es/privacy/privacystatement)
- [Privacidad, seguridad y cumplimiento en OneDrive](https://learn.microsoft.com/es-es/sharepoint/onedrive-privacy-security-overview)

## 15. Comprobación de contraseñas comprometidas

SimplyPassManager puede permitir que la persona usuaria compruebe si una contraseña aparece en conjuntos conocidos de contraseñas expuestas.

Esta función utiliza el servicio Pwned Passwords de Have I Been Pwned.

La aplicación no envía la contraseña completa al servicio.

El proceso consiste en:

1. calcular en el dispositivo un resumen criptográfico SHA-1 de la contraseña;
2. enviar únicamente los cinco primeros caracteres del resumen;
3. recibir un conjunto de coincidencias posibles;
4. comparar localmente el resto del resumen;
5. mostrar el resultado a la persona usuaria.

El uso de SHA-1 en este proceso no tiene como finalidad cifrar ni almacenar la contraseña. Se utiliza para aplicar el protocolo de consulta por rangos del servicio.

El servicio externo puede recibir información técnica inherente a una conexión de Internet, como:

- dirección IP;
- encabezados de red;
- fecha y hora de la solicitud;
- agente identificativo de la aplicación.

Ese tratamiento corresponde al proveedor del servicio.

Más información:

- [Política de privacidad de Have I Been Pwned](https://haveibeenpwned.com/Privacy)

## 16. Notificaciones

SimplyPassManager puede solicitar permiso para mostrar notificaciones relacionadas con funciones de la aplicación, por ejemplo:

- estado o fallo de una sincronización;
- operaciones que requieren atención;
- avisos relacionados con cambios de credenciales;
- información operativa relevante.

La persona usuaria puede denegar o revocar este permiso desde los ajustes de Android.

SimplyPassManager no utiliza las notificaciones para publicidad comportamental.

## 17. Comunicaciones por correo electrónico

Cuando una persona contacta con el desarrollador mediante:

[simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)

pueden tratarse los siguientes datos:

- dirección de correo electrónico;
- nombre o alias utilizado;
- asunto;
- contenido del mensaje;
- archivos o capturas adjuntos;
- información técnica facilitada voluntariamente.

La finalidad es:

- responder a la consulta;
- investigar una incidencia;
- atender una solicitud de privacidad;
- mantener la comunicación relacionada con SimplyPassManager;
- conservar constancia de la gestión realizada cuando sea necesario.

Los mensajes se conservarán durante el tiempo necesario para gestionar la consulta y, cuando corresponda, acreditar su resolución o cumplir obligaciones legales.

No deben enviarse por correo:

- contraseñas;
- secretos TOTP;
- claves privadas;
- códigos de recuperación;
- archivos de bóveda sin protección;
- tokens de autenticación;
- capturas que muestren credenciales reales.

## 18. Publicidad, analítica y seguimiento

SimplyPassManager no muestra publicidad.

La versión actual de la aplicación no incorpora Firebase Analytics, Google Analytics, Firebase Crashlytics ni utiliza el identificador publicitario de Android.

SimplyPassManager no utiliza los datos de la bóveda para:

- publicidad;
- marketing directo;
- venta de información;
- perfiles comerciales;
- seguimiento entre aplicaciones;
- decisiones automatizadas con efectos jurídicos o equivalentes.

Los proveedores externos elegidos por la persona usuaria pueden tratar información técnica conforme a sus propias políticas.

## 19. Cuentas de usuario

SimplyPassManager no crea ni administra una cuenta propia de usuario.

Las cuentas de Google o Microsoft conectadas para sincronizar la bóveda son cuentas externas administradas por esos proveedores.

Eliminar SimplyPassManager, borrar la bóveda o desconectar la sincronización no elimina automáticamente la cuenta de Google o Microsoft.

La eliminación o revocación de una cuenta externa debe gestionarse mediante las herramientas del proveedor correspondiente.

## 20. Motivos del tratamiento

El tratamiento local de la información se realiza para proporcionar las funciones solicitadas por la persona usuaria al instalar y utilizar SimplyPassManager.

Las operaciones opcionales, como:

- activar la biometría;
- usar la cámara;
- conectar Google Drive;
- conectar OneDrive;
- comprobar contraseñas comprometidas;
- exportar o compartir archivos;
- copiar información al portapapeles;

se inician por decisión de la persona usuaria y pueden desactivarse, evitarse o revocarse mediante la aplicación, Android o el proveedor correspondiente.

Cuando la persona usuaria contacta por correo, la información facilitada se trata para atender la solicitud y mantener la comunicación necesaria.

## 21. Comunicación y compartición de datos

El desarrollador no vende ni alquila datos personales.

El contenido de la bóveda no se comparte con el desarrollador.

Pueden intervenir terceros cuando la persona usuaria activa una función que los requiere:

- Google, para autenticación y Google Drive;
- Microsoft, para autenticación, Microsoft Graph y OneDrive;
- Have I Been Pwned, para la comprobación opcional mediante prefijos de hashes;
- Android y el fabricante del dispositivo, para funciones del sistema;
- la aplicación o sitio web de destino, cuando la persona usuaria utiliza autorrelleno, passkeys o abre un enlace;
- la aplicación o proveedor elegido para exportar, compartir o guardar un archivo;
- el proveedor de correo, cuando la persona usuaria contacta con soporte;
- Google Play, para distribución, actualizaciones y funciones propias de la tienda.

Cada tercero actúa conforme a sus propias condiciones, políticas y responsabilidades.

## 22. Tratamiento internacional

Google, Microsoft, Have I Been Pwned, GitHub y otros proveedores pueden tratar información técnica o archivos en países distintos al de residencia de la persona usuaria.

La ubicación, las garantías aplicables y los mecanismos de transferencia dependen del proveedor, del tipo de cuenta y de la configuración del servicio.

La persona usuaria debe consultar la política del proveedor correspondiente para conocer los detalles de su tratamiento internacional.

## 23. Conservación de la información

### Información local

La bóveda y las preferencias permanecen en el dispositivo mientras la aplicación las conserve y la persona usuaria no:

- elimine entradas;
- restablezca o borre la bóveda;
- elimine los datos de la aplicación;
- desinstale la aplicación;
- utilice una función de eliminación disponible.

### Copias externas

Las copias de Google Drive o OneDrive permanecen en la cuenta externa hasta que sean eliminadas mediante SimplyPassManager, por la persona usuaria o por el proveedor correspondiente.

Desinstalar SimplyPassManager no elimina necesariamente las copias remotas.

### Archivos exportados

Los archivos exportados permanecen en la ubicación elegida hasta que la persona usuaria o el proveedor de almacenamiento los elimine.

### Datos de soporte

Los mensajes enviados al correo de soporte se conservarán durante el tiempo necesario para responder, investigar la incidencia y atender posibles obligaciones legales.

## 24. Eliminación y control de los datos

La persona usuaria mantiene el control sobre la bóveda y puede, según las funciones disponibles:

- eliminar entradas;
- eliminar passkeys almacenadas;
- modificar o eliminar configuraciones TOTP;
- borrar o restablecer la bóveda;
- exportar una copia;
- eliminar archivos exportados;
- desconectar Google Drive;
- desconectar OneDrive;
- revocar el acceso desde Google o Microsoft;
- borrar copias remotas;
- eliminar los datos de la aplicación desde Android;
- desinstalar SimplyPassManager.

La desinstalación puede eliminar la información local, pero no elimina automáticamente:

- copias remotas;
- archivos exportados;
- datos enviados a otras aplicaciones;
- registros conservados por servicios externos;
- cuentas de Google o Microsoft;
- passkeys registradas en el servicio de destino.

La persona usuaria debe revisar y eliminar esos elementos en cada proveedor cuando sea necesario.

## 25. Seguridad

SimplyPassManager aplica medidas técnicas destinadas a proteger la información, entre ellas:

- cifrado de la bóveda;
- derivación de claves;
- cifrado autenticado;
- bloqueo mediante contraseña maestra;
- integración opcional con autenticación biométrica;
- control de acceso mediante Android;
- copias cifradas;
- limpieza programada del portapapeles;
- uso de conexiones cifradas con servicios externos.

Ningún sistema puede garantizar una seguridad absoluta.

La protección depende también de:

- la fortaleza de la contraseña maestra;
- la seguridad del dispositivo;
- las actualizaciones de Android;
- el método de bloqueo del dispositivo;
- las aplicaciones instaladas;
- las cuentas externas;
- las copias disponibles;
- la actuación de la persona usuaria.

La persona usuaria debe conservar métodos de recuperación independientes para sus cuentas importantes.

## 26. Menores de edad

SimplyPassManager no está diseñado específicamente para menores.

La aplicación no tiene como finalidad recopilar datos de menores ni ofrecer publicidad dirigida.

Cuando la legislación aplicable exija autorización de padres, madres o tutores, el uso por una persona menor deberá realizarse con dicha autorización y supervisión.

## 27. Derechos de protección de datos

Cuando el desarrollador trate datos personales que permitan identificar a una persona, esta puede ejercer, cuando corresponda, los derechos reconocidos por la legislación aplicable:

- acceso;
- rectificación;
- supresión;
- oposición;
- limitación del tratamiento;
- portabilidad;
- derecho a no ser objeto de decisiones exclusivamente automatizadas que produzcan efectos jurídicos o similares.

Las solicitudes pueden enviarse a:

[simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)

La solicitud debe indicar claramente:

- el derecho que desea ejercerse;
- la información o comunicación afectada;
- los datos necesarios para comprobar razonablemente la identidad de la persona solicitante.

Dado que el desarrollador no tiene acceso a la bóveda ni administra cuentas propias de SimplyPassManager, puede no disponer de datos que permitan ejecutar desde sus sistemas una solicitud relativa al contenido local o a una cuenta externa.

La persona usuaria también puede presentar una reclamación ante la autoridad de control correspondiente.

En España puede consultar:

https://www.aepd.es/

## 28. Cambios en esta política

Esta Política de privacidad puede actualizarse para reflejar:

- cambios en SimplyPassManager;
- nuevas funciones;
- modificaciones en los servicios externos;
- cambios legales o regulatorios;
- mejoras de seguridad;
- aclaraciones sobre el tratamiento de datos.

La fecha de la última actualización se mostrará al principio del documento.

Cuando un cambio afecte de forma significativa al tratamiento de información, podrá comunicarse mediante:

- la aplicación;
- el sitio web;
- la ficha de Google Play;
- el correo electrónico, cuando corresponda;
- cualquier otro medio adecuado.

## 29. Contacto

Para consultas sobre esta Política de privacidad, SimplyPassManager o el tratamiento de información:

**Responsable:** Manuel Portela Jelusich  
**Correo electrónico:** [simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)  
**Sitio web:** [Información legal y de privacidad de SimplyPassManager](https://mportelj.github.io/simplypassmanager-legal/)
