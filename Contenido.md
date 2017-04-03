#### A. Tablas (table)

 * Agregar atributos border=0, cellpadding=0, cellspacing=0.
 * Crear una tabla con una ancho de 100% que actua como body del documento y centra el contenido en Yahoo.
```html
<table border="0" cellpadding="0" cellspacing="0" width="100%">
```
 * Crear una tabla con un ancho de 600px, es un ancho seguro para visualizar el mail en los servicios de mail; y align center para centrar las celdas.
```html
<table align="center" cellpadding="0" cellspacing="0" width="600">
```
 * Soporta medias en porcentajes para los anchos.
 * Si contiene elementos de medidas fijas (px) el ancho de la tabla depende de ese ancho.

#### B. Celdas (td)

 * Agregar atributos align(alineamiento) y valign(alineamiento vertical).
```html
<td align="center" valign="top">
```
 * Son elementos seguros donde usar padding; en divs, títulos o párrafos tiene diferente comportamiento para Outlook y Yahoo.
 * Los estilos para fuentes y textos son seguros de aplicar en las celdas.

#### C. Imagenes

 * Usar Alt para dar referencia al usuario del contenido de la imagen.
 * Mantener un peso ligero en las imágenes (standard 250kb - ideal 100kb).
 * Para Outlook establecer el ancho fijo con atributo HTML.
 
#### D. Tipografias

 * Fuentes como Arial, Comic Sans, Courier, Georgia, Verdana, Times New Roman; son confiables y soportadas por los clientes de mail. [EMail Save Fonts](https://help.sharpspring.com/hc/en-us/articles/115001033467-Using-Fonts-to-Get-the-Most-Out-of-Your-Email-Marketing) .
 * El método @import tiene soporte en dispositivos iOS y Apple Mail, en Gmail y Outlook no tiene soporte.

#### E. Fondos

 * Usar el atributo bgcolor con los seis caracteres hexadecimales para color de fondo.
 * Usar el atributo background para imágenes de fondo; las celdas (td) son elementos seguros para este atributo. 
 * Para Outlook usar VML (Vector Markup Language) para visualizar las imágenes de fondo, como defecto usar color de fondo con bgcolor.

#### F. Videos 

* Compatible con iOS, Apple Mail y Outlook.com, usar media queries para ocultar o mostrar segun el tipo de cliente.

* * * 
**Siguiente:** [**Clientes de servicio de mail**](https://github.com/jenniferjara/research-emaill/wiki/Servicios-de-Mail) 
