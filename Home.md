# KODIFIKADES - Wiki :page_facing_up: - Panel Administración Empleados 


## Interfaz Gráfica
![1](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/dd3be17b-cd36-408c-996d-d9a8b846aacf)


## Campos  
![campos](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/fcfd66bb-6ed7-4389-98b3-9f29ff967bef)


## ComboBox Estado  
![estado](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/a77d2671-3160-4ab2-b3ff-9480bc0430b3)


## ComboBox Departamento  
![departamento](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/cf8998db-593a-40b3-8fd9-365044c647b1)


## Botón Agregar  
![agregar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/2964cfd5-38ee-4d01-b404-f50177e38752)  


## Botón Actualizar  
![actualizar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/f93ca852-bd2d-48b7-a6ec-e6e38a877334)


## Botón Eliminar  
![eliminar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/35055de3-ff7b-4491-9226-8f2c9b250ceb)


## Botón Seleccionar  
![seleccionar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/25d41d4e-4155-480a-a45f-b46f1156a842)


## Botón Buscar  
![buscar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/94db7d41-9e8a-4345-bb70-f128ad4597f6)


## Visualizador  
![visualizador](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/fe9684ee-36bd-471e-ab1e-2308a021ee9f)
 

## Base de datos (PostgreSQL)
![database](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/c3acf0ea-e4e5-4761-9e81-611726ddae8b)


## Logos  
![logos](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/5a50caec-b8da-498e-b6b9-b232b5bf5e0f)


## Buscar ID
![buscar id](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/70d3462c-3bba-4970-a57e-76845656b07a)


## Ventanas Emergentes  
![datosObligatorios](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/a30161bf-f90c-44a2-bde9-7b80b82d3585)  
![confirmarEliminar](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/527e3c81-f174-4d6a-a804-8028243be4ae)


## Base de datos "empleados" en pgAdmin  
![basedatos](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/49ef1072-0ff3-4e2e-b776-a84f9b00370d)


##  Librerías necesarias para el uso del programa

* ### `pip install psycopg2`  
* ### `pip install tkinter`  
* ### `pip install pillow`  
Para correr el programa se debe ingresar al archivo **main.py** y ejecutar desde ahí.

## Configuración de PostgreSQL
En el archivo **conexion.py** se puede editar la configuración para conectarse a PostgreSQL.


![image](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/9b65e6ca-0b5b-47df-91bd-709def664e49)  
![conexion](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/95185d5a-4ca0-4565-b1de-b352a774b16c)


## Botón Agregar  
Este botón nos permite añadir nuevos empleados. Es posible realizar una inserción rápida (únicamente con el nombre, apellido y DNI) esto es muy útil porque no obliga al usuario a completar todos los datos para agregar una persona. Cuando los datos obligatorios no están completados, aparecerá una ventana emergente indicando que debemos completar los campos faltantes agregar a un empleado el campo ID se autoincrementa esto quiere decir que la base de datos se encarga de gestionar el número de ID.

## Botón Actualizar
Nos permite modificar cualquier campo en todo momento. Para actualizar a un empleado únicamente debemos seleccionarlo y cambiar el dato que deseamos modificar, luego damos click en el botón y los cambios se reflejaran tanto en el visualizador como en la base de datos.

## Botón Eliminar
Cuando un empleado ya no tiene relación con la empresa es posible borrarlo de la base de datos, para ello debemos seleccionarlo y dar click en el botón eliminar. El programa mostrará una ventana emergente para avisarnos de que estamos a punto de borrar un registro y nos pedirá una confirmación.

## Botón Seleccionar
Este botón nos permite cargar todos los datos del empleado que hayamos introducido en algún momento en los campos. Para usarlo simplemente damos click en el registro que deseamos seleccionar y posteriormente damos click en el botón.

## Botón Buscar
Podemos buscar empleados de varias formas. La primera es buscar por número de ID. También podemos buscar por el nombre, apellido, DNI. Otra función interesante es que podemos buscar por estado y departamento. Esto es especialmente útil porque por ejemplo, en un momento determinado tal vez necesitemos saber que personas trabajan en el departamento de "Sistemas" o que empleados están con el estado "Licencia".

## Visualizador
El visualizador es una parte muy importante del programa, ya que nos permite observar todos los datos cargados de la misma forma en como los veríamos directamente de la base de datos. También nos permite interactuar con los mismos, pudiendo seleccionar un registro, eliminarlo, actualizarlo, etc.

## Gracias por haber leído nuestra Wiki:heart:
![kodifikades](https://github.com/CodeSystem2022/Kodifikades_Proyecto_Python/assets/81488933/0c3a76ca-54ea-44af-ab48-db091b5589b0)


