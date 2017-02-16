| ID | SAA003 |
|----|-------|
|Nombre: |Gráfica de datos históricos |
|Referencias Cruzadas:||
|Creado por: | David Andrés Roa|
|Fecha de Creación:| 15/02/2017|
|Fecha de última actualización:|15/02/2017|
|Actores|Usuario General |
|Descripción| Los usuarios que se encuentran registrados en la base de datos, pueden generar una gráfica que presenta los valores históricos de los datos registrados de cada un de las variables atmosféricas de la finca de cada usuario.|
|Trigger|Diligenciar los campos de identificación y presionar el botón "Ingresar".|
|Pre-Condición|El usuario ha sido creado anteriormente en la base de datos del proyecto|
|Post-Condición|El usuario podrá ingresar los valores de las variables ambientales que requieren ser almacenadas en el sistema de almacenamiento alterno, tales como: pH en el suelo, pH en el tanque de fermentación y temperatura en el tanque de fermentación. Adicional a esto, podrá ver para cada variable medida de forma remota o por medición manual, una gráfica del comportamiento histórico de la misma variable en la finca a la pertenece el usuario. |
|Flujo Normal|1. Ingresa los datos de identificación para acceder a la aplicación. 2. El usuario pide los datos históricos a la base de datos para realizar la gráfica. 3. Se realiza la gráfica del los históricos de las variables ambientales.| 
|Flujo alternativo|1. El usuario es rechazado por la aplicación, ya que no ha sido registrado en la base de datos, como un usuario certificado para el uso de la aplicación.|
|Notas y Asunto||