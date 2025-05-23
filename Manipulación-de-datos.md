# 1. Introducción
MySQL es un sistema de gestión de bases de datos, en el que se utiliza SQL (Structured Query Language) para gestionar datos. Permite almacenar, consultar, actualizar y administrar grandes volúmenes de datos estructurados.

```sql 
CREATE DATABASE tienda;
USE tienda;
CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    precio DECIMAL(10,2)
);
``` 

---

# 2. Añadir filas a una tabla
Cuando queremos añadir filas, estamos interpretando que queremos insertar nuevos registros (datos) en una tabla existente. Esto se hace principalmente con la sentencia `INSERT`.

## 2.1. Indicando los datos directamente
Se insertan los valores especificados directamente, los que haya en la tabla. Tenemos que tener en cuenta que los campos, el tipo de dato,... De esta forma si conoces los valores que deseas insertar será de mayor utilidad, más rápido y directo. Usando valores como `INSERT INTO ... VALUES (...); `
```sql
INSERT INTO productos (nombre, precio, stock)
VALUES ('Camisa', 19.99, 10), ('Pantalón', 29.99, 5);
```

## 2.2. Utilizando subconsultas
Además también nos podemos basar en los resultados de la consulta `SELECT` de la tabla u otra tabla existente para transferir o copiar datos. De esta manera estaríamos migrando, restaurando o transformando los datos.
```sql
INSERT INTO productos (nombre, precio, stock)
SELECT nombre, precio, stock FROM productos_backup
WHERE stock > 0;
```

## 2.3. Copiar Tablas
Duplicar la estructura de una tabla (opcionalmente los datos). Copiando para respaldar la estructura, crear nuevas versiones de la tabla con datos iniciales, pruebas sin afectar la original,...

- Copiar solamente la estructura 
```sql
CREATE TABLE copia_productos LIKE productos;
```

- Copiar la estructura y los datos
```sql
CREATE TABLE copia_productos AS
SELECT * FROM productos;
```

---

# 3. Modificar filas de una tabla
Cambiar el contenido de una o más filas existentes con la instrucción de `UPDATE`. De forma que se actualice la tabla con los campos indicados. Suele utilizarse para corregir errores en los datos, aplicar cambios globales y mantener la información actualizada. 
```sql
UPDATE productos
SET precio = precio * 1.10
WHERE stock < 5;
```

---


# 4. Eliminar filas de una tabla
Si queremos borrar los registros específicos de una tabla `DELETE`. Elimina los datos sensibles una vez se procesa. Se mantiene la base de datos limpia y ordenada. 
```sql
DELETE FROM productos
WHERE stock = 0;
```

> [!NOTE]
> Esta sentencia no afecta a la estructura de la tabla. Para eliminar toda la tabla se usa `DROP TABLE`.

---


# 5. Transacciones
Una transacción agrupa varias operaciones SQL en una única unidad lógica. Todas deben completarse correctamente; si una falla, se pueden deshacerse todas. Garantizando la integridad de los datos. Siendo fundamental en operaciones bancarias, ventas,... Se evita las inconsistencia en las que pueda haber fallos inesperados.

```sql
START TRANSACTION;

UPDATE productos SET stock = stock - 1 WHERE id = 1;
INSERT INTO ventas (producto_id, cantidad, fecha)
VALUES (1, 1, NOW());

COMMIT; -- guarda los cambios
-- o
ROLLBACK; -- deshace todo si hay error
```

Las principales instrucciones que se suelen utilizar son las siguientes:
- `BEGIN` es la que inicia una nueva transacción y todo lo que viene después será tratado como una unidad.

```sql
START TRANSACTION;
-- o
BEGIN;
```
- `COMMIT` confirma la transacción y guarda todos los cambios hechos desde el inicio. Una vez hecho los cambios no pueden deshacerse.
```sql
COMMIT;
```

- `ROLLBACK` revierte todos los cambios realizados desde que se inició la transacción. Se suele utilizar cuando ocurre un error o falla alguna condición lógica. 
```sql 
ROLLBACK;
```

## 5.1. Ejecutar una secuencia de sentencias en una transacción
Permite ejecutarse múltilples sentencias como si fuera uno solo. Si una de ellas falla, ninguno de las sentencias se aplican.

```sql
START TRANSACTION;
UPDATE cuentas SET saldo = saldo - 100 WHERE id = 1;
UPDATE cuentas SET saldo = saldo + 100 WHERE id = 2;
COMMIT; -- solo se confirma si ambos updates funcionan
```

---


# 6. Vistas actualizables
Una vista es una tabla virtual creada a partir de una consulta `SELECT`. En la que se permite representar los datos de una manera específica sin duplicarlos. Simplificando las consultas complejas, restringiendo el acceso a ciertos datos y manteniendo una capa de abstacción a los usuarios finales.
```sql
CREATE VIEW productos_disponibles AS
SELECT id, nombre, precio FROM productos
WHERE stock > 0;
```
> [!IMPORTANT]
> No todas las vistas son actualizables. Una vista no se puede modificar si se usa `DISTINCT`, funciones 
> agregadas, `GROUP BY`, `JOIN`, `UNION`,...
