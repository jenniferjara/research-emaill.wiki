Estas son recomendaciones al momento de poner estilos en el email.

 * Detiene que Windows mobile redimencione el texto pequeño. 
```css
     * {
        -ms-text-size-adjust: 100% !important;
        -moz-text-size-adjust: 100% !important;
	-webkit-text-size-adjust: 100% !important;
       }
```

 * Evita estos estilos según cada navegador y tenemos las mismas proporciones en todos.
``` css
  body{
	padding: 0px !important;
	margin: 0px !important;
       }
```

 * Evita espacios en los border de las tablas.
```css
  table{
	border-collapse: collapse !important;
       }
``` 

 * Remueve los espacio entre tablas y celdas en Outlook.
```css
  table, td{
	mso-table-lspace: 0pt !important;
	mso-table-rspace: 0pt !important;
       }
```

 * En Outlook y Yahoo estos elementos se comportan de forma diferente.
```css
  h1,h2,h3,h4,h5,h6,div,p{
	padding: 0px !important;
	margin: 0px !important;
       }
```
_Para ver la maquetacion del mail normalmente lo hacemos usando algún navegador (Chrome, Mozila, IE, etc), estos tienen diferentes estilos para estos elementos los cuales no son reconocidos en los servicios de mail al realizar el test; para evitar los problemas es mejor que estos elementos tengan margin y padding 0 (igual que el body)._

 * En imagenes añadir:
```css
  img{
	display: block !important;
        /*para evitar Outlook les agregue espacios debajo*/
	-ms-interpolation-mode: bicubic;
        max-width: 100%;
        /*se adaptará al tamaño de su contenedor*/
     }
```

 * Colores: usar los seis dígitos de código hexadecimal.
 * En media queries se puede cambiar los estilos de un elemento usando !important.

_*retirar los comentarios para maquetar._

* * *
[Siguiente - Estructura del contenido](https://github.com/jenniferjara/research-emaill/wiki/Estructura-del-contenido) 
* * *