## Views

- Todas las clases dentro de views.py que realicen la lógica de un template deben nombrarse con el formato:
NombrePageView

Ejemplo: ProductoPageView, UsuarioPageView.

## Modelos

- Los nombres de los modelos deben estar en PascalCase (ejemplo: Usuario, Producto, Reserva).

## Templates

- Todos los templates deberán estar en snake_case, si dos nombres es necesario. 

## Variables y atributos 

- Todos los atributos de los modelos deben seguir el formato:
atributoNombreModelo

Ejemplos: idReserva, nombreCompletoUsuario, fechaVencimientoProducto. 

- Excepto las relaciones entre modelos, estas no seguirán un formato en específico aparte de ser nemotécnicos, se nombrarán a conveniencia del programador.

Ejemplos: usuario, reserva, productos, reseñaUsuario

- Las variables y atributos que no sean clases o modelos deben escribirse en camelCase.

Ejemplos: calificaciónReseña, totalCompra.

## Rutas
- Todos los nombres de las rutas deben estar en snake_case, si dos nombres es necesario 