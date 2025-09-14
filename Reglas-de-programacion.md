# Reglas de programación

## **Reglas para Vistas (Views)**

- Todas las views deben implementarse como Clases, no funciones.

- Todas las clases dentro de views.py que realicen la lógica de un template deben nombrarse con el formato:
NombrePageView

Ejemplo: ProductoPageView, UsuarioPageView.

## **Reglas para Modelos (Models)**

- Los nombres de los modelos deben estar en PascalCase (ejemplo: Usuario, Producto, Reserva).

- Solo deben existir modelos que existan en el diagrama de clases. 

## **Reglas para Templates**

- Todos los templates deben ser archivos HTML.
- Todos los templates deben extender de base.html.
- Todos los templates deberán estar en snake_case, si dos nombres es necesario. 


## **Reglas para Variables y Atributos**

- Todas las variables deben ser nemotécnicas y descriptivas (evitar abreviaturas confusas).

- Todos los atributos de los modelos deben seguir el formato:
atributoNombreModelo

Ejemplos: idReserva, nombreCompletoUsuario, fechaVencimientoProducto. 

- Excepto las relaciones entre modelos, estas no seguirán un formato en específico aparte de ser nemotécnicos, se nombrarán a conveniencia del programador.

Ejemplos: usuario, reserva, productos, reseñaUsuario

- Las variables y atributos que no sean clases o modelos deben escribirse en camelCase.

Ejemplos: calificaciónReseña, totalCompra.

## **Reglas para Rutas**

- Todos los nombres de las rutas deben estar en snake_case, si dos nombres es necesario 
- Todas las rutas deben de venir de un view como clase (.as_view())