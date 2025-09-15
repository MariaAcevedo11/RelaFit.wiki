# Reglas de programación

## **Reglas para Vistas**

- Todas las views deben implementarse como Clases, no funciones.

- Todas las clases dentro de views.py que tengan el formato: 
NombrePageView 
deben realizar la lógica de un template

Cada view debe encargarse de un solo template.

## **Reglas para Modelos**

- Solo deben existir modelos que existan en el diagrama de clases. 

## **Reglas para Templates**

- Todos los templates deben ser archivos HTML.
- Todos los templates deben extender de base.html.
- Todos los templates deben estar organizados en carpetas según su modelo de proveniencia. Ej: templates/producto/producto.html, templates/sesion/ sesion_list.html

## **Reglas para Variables y Atributos**

- Todas las variables deben ser nemotécnicas y descriptivas (evitar abreviaturas confusas).


## **Reglas para Rutas**

- Todas las rutas deben provenir de una clase view con .as_view()