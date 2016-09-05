# Práctica 1.3: Hebras de un programa sin hebras

Gracias a los nombres de las hebras (Java) podemos intuir que la JVM crea hebras de gestión para su uso interno, independientemente del programa que esté ejecutando. Si analizaste las salidas de VisualVM, jConsole y
jstack, habrás notado al menos las hebras JMX Connection y RMO TCP Connection que se crean para atender las consultas externas de auditoría y monitorización) así como G C Task Thread (recolector de basura) y Cn
CompilerThread del compilador JIT.

Había más hebras con nombres menos significativos. Para saber si eran hebras internas de la JVM o hebras lanzadas por el propio Eclipse, vamos a hacer nuestro primer programa sencillo. Tendrá únicamente un bucle infinito)
de modo que estaremos seguros de que el programa tendrá una única hebra “de usuario” (escrito por el programador de Java).

* Crea un proyecto nuevo en Eclipse y llámalo _BucleInfinito_. Crea una clase `BucleInfinito` con el siguiente código:

```
package libro.azul;
public class BucleInfinito
    public static void main(String [] args)
         while (true);
    }
}
```
* Ejecútalo desde una consola:
```
java -cp . libro.azul.BucleInfinito
```
* Usando ``` ps -eO nlwp ``` mira el número de hebras.

* Comienza a monitorizar el programa desde VisualVM con `jvisualvm`. Mira el número de hebras y comprueba que el número es mucho menor.

* Vuelve a mirar el número de hebras del sistema con `ps aux -L`. Observa que ha crecido.

* Como jConsole, VisualVM es intrusivo porque fuerza a la creación de hebras adicionales en el proceso Java.

* Detén el programa (pulsando Ctrl-C). Lánzalo de nuevo y vuelve a comprobar el número de hebras usando ps.

* Usa jstack para ver las hebras, averigua el pid con `jps -l`, cuéntalas.

* Dado que jstack nos muestra la pila de llamadas, ¿encuentras la hebra que ejecuta nuestro bucle infiito? ¿Cómo se llama? Todas las demás son hebras de gestión internas de la JVM.

> Sí, main