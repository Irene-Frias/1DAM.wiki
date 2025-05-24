# 📔 Guía de Extensible Markup Language (XML)

## 📑 ¿Qué es un XML?
XML (Extensible Markup Language) es un lenguaje de marcado utilizado para almacenar y transportar datos de manera estructurada y legible tanto para humanos como para máquinas.

----

## ✍🏻 Características principales de XML
- Estructura jerárquica: Organiza los datos en un formato de árbol.
- Legible por humanos y máquinas.
- Extensible: Permite definir etiquetas personalizadas.
- Independiente de plataforma y sistema.
- Usado para intercambio de datos entre aplicaciones y servicios.

----

## 🧩 Estructura de un documento XML
- Declaramos el tipo de fichero, es opcional pero es lo que se recomienda. Se indica la versión del estándar XML utilizado `version="1.0"` y se especifica a continuación la codificación del documento `encoding="UTF-8"`   
```xml
`<?xml version="1.0" encoding="UTF-8"?>`
```
- Escogemos cual será nuestro elemento raíz (root), este será el que contenga todos los demás elementos. Además de ser único en todo el documento. 
<br> En el siguiente ejemplo, podremos ver que el elemento raíz sería `<persona>` y los demás elementos anidados serían `<nombre>`, `<edad>` y `<correo>`.

```xml
<persona>
    <nombre>Juan</nombre>
    <edad>30</edad>
    <correo>juan@example.com</correo>
</persona>
```

- Como podemos ver cada una de las etiquetas se abre y cierra correctamente.
   - `<nombre>`, etiqueta de apertura
   - `Juan`, el contenido del elemento
   - `</nombre>`, etiqueta de cierre
```xml
<nombre>Juan</nombre>
```

- Los atributos son los elementos que pueden contener y proporcionar la información adicional en formato clave-valor dentro de la etiqueta de apertura.
   - `id="123"`, atributo con identificador del usuario
   - `tipo="admin"`, atributo que indica el tipo de usuario
```xml
<usuario id="123" tipo="admin">
    <nombre>Pedro</nombre>
</usuario>
```

- Se pueden incluir comentarios en el documento y no afectan ni a la estructura ni a los datos.
```xml
<!-- Este es un comentario en XML -->
```
----

## 📏 Reglas fundamentales de XML

Para que un documento XML sea válido, debe cumplir ciertas reglas: 
1. Debe tener un único elemento raíz en todo el documento XML, que debe tener un único elemento raíz que contenga a todos los demás elementos.
2. Las etiquetas deben estar bien anidadas, y no se pueden cerrar etiquetas fuera de orden.
3. Las etiquetas deben cerrarse y no puede haber etiquetas sin cierre.
4. Los atributos deben ir entre comillas.
