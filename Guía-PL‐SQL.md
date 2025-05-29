# Estructuras de Control 
## Condicional `IF`
```sql
DECLARE
  v_edad NUMBER := 20;
BEGIN
  -- Verifica si la persona es mayor de edad
  IF v_edad >= 18 THEN
    DBMS_OUTPUT.PUT_LINE('Es mayor de edad');
  ELSE
    DBMS_OUTPUT.PUT_LINE('Es menor de edad');
  END IF;
END;
```

## Condicional `CASE`
```sql
DECLARE
  v_dia NUMBER := 3;
BEGIN
  -- Usa CASE para decidir qué día es
  CASE v_dia
    WHEN 1 THEN DBMS_OUTPUT.PUT_LINE('Lunes');
    WHEN 2 THEN DBMS_OUTPUT.PUT_LINE('Martes');
    WHEN 3 THEN DBMS_OUTPUT.PUT_LINE('Miércoles');
    ELSE DBMS_OUTPUT.PUT_LINE('Otro día');
  END CASE;
END;
```

## Condicional `FOR`
```sql
BEGIN
  -- Bucle que va de 1 a 5
  FOR i IN 1..5 LOOP
    DBMS_OUTPUT.PUT_LINE('Contador: ' || i);
  END LOOP;
END;
```


## Bucle `WHILE`
```sql
BEGIN
  -- Bucle que va de 1 a 5
  FOR i IN 1..5 LOOP
    DBMS_OUTPUT.PUT_LINE('Contador: ' || i);
  END LOOP;
END;
```

## Bucle `LOOP`

# Cursores
## Cursor **explícito** 


# Subprogramas
## Procedimiento
```sql
CREATE OR REPLACE PROCEDURE saludar(p_nombre IN VARCHAR2) IS
BEGIN
  DBMS_OUTPUT.PUT_LINE('Hola, ' || p_nombre);
END;
```

```sql
BEGIN
  saludar('Carlos');
END;
```

## Función 
```sql
CREATE OR REPLACE FUNCTION obtener_doble(p_num IN NUMBER) RETURN NUMBER IS
BEGIN
  RETURN p_num * 2;
END;
```

```sql
DECLARE
  resultado NUMBER;
BEGIN
  resultado := obtener_doble(5);
  DBMS_OUTPUT.PUT_LINE('El doble es: ' || resultado);
END;
```

