# 📌 Guía de JSON

El JavaScript Object Notation (JSON) es un formato ligero de intercambio de datos. Se basa en una sintaxis fácil de leer y escribir tanto para humanos como para máquinas. Aunque deriva de JavaScript, es compatible con casi todos los lenguajes de programación.

---

## 🤔 ¿Para qué sirve JSON?
- **Intercambio de datos entre sistemas**: es común en aplicaciones web para enviar y recibir información entre el servidor y el cliente.
- **Almacenamiento de datos**: se usa en archivos de configuración y bases de datos NoSQL (como MongoDB).
- **API's y Servicios Web**: muchas APIs utilizan JSON para enviar respuestas en formato estructurado.

---

## 📝 Estructuras y elementos 
- **Objetos**: son colecciones de pares clave-valor encerradas entre `{}`
- **Arrays**: listas ordenadas con valores encerradas entre `[]`
- **Tipos de datos**: cadenas de texto, números, booleanos, nulos,...

```json
{
  "nombre": "Ana",	
  "edad": 25,		
  "casado": false,	
  "hobbies": ["leer", "viajar", "cocinar"],	
  "vehiculo": null	

  "direccion": {	
    "calle": "Av. Principal",
    "ciudad": "Madrid",
    "pais": "España"
  }
}
```

> [!NOTE]
> Las cadenas claves van ente comillas `" "`. Y además, los valores pueden ser varios tipos de datos, no tienen porqué ser los mismos.

---

## 🚀 Cómo obtener datos de una API con JSON
Las APIs (Application Programming Interfaces) permiten que diferentes sistemas se comuniquen entre sí. En el contexto de las aplicaciones web, se utilizan para obtener y enviar datos de servidores. JSON es el formato más común en el que se reciben estos datos.

Para obtener datos de una API en JavaScript, utilizamos la función `fetch()`, que permite hacer solicitudes HTTP. La estructura básica de `fetch()` es la siguiente:

```javascript
fetch('https://api.ejemplo.com/datos')
  .then(response => response.json())	// Convertimos la respuesta a JSON
  .then(data => console.log(data))	// Usamos los datos obtenidos
  .catch(error => console.error('Error:', error));	// Manejo de errores
```

- `fetch(url)` hace una solicitud HTTP a la URL especificada.
- `.then(response => response.json())` convierte la respuesta en un objeto JSON.
- `.then(data => console.log(data))` usa los datos recibidos.
- `.catch(error => console.error('Error:', error))` captura y muestra errores en caso de fallo en la petición.

---

## 🤝🏻 Acceder a datos específicos de una API
Dependiendo de como queramos acceder a los datos de una API utilizaremos específicamente de una forma. Si queremos escoger una API externa con utilizaremos `fetch()` y si queremos acceder desde una base de datos local con `JSON.parse()`.

####  Obteniendo datos desde una URL (API - Externa):
- Se usa `await fetch(URL)` para obtener la respuesta.
- Se convierte la respuesta a JSON con `await respuesta.json()`
- Se accede a los datos con `datos.daily.sunrise[0]`
- Se captura cualquier error con `try...catch`

```javascript
const URL = "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.409985&daily=weather_code,sunrise,rain_sum&timezone=Europe%2FBerlin";

async function obtenerDatosAPI() {
    try {
        let respuesta = await fetch(URL);	// Hacemos la solicitud HTTP
        let datos = await respuesta.json(); 	// Convertimos la respuesta en JSON
        
        // Accedemos a los datos específicos de la API
        let valor = datos.daily.sunrise[0];	// Ejemplo: obtener la primera hora de amanecer
        
        // Mostramos el dato en el HTML
        document.getElementById("dato-api").innerText = `Hora de amanecer: ${valor}`;
    } catch (error) {
        console.error("Error al obtener los datos:", error);
    }
}

// Llamamos a la función al cargar la página
obtenerDatosAPI();
```

####  Obteniendo datos desde una base de datos local (cadena - JSON):
- `JSON.parse(datos)` convierte la cadena JSON en un objeto.
- Se accede a los datos con `persona.nombre`, `persona.edad`, `persona.hijo.nombre`,...
- Los valores se muestran en el HTML.

```javascript
const datos = '{"nombre": "pepe", "edad": 25, "hijo":{"nombre": "paco", "edad":21}}';

function obtenerDatosLocal() {
    let persona = JSON.parse(datos);	// Convertimos la cadena JSON en un objeto

    // Mostramos los datos en el HTML
    document.getElementById("nombre-persona").innerText = `Nombre: ${persona.nombre}`;
    document.getElementById("edad-persona").innerText = `Edad: ${persona.edad}`;
    document.getElementById("nombre-hijo").innerText = `Hijo: ${persona.hijo.nombre}, Edad: ${persona.hijo.edad}`;
}

// Llamamos a la función al cargar la página
obtenerDatosLocal();
```
####  Para mostrar la información de ambos scripts el HTML será:  

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo JSON</title>
</head>
<body>

    <h2>Datos desde API:</h2>
    <p id="dato-api">Cargando...</p>

    <h2>Datos desde Base de Datos Local:</h2>
    <p id="nombre-persona"></p>
    <p id="edad-persona"></p>
    <p id="nombre-hijo"></p>

    <script src="script.js"></script>

</body>
</html>
```
---

## 💡 Revisar los datos de la API's
Algunos consejos para la utilización de las API's: 
1. Antes de hacer nada, revisa la estructura con `console.log()`, así sabes exactamente qué tienes enfrente.
2. Si ves que la información está dentro de corchetes `[]`, significa que es una lista, así que tienes que acceder a un elemento usando un número, como el primero `[0]`.
3. Si el contenido está dentro de llaves `{}`, significa que es un objeto, así que puedes acceder directo a la propiedad que necesitas.
4. Si una propiedad contiene una lista dentro, no olvides elegir el primer elemento antes de usarlo.
5. Si no estás segura de si algo es una lista o no, puedes comprobarlo antes para evitar errores.

---

## 💼 Consideraciones al trabajar con API's
- **CORS (Cross-Origin Resource Sharing):** algunas API's restringen quién puede acceder a sus datos.
- **Autenticación:** muchas API's requieren claves API o tokens de acceso.
- **Manejo de errores:** siempre es recomendable gestionar posibles errores con `.catch()`
- **Límites de uso:** algunas API's imponen restricciones en la cantidad de solicitudes por minuto u hora.
