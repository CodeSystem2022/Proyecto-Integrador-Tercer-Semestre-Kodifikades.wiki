##  Librerías necesarias para el uso del programa

* ### `pip install psycopg2`  
* ### `pip install tkinter`  
* ### `pip install pillow`  

## Configuración de PostgreSQL
En el archivo **conexion.py** se puede editar la configuración para conectarse a PostgreSQL.

![image](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/9b65e6ca-0b5b-47df-91bd-709def664e49)  
![conexion](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/95185d5a-4ca0-4565-b1de-b352a774b16c)


## Botón Agregar  
Este botón nos permite añadir nuevos empleados. Es posible realizar una insersión rápida (unicamente con el nombre, apellido y DNI) esto es muy utíl porque no obliga al usuario a completar todos los datos para agregar una persona.
Cuando los datos obligatorios no están completados, aparecerá una ventana emergente indicando que debemos completar los campos faltantes
Al agregar a un empleado el campo ID se auto-incrementa esto quiere decir que la base de datos se encarga de gestionar el número de ID.

## Botón Actualizar
Nos permite modificar cualquier campo en todo momento. Para actualizar a un empleado unicamente debemos seleccionarlo y cambiar el dato que deseamos modificar, luego damos click en el botón y los cambios se reflejaran tanto en el visualizador como en la base de datos.

## Botón Eliminar
Cuando un empleado ya no tiene relación con la empresa es posible borrarlo de la base de datos, para ello debemos seleccionarlo y dar click en el botón eliminar. El programa mostrará una ventana emergente para avisarnos de que estamos a punto de borrar un registro y nos pedirá una confirmación.

## Botón Seleccionar
Este botón nos permite cargar todos los datos del empleado que hayamos introducido en algún momento en los campos. Para usarlo simplemente damos click en el registro que deseamos seleccionar y posteriormente damos click en el botón.

## Botón Buscar
Podemos buscar empleados de varias formas. La primera es buscar por número de ID. También podemos buscar por el nombre, apellido, DNI. Otra función interesante es que podemos buscar por estado y departamento. Esto es especialmente útil porque por ejemplo, en un momento determinado tal vez necesitemos saber que personas trabajan en el departamento de "Sistemas" o que empleados están con el estado "Licencia".

## Gracias por haber leído nuestra Wiki:heart:
![kodifikades](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/0c3a76ca-54ea-44af-ab48-db091b5589b0)


