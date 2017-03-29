Esta es una estructura básica para empezar a maquetar un email

``` html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional //EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="es">
<head>
        <!-- Soporte para los caracteres del documento a tráves de varios clientes de mail -->
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <!-- Control el tamaño en que el navegador muestra el mail -->
        <meta name="viewport" content="width=device-width">
        <!-- Permite una vista adaptable en windows phone -->
        <meta http-equiv="X-UA-Compatible" content="IE=edge" />
        
        <!-- Evitan que iOS convierta a direcciones y números de teléfono en enlaces -->
        <meta name="format-detection" content="date=no">
        <meta name="format-detection" content="telephone=no">
        <!-- Evita la escala automatica en iOS 10 mail -->
        <meta name="x-apple-disable-message-reformatting"> 

        <title>Título del email</title>

        <style>

            /*aquí van los estilos*/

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


Referencias: [Code a Email](https://litmus.com/community/learning/24-how-to-code-a-responsive-email-from-scratch) / [Email Meta Tag](https://www.emailonacid.com/blog/article/email-development/demystifying-meta-tags-in-email) 

* * * 
**Siguiente:** [**Estilos**](https://github.com/jenniferjara/research-emaill/wiki/Gu%C3%ADa-para-los-estilos-(CSS))
* * *