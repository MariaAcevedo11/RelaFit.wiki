# Reglas de programación

## **Reglas para Vistas (Views)**

Todas las views deben implementarse como Clases, no funciones.

Todas las clases dentro de views.py deben nombrarse con el formato:
NombrePageView

Ejemplo: ProductoPageView, UsuarioPageView.

## **Reglas para Modelos (Models)**

Todos los atributos de los modelos deben seguir el formato:
atributoNombreModelo

Ejemplos: idReserva, nombreCompletoUsuario, fechaVencimientoProducto. 

Excepto las relaciones entre clases, estas seguirán el siguiente formato: 

clase 

Ejemplos: usuario, reserva, producto


Los nombres de los modelos deben estar en PascalCase (ejemplo: Usuario, Producto, ItemCarrito).

## **Reglas para Templates**

Todos los templates deben ser archivos HTML.

Todos los templates deben extender de base.html.


## **Reglas para Variables y Atributos**

Las variables y atributos que no sean clases o modelos deben escribirse en camelCase.

Ejemplos: numeroItems, totalCompra.

Todas las variables deben ser nemotécnicas y descriptivas (evitar abreviaturas confusas).