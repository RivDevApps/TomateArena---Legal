---
layout: default
title: "Política de Privacidad / Privacy Policy — TomateArena"
---

# Política de Privacidad / Privacy Policy — TomateArena

**Última actualización / Last updated:** 27 de diciembre de 2026 / December 27, 2026  
**Versión / Version:** 2.0  
**Se aplica a / Applies to:** TomateArena para Android, versión con multijugador y sin anuncios / TomateArena for Android, version with multiplayer and without ads

[Español](#espanol) · [English](#english) · [Eliminación de datos](#eliminacion-de-datos) · [Data deletion](#data-deletion) · [Aviso Legal / Legal Notice](aviso-legal.md) · [Términos de Servicio / Terms of Service](terminos-del-servicio.md)

*En caso de discrepancia entre las versiones española e inglesa, prevalece la versión en español, sin perjuicio de los derechos imperativos que te correspondan como consumidor. / In the event of discrepancy between the Spanish and English versions, the Spanish version prevails, without prejudice to your mandatory rights as a consumer.*

---

<a id="espanol"></a>

# ESPAÑOL (ES)

## Resumen rápido (no sustituye al texto completo)

- El modo sin conexión no envía datos de juego a nuestros servidores.
- El multijugador usa un identificador técnico aleatorio de tu dispositivo, un apodo que eliges, el código de la sala y datos técnicos de conexión (como tu dirección IP).
- No pedimos nombre real, correo, teléfono, contraseña ni creación de cuenta.
- Esta versión no muestra publicidad ni incluye herramientas de analítica propias.
- El recordatorio diario de racha es opcional y está desactivado por defecto.
- No vendemos tus datos.
- Puedes borrar tus datos en línea desde la propia Aplicación.
- La aplicación está dirigida a personas de 13 años o más.

## 1. Responsable del tratamiento

- **Responsable (en adelante, el "Titular"):** Pablo Rivero Galvín, persona física, que actúa bajo el nombre comercial **RivDevApps**.
- **Correo electrónico de contacto (privacidad y derechos):** [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com)
- **Delegado de Protección de Datos:** no se ha designado, al no ser obligatorio conforme al artículo 37 del RGPD. Toda cuestión puede dirigirse al correo anterior.

Esta política se refiere a la aplicación móvil **TomateArena** (en adelante, "la Aplicación" o "el Juego"), disponible actualmente para Android.

## 2. Normativa aplicable

Reglamento (UE) 2016/679, General de Protección de Datos (RGPD), y Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD).

## 3. Qué datos tratamos y de dónde proceden

Aplicamos el principio de minimización (art. 5.1.c RGPD). No exigimos nombre real, correo electrónico, teléfono, dirección postal, contraseña, ni credenciales de redes sociales, y no existe registro de cuentas. Los datos proceden del propio usuario o de su dispositivo.

### 3.1 Modo sin conexión (contra la IA)

Las partidas contra la IA se ejecutan en tu dispositivo. Los datos de juego, estadísticas, rachas y ajustes no se envían a nuestros servidores.

### 3.2 Modo multijugador

Para jugar en línea se tratan los siguientes datos:

- **Identificador técnico de dispositivo (UUID):** un identificador aleatorio (UUID v4) que la Aplicación genera y guarda en tu dispositivo la primera vez que usas el Multijugador, después de que aceptes los Términos de Servicio. A partir de entonces, la Aplicación se conecta al servidor cuando abres la pantalla de Multijugador, incluso antes de crear o unirte a una sala, y también al arrancar si quedó una partida sin terminar, para intentar recuperarla. La conexión se cierra al salir de esa pantalla, salvo que dejes a medias una partida de la que eres anfitrión: en ese caso continúa hasta que termine, para no cortársela a los demás. Al conectarse le envía este identificador (junto con tu dirección IP, que el servidor recibe inevitablemente) para autenticarte sin cuenta ni contraseña. El servidor (Nakama) crea un registro interno con un identificador interno de usuario distinto, un nombre de usuario técnico generado automáticamente de forma aleatoria, fechas de creación/actualización y el vínculo con tu UUID. Los demás campos habituales de Nakama (correo, nombre visible, avatar, etc.) permanecen vacíos. Al poder distinguir o vincular la actividad de una misma instalación, este identificador es un **dato personal seudonimizado**, no un dato anónimo. **Ten en cuenta que el UUID funciona como tu "llave" de acceso al registro en línea:** quien lo conozca podría autenticarse como tu instalación, así que no lo publiques; compártelo solo con nosotros si ejerces tus derechos (apartado 8).
- **Apodo:** el apodo que escribes al crear o unirte a una sala (longitud limitada). Es lo único que se te pide como dato propio. Lo ven los demás jugadores de la sala. Puedes elegir uno distinto cada vez, no tiene por qué ser tu nombre real y te pedimos que no uses datos que te identifiquen. La Aplicación guarda localmente tu último apodo para sugerírtelo la próxima vez; puedes cambiarlo libremente.
- **Filtro automático de contenido:** el servidor comprueba automáticamente el apodo y el código de sala personalizado frente a listas de términos no permitidos (español e inglés) para impedir contenido ofensivo. También rechaza los apodos que no se ven o que se confunden con el de otro jugador de la sala. La comprobación se hace al introducir el texto; si se rechaza, se te pide otro y el texto rechazado no se guarda ni se registra. Es un proceso automatizado que solo rechaza un texto concreto; no elabora perfiles ni produce efectos jurídicos sobre ti.
- **Reportes de contenido o de usuarios:** si pulsas "Reportar" en la Aplicación, se abre tu aplicación de correo con un mensaje preparado para [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com). Incluye el motivo que elijas, el apodo reportado, el identificador seudónimo del jugador reportado y de la partida, la fecha y hora, la versión de la Aplicación y el texto que añadas. Si no tienes aplicación de correo, el reporte se copia en el portapapeles para que puedas pegarlo. No se envía nada hasta que tú pulses enviar; al hacerlo, recibiremos también tu dirección de correo, que usaremos para acusar recibo y comunicarte la decisión.
- **Código de sala:** el código que elige el creador o genera la Aplicación. Es un código de acceso, no una clave de seguridad robusta: compártelo solo con quien quieras que entre. Se mantiene en la memoria del servidor mientras la sala está abierta.
- **Enlace para compartir la sala (opcional):** si pulsas "Compartir", la Aplicación abre el menú de compartir de tu dispositivo con un mensaje que contiene el código y un enlace a la sala. Tú eliges la aplicación y el destinatario; la Aplicación no accede a tus contactos ni sabe con quién lo compartes, y el mensaje no incluye tu apodo ni tus identificadores. La aplicación que elijas (por ejemplo, WhatsApp) trata el mensaje conforme a su propia política. El enlace abre una página alojada en GitHub Pages (apartado 3.9), sin cookies ni analítica. El enlace lleva el código y una parte del identificador aleatorio de la sala, que no identifica a ninguna persona y evita entrar en otra sala que use después el mismo código. Ambos van en una parte del enlace que el navegador no envía a GitHub. El enlace solo sirve mientras la sala está abierta: al abrirlo, la Aplicación lo comprueba con el servidor, una vez aceptados los Términos.
- **Expulsión de jugadores:** el anfitrión puede expulsar a un jugador de su sala. El servidor recuerda en memoria su identificador seudónimo para que no vuelva a entrar en ella, y lo olvida al cerrarse la sala.
- **Identificador seudónimo de jugador en la sala:** los demás jugadores de tu sala reciben tu identificador interno de usuario junto a tu apodo, para gestionar asientos, turnos y reconexiones.
- **Datos de partida:** las acciones de juego y los resultados (puestos, puntuaciones y cartas finales) se retransmiten entre los jugadores de la sala a través del servidor. En el multijugador, **el dispositivo del anfitrión de la sala ejecuta la lógica de la partida** y, por tanto, recibe las acciones, apodos e identificadores de los demás jugadores. Para poder reanudar una partida si la aplicación del anfitrión se cierra inesperadamente, ese dispositivo guarda localmente una copia del estado de la partida y la correspondencia entre asientos, apodos e identificadores. Al ejecutar la lógica de la partida, el dispositivo del anfitrión tiene técnicamente acceso al estado completo de la partida, incluidas las cartas de los demás jugadores. El anfitrión no debe usar esa información en su ventaja ni para ningún otro fin.
- **Datos técnicos de conexión:** dirección IP, tipo y versión del software cliente que envía la petición, marcas de tiempo, versión (número de compilación) de la Aplicación, identificadores de usuario, sala y partida, y eventos de funcionamiento y errores. Los registros de la red de Railway guardan, de cada petición, la dirección IP, la fecha, la ruta solicitada, el resultado y el software cliente, además de las consultas DNS y las conexiones de red del servidor. Entre los datos que Railway documenta en esos registros no figura el contenido de las peticiones, que es donde viajan el apodo, el código de sala y el UUID. Los registros propios del servidor se limitan a eventos de funcionamiento y errores y no incluyen direcciones IP ni apodos. Solo incluyen identificadores técnicos (el interno de usuario y el de la conexión) cuando el servidor cierra una conexión por enviar demasiados mensajes o porque el dispositivo ha dejado de recibirlos. La IP y el identificador de usuario se usan también en memoria para limitar peticiones abusivas (límite de velocidad), y esos contadores se descartan automáticamente en menos de una hora. Además, mientras una sala está abierta, el servidor recuerda en memoria la IP desde la que se creó, para limitar cuántas salas se abren desde una misma conexión.
- **Datos para la reconexión:** si pierdes la conexión, el servidor reserva tu plaza durante un máximo aproximado de 5 minutos para que puedas volver. La Aplicación guarda localmente el identificador de la sala activa, tu apodo y el código para reconectar; se borran al salir de la sala.

No existe chat de texto libre entre jugadores. El único texto escrito por ti que ven los demás jugadores de la sala es tu apodo.

### 3.3 Datos guardados en tu dispositivo

La Aplicación guarda localmente, mediante el almacenamiento local de la aplicación (por ejemplo, `shared_preferences`), entre otros: el UUID del dispositivo; tu aceptación de los Términos para usar el multijugador; tu último apodo; los datos de la sala activa; idioma; preferencias de audio (música y efectos, y volúmenes); modo oscuro; velocidad de animaciones; confirmación de jugadas; ajuste del recordatorio de racha; **estadísticas** (cuántas veces has quedado en cada puesto, por separado en local y en línea); **racha** (racha actual, récord y fecha de la última victoria); y el estado serializado de una partida en línea arbitrada por ese dispositivo.

Estos datos **no se envían a nuestros servidores** por el mero hecho de estar guardados localmente (salvo, durante el uso del multijugador, el UUID y el apodo según se describe arriba). Se conservan hasta que los cambies, desinstales la Aplicación o borres sus datos. La Aplicación desactiva la copia de seguridad automática de Android y, desde Android 12, excluye sus datos de la transferencia directa entre móviles: no se incluyen en copias en tu cuenta de Google ni se restauran en otro dispositivo, por lo que, si cambias de móvil o desinstalas la Aplicación, se pierden.

### 3.4 Notificaciones locales (opcionales)

El recordatorio diario de racha **está desactivado por defecto**. Solo si lo activas en Opciones (y, en Android 13 o superior, concedes el permiso de notificaciones), la Aplicación programa en tu dispositivo recordatorios diarios para un máximo de siete días, aproximadamente a las 19:00 (hora local), para mantener o empezar tu racha de victorias. Se vuelven a calcular cada vez que abres la Aplicación; si no la abres en siete días, dejan de llegar. Si retiras el permiso de notificaciones en el sistema, el recordatorio se desactiva al volver a la Aplicación. Los avisos se conservan al reiniciar el dispositivo. Se generan y programan íntegramente en el dispositivo (usando la zona horaria del sistema), sin tokens de notificación ni envío de datos a servidores remotos. Puedes desactivarlo en Opciones o en los ajustes del sistema en cualquier momento; la Aplicación funciona igual sin él.

### 3.5 Publicidad

Esta versión no muestra anuncios, no solicita anuncios a Google AdMob y no usa el identificador de publicidad. Si una versión futura los incorpora, actualizaremos antes esta política y pediremos los consentimientos que exija la ley.

### 3.6 Google Play y sistema operativo

- **Actualizaciones:** la Aplicación usa la API de actualizaciones in-app de Google Play para comprobar si hay versiones nuevas y, en actualizaciones críticas, exigirlas. Ese intercambio lo realiza Google Play, que puede tratar tu cuenta, tu dirección IP y datos del dispositivo como responsable independiente.
- **Informes de fallos y estadísticas de tienda:** si tienes activada esa opción en tu dispositivo, Google Play puede facilitarnos informes de fallos y rendimiento (versión de la Aplicación y de Android, modelo de dispositivo, país y detalle técnico del error), sin tu nombre ni tu cuenta. También vemos estadísticas agregadas de instalación y las reseñas públicas. No integramos servicios propios de analítica ni de informes de errores.

### 3.7 Datos que no recogemos

No recogemos a través de la Aplicación: nombre real, correo, teléfono, contactos, fotos, micrófono, cámara, ubicación precisa (GPS), datos de pago ni datos sensibles (art. 9 RGPD). Solo recibimos tu dirección de correo si nos escribes o envías un reporte (apartados 3.2 y 8); nuestro buzón es de Gmail, un servicio de Google. No utilizamos analítica propia ni SDK de seguimiento o publicidad. No tomamos decisiones automatizadas con efectos jurídicos ni elaboramos perfiles sobre ti.

### 3.8 ¿Es obligatorio facilitar los datos?

Para el multijugador es necesario el identificador técnico, el apodo y los datos técnicos de conexión; sin ellos no podrás jugar en línea. El modo sin conexión funciona sin enviar esos datos.

### 3.9 Documentos legales alojados en GitHub Pages

Estos documentos se alojan en GitHub Pages, un servicio de GitHub (GitHub, Inc. y GitHub B.V.). Si los abres desde la Aplicación o un navegador, GitHub registra y conserva tu dirección IP por motivos de seguridad y puede tratar otros datos técnicos del navegador y del dispositivo, conforme a [su política](https://docs.github.com/es/site-policy/privacy-policies/github-general-privacy-statement).

## 4. Finalidades y bases jurídicas

| Tratamiento | Finalidad | Base jurídica |
| --- | --- | --- |
| UUID, identificador interno, apodo, código de sala, datos de partida | Prestar el multijugador: autenticar, crear/unir salas, retransmitir la partida, reconectar | Ejecución del contrato (art. 6.1.b RGPD) |
| IP, registros del servidor, límites de velocidad, bloqueos | Seguridad, prevención de abusos, protección frente a ataques (DDoS), resolución de incidencias, aplicación de los Términos | Interés legítimo (art. 6.1.f RGPD) |
| Versión de la Aplicación (comprobación de la versión mínima) | Evitar que versiones incompatibles o inseguras usen el servidor | Interés legítimo (art. 6.1.f RGPD) |
| Eliminación automática de registros de usuario inactivos | Limitación del plazo de conservación y minimización | Interés legítimo (art. 6.1.f RGPD) |
| Atención de derechos y obligaciones legales | Cumplimiento normativo | Obligación legal (art. 6.1.c RGPD) |
| Filtro automático de apodos y códigos de sala | Prevenir contenido ofensivo o ilícito y proteger a los demás jugadores | Interés legítimo (art. 6.1.f RGPD) |
| Reportes de contenido o de usuarios | Atender avisos, moderar, adoptar medidas y proteger a los demás jugadores | Interés legítimo (art. 6.1.f RGPD) |

**Datos que solo están en tu dispositivo:** las estadísticas, las rachas, los ajustes y el recordatorio diario se guardan y funcionan únicamente en tu dispositivo. El Titular no los recibe ni puede acceder a ellos, por lo que no figuran en esta tabla. Se describen en los apartados 3.3 y 3.4 para que sepas qué guarda la Aplicación.

**Sobre el interés legítimo:** los intereses que perseguimos son mantener el servicio multijugador seguro y compatible, evitar abusos y contenido ofensivo, y limitar la conservación de datos. Los datos tratados son mínimos y seudonimizados, y puedes oponerte según el apartado 8. Si lo deseas, puedes solicitar información sobre la ponderación realizada.

## 5. Destinatarios y encargados del tratamiento

- **Otros jugadores de tu sala:** apodo, identificador seudónimo y datos de partida. El anfitrión de la sala recibe y procesa además las acciones de los demás.
- **Railway** (Railway Corporation): proveedor de infraestructura en la nube que aloja el servidor Nakama y la base de datos PostgreSQL. Actúa como encargado del tratamiento. Región de alojamiento: UE Oeste (Ámsterdam, Países Bajos). Al ser Railway Corporation una entidad estadounidense, pueden producirse accesos desde fuera del EEE (ver apartado 6).
- **Nakama:** software de servidor de código abierto que el Titular ejecuta en su propia instancia (no se utiliza el servicio alojado de Heroic Labs, su desarrollador, que no recibe tus datos).
- **Google** (Google Play y Gmail): distribución, actualizaciones, informes técnicos y correo.
- **GitHub** (GitHub, Inc. y GitHub B.V.; alojamiento de estos documentos): ver apartado 3.9.
- **Autoridades y tribunales**, cuando exista obligación legal.

No vendemos, alquilamos ni cedemos tus datos a intermediarios de datos (data brokers).

## 6. Transferencias internacionales

Railway, Google, GitHub y algunos de sus subencargados pueden tratar datos fuera del Espacio Económico Europeo, incluyendo Estados Unidos. Cuando ocurre, se apoya en un mecanismo válido del RGPD: decisión de adecuación (por ejemplo, el Marco de Privacidad de Datos UE–EE. UU. para entidades certificadas), Cláusulas Contractuales Tipo de la Comisión Europea u otra garantía reconocida. La relación con Railway se rige por su acuerdo de tratamiento de datos (DPA), que prevé esas garantías. Aunque el servidor se aloja en la UE, Railway puede tratar datos en Estados Unidos. Puedes solicitar información sobre las garantías aplicadas escribiendo a [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com).

## 7. Plazos de conservación

| Datos | Plazo |
| --- | --- |
| Datos de la sala y de la partida en memoria del servidor (código, apodos, identificadores, plazas reservadas y jugadores expulsados) | Mientras la sala esté abierta: se cierra tras unos 20 minutos de espera sin actividad y, como máximo, a las 4 horas; se pierden también si el servidor se detiene. Las plazas de jugadores desconectados se reservan un máximo aproximado de 5 minutos (3 para el anfitrión en la sala de espera). |
| Contadores de límite de velocidad (IP e identificador de usuario) | En memoria, descartados automáticamente en menos de una hora. |
| IP desde la que se creó una sala | En memoria, mientras la sala esté abierta (4 horas como máximo). |
| Registro interno de usuario (identificador interno, nombre técnico, UUID) | Hasta que solicites su supresión o hasta 30 días sin conectarte al multijugador (contados desde tu última conexión en línea), lo que ocurra primero. El servidor se detiene cuando nadie juega, así que el borrado se hace al ponerse de nuevo en marcha si el plazo se cumplió mientras estaba parado. |
| Registros del servidor y de seguridad (pueden incluir IP, identificadores y eventos) | 3 días, el plazo del plan actual de Railway (Free). Después se eliminan automáticamente; no los exportamos a otros sistemas. Si cambia el plan y con él el plazo, actualizaremos antes esta política. |
| Copias de seguridad de la base de datos | No hay copias periódicas programadas. Railway puede crear alguna copia puntual, por ejemplo antes de aplicar un parche de seguridad; en ese caso, el Titular la elimina en un máximo de 30 días desde su creación. Si se programasen copias periódicas, antes indicaríamos aquí su plazo. |
| Datos locales en tu dispositivo (ajustes, estadísticas, rachas, UUID, último apodo, estado de partida del anfitrión) | Hasta que los modifiques, desinstales la app o borres sus datos; el estado de una partida del anfitrión se elimina al finalizar la partida, al cerrarse la sala o, como muy tarde, al abrir la Aplicación cuando ya no hay una sala activa. |
| Datos tratados por Google (Google Play) | Según las políticas de retención de Google. |
| Solicitudes de derechos y su resolución | Mientras puedan derivarse responsabilidades, bloqueados conforme a la ley. |
| Reportes recibidos por correo | El tiempo necesario para tramitarlos y, como máximo, 3 meses desde su resolución, salvo que se necesiten para reclamaciones o por obligación legal. |
| Cuentas bloqueadas por incumplimiento (identificador interno, nombre técnico, UUID y fecha del bloqueo) | Mientras dure la medida, sin aplicarse la eliminación automática por inactividad, por interés legítimo en la seguridad del servicio y para evitar su elusión. Se eliminan al levantarse el bloqueo. Si pides su supresión por correo mientras el bloqueo esté vigente, podremos conservarlas durante ese tiempo, comunicándotelo, en la medida permitida por el RGPD. |

## 8. Tus derechos

Puedes ejercer los derechos de **acceso, rectificación, supresión, limitación, oposición, portabilidad** y **retirada del consentimiento** (sin afectar a la licitud del tratamiento anterior). También tienes derecho a no ser objeto de decisiones automatizadas con efectos jurídicos (no las realizamos). Cuando el tratamiento se base en el interés legítimo, puedes oponerte por motivos relacionados con tu situación particular.

**Cómo ejercerlos:** escribe a [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com) indicando el derecho que ejerces. Como no tenemos cuentas, para localizar tus registros necesitaremos el **UUID de tu dispositivo** (lo encontrarás en **Opciones → Mis datos en línea**, con un botón para copiarlo) y, si hubiera dudas razonables sobre tu identidad, información adicional para verificarla. Envíalo únicamente en tu solicitud y no lo publiques en ningún otro sitio (ver apartado 3.2). Responderemos en el plazo máximo de **un mes** (prorrogable dos meses más en casos complejos, con aviso).

Puedes ejercer el derecho de supresión sobre tus datos en línea directamente desde **Opciones → Mis datos en línea → Borrar mis datos en línea**, que elimina del servidor tu registro de usuario y las salas que lideres, y borra de tu dispositivo el identificador, el apodo, los datos de la sala activa y tu aceptación de los Términos para el multijugador (si vuelves a jugar en línea, te la pediremos de nuevo). No borra tus estadísticas, rachas ni ajustes locales, que puedes eliminar desinstalando la Aplicación o borrando sus datos desde los ajustes del sistema. Consulta el apartado 8.1.

<a id="eliminacion-de-datos"></a>

### 8.1 Eliminación de datos: cómo solicitar el borrado

Esta sección explica cómo pedir la eliminación de los datos que TomateArena (de RivDevApps, Pablo Rivero Galvín) trata en el servidor.

**Opción 1 — Desde la app (inmediata):** Opciones → Mis datos en línea → Borrar mis datos en línea. Si tu acceso al multijugador está bloqueado, usa la opción 2.

**Opción 2 — Por correo, sin abrir la app:** escribe a [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com) con el asunto "Eliminar mis datos" e indica el ID de dispositivo (se muestra en Opciones → Mis datos en línea). Ejecutaremos el borrado y te lo confirmaremos en un máximo de un mes. Si conservas la Aplicación instalada y vuelves a abrir el Multijugador, se creará un registro nuevo con el mismo identificador; para evitarlo, desinstálala o borra también tus datos desde la app.

| Dato | Qué ocurre | Plazo |
| --- | --- | --- |
| Registro de usuario en el servidor (ID interno, nombre técnico, UUID) | Se elimina | Inmediato (app) o hasta un mes (correo) |
| Sala abierta que lideras | Se cierra | Inmediato (app); por correo, se cierra sola en los plazos del apartado 7 |
| Datos del multijugador en tu dispositivo (UUID, apodo, sala activa, estado de partida y aceptación de los Términos) | Se eliminan (solo desde la app) | Inmediato |
| Registros técnicos del servidor (pueden incluir IP) | No se borran a mano; caducan solos | 3 días (apartado 7) |
| Estadísticas, rachas y ajustes locales | No se tocan; solo existen en tu dispositivo | Al desinstalar la app |
| Copia de tu solicitud y de nuestra respuesta | Se conserva bloqueada por obligación legal | Plazos legales |

Si ya desinstalaste la app y perdiste el ID de dispositivo, no podemos identificar tu registro, porque no conservamos ningún otro dato que lo vincule contigo. En ese caso se elimina automáticamente a los 30 días de inactividad.

Si consideras que no hemos tratado tus datos correctamente, puedes presentar una reclamación ante la **Agencia Española de Protección de Datos** ([www.aepd.es](https://www.aepd.es)) o ante la autoridad de control de tu país de residencia.

## 9. Seguridad

Aplicamos medidas técnicas y organizativas razonables según el riesgo (art. 32 RGPD), entre ellas: cifrado en tránsito (HTTPS/WSS) entre la Aplicación y el servidor; validación de datos en el servidor; limitación de peticiones; acceso restringido y protegido por credenciales a la administración del servidor; y almacenamiento de las claves del servidor como variables de entorno, no en el código. Ningún sistema es infalible. En caso de brecha de seguridad con riesgo para tus derechos, actuaremos y notificaremos a la autoridad de control y, cuando proceda, a los afectados, conforme a los arts. 33 y 34 del RGPD. La clave pública de cliente del servidor de juego va incluida en la Aplicación, como es habitual en este tipo de software; la seguridad no depende de ella sino de la validación y autenticación en el servidor.

## 10. Menores

La Aplicación está dirigida a personas de **13 años o más**. No pedimos ni verificamos la edad. No recogemos conscientemente datos de menores de 13 años; si detectamos o se nos comunica que un menor de esa edad ha facilitado datos, los eliminaremos.

Ninguno de los tratamientos descritos en esta política se basa en el consentimiento del usuario. Si en el futuro alguno se basara en él, se aplicarían las reglas sobre el consentimiento de menores para el tratamiento de sus datos (en España, artículo 7 de la LOPDGDD).

Si eres padre, madre o tutor y crees que se han tratado datos de un menor a tu cargo, escríbenos a [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com). Las condiciones de edad para usar la Aplicación están en los [Términos de Servicio](terminos-del-servicio.md).

## 11. Residentes en otras jurisdicciones

Si resides fuera de España, puedes tener derechos adicionales conforme a la ley de tu país o estado. El Titular no vende datos personales ni los comparte para publicidad dirigida. Para ejercer tus derechos, escribe a [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com).

## 12. Servicios y enlaces de terceros

La Aplicación enlaza a páginas externas (por ejemplo, estos documentos legales, alojados en un servicio de terceros). El Titular no es responsable de las prácticas de privacidad de terceros ajenas a su control.

## 13. Cambios en esta política

Podemos actualizarla para reflejar cambios en la Aplicación, los datos tratados, los proveedores o la ley. La nueva versión mostrará su fecha. Si los cambios son sustanciales, te lo comunicaremos por medios adecuados (por ejemplo, un aviso en la Aplicación).

## 14. Contacto

- **Correo electrónico:** [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com)

---

<a id="english"></a>

# ENGLISH (EN)

## Quick summary (does not replace the full text)

- Offline mode does not send game data to our servers.
- Multiplayer uses a random technical identifier of your device, a nickname you choose, the room code and technical connection data (such as your IP address).
- We do not ask for your real name, email, phone number, password, or account creation.
- This version shows no advertising and includes no analytics tools of our own.
- The daily streak reminder is optional and off by default.
- We do not sell your data.
- You can delete your online data from within the Application.
- The application is directed at persons aged 13 or over.

## 1. Data Controller

- **Controller (the "Owner"):** Pablo Rivero Galvín, an individual operating under the trade name **RivDevApps**.
- **Contact email (privacy and rights requests):** [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com)
- **Data Protection Officer:** not appointed, as it is not mandatory under Article 37 GDPR. Any question can be sent to the email above.

This policy refers to the mobile application **TomateArena** (the "Application" or the "Game"), currently available for Android.

## 2. Applicable Law

Regulation (EU) 2016/679, the General Data Protection Regulation (GDPR), and Spanish Organic Law 3/2018 on the Protection of Personal Data and the guarantee of digital rights (LOPDGDD).

## 3. What Data We Process and Where It Comes From

We apply data minimization (Art. 5(1)(c) GDPR). We do not require your real name, email, phone number, postal address, password or social-media credentials, and there is no account registration. Data comes from you or from your device.

### 3.1 Offline mode (against the AI)

AI games run on your device. Game data, statistics, streaks and settings are not sent to our servers.

### 3.2 Multiplayer mode

To play online we process:

- **Technical device identifier (UUID):** a random identifier (UUID v4) that the Application generates and stores on your device the first time you use Multiplayer, after you accept the Terms of Service. From then on, the Application connects to the server when you open the Multiplayer screen, even before you create or join a room, and also at startup if a match was left unfinished, to try to resume it. The connection is closed when you leave that screen, unless you leave an unfinished match that you are hosting: in that case it continues until the match ends, so as not to cut it off for the others. When connecting it sends it this identifier (together with your IP address, which the server necessarily receives) to authenticate you without an account or password. The server (Nakama) creates an internal record containing a different internal user ID, an automatically generated random technical username, creation/update timestamps and the link to your UUID. The other usual Nakama fields (email, display name, avatar, etc.) remain empty. Because it can distinguish or link the activity of the same installation, this identifier is **pseudonymised personal data**, not anonymous data. **Please note that the UUID works as your "key" to the online record:** anyone who knows it could authenticate as your installation, so do not post it publicly; share it only with us if you exercise your rights (section 8).
- **Nickname:** the nickname you type when creating or joining a room (length-limited). It is the only data we ask of you. Other players in the room can see it. You can choose a different one each time, it does not need to be your real name, and we ask you not to use identifying information. The Application stores your last nickname locally to suggest it next time; you can change it freely.
- **Automatic content filter:** the server automatically checks the nickname and custom room code against lists of disallowed terms (Spanish and English) to prevent offensive content. It also rejects nicknames that cannot be seen or that look the same as another player's in the room. The check is carried out when you enter the text; if rejected, you are asked to choose another, and the rejected text is neither stored nor logged. It is an automated process that only rejects specific text; it does not profile you or produce legal effects on you.
- **Content and user reports:** if you tap "Report" in the Application, your email app opens with a message ready for [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com). It includes the reason you choose, the reported nickname, the pseudonymous identifier of the reported player and of the match, the date and time, the Application version and any text you add. If you have no email app, the report is copied to the clipboard so that you can paste it. Nothing is sent until you press send; when you do, we will also receive your email address, which we will use to acknowledge receipt and tell you the decision.
- **Room code:** the code chosen by the creator or generated by the Application. It is an access code, not a strong security credential: share it only with the people you want to let in. It is kept in the server's memory while the room is open.
- **Room sharing link (optional):** if you tap "Share", the Application opens your device's share menu with a message containing the code and a link to the room. You choose the app and the recipient; the Application does not access your contacts or know who you share it with, and the message does not include your nickname or identifiers. The app you choose (for example, WhatsApp) processes the message under its own policy. The link opens a page hosted on GitHub Pages (section 3.9), with no cookies or analytics. The link contains the code and part of the room's random identifier, which does not identify any person and prevents you from entering another room that later uses the same code. Both are in a part of the link that the browser does not send to GitHub. The link only works while the room is open: when you open it, the Application checks this with the server, once the Terms have been accepted.
- **Removing players:** the host can remove a player from their room. The server remembers that player's pseudonymous identifier in memory so they cannot rejoin it, and forgets it when the room closes.
- **Pseudonymous player identifier in the room:** the other players in your room receive your internal user ID along with your nickname, to manage seats, turns and reconnections.
- **Match data:** game actions and results (rankings, scores and final cards) are relayed between the room's players through the server. In multiplayer, **the room host's device runs the game logic** and therefore receives the other players' actions, nicknames and identifiers. To be able to resume a match if the host's app closes unexpectedly, that device stores locally a copy of the game state and the mapping between seats, nicknames and identifiers. Because it runs the game logic, the host's device technically has access to the full match state, including the other players' cards. The host must not use that information to gain an advantage or for any other purpose.
- **Technical connection data:** IP address, type and version of the client software sending the request, timestamps, the Application's version (build number), user, room and match identifiers, and operation and error events. For each request, Railway's network logs keep the IP address, the date, the requested path, the result and the client software, as well as the server's DNS queries and network connections. The data Railway documents for those logs does not include the content of the requests, which is where the nickname, the room code and the UUID travel. The server's own logs are limited to operation and error events and do not include IP addresses or nicknames. They only include technical identifiers (the internal user ID and the connection ID) when the server closes a connection for sending too many messages or because the device has stopped receiving them. IP and user ID are also used in memory for rate limiting abusive requests, and those counters are automatically discarded in less than one hour. In addition, while a room is open, the server remembers in memory the IP address it was created from, to limit how many rooms are opened from the same connection.
- **Reconnection data:** if you lose connection, the server reserves your seat for up to approximately 5 minutes so you can return. The Application stores locally the active room ID, your nickname and the code in order to reconnect; these are erased when you leave the room.

There is no free-text chat between players. The only text written by you that the other players in the room see is your nickname.

### 3.3 Data stored on your device

The Application stores locally, using the app's local storage (for example `shared_preferences`), among others: the device UUID; your acceptance of the Terms to use multiplayer; your last nickname; active room data; language; audio preferences (music and effects, and volumes); dark mode; animation speed; play confirmation; the streak-reminder setting; **statistics** (how many times you finished in each position, separately for local and online); **streak** (current streak, record and date of last win); and the serialized state of an online match hosted by that device.

This data is **not sent to our servers** merely because it is stored locally (except, while using multiplayer, the UUID and nickname as described above). It is kept until you change it, uninstall the Application or clear its data. The Application disables Android's automatic backup and, from Android 12, excludes its data from direct phone-to-phone transfer: it is not included in backups to your Google account or restored on another device, so if you change phones or uninstall the Application, it is lost.

### 3.4 Local notifications (optional)

The daily streak reminder is **off by default**. Only if you turn it on in Options (and, on Android 13 or later, grant the notification permission), the Application schedules on your device daily reminders for up to seven days, at approximately 19:00 (local time), to keep or start your winning streak. They are recalculated each time you open the Application; if you do not open it for seven days, they stop. If you remove the notification permission in the system, the reminder is turned off when you return to the Application. The notices are kept when the device restarts. They are generated and scheduled entirely on the device (using the system time zone), with no notification tokens and no data sent to remote servers. You can turn it off in Options or in your system settings at any time; the Application works the same without it.

### 3.5 Advertising

This version shows no ads, requests no ads from Google AdMob and does not use the advertising identifier. If a future version adds them, we will update this policy first and request any consent required by law.

### 3.6 Google Play and the operating system

- **Updates:** the Application uses the Google Play in-app updates API to check for new versions and, for critical updates, require them. That exchange is carried out by Google Play, which may process your account, IP address and device data as an independent controller.
- **Crash reports and store statistics:** if you have enabled that option on your device, Google Play may provide us with crash and performance reports (Application and Android version, device model, country and technical details of the error), without your name or account. We also see aggregated installation statistics and public reviews. We do not integrate our own analytics or error-reporting services.

### 3.7 Data we do not collect

We do not collect through the Application: real name, email, phone number, contacts, photos, microphone, camera, precise location (GPS), payment data, or sensitive data (Art. 9 GDPR). We only receive your email address if you write to us or send a report (sections 3.2 and 8); our mailbox is a Gmail account, a Google service. We do not use analytics of our own or tracking or advertising SDKs. We do not make automated decisions with legal effects or profile you.

### 3.8 Is providing data mandatory?

For multiplayer, the technical identifier, nickname and technical connection data are necessary; without them you cannot play online. Offline mode works without sending that data.

### 3.9 Legal documents hosted on GitHub Pages

These documents are hosted on GitHub Pages, a service of GitHub (GitHub, Inc. and GitHub B.V.). If you open them from the Application or a browser, GitHub logs and stores your IP address for security purposes and may process other technical browser and device data under [its policy](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 4. Purposes and Legal Bases

| Processing | Purpose | Legal basis |
| --- | --- | --- |
| UUID, internal ID, nickname, room code, match data | Provide multiplayer: authenticate, create/join rooms, relay the match, reconnect | Performance of a contract (Art. 6(1)(b) GDPR) |
| IP, server logs, rate limits, blocks | Security, abuse prevention, protection against attacks (DDoS), troubleshooting, enforcement of the Terms | Legitimate interests (Art. 6(1)(f) GDPR) |
| Application version (minimum-version check) | Prevent incompatible or insecure versions from using the server | Legitimate interests (Art. 6(1)(f) GDPR) |
| Automatic deletion of inactive user records | Storage limitation and minimisation | Legitimate interests (Art. 6(1)(f) GDPR) |
| Handling of rights requests and legal obligations | Legal compliance | Legal obligation (Art. 6(1)(c) GDPR) |
| Automatic filter of nicknames and room codes | Prevent offensive or unlawful content and protect other players | Legitimate interests (Art. 6(1)(f) GDPR) |
| Content and user reports | Handle notices, moderate, take measures and protect other players | Legitimate interests (Art. 6(1)(f) GDPR) |

**Data that is only on your device:** statistics, streaks, settings and the daily reminder are stored and work solely on your device. The Owner does not receive them and cannot access them, so they are not listed in this table. They are described in sections 3.3 and 3.4 so that you know what the Application stores.

**On legitimate interests:** the interests we pursue are keeping the multiplayer service secure and compatible, preventing abuse and offensive content, and limiting data retention. The data processed is minimal and pseudonymised, and you may object as described in section 8. You may request information on the balancing assessment carried out.

## 5. Recipients and Processors

- **Other players in your room:** nickname, pseudonymous identifier and match data. The room host additionally receives and processes the other players' actions.
- **Railway** (Railway Corporation): cloud infrastructure provider hosting the Nakama server and the PostgreSQL database. It acts as a processor. Hosting region: EU West (Amsterdam, Netherlands). As Railway Corporation is a US entity, access from outside the EEA may occur (see section 6).
- **Nakama:** open-source server software run by the Owner on the Owner's own instance (the hosted service of Heroic Labs, its developer, is not used, and Heroic Labs does not receive your data).
- **Google** (Google Play and Gmail): distribution, updates, technical reports and email.
- **GitHub** (GitHub, Inc. and GitHub B.V.; hosting of these documents): see section 3.9.
- **Authorities and courts**, where legally required.

We do not sell, rent or share your data with data brokers.

## 6. International Transfers

Railway, Google, GitHub and some of their sub-processors may process data outside the European Economic Area, including the United States. Where this happens, it relies on a valid GDPR mechanism: an adequacy decision (for example, the EU–US Data Privacy Framework for certified entities), the European Commission's Standard Contractual Clauses, or another recognised safeguard. The relationship with Railway is governed by its data processing addendum (DPA), which provides for those safeguards. Although the server is hosted in the EU, Railway may process data in the United States. You may request information on the safeguards applied by writing to [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com).

## 7. Retention periods

| Data | Timeframe |
| --- | --- |
| Room and match data in server memory (code, nicknames, identifiers, reserved seats and removed players) | While the room is open: it closes after about 20 minutes of waiting without activity and, at most, after 4 hours; it is also lost if the server stops. Seats of disconnected players are reserved for up to approximately 5 minutes (3 for the host in the waiting room). |
| Rate-limiting counters (IP and user ID) | In memory, automatically discarded in less than one hour. |
| IP address a room was created from | In memory, while the room is open (4 hours at most). |
| Internal user record (internal ID, technical name, UUID) | Until you request erasure or after 30 days without connecting to multiplayer (counted from your last online connection), whichever comes first. The server stops when nobody is playing, so if the period ends while it is stopped, deletion takes place when it next starts. |
| Server and security logs (may include IP, IDs, and events) | 3 days, the period of the current Railway plan (Free). They are then deleted automatically; we do not export them to other systems. If the plan changes and the period with it, we will update this policy first. |
| Database backups | No periodic backups are scheduled. Railway may create an occasional backup, for example before applying a security patch; in that case, the Owner deletes it within 30 days of its creation at most. If periodic backups were scheduled, we would first state their retention period here. |
| Local data on your device (settings, stats, streaks, UUID, last nickname, host match state) | Until you modify them, uninstall the app, or clear its data; a host's match state is deleted when the match ends, when the room closes or, at the latest, when you open the Application and there is no active room. |
| Data processed by Google (Google Play) | According to Google's retention policies. |
| Rights requests and resolution | Kept blocked as required by law for as long as legal liabilities may arise. |
| Reports received by email | The time needed to handle them and, at most, 3 months after resolution, unless needed for claims or by legal obligation. |
| Accounts blocked for breach (internal ID, technical name, UUID and date of the block) | For as long as the measure lasts, without applying the automatic deletion for inactivity, on the basis of legitimate interest in the security of the service and preventing circumvention. They are deleted when the block is lifted. If you request erasure by email while the block is in force, we may keep them for that time, informing you, to the extent permitted by the GDPR. |

## 8. Your Rights

You may exercise your rights of **access, rectification, erasure, restriction, objection, data portability**, and **withdrawal of consent** (without affecting the lawfulness of processing based on consent before its withdrawal). You also have the right not to be subject to automated decision-making with legal effects (we do not carry out such processing). Where processing is based on legitimate interests, you may object on grounds relating to your particular situation.

**How to exercise them:** write to [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com) specifying the right you wish to exercise. Since we do not use accounts, to locate your records we will need your **device UUID** (found under **Options → My Online Data**, with a button to copy it) and, if there are reasonable doubts regarding your identity, additional information to verify it. Send it only in your request and do not post it anywhere else (see section 3.2). We will respond within a maximum period of **one month** (extendable by two further months in complex cases, with prior notice).

You can exercise your right to erasure of your online data directly from **Options → My Online Data → Delete My Online Data**, which removes your user record and any rooms you lead from the server, and deletes your identifier, nickname, active room data and your acceptance of the Terms for multiplayer from your device (if you play online again, we will ask you for it again). It does not delete your stats, streaks, or local settings, which you can remove by uninstalling the Application or clearing its data from your system settings. See section 8.1.

<a id="data-deletion"></a>

### 8.1 Data deletion: how to request deletion

This section explains how to request the deletion of data processed on the server by TomateArena (by RivDevApps, Pablo Rivero Galvín).

**Option 1 — In-app (immediate):** Options → My Online Data → Delete My Online Data. If your access to multiplayer is blocked, use option 2.

**Option 2 — By email, without opening the app:** write to [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com) with the subject "Delete my data" and provide your device ID (shown under Options → My Online Data). We will execute the deletion and confirm it to you within a maximum of one month. If you keep the Application installed and open Multiplayer again, a new record will be created with the same identifier; to avoid this, uninstall it or also delete your data from the app.

| Data | What happens | Timeframe |
| --- | --- | --- |
| Server user record (internal ID, technical name, UUID) | Deleted | Immediate (app) or up to one month (email) |
| Open room you lead | Closed | Immediate (app); by email, it closes by itself within the periods in section 7 |
| Multiplayer data on your device (UUID, nickname, active room, game state and acceptance of the Terms) | Deleted (only via app) | Immediate |
| Technical server logs (may include IP) | Not manually deleted; automatically expire | 3 days (section 7) |
| Local stats, streaks, and settings | Untouched; only exist on your device | Upon app uninstallation |
| Copy of your request and our response | Kept blocked due to legal obligations | Statutory retention periods |

If you have already uninstalled the app and lost your device ID, we cannot identify your record because we do not retain any other data linking it to you. In that case, it is automatically deleted after 30 days of inactivity.

If you consider that we have not processed your data correctly, you may lodge a complaint with the **Spanish Data Protection Agency** ([www.aepd.es](https://www.aepd.es)) or with the supervisory authority of your country of residence.

## 9. Security

We apply reasonable technical and organisational measures according to risk (Art. 32 GDPR), including: encryption in transit (HTTPS/WSS) between the Application and the server; server-side data validation; request rate limiting; restricted, credential-protected access to server administration; and storing the server's keys as environment variables, not in the code. No system is infallible. In the event of a breach that poses a risk to your rights, we will act and notify the supervisory authority and, where appropriate, affected persons, as required by Arts. 33 and 34 GDPR. The game server's public client key is included in the Application, as is usual for this type of software; security does not depend on it but on server-side validation and authentication.

## 10. Minors

The Application is directed at persons **aged 13 or over**. We neither ask for nor verify age. We do not knowingly collect data from children under 13; if we detect or are told that a child under that age has provided data, we will delete it.

None of the processing described in this policy is based on the user's consent. If any were based on it in the future, the rules on minors' consent to the processing of their data would apply (in Spain, Article 7 LOPDGDD).

If you are a parent or guardian and believe that data of a minor in your care has been processed, write to [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com). The age conditions for using the Application are set out in the [Terms of Service](terminos-del-servicio.md).

## 11. Residents of Other Jurisdictions

If you live outside Spain, you may have additional rights under the law of your country or state. The Owner does not sell personal data or share it for targeted advertising. To exercise your rights, write to [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com).

## 12. Third-Party Services and Links

The Application links to external pages (for example, these legal documents, hosted on a third-party service). The Owner is not responsible for third parties' privacy practices outside the Owner's control.

## 13. Changes to This Policy

We may update it to reflect changes to the Application, the data processed, providers or the law. The new version will show its date. For material changes, we will inform you by appropriate means (for example, an in-app notice).

## 14. Contact

- **Email:** [rivdevapps@gmail.com](mailto:rivdevapps@gmail.com)
