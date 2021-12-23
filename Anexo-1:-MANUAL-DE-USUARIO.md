
> ***Puede consultar el manual de usuario a continuación o descargarlo en formato PDF [aquí](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Documentacion/MANUAL%20DE%20USUARIO.pdf).***

# INTRODUCCIÓN

En este manual se explica detalladamente cómo utilizar GEPI, nuestro sistema de gestión de pacientes con enfermedades infectocontagiosas para el SESCAM.

Primero, se mostrará un menú donde se informará al usuario de las opciones disponibles que podrá realizar, además del logo y el nombre de la aplicación. Cada botón corresponde con un apartado del enunciado.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Inicio.png)


# BOTÓN 1: GESTIÓN

Seleccionamos la opción desea en el desplegable para poder ver el listado de enfermedades, campañas o estudios con todas sus características.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Gestion.png)


# BOTÓN 2: SEGUIMIENTO

Al presionar el botón “Seguimiento” se abre otra ventana con la información de todas las personas registradas en la base de datos. 

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Seguimiento.png)

Para agregar una persona nueva clicamos en el botón “Añadir Persona”

* Introducimos el DNI SIN LETRA junto con el resto de los datos. 

* Como el DNI es SIN LETRA, si intentamos meter una no lo va a permitir, al igual que pasa con el teléfono.

* La fecha de nacimiento debe tener el formato AA-MM-DD. Por ejemplo, 25-07-1972.

Para registrarlo en la base de datos pulsamos el botón “Guardar”.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Aniadir%20Personas.png)

Todos los campos son obligatorios por lo que si queda algún campo vacío, el programa avisará al usuario mediante una ventana de error.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Mensaje%20Error%20A%C3%B1adir%20Personas%20Seguimiento.png)

En la ventana de seguimiento también podemos relacionar a dos o más personas en caso de necesidad por contagio. Para ello seleccionamos la primera persona en la tabla pinchando sobre ella y, después, presionamos el botón “Establecer Contactos”.

En la siguiente ventana que se abre seleccionamos las personas con las que ha tenido un contacto estrecho. Si son varias las podemos relacionar a la vez haciendo _ctrl + click_ al pinchar en ellas.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Establecer%20Contacto.png)

Se puede observar que si una persona ya tiene establecido contacto con otras, estas no salen disponibles en la lista para evitar una duplicación.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Establecer%20Contacto%20Nuevo.png)

Al final, pulsamos el botón “Establecer Contacto” para que quede registrado en la base de datos. Podemos ver el resultado pulsando el botón “Visualizar Contactos” de la ventana Seguimiento.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Contactos%20de%20la%20%20persona.png)

Si intentamos acceder a los contactos de una persona o crear nuevas relaciones sin seleccionar una saltará un mensaje de error.

Aparece la misma ventana si intentamos establecer contactos sin seleccionar ninguna fila.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Mensaje%20Error%20Contactos%20Personas.png)

Además, en la primera ventana de este apartado, Seguimiento, hay un botón que sirve para actualizar los datos de la tabla.


# BOTÓN 3: VACUNAS

Si volvemos a la ventana de inicio y pulsamos el botón “Vacunas”, aparece una ventana con varias pestañas. En la primera, podemos añadir una nueva campaña a la base de datos seleccionando el tipo de campaña en el desplegable e introduciendo los demás datos.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20Campa%C3%B1a.png)

En la pestaña “Vacunas” podemos registrar la cantidad disponible.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20Vacunas.png)

En “Personas” podemos consultar la información de todas las personas registradas (si están vacunas, en confinamiento, son vulnerables…).

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20Personas.png)

Por último, en la pestaña “SMS” tenemos la opción de seleccionar una campaña en la lista de la izquierda y enviar un mensaje de texto a las personas objetivo de dicha campaña.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20SMS.png)

Después de seleccionar la campaña y darle a enviar, el programa muestra un mensaje de confirmación.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20Confirmacion%20SMS.png)

Si no hubiésemos seleccionado la campaña, nos saltaría un mensaje de error.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Vacunas%20Seleccionar%20Campa%C3%B1a%20Error.png)


# BOTÓN 4: ESTADÍSTICAS

Esta opción solo está disponible para los directivos del SESCAM. Por eso, debes introducir la contraseña de seguridad para poder acceder a ellas.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Autentificacion.png)

Si la contraseña no es correcta, saltará un mensaje de aviso y no le permitirá el acceso.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Error%20Contrasena.png)

Una vez dentro, aparecen varias pestañas. En la primera se muestran las estadísticas generales.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Generales.png)

En la segunda se indica el número de enfermedades infectocontagiosas catalogadas, que aparecen en la lista de la izquierda. Si pinchamos en una de ellas, aparecen el número de contagios por fecha. 

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Enfermedades.png)

Abajo aparece una estadística visual del nivel de contagios en cada trimestre del año.
Si pinchamos en el botón “Leyenda”, se explica el significado de cada uno de los colores.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Leyenda.png)

En la pestaña “Campañas” se muestran el número de campañas informativas y de vacunación que se han realizado para cada una de las enfermedades. Sólo hay que seleccionar la enfermedad de la que se quieren ver los datos en la lista de la izquierda.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Campa%C3%B1as.png)

En la siguiente pestaña, “Vacunas”, se pueden consultar todas las vacunas que existen para cada enfermedad y el número de unidades disponibles de cada una de ellas.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Vacunas.png)

Para finalizar, el número de personas vacunas e infectadas asó como la relación entre ambas se muestra en la pestaña “Relaciones y Previsiones” además de la previsión de olas de contagio. Se selecciona la enfermedad en el desplegable de la izquierda y el intervalo de tiempo en el de la derecha. Si elegimos “semana”, se calcula la probabilidad de que haya una ola de contagios con los datos de las últimas tres semanas y si escogemos “mes” se hace el mismo cálculo con los valores de los últimos tres meses.

![](https://github.com/jcalzadog/ISO2-2122-BC.02/blob/main/Gepi/Imagenes/IU%20Estadisticas%20Relaciones%20y%20Previsiones.png)


# ¿CÓMO EJECUTAR LA APLICACIÓN?

**ADVERTENCIA:** 
Requiere tener instalada la máquina virtual Java versión 8 o superior.

Hay dos formas: 
* Si tenemos asociados los archivos .jar con la vm de java correctamente bastará con hacer doble click.
* Desde consola introduciendo el comando “java -jar {nombre del jar}”.


