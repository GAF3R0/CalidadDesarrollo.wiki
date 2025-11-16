Para este proyecto, no implementamos scripts de pruebas automatizadas, pero sí definimos un plan de pruebas manuales enfocado en la validación y el rendimiento, como parte de nuestra matriz de riesgos.

Tipos de Pruebas:
Pruebas de Aceptación del Usuario (UAT): Como parte del plan de mitigación del riesgo R7 ("Falta de pruebas adecuadas"), definimos un plan de UAT. Este plan sería ejecutado por el personal administrativo y un grupo de especialistas (nuestros usuarios finales) para validar que el flujo de asignación de quirófanos es correcto y cumple con sus necesidades.
Pruebas de Carga (Stress Testing): Para mitigar el riesgo R6 ("Problemas de rendimiento"), planeamos realizar pruebas de carga. La idea era simular 100 usuarios concurrentes registrando cirugías al mismo tiempo para asegurar que la base de datos y el backend respondieran bien.
Cobertura de Tests
La cobertura no se midió con herramientas, sino que se enfocó en la validación funcional a través del UAT, asegurando que todos los casos de uso (desde "Gestionar Pacientes" hasta "Registrar Cirugía de Emergencia") funcionaran como se especificó.