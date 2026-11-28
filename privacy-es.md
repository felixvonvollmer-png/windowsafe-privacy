---
title: Política de privacidad de WindowSafe
lang: es
---

# Política de privacidad de WindowSafe

**Texto traducido automáticamente. En caso de duda, prevalece la versión en inglés: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Versión 0.1.1 · Última actualización: 27 de noviembre de 2026

WindowSafe es un complemento de Firefox que guarda una copia de seguridad local de sus ventanas y pestañas normales, para que pueda volver a abrir una ventana que se haya perdido. Esta página explica con palabras sencillas qué guarda y qué no guarda.

**En resumen:** WindowSafe funciona únicamente en su ordenador. No tiene servidores, ni cuentas, ni seguimiento, ni analíticas, y el propio complemento no envía nada a ninguna parte.

## Qué guarda WindowSafe

De sus ventanas normales de Firefox guarda:

- las direcciones (URL) y los títulos de sus pestañas abiertas, y su orden
- los grupos de pestañas, y si una pestaña está fijada o silenciada
- el contenedor de una pestaña (si usa los contenedores de Firefox)
- el tamaño y la posición de la ventana
- el nombre de la ventana y el grupo de ventanas que usted asigna en WindowSafe

## Dónde se guarda

- **En su perfil de Firefox**, en el almacenamiento propio del complemento (una base de datos IndexedDB), además de marcadores de sesión de corta duración.
- **Como archivos**: una copia de seguridad diaria en su carpeta de descargas de Firefox (subcarpeta `WindowSafe`), y las exportaciones que usted mismo crea en el lugar que elija.

Estos datos y archivos guardados **no están cifrados**. Contienen direcciones y títulos de pestañas, que pueden ser sensibles (por ejemplo, direcciones de páginas internas o personales). Conserve los archivos donde guarda sus demás archivos personales.

## Qué nunca guarda WindowSafe

- ventanas privadas (el complemento no tiene permiso para funcionar en ellas)
- contenido de las páginas
- contraseñas
- cookies (véase la nota sobre el permiso más abajo)
- historial de navegación
- nada de lo que escriba en las páginas web

## Sin transmisión

WindowSafe no envía sus datos a ninguna parte. El complemento no contiene solicitudes de red, no carga código remoto y declara «sin recopilación de datos» en su manifiesto. La importación solo lee un archivo que usted elige y nunca reemplaza ni elimina datos existentes.

## Permisos y por qué son necesarios

- `tabs`: leer ventanas y pestañas (dirección, título, orden, estado de fijada) para guardarlas y volver a abrirlas.
- `tabGroups`: guardar y restaurar grupos de pestañas.
- `sessions`: marcar las ventanas con los marcadores propios de Firefox para que una ventana se reconozca de nuevo tras un reinicio.
- `storage`, `unlimitedStorage`: conservar el registro local; los perfiles grandes necesitan más que la cuota predeterminada.
- `alarms`: programar la copia de seguridad diaria y los reintentos sin mantener el complemento en ejecución.
- `downloads`: escribir la copia de seguridad diaria y sus exportaciones como archivos, y gestionar únicamente los archivos de copia de seguridad propios de WindowSafe.
- `contextualIdentities`: leer su lista de contenedores para que una ventana se vuelva a abrir en el contenedor correcto.
- `cookies`: Firefox solo indica el contenedor de una pestaña con este permiso. WindowSafe lo usa únicamente con ese fin y nunca lee, guarda ni modifica cookies.

WindowSafe no solicita acceso a sitios web.

## Eliminar sus datos

- **Quitar el complemento** elimina el almacenamiento del complemento en su perfil.
- Los **archivos de copia de seguridad** de la carpeta de descargas (subcarpeta `WindowSafe`) y las **exportaciones** son archivos normales. No se eliminan al quitar el complemento; elimínelos usted mismo.

## Enlaces externos (solo si hace clic)

WindowSafe contiene dos enlaces. No se contacta con nada a menos que haga clic en ellos.

- **Comentarios**: abre un formulario de Google. Lo que escriba allí llega al desarrollador y lo gestiona Google; se aplica la política de privacidad de Google. El formulario no pide una dirección de correo electrónico; no introduzca datos personales ni nada que no quiera compartir.
- **Donar**: abre PayPal. Se aplica la política de privacidad de PayPal; WindowSafe no recibe datos de pago.

## Menores

WindowSafe es una utilidad general y no está dirigida a menores. No recopila datos personales de nadie.

## Cambios

Si esta política cambia, la nueva versión se publicará con el complemento y se actualizará la fecha indicada arriba.

## Contacto

Para preguntas, informes de errores e ideas, utilice el formulario de comentarios: https://forms.gle/yt7xFvQc5UJGzPXV7

El formulario no pide una dirección de correo electrónico ni ningún otro dato personal. No introduzca ninguno.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
