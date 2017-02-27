| ID | SR003 |
|----|-------|
|Nombre: | Lectura de Humedad ([WaterScout SM 100](WaterScout SM 100)) |
|Referencias Cruzadas:||
|Creado por: | Germán Felipe Giraldo|
|Fecha de Creación:| 13/02/2017|
|Fecha de última actualización:|20/02/2017|
|Actores|LMP90100|
|Descripción| El sistema remoto obtiene el valor de voltaje obtenido del sensor de temperatura RTD a través del Analog Front end LMP90100. Se realiza una verificación de factibilidad del valor recibido. El valor leído es almacenado en un registró local, junto con la hora de la medición|
|Pre-Condición|Existe comunicación con LMP90100, la cual se comprobó como se describe en [SR007-Comprobación de comunicación con LMP90100](Comprobación de comunicación con LMP90100). El RTC del dispositivo está sincronizado con el de la central ([SR009-Sincronización de RTC](Sincronización de RTC))|
|Post-Condición|Un nuevo registro de medición se ha creado en el log de temperatura|
|Flujo Normal|<ol><li>Seleccionar el canal de LMP90100 que se desea leer ([SR008-Configuración de Front End](Configuración de Front End))</li><li>Esperar un tiempo igual a 1/[ODR](LMP90100)</li><li>Leer el registro de medición del LMP90100</li><li>Comprobar que el valor obtenido se encuentre en el rango válidos</li><li>Se agrega una nueva linea al final del archivo de registro de temperatura donde se consigna la hora, la temperatura leída y el resultado de la comprobación</li></ol>| 
|Flujo alternativo||
|Notas y Asunto||