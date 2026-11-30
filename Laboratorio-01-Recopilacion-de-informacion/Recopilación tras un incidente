Recopilación de información luego de un incidente

Objetivos:
•	Aprender a recopilar información después de un incidente.
•	Familiarizarme con los comandos de Linux para consultar registros y procesos.
•	Practicar la documentación de los hallazgos en un reporte ordenado, siguiendo el proceso de un equipo de respuesta a incidentes.

Descripción del laboratorio:
Inicialmente empleé el comando sudo su para acceder al modo de usuario raíz; con este creé un archivo llamado report.txt con la fecha y hora de inicio. En este archivo imprimí toda la información del sistema con el comando uname -a; seguidamente, mediante el comando ifconfig -a, añadí toda la información de la interfaz de red al archivo. Para recopilar las estadísticas de red utilicé el comando netstat -ano, el cual permitiría tener datos de todos los sockets.
Mediante el comando ps -axu enlisté los procesos actuales que se ejecutan en el sistema y lo agregué al archivo de reporte. Para listar direcciones IP en lugar de intentar determinar nombres de host ejecuté el comando route -n, y para finalizar la recolección de información utilicé el comando date, añadí la fecha y hora y procedí a revisar la información recopilada en el archivo report.txt.
Para finalizar el reporte, revisé los registros auth.log, btmp y wtmp, los cuales contienen información que podría ser importante para la investigación.

## Evidencias

![Sudo](01-Sudo.png)

![Revisión del reporte](02-Revision del reporte.png)

![auth.log y btmp](03-auth.log y btmp.png)

![wtmp y salida del laboratorio](04-wtmp y salida del laboratorio.png)

Herramientas: Linux (Ubuntu), terminal.

