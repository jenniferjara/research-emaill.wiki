### Estilos en el Head

 * Selector Universal: -ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; detiene que Windows mobile redimencione el texto pequeño. 
 * Body: añadir padding y margin 0.
 * Tablas: Border-collapse: collapse; evita espacios en los border.
 * Tablas y celdas: mso-table-lspace: 0pt y mso-table-rspace: 0pt, remueve los espacio entre ellas en Outlook.
 * Titulos, parrafos o divs, añadir padding y margin 0, porque en Outlook y Yahoo estos elementos se comportan de forma diferente.
 * En imagenes añadir:
   + display: block, para evitar Outlook les agregue espacios debajo; 
   + -ms-interpolation-mode: bicubic; redenrizacion suave en el tamaño de las imágenes en IE.
   + max-width: 100%; se adaptará al tamaño de su contenedor.
 * Colores: usar los seis dígitos de código hexadecimal.

* * *
[Next - Estructura y contenido](https://github.com/jenniferjara/research-emaill/wiki/Estructura-y-contenido) 
* * *