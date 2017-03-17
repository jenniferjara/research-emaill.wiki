### Servicios de Mail

#### A. Outlook

 * Fuerza a Outlook a respetar la altura de la celda: mso-line-height-rule: exactly; .
 * Agregar condicionales <!--[if mso]>Outlook<![endif]--> para especificaciones de estilos, fondos de imagen o estructura en Outlook.
 *  Margin (con mayúscula) funciona en Outlook.

#### B. Yahoo 

 * Centrar los elementos en una tabla con table-layout: fixed; .
 * Si un elemento tiene estilos específicos usar estilos inline con !important.

#### C. Gmail

 * Soporta estilos en el head y especificaciones en las media queries usando !important. 
 * El bloque de estilos no debe superar los 8192 carácteres.
 * Usar un bloque para estilos y otro para Media Queries. 
 * Gmail no es compatible con selectores de atributos y para Yahoo ya no es necesario el uso de ellos.

* * *