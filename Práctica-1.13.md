# Práctica 1.13: Prioridades de las hebras

La clase `Thread` tiene el método `setPriority(int)` para establecer la prioridad de la hebra. Recibe un entero con la prioridad. La clase Thread define tres constantes que se pueden utilizar:

* MAX_PRIORITY: máxima prioridad posible. El valor que tiene es 10.

* NORM_PRIORITY: prioridad por defecto de las hebras. El valor es 5.

* MIN_PRIORITY: menor prioridad posible. El valor es 1.

Aunque los valores numéricos de las constantes se conozcan, se recomienda usar los nombres por ser más explícitos. Es habitual utilizar operaciones aritméticas como `NORM_PRIORITY + 1.`

1.- Crea un proyecto nuevo y llámalo Prioridades. Crea una nueva clase con el mismo nombre.

2.- Crea una clase no pública que herede de `Thread`. En el método `run() `se escribirá a sí misma y entrará en un bucle infinito.

```
class MiHebra extends Thread {
     
    public MiHebra(String name) {
        super(name);
    }
 
    public void run() {
        System.out.println("Iniciada hebra " + this);
        while(true)
            ;
         
    } // run
 
} // MiHebra

//-------------------------------------------------------------------
 
public class Prioridades {
     
    
    public static void main(String[] args) {
         
        MiHebra mh = new MiHebra("Lenta");
        mh.setPriority(Thread.MIN_PRIORITY);
        mh.start();

        mh = new MiHebra("Rapida");
        mh.setPriority(Thread.MAX_PRIORITY);
        mh.start();
 
    } // main
 
} // class Prioridades 
```

5.- Ejecuta el programa. Utiliza `taskset` (GNU/Linux) o `start / affínity` (Windows) para garantizar que se utiliza un único procesador.

6.- Utiliza `ps` para ver el uso del procesador por parte de cada una de las dos hebras. ¿Cómo explicas el resultado?

7.- Comprueba la ejecución de las hebras con VisualVM. Observa que aparecen los nombres que hemos puesto por código, en lugar de los predefinidos `Thread-X`.

8.- Dado que la J VM utiliza _hebras nativas_ y no hebras verdes, la prioridad _es dependiente de la plataforma_. En la implementación original para Solaris (con hebras verdes), se garantizaba que si una hebra de mayor prioridad
podía ser ejecutada, lo sería siempre antes que una hebra de menor prioridad.
Si había varias hebras de la misma prioridad, se usaba round-robin.

Al hacer uso de hebras nativas, la responsabilidad pasa al sistema Operativo. En Windows, por ejemplo, no hay 10 niveles de prioridad para las hebras, por lo que algunos valores numéricos de Java se mapean a la misma
prioridad real (Windows). Por si esto fuera poco, la asignación ha cambiado en algunos casos en versiones sucesivas del JDK. En GNU/Linux, por su parte, las prioridades directamente _no funcionan_.

La conclusión por tanto es que es preferible no usar prioridades en las hebras.