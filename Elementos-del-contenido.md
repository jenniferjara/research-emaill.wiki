#### A. Tablas (table)

 * Agregar atributos border=0, cellpadding=0, cellspacing=0.
 * Crear una tabla con una ancho de 100% que actuará como en body del documento. Ayuda a centrar el mail en Yahoo.
```html
<table border="0" cellpadding="0" cellspacing="0" width="100%">
```
 * Crear una tabla con un ancho de 600px, es un ancho seguro para visualizar el mail en los servicios de mail; y align center para centrar las celdas.
```html
<table align="center" cellpadding="0" cellspacing="0" width="600">
```
 * En las siguientes tablas de documento se puede usar anchos en porcentaje.
 * Cuando no se especifica el ancho de la tabla, la tabla se alinea según el alineamiento de la celda que la contiene.
 * Si la tabla contiene elementos de medidas fijas (mayormente imágenes) el ancho de la tabla debe tener anchos de medidas fijas.

#### B. Celdas (td)

 * Agregar atributos align(alineamiento) y valign(alineamiento vertical).
```html
<td align="center" valign="top">
```
 * Las celdas son elementos seguros donde se puede usar padding, en elementos como divs, títulos o párrafos tienen un comportamiento diferente en Outlook y Yahoo. 
 * Los estilos para fuentes y textos son seguros de aplicar en las celdas, y evitas que Yahoo sobreescriba tu estilos.
 * Para Outlook ser más específicos en los estilos.

#### C. Imagenes

 * Usar Alt adecuados para dar referencia al usuario del contenido de la imagen en caso no carguen.
 * Mantener un peso ligero en las imágenes (standard 250kb - ideal 100kb).
 * Para Outlook establecer el ancho de la imagen con atributo HTML. 

#### D. Tipografias

 * Fuentes como Arial, Comic Sans, Courier, Georgia, Verdana, Times New Roman; son confiables y soportadas por los clientes de mail. [EMail Save Fonts](https://help.sharpspring.com/hc/en-us/articles/115001033467-Using-Fonts-to-Get-the-Most-Out-of-Your-Email-Marketing) .
 * El método @import tiene soporte en dispositivos iOS y Apple Mail, en Gmail y Outlook no tiene soporte.

#### E. Fondos

 * Añadir color de fondo con el atributo bgcolor y con los seis caracteres hexadecimales.
 * Añadir una imagen de fondo con el atributo background en las celdas (td). 
 * Para Outlook usar configuración especial con VML (Vector Markup Language)

#### F. Videos 

* Compatible con iOS, Apple Mail y Outlook.com, usar media queries para ocultar o mostrar segun el tipo de cliente.

* * * 
**Siguiente:** [**Clientes de servicio de mail**](https://github.com/jenniferjara/research-emaill/wiki/Servicios-de-Mail) 
