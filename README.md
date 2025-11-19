## 👨‍💻 Autor

Kevin Rico

------------------------------------------------------------------------

# 📦 API REST con Node.js, Express y MySQL

Este proyecto consiste en la creación de una API REST utilizando
Node.js, **Express y MySQL, implementando los métodos **GET,
POST, PUT y DELETE*, además del uso de *CORS para permitir
solicitudes desde diferentes orígenes.


------------------------------------------------------------------------

## 🚀 Tecnologías utilizadas

-   Node.js\
-   Express.js\
-   MySQL (mysql2)\
-   CORS

------------------------------------------------------------------------

## 📁 Estructura del proyecto

    api/
    │── index.js
    │── db.js
    │── package.json
    │── package-lock.json   (generado automáticamente)
    │── node_modules/       (generado automáticamente)

------------------------------------------------------------------------

## 📌 Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

-   Node.js (v16 o superior)
-   MySQL Server
-   Postman o Thunder Client (opcional para pruebas)

------------------------------------------------------------------------

## 🛠 Instalación del proyecto

Clona el repositorio:

 bash
git clone https://github.com/tuusuario/tu-repo.git
cd tu-repo


Instala las dependencias:

 bash
npm install


Esto generará automáticamente:\
- node_modules/\
- package-lock.json

------------------------------------------------------------------------

## 🗄 Creación de la base de datos en MySQL

Ejecuta los siguientes comandos en MySQL:

 sql
CREATE DATABASE IF NOT EXISTS api_prueba;

USE api_prueba;

CREATE TABLE IF NOT EXISTS productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    precio DECIMAL(10,2)
);


------------------------------------------------------------------------

## 🔧 Configuración de conexión a MySQL

En el archivo db.js, configura tus credenciales:

 js
const db = mysql.createConnection({
    host: "localhost",
    user: "root",
    password: "",
    database: "api_prueba"
});


------------------------------------------------------------------------

## ▶ Ejecutar el servidor

 bash
node index.js


Si todo está correcto, verás:

    Conexión MySQL exitosa
    API corriendo en http://localhost:3000

------------------------------------------------------------------------

# 📡 Endpoints de la API

## 🔹 GET --- Obtener todos los productos

    GET http://localhost:3000/productos

------------------------------------------------------------------------

## 🔹 POST --- Crear un producto

    POST http://localhost:3000/productos
    Content-Type: application/json

Body:

 json
{
  "nombre": "Pan",
  "precio": 2500
}


------------------------------------------------------------------------

## 🔹 PUT --- Actualizar un producto

    PUT http://localhost:3000/productos/:id

Body:

 json
{
  "nombre": "Pan integral",
  "precio": 2800
}


------------------------------------------------------------------------

## 🔹 DELETE --- Eliminar un producto

    DELETE http://localhost:3000/productos/:id
