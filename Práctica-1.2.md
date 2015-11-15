# Practica 1.2: Las hebras desde dentro de la JVIVI

En la práctica 1.1 hemos visto que la ejecución de Eclipse hace uso de multitud de hebras; las hemos detectado gracias a las herramientas del sistema Operativo.
La JVM de Sun/Oracle, soporta herramientas de monitorización y auditoría externa para analizar su funcionamiento. Vamos a utilizarlas para ver esas hebras.

* Con Eclipse aún lanzado, ejecuta VisualVM (en la carpeta bin del jdk jvisualvm).
* En el lado izquierdo de la ventana veras los "procesos Java" lanzados localmente. También podríamos conertanos a máquinas remotas y analizar los procesos Java que tenga lanzados que admitan monitorización remota.
* Verás dos procesos: eclipse, y el propio VisualVM. Haz doble clic sobre el de Eclipse, y selecciona la pestaña Threads 

![VisualVM](https://dl.dropboxusercontent.com/u/14097447/Capturas/Java%20VisualVM.PNG)

* VisualVM nos muestra información interesante sobre las hebras, incluyendo su nombre (Java).
* Observa los posibles estados de las hebras: running, sleeping, wait, monitor. Las iremos viendo cuando llegue el momento.
* Compara el número de hebras mostradas por VisualVM y por el sistema. Verás que no es igual.
* Vamos a utilizar una herramienta de monitorización distinta para versi nos muestra todas las hebras. Sin cerrar VisualVM, lanza jconsole. Como antes, selecciona el proceso asociado a Eclipse, y ve a la pestaña
Threads. De nuevo, el número total no es el mismo, aunque parece ser mayor que en VisualVM.

* Vuelve a VisualVM y mira el número de hebras. Verás que ha crecido y que coincide con el indicado por jConsole. Ve a la pestaña Monitor para ver el número de hebras en una gráfica temporal. Fíjate que el número
ha subido, justo en el instante en el que comenzamos la monitorización desde jConsole.

* Cierra jConsole. En VisualVM observa que el número de hebras no baja, al menos inmediatamente. Si eres paciente, veras que finalmente las hebras adicionales desaparecen.

* jConsole tampoco muestra todas las hebras. Ejecuta:
``` jstack <pid>```
* sustituyendo pid por el identiñcador del proceso de Eclipse. Puedes verlo en VisualVM, conseguirlo con ps 0) más cómodo, con jps -1.

* Para cada hebra, nos muestra información adicional, como la pila de llamadas actual. Cuenta el número de hebras y comprueba que hay hebras adicionales.

* Cierra la monitorización desde VisualVM.