La arquitectura del sistema se divide en tres capas principales, como se muestra en nuestro diagrama de componentes:

Frontend (Capa de Presentación): Es la interfaz de usuario con la que interactúan el Administrador y el Especialista. Está compuesta por varios módulos que representan cada pantalla o funcionalidad principal .



Backend (Capa de Lógica de Negocio): Es el servidor que procesa todas las solicitudes. Aquí se maneja la lógica de negocio, la autenticación y la comunicación con la base de datos. Contiene los controladores, rutas de la API, modelos y middleware .




Persistencia (Capa de Datos): Es la base de datos donde se almacena toda la información del hospital, como los pacientes, especialistas, cirugías, etc..


A continuación se muestra el diagrama de componentes que diseñamos: 

Estructura de Carpetas
Aunque la estructura de carpetas puede variar, la organización lógica de nuestros componentes en el backend sigue este patrón:


/controllers: Contiene la lógica para manejar las solicitudes (ej. pacienteController.js, cirugiaController.js).



/models: Define la estructura de los datos (ej. Paciente.js, Especialista.js) que se conectan a la base de datos.



/routes: Define los endpoints de la API (ej. /api/pacientes, /api/login) y los conecta con su respectivo controlador.



/middleware: Contiene funciones que se ejecutan antes de llegar al controlador, como nuestro authMiddleware.js que valida el token JWT.

/utils o /services: Podría contener lógica de apoyo, como el manejador de archivos para reportes.

Patrones de Diseño
El proyecto sigue una arquitectura basada en el patrón MVC (Modelo-Vista-Controlador) o una variación muy similar (API RESTful con frontend separado):
Modelo: Representado por nuestros "Modelos de Datos" en el backend y el "Diagrama de Clases". Define qué datos se manejan y cómo se estructuran.


Vista: Es toda la capa de "Frontend" (Interfaz de Usuario). Es lo que el usuario ve y con lo que interactúa.


Controlador: Representado por nuestros "Controladores" y el "Gestor de Rutas" en el backend. Actúa como el intermediario que recibe las peticiones de la Vista (Frontend) y le pide al Modelo (Base de Datos) que guarde o recupere información, para luego enviarla de regreso a la Vista.