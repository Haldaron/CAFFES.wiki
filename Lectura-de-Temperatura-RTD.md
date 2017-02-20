| ID | SR001 |
|----|-------|
|Nombre: | Lectura de Temperatura RTD |
|Referencias Cruzadas:||
|Creado por: | Germán Felipe Giraldo|
|Fecha de Creación:| 13/02/2017|
|Fecha de última actualización:|20/02/2017|
|Actores|LMP90100|
|Descripción| El sistema remoto obtiene el valor de voltaje obtenido del sensor de temperatura RTD a través del Analog Front end LMP90100. Se realiza una verificación de factibilidad del valor recibido. El valor leido es almacenado en un registró local, junto con la hora de la medición|
|Pre-Condición|Existe comunicación con LMP90100, la cual se comprobó comose describe en [SR007-Comprobación de comunicación con LMP90100](Comprobación de comunicación con LMP90100)|
|Post-Condición|Si el usuario es un usuario general podra acceder a los servicios de visualización de datos, si es un usuario admin, accederá al menú de administración de la plataforma|
|Flujo Normal|1. Ingresa a la URL de la aplicación| 
|Flujo alternativo||
|Notas y Asunto||