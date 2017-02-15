| ID | SAA002 |
|----|-------|
|Nombre: |Ingreso de datos nuevos |
|Referencias Cruzadas:||
|Creado por: | David Andrés Roa|
|Fecha de Creación:| 15/02/2017|
|Fecha de última actualización:|15/02/2017|
|Actores|Usuario General |
|Descripción| Una vez se ha ingresado en la aplicación, el usuario ingresa los datos de pH en el suelo, pH en el tanque de fermentación y temperatura en el tanque de fermentación, en los campos creados para ello, da click en el botón "Guardar datos" para almacenar los datos en la base de datos  y en la memoria del dispositivo.|
|Trigger|Diligenciar los campos de identificación y presionar el botón "Ingresar".|
|Pre-Condición|El usuario a ingresado a la aplicación de forma correcta y ha tomado las mediciones de las variables a almacenar, es decir, pH en suelo, temperatura en tanque de fermentación y pH en tanque de fermentación.|
|Post-Condición|Se almacenan los valores ingresados de las variables ambientales medidas, las mediciones se almacenan en la memoria del dispositivo y se envían a la base de datos. |
|Flujo Normal|1. Los valores ingresados se encuentran en los rangos de medición de la variable y se almacenan en la memoria del dispositivo y se envían a la base de datos. 2. Se notifica al usuario que los datos que ha ingresado en la aplicación se almacenaron de forma correcta.| 
|Flujo alternativo|1. Los valores ingresados por el usuario, no se encuentran en los rangos establecidos, se genera una alerta que notifica que los valores de los datos ingresados no se encuentran en el rango de medición, para que el mismo usuario modifique los datos erroneos que se intentan almacenar. |
|Notas y Asunto||