# 📚 Programadores Por La Paz - Semana 6

## 🎯 JSON, req.body y Peticiones POST

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📖 Objetivo

Comprender cómo recibir y procesar datos enviados por el usuario, aprender a trabajar con **JSON**, entender el uso de **req.body** en Express y construir un pequeño servicio que registre información enviada desde un cliente.

---

## 📁 Estructura del Proyecto

```
semana6/
├── 📄 preguntas-semana6.txt    # Respuestas de selección múltiple
├── 🖥️ server.js                # Servidor con rutas POST
├── 🧪 prueba-api.txt           # Resultados de pruebas de la API
├── 📄 ejemplo-incidencia.txt   # Ejemplo de JSON comunitario
└── 📄 reflexion-semana6.txt    # Reflexión sobre reportes ciudadanos
```

---

## ✅ Contenido

### 📝 Preguntas de Selección Múltiple

| Pregunta | Tema | Respuesta |
|----------|------|-----------|
| 1 | ¿Qué es JSON? | B - Formato de intercambio de datos |
| 2 | ¿Qué permite express.json()? | B - Leer datos en formato JSON |
| 3 | ¿Dónde están los datos en POST? | B - req.body |
| 4 | Objeto JSON correcto | C - { "nombre": "Juan" } |

### 🖥️ Servidor con Rutas POST

```javascript
app.post('/registro', (req, res) => {
  const nombre = req.body.nombre;
  const mensaje = req.body.mensaje;
  res.json({
    estado: "Datos recibidos",
    nombre: nombre,
    mensaje: mensaje
  });
});

app.post('/incidencia', (req, res) => {
  const tipo = req.body.tipo;
  const descripcion = req.body.descripcion;
  res.json({
    mensaje: "Incidencia registrada",
    tipo: tipo,
    descripcion: descripcion
  });
});
```

### 🧪 Resultados de Pruebas

| Ruta | JSON enviado | Respuesta del servidor |
|------|-------------|------------------------|
| POST `/registro` | `{"nombre":"Maria","mensaje":"Hola comunidad"}` | `{"estado":"Datos recibidos","nombre":"Maria","mensaje":"Hola comunidad"}` |
| POST `/incidencia` | `{"tipo":"Iluminación pública","descripcion":"Lámpara del parque no funciona"}` | `{"mensaje":"Incidencia registrada","tipo":"Iluminación pública","descripcion":"Lámpara del parque no funciona"}` |

### 🤔 Reflexión

> *"Recibir datos de forma estructurada ayuda a construir servicios más claros, organizados y útiles para la comunidad."*

---

## 🛠️ Herramientas Utilizadas

- **Node.js** - Entorno de ejecución de JavaScript
- **Express** - Framework para servidores web
- **JSON** - Formato de intercambio de datos
- **POSTMAN / Thunder Client** - Para probar rutas POST

---

## 👨‍💻 Autor

**Devin Polanco Romero**

Programa: *Programadores Por La Paz*

Universidad de Cartagena

---

## 📅 Fecha de Entrega

Semana 6 - Junio 2026

---

## 📚 Referencias

- [Express Documentation](https://expressjs.com/)
- [JSON Specification](https://www.json.org/)
- [req.body - Express](https://expressjs.com/en/api.html#req.body)
