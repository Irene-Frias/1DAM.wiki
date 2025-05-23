# 1. Introducción 
El desarrollo de un sistema de información es parte del análisis estructurado, su finalidad es identificar de forma precisa, exhaustiva y verificable las necesidades del sistema. Una vez que la abstracción conceptual del problema tome nota, se procederá a implementarla como solución informatizada. 

---
El modelo obtenido deberá contener la información más relevante de la misma para el campo de
aplicación que se está estudiando así como las relaciones que se producen entre los datos. Por tanto, el
objetivo es obtener una foto realista que sea una descripción fiel de la realidad que se quiere modelar y al
mismo tiempo, lo bastante simple para poder implementarla en un sistema real de bases de datos.
Para crear el modelo conceptual emplearemos el modelo Entidad / Relación (E/R), una técnica propuesta
por Peter Chen en 1976 junto con una notación bien definida para cada elemento del modelo. Aunque hoy
en día existen muchas notaciones gráficas, para comenzar nuestro estudio del modelo E/R emplearemos
la notación de Chen.
El primer paso será ver los diferentes elementos que tiene este modelo para representar la información.
---

# 2. Modelo E/R
El objetivo del modelo entidad-relación es la representación y definición de todos los datos que se introducen, almacenan, transforman y producen dentro de un sistema de información son tener en cuenta las necesidades tecnológicas, ni otras restrincciones.

Su implementación final es representar un modelo semántico ya que el significado de los datos dará solución al problema planteado sin importar cuál sea el SGBD que se vaya a utilizar.

Este modelo entidad-relación utiliza los conceptos abstractos de entidad, atributo y relación.


## 2.1 Entidad
La entidad es elemento fundamental, una descripción global representada mediante sustantivos. La definición concreta sería que es cualquier objeto concreto o abstracto del cual se quiere almacenar la información en el sistema.

Cada elemento concreto de una entidad es una ocurrencia o instancia. Este modelo E/R diferencia en dos tipos de entidades:

- **Fuertes:** tienen existencias por sí mismas y sus ocurrencias, no dependen de otra entidad. Corresponde a la mayoría de las entidades y son representadas mediante un rectángulo con el nombre en medio.

- **Débiles:** la existencia de sus ocurrencias depende de su existencia en las ocurrencias de otra entidad. Se representa mediante un doble rectángulo.

En general se representa el sustantivo en mayúscula y la entidad se indica en singular.
 

## 2.2 Atributos
Los atributos son las propiedades o características que queremos guardar de una entidad o de una relación. Se definen en minúscula con un único nombre en el que se hace referencia al contenido.


### 2.2.1 Tipos de Atributos
Para especificar el valor que se debe almacenar un atributo se establecen las siguientes clasificaciones:
- **Compuesto:** en caso de que contenga un valor que pueda ser dividido en partes más pequeñas con significado propio.
- **Multievaluado:** cuando para la misma instancia del atributo pueda coger varios valores.
- **Opcional:** si permite que pueda haber instancias de la entidad en las que el atributo no esté definido o no tenga valor.
- **Derivado:** cuando el valor del atributo pueda obtenerse a partir del valor o valores de los otros atributos relacionados 
- **Clave:** si el valor es único para cada ocurrencia de la entidad y por lo tanto permite identificarlo de manera única. Un atributo clave no puede ser nulo.


### 2.2.2 Claves
Todas las entidades deben identificarse unívocamente cualquier instancia de la misma.

Si la entidad es fuerte, significará que el atributo lo consigue por sí mismo o si es necesario alguna combinación de éstos. A todos los resultados obtenidos se les llama **claves candidatas** y debe seleccionar una entre varias, entendiendo el contexto en el que se esté trabajando, como **clave principal**. Las claves candidatas que no hayan sido seleccionadas se les reconoce como claves alternativas.

Cuando una entidad es débil y no dispone de atributos para identificar unívocamente sus instancias, su clave se forma con la clave principal de la entidad fuerte de la que depende más la **clave parcial** que la entidad débil.


### 2.2.3 Representación gráfica
La representación varía según la notación elegida:

![image](https://github.com/user-attachments/assets/e4de22ec-8cee-41eb-aaca-9c042613d31f)

Las restricciones de los atributos pueden combinarse entre sí. Es fácil realizar un modelo que requiera cierta complejidad utilizando representación gráfica para describir los atributos de las relaciones será complicado de .......??????

### 2.2.4 Dominio de un Atributo



## 2.3 Relacionales
### 2.3.1 Grado
### 2.3.2 Cardinalidad
### 2.3.3 Modalidad
### 2.3.4 Atributo de relación
### 2.3.5 Representaciones
### 2.3.4 Relaciones débiles
# 3. Modelo E/R Extendido
## 3.1 Restricciones en las relaciones
### 3.1.1 Exclusividad 
### 3.1.2 Exclusión 
### 3.1.3 Inclusividad 
### 3.1.4 Inclusión 
## 3.2 Jerarquías de Generalización / Especialización
## 3.3 Entidad asociativa y agregación 
### 3.3.1 Entidad asociativa
### 3.3.2 Agregación




