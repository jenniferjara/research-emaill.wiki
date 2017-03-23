### DOCTYPE para el documento 

``` html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional //EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> 
```
### Content Type y Meta tags

* Soporte para los caracteres Unicode del documento y especifica el tipo de contenido:
``` html 
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" /> 
```
* Control en las vistas móvil 
``` html 
<meta name="viewport" content="width=device-width"> 
```
* Permite una vista responsive en Windows Phone: 
``` html 
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
``` 
* Evita que los números telefónicos aparezcan como link
``` html
<meta name="format-detection" content="telephone=no">
``` 
* Deshabilita el auto-scale en iOS 10 mail: 
``` html 
<meta name="x-apple-disable-message-reformatting"> 
```
### Estilos CSS en el head
* Colocar etiquetas para el futuro css y media queries para las vistas móviles.
```html
<style type="text/css"> 
        @media screen and (max-width: 630px) {

        }
</style>
```
* * * 
[[my internal link|https://github.com/jenniferjara/research-emaill/wiki/Estilos-en-el-Head]]
[Siguiente](https://github.com/jenniferjara/research-emaill/wiki/Estilos-en-el-Head)

* * *
[Code a Email](https://litmus.com/community/learning/24-how-to-code-a-responsive-email-from-scratch)

[Email Meta Tag](https://www.emailonacid.com/blog/article/email-development/demystifying-meta-tags-in-email)
