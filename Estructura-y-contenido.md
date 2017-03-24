### Contenido

#### A. Tablas

 * Agregar atributos border=0, cellpadding=0, cellspacing=0.
 * Una tabla con una ancho de 100% que actuará como en body del documento. 
 * Una tabla con un ancho de 600px, es un ancho seguro para la visualizacipon del documento en los clientes de mail; y align center para centrar las celdas.
 * En las siguientes tablas de documento se puede usar anchos en porcentaje, si la tabla contiene elementos con medidas fijas usar medidas fijas tambien para la tabla.

#### B. Celdas

 * Agregar atributos align(alineamiento) y valign(alineamiento vertical).
 * Es seguro usar relleno (padding) en las celdas (td), en otros elementos (como divs o párrafos) tiene un comportamiento diferente en Outlook y en Yahoo.
 * Los estilos para fuentes y textos son seguros de aplicar en las celdas, y evitas que Yahoo sobreescriba tu estilos.
 * Para Outlook ser más especificos en los estilos.

#### C. Fondos

 * Añadir color de fondo con el atributo bgcolor y con los seis caracteres hexadecimales.
 * Añadir una imagen de fondo con el atributo background en las celdas (td).

#### D. Imagenes

 * Usar Alt adecuados para dar referencia al usuario del contenido de la imagen en caso no carguen.
 * Mantener un peso ligero en las imágenes (standard 250kb - ideal 100kb).
 * Para Outlook establecer el ancho de la imagen con atributo HTML. 

#### E. Tipografias

 * Fuentes como Arial, Comic Sans, Courier, Georgia, Verdana, Times New Roman; son confiables y soportadas por los clientes de mail. [Fonts en Email](https://help.sharpspring.com/hc/en-us/articles/115001033467-Using-Fonts-to-Get-the-Most-Out-of-Your-Email-Marketing) .
 * El método @import tiene soporte en dispositivos iOS y Apple Mail, en Gmail y Outlook no tiene soporte.

#### F. Videos 

* Compatible con iOS, Apple Mail y Outlook.com, usar media queries para ocultar o mostrar segun el tipo de cliente.

* * * 
[Next - Clientes de servicio de mail](https://github.com/jenniferjara/research-emaill/wiki/Servicios-de-Mail) 
* * *