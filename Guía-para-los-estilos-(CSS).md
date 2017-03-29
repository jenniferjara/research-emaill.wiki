Estas son recomendaciones al momento de poner estilos en el email.

 * Detiene que Windows mobile redimencione el texto pequeño. 
```css
     * {
        -ms-text-size-adjust: 100% !important;
        -moz-text-size-adjust: 100% !important;
	-webkit-text-size-adjust: 100% !important;
       }
```

 
 * Body: añadir padding y margin 0.
 * Tablas: Border-collapse: collapse; evita espacios en los border.
 * Tablas y celdas: mso-table-lspace: 0pt y mso-table-rspace: 0pt, remueve los espacio entre ellas en Outlook.
 * Titulos, parrafos o divs, añadir padding y margin 0, porque en Outlook y Yahoo estos elementos se comportan de forma diferente.

    _Para ver la maquetacion del mail normalmente lo hacemos usando algún navegador (Chrome, Mozila, IE, etc), 
    estos tienen diferentes estilos para estos elementos los cuales no son reconocidos en los servicios de mail al 
    realizar el test; para evitar los problemas es mejor que estos elementos tengan margin y padding 0 (igual que el body)._

 * En imagenes añadir:
   + display: block, para evitar Outlook les agregue espacios debajo; 
   + -ms-interpolation-mode: bicubic; redenrizacion suave en el tamaño de las imágenes en IE.
   + max-width: 100%; se adaptará al tamaño de su contenedor.
 * Colores: usar los seis dígitos de código hexadecimal.
 * En media queries se puede cambiar los estilos de un elemento usando !important.

* * *
[Siguiente - Estructura del contenido](https://github.com/jenniferjara/research-emaill/wiki/Estructura-del-contenido) 
* * *