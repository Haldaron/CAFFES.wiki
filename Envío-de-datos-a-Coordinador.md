| ID | SR001 |
|----|-------|
|Nombre: | Envío de datos a coordinador |
|Referencias Cruzadas:||
|Creado por: | Germán Felipe Giraldo|
|Fecha de Creación:| 26/02/2017|
|Fecha de última actualización:|20/02/2017|
|Actores|[sistema coordinador](Sistema Coordinador)|
|Descripción| El [sistema remoto](Sistema Remoto) envía datos de sensores a el sistema coordinador. Se recibe una confirmación. El valor leído es almacenado en un registró local, junto con la hora de la medición|
|Pre-Condición|Existe comunicación con LMP90100, la cual se comprobó como se describe en [SR007-Comprobación de comunicación con LMP90100](Comprobación de comunicación con LMP90100). El RTC del dispositivo está sincronizado con el de la central ([SR009-Sincronización de RTC](Sincronización de RTC))|
|Post-Condición|Un nuevo registro de medición se ha creado en el log de temperatura|
|Flujo Normal|<ol><li>Seleccionar el canal de LMP90100 que se desea leer ([SR008-Configuración de Front End](Configuración de Front End))</li><li>Esperar un tiempo igual a 1/[ODR](LMP90100)</li><li>Leer el registro de medición del LMP90100</li><li>Comprobar que el valor obtenido se encuentre en el rango válidos</li><li>Se agrega una nueva linea al final del archivo de registro de temperatura donde se consigna la hora, la temperatura leída y el resultado de la comprobación</li></ol>| 
|Flujo alternativo||
|Notas y Asunto||