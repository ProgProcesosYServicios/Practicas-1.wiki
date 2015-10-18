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

# Práctica 1.3: Hebras de un programa sin hebras

Gracias a los nombres de las hebras (Java) podemos intuir que la JVM crea hebras de gestión para su uso interno, independientemente del programa que esté ejecutando. Si analizaste las salidas de VisualVM, jConsole y
jstack, habrás notado al menos las hebras JMX Connection y RMO TCP Connection que se crean para atender las consultas externas de auditoría y monitorización) así como G C Task Thread (recolector de basura) y Cn
CompilerThread del compilador JIT.

Había más hebras con nombres menos signiñcativos. Para saber si eran hebras internas de la JVM o hebras lanzadas por el propio Eclipse, vamos a hacer nuestro primer programa sencillo. Tendrá únicamente un bucle infinito)
de modo que estaremos seguros de que el programa tendrá una única hebra “de usuario” (escrito por el programador de Java).

* Crea un proyecto nuevo en Eclipse y llámalo Bucle1nfinito. Crea una clase Bucle1nfinito con el siguiente código:
```
package libro.azul;
public class Bucle1nfinito
    public static void main(String [] args)
         while (true);
    }
}
```
* Ejecútalo desde una consola:
```
java -cp . libro.azul.Bucle1nfinito
```
* Usando ``` ps -eo nlwp ``` mira el número de hebras.

* Comienza a monitorizar el programa desde VisualVM. Mira el número de hebras y comprueba que el número es mucho menor.

* Vuelve a mirar el número de hebras del sistema. Observa que ha crecido.

* Como jConsole, VisualVM es intrusivo porque fuerza a la creación de hebras adicionales en el proceso J ava.

* Detén el programa (pulsando Ctrl-C). Lánzalo de nuevo y vuelve a comprobar el número de hebras usando ps.

* Usa jstack para ver las hebras, y cuéntalas.

*Dado que jst ack nos muestra la pila de llamadas, ¿encuentras la hebra que ejecuta nuestro bucle inñnito? ¿Cómo se llama? Todas las demás son hebras de gestión internas de la JVM.


# Práctica 1.4: Nuestra primera hebra

Las hebras en Java heredan de la clase java.lang.Thread. Para crear una nueva hebra) creamos una subclase suya, y reimplementamos el método público void run(). Ese método no debe llamarse directamente, porque de hacerlo se ejecutaría en la hebra del método invocante. Para lanzar la hebra) se llama al método start (). La J VM se encargará de realizar las operaciones subyacentes para conseguir ejecutar el código del método run() de manera
independiente en un nuevo hilo de ejecución.

* Crea un nuevo proyecto en Eclipse y llámalo PrimeraHebra. Crea una nueva clase con ese mismo nombre y escribe el siguiente código:

```
package libro.azul;

class MiHebra extends Thread {

	public void run() {

		// Bucle infinito.
		while(true)
			;
		
	} // run

} // MiHebra


public class PrimeraHebra {

	public static void main(String[] args) {
		
		MiHebra mh = new MiHebra();
		mh.start();
		
		// Bucle infinito.
		while(true)
			;

	} // main

} // class PrimeraHebra

```

Observa que, por claridad, hay dos clases, una pública que contiene el main, y otra que no lo es que hereda de java.lang.Thread. Tanto el programa principal como el método run() de la nueva hebra contienen
un bucle infnito.

* Lanza la aplicación:
```
java -cp . libro.azul.PrimeraHebra
```

* Utiliza ``` ps -eo nlwp ``` para averiguar el número de hebras que tiene el proceso. Verás que hay una más de las que había en la práctica 1.3.

* Utiliza ```ps aux -L``` o Process Explorer para ver el estado de las hebras.
Cuántas hay en ejecución?

* Usa jstack para ver las hebras Java. ¿Qué nombre recibe la hebra asociada al objeto de la clase MiHebra?

* Lanza VisualVM y monitoriza el programa. ¿Cuántas hebras ves? ¿Esta la hebra nueva? ¿En que estado están ella y main?

* Modifica el código y sustituye la llamada ```mh.start()``` por ```mh.run()```. Repite todas las pruebas anteriores. ¿Qué ocurre?