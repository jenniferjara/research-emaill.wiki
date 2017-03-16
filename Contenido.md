### Contenido

#### A. Tablas

* En las tablas agregar atributos border=0, cellpadding=0, cellspacing=0.
* Una tabla con una ancho de 100% que actuará como en body del documento. 
* Una tabla con un ancho de 600px, es un ancho seguro para la visualizacipon del documento en los clientes de mail y align center para centrar las celdas.
* En las siguientes tablas usar width de 100% para que ocupe todo el ancho de la tabla de 600px.

#### B. Celdas

* En las celdas (td) agregar atributos align(alineamiento) y valign(alineamiento vertical).
* Es seguro usar relleno en las celdas (td), en otros elementos (como divs o párrafos) se comportan de manera inesperada en Outlook. 
* Los estilos para fuentes y textos son seguros de aplicar en las celdas.

#### C. Fondos

* Añadir color de fondo con el atributo bgcolor y con los seis caracteres hexadecimales.
* Añadir una imagen de fondo con el atributo background en las celdas (td).

#### D. Botones

 1. Con Borde
  + Una tabla sin ancho. (tr>td>)
  + Usar una tabla con border-collapse separate, border-radius y borde. (tr>)
  + Una celda con padding y estilos de fuentes.
  + Un enlace con sus estilos especificos.

 2. Con Relleno
  + Una tabla sin ancho. (tr>)
  + Una celda con padding, border-radius y color de fondo.
  + Un enlace con sus estilos especificos.

* Colocar en los enlaces href validos para las pruebas del mail.

#### E. Imagenes

* Usar Alt adecuados para dar referencia al usuario del contenido de la imagen en caso no carguen.
* Mantener con un tamaño ligero en las imágenes (standard 250kb - ideal 100kb).
* Si la imagen se usa como enlace, con borde 0 se evita el borde azul típico de los enlaces.
* Para evitar que las imagenes tengan el border azul al usarlas de enlaces, aplicar el atributo border=0.
* Establecer ancho como atributo HTML para Outlook, y CSS para Gmail y Yahoo.
* Para Outlook establecer ancho con atributo HTML, y para Gmail y Yahoo usar CSS. 

#### F. Tipografias

* Fuentes como Arial, Comic Sans, Courier, Georgia, Verdana, Times New Roman; son confiables y soportadas por los clientes de mail.
 [Fonts en Email](https://help.sharpspring.com/hc/en-us/articles/115001033467-Using-Fonts-to-Get-the-Most-Out-of-Your-Email-Marketing) .
* El método @import tiene soporte en dispositivos iOS y Apple Mail. No tiene soporte en Gmail y Outlook o Yahoo.

#### G. Videos 

* El video es compatible con iOS, Apple Mail y Outlook.com, usar media queries para ocultar o mostrar segun el tipo de cliente.

* * * 