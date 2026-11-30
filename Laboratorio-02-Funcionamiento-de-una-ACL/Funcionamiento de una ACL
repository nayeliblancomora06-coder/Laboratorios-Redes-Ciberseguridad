Funcionamiento de una ACL

Objetivos:

•	Entender el funcionamiento de una ACL.
•	Aprender cómo eliminar una ACL.

Descripción del laboratorio:

Inicialmente probé la conectividad en la red local, realizando ping a dos de los dispositivos que se encontraban en esta. Posteriormente realicé este mismo proceso, pero con dos dispositivos que se encontraban en redes remotas: como era de esperar, los pings a la red local funcionaron sin ningún problema y los pings a redes remotas dieron error.
Seguidamente utilicé el comando show access-lists ?, el cual me permitió ver las opciones disponibles (número o nombre de ACL). Con esto ejecuté el comando show access-lists para ver la ACL configurada en R1: esta denegaba cualquier paquete proveniente de la red 192.168.10.0/24 y permitía todo el tráfico restante de cualquier origen. Conociendo esto, apliqué el comando no ip access-group 11 out en la interfaz Serial0/0/0, que elimina la lista de acceso 11 que se tenía aplicada sobre la interfaz. Para finalizar la eliminación de la ACL, apliqué el comando no access-list 11 en modo de configuración global.
Por último, realicé ping nuevamente a los dispositivos de la red remota, obteniendo en este caso un resultado positivo.

Herramientas: Cisco Packet Tracer.
