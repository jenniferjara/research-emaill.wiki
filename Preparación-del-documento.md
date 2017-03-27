Esta es una estructura básica para empezar a maquetar un email

``` html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional //EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="es">
<head>
        <!-- Soporte para los caracteres Unicode del documento y especifica el tipo de contenido -->
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <!-- Control en las vistas móvil -->
        <meta name="viewport" content="width=device-width">
        <!-- Vista responsive en Windows Phone -->
        <meta http-equiv="X-UA-Compatible" content="IE=edge" />
        
        <!-- Evita que los números telefónicos aparezcan como link -->
        <meta name="format-detection" content="telephone=no">
        <!-- Evita la escala automatica en iOS 10 mail -->
        <meta name="x-apple-disable-message-reformatting"> 
        

        <meta name="robots" content="noodp,noydir" /> 
        <meta name="description" content="Descripcion corta del email."/>

        <title>Título del email</title>

        <style>

            /*aquí van tus estilos*/

        </style>

        <style>
            @media only screen and (max-width: 900px) {
              /*....*/
            }
            @media only screen and (max-width: 600px) {
                /*.....*/
            }
        </style>

    </head>
``` 

_* retirar los comentarios para empezar a maquetar_
* * *
##### Referencias
[Code a Email](https://litmus.com/community/learning/24-how-to-code-a-responsive-email-from-scratch) / [Email Meta Tag](https://www.emailonacid.com/blog/article/email-development/demystifying-meta-tags-in-email) 
* * * 
[Next - Estilos](https://github.com/jenniferjara/research-emaill/wiki/Gu%C3%ADa-para-los-estilos-(CSS))
* * *