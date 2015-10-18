Práctica 1.1: Concurrencia en la JVM: Eclipse
En el curso vamos a utilizar Eclipse como entorno integrado de desarrollo (IDE). 
En esta primera práctica, sin embargo, vamos a utilizarlo para analizarlo como aplicación escrita en Java que es.
* Lanza Eclipse.
* Utilizando las herramientas del sistema, mira cuántas hebras tiene lanzadas.
**  En GNU/Linux, usa ps -eO nlwp1
**  En [Windows](http://superuser.com/questions/347250/how-can-you-get-thread-count-of-running-process-in-windows-7), lanza el administrador de tareas, y en Detalles activa la columna “Threads”
* Observa que el número de hebras lanzadas es significativo.
En GNU/Linux, podemos ver el estado de cada hebra (si se esta o no ejecutando) usando:
$ ps aux -L


