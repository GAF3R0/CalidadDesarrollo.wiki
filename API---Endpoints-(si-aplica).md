El backend es una API REST que se comunica con el frontend. La autenticación se maneja con JWT.
Aunque no tenemos una documentación de Swagger, los diagramas de secuencia  definen la lógica de los endpoints.
Ejemplos de Endpoints :

Autenticación:
POST /api/auth/login: (Valida usuario y retorna un JWT).

Pacientes:
POST /api/pacientes: (Corresponde a Crear(Datos) ).
GET /api/pacientes: (Corresponde a Solicitar Lista() ).

Especialistas:
POST /api/especialistas: (Corresponde a Crear(Datos) ).
GET /api/especialistas: (Corresponde a Solicitar Lista() ).

Cirugías:
POST /api/cirugias: (Corresponde a Programar(Datos) ).
POST /api/cirugias/emergencia: (Corresponde a Registrar(Datos) )
