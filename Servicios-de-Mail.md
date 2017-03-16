Welcome to the research-emaill wiki!### Servicios de Mail

#### A. Outlook

* Evitar espaciado en tablas:  mso-table-lspace: 0pt !important; mso-table-rspace: 0pt !impotant; .
* Fuerza a Outlook a respetar el alto de la tabla: mso-line-height-rule: exactly; .
* Agregar condicionales <!--[if mso]>Outlook<![endif]--> para especificaciones de estilos, fondos de imagen o estructura en Outlook.
*  Margin (con mayúscula) funciona en Outlook.

#### B. Yahoo 

* Centrar los elementos en una tabla con table-layout: fixed; .
* Si un elemento tiene estilos especificos usar !important.

#### C. Gmail

* Soporta estilos en el head y especificaciones en las media queries usando !important.
* Usar un bloque para estilos generales y otro para Media Queries.
* Gmail no es compatible con selectores de atributos y para Yahoo ya no es necesario el uso de ellos.


* * *