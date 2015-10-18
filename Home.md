# Práctica 1.1: Concurrencia en la JVM: Eclipse
En el curso vamos a utilizar Eclipse como entorno integrado de desarrollo (IDE). 
En esta primera práctica, sin embargo, vamos a utilizarlo para analizarlo como aplicación escrita en Java que es.
* Lanza Eclipse.
* Utilizando las herramientas del sistema, mira cuántas hebras tiene lanzadas.
* En GNU/Linux, usa ps -eO nlwp1
* En [Windows](http://superuser.com/questions/347250/how-can-you-get-thread-count-of-running-process-in-windows-7), lanza el administrador de tareas, y en Detalles activa la columna “Threads”
* Observa que el número de hebras lanzadas es significativo.
En GNU/Linux, podemos ver el estado de cada hebra (si se esta o no ejecutando) usando:
$ ps aux -L

* ax: muestra los procesos de todos los usuarios, incluso los que no estén
asociados a ningún terminal.

* u: muestra columnas adicionales, como el usuario al que pertenece el
proceso, tiempo de ejecución, etcétera.
* -L: muestra las hebras de manera independiente.

En la columna STAT puedes ver el estado de cada hebra. Algunas de las letras que pueden aparecer para indicar el estado son:

* D: uninterruptible sleep (normalmente por E / S)
* R: en ejecución, o preparado a la espera de procesador.
* S: interruptible sleep (esperando a que ocurra algún evento).
* Z: zombie.

También pueden aparecer otras con información extra:

* s: lider de sesión.
* l: multihebra.
* +:proceso en primer plano (en su terminal).
* <:proceso con prioridad alta.
* N: proceso con prioridad baja.
* L: proceso con páginas bloqueadas en memoria.

En Windows, por su parte, puedes usar el monitor de rendimiento de Windows y añadir los contadores de los subprocesos, aunque es muy incómodo. También puedes utilizar Process Explorer de Sysinternals. Pulsa la tecla de windows y la R e introduce lo siquiente: \\live.sysinternals.com\procexp.exe

![Process Explorer](http://cdn9.howtogeek.com/wp-content/uploads/2014/03/Windows_8_1__More_crapware__conduit__etc___Running_.jpg)

Ten en cuenta que el porcentaje informado de uso de la CPU es diferente;
se muestra 100 % cuando todos los procesadores están en su uso máximo. 
En que estado estan las hebras de Eclipse?

# Practica 1.2: Las hebras desde dentro de la JVIVI

En la práctica 1.1 hemos visto que la ejecución de Eclipse hace uso de multitud de hebras; las hemos detectado gracias a las herramientas del sistema Operativo.
La JVM de Sun/Oracle, soporta herramientas de monitorización y auditoría externa para analizar su funcionamiento. Vamos a utilizarlas para ver esas hebras.

* Con Eclipse aún lanzado, ejecuta VisualVM (jvisualvm en Linux).
* En el lado izquierdo de la ventana veras los "procesos Java" lanzados localmente. También podríamos concertanos a máquinas remotas.
