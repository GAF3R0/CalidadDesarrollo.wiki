Requisitos Previos
Node.js (v16 o superior)

Un servidor de Base de Datos (potgres)

Git

Guía Paso a Paso
Clonar el repositorio:(https://github.com/GAF3R0/CalidadDesarrollo.git)

Instalar dependencias del Backend:

Bash

cd abmodel/backend
npm install
Configurar Backend:

Crea un archivo .env en la raíz del backend.

Añade las variables de entorno para la conexión a la base de datos y el JWT_SECRET.

Correr el Backend: npm run dev

Instalar dependencias del Frontend:

Bash

cd ../frontend
npm install
Correr el Frontend: npm run dev

Ejecución Inicial
Una vez que ambos servidores (frontend y backend) estén corriendo, puedes acceder a la aplicación en http://localhost:3000 (o el puerto que esté configurado)

esto de manera local ya que nuestro programa aun no se encuentra en la nube 
