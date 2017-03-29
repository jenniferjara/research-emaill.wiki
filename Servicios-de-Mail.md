### Servicios de Mail

#### A. Outlook

 * Fuerza a Outlook a respetar la altura de la celda (td): mso-line-height-rule: exactly; .
 * Utlizar márgenes (margin) con letra mayúscula.
 * Usar condicionales ``` <!--[if mso]>Outlook<![endif]--> ``` para indicaciones de estilo, imagenes de fondo, etc en Outlook.
 * Soporta clases de estilos.

   [Emails in Outlook](https://www.emailonacid.com/blog/article/email-development/tips_and_tricks_outlook.com) / [Condicionales para Outlook](http://labs.actionrocket.co/microsoft-outlook-conditional-statements)

* * *

#### B. Yahoo 

 * Usar table-layout: fixed; para centrar los elementos de una tabla.
 * Si un elemento tiene estilos específicos usar estilos inline.

* * *

#### C. Gmail

 * Soporta estilos en el head y especificaciones en las media queries usando !important. 
 * Gmail no soporta más de 8192 cáracteres por bloque de estilos.
 * Usar un bloque para estilos y otro para Media Queries. 
 * Gmail no es compatible con selectores de atributos y en Yahoo ya no es necesario el uso de ellos.

    [CSS in Gmail](https://developers.google.com/gmail/design/reference/supported_css) / [Email Development in Gmail](https://www.emailonacid.com/blog/article/email-development/12_things_you_must_know_when_developing_for_gmail_and_gmail_mobile_apps)

* * *
**Siguiente:** [**Infografía**](https://github.com/jenniferjara/research-emaill/wiki/Infograf%C3%ADa) 
* * *