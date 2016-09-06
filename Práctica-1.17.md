# Práctica 1.17: Ejecución de hebras con objetos Runnable

En todas las prácticas anteriores hemos creado hebras de la misma forma: hemos creado una subclase de la clase `Thread`, sobreescrito el método `run() `y llamado al método `start() `de uno de sus ob jetos.

Este mecanismo es poco versátil, porque al tener que heredar de `Thread` nuestra clase no podrá hacerlo de alguna otra clase.

Una alternativa es hacer una clase que _implemente_ el _interfaz_ `Runnable`, y utilizar un objeto de la clase Thread para que “lo ejecute”. Para eso, la clase `Thread` consta de un constructor que recibe un objeto Runnable como
parámetro. Cuando se llama al método `start() `de una hebra a la que se le ha pasado uno de tales objetos llama al método `run()` del `Runnable` desde su propio método `run()`, por lo que se ejecutará en un hilo diferente.

1.- Haz una copia del proyecto de la práctica 1.4. Renombra (refactoriza) la clase pública a `PrimerRunnable`

2.- Modifica la clase MiHebra para que en lugar de extender la clase `Thread` implemente el interfaz `Runnable`. Como el nombre del método que hay que implementar es el mismo, no es necesario realizar ningún otro
cambio.

3.- Modifica el programa principal para crear un objeto de la clase anterior, y un objeto de la clase Thread que reciba en el constructor el otro. Llama a su método `start()`.

```

class MiRunnable implements Runnable {
 
  
    public void run() {
 
        // Bucle infinito.
        while(true)
            ;
         
    } // run
 
} // MiRunnable
 
//-------------------------------------------------------------------
 

public class PrimerRunnable {
 

    public static void main(String[] args) {
         
        MiRunnable mr = new MiRunnable();
        Thread t = new Thread(mr);
        t.start();
         
        // Bucle infinito.
        while(true)
            ;
 
    } // main
 
} // class PrimerRunnable

```

En general, este método de crear nuevas hebras _es el recomendado_, y es preferible al de heredar de la clase `Thread` al darnos la posibilidad de heredar de cualquier otra clase.