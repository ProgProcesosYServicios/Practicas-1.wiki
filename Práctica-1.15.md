# Practica 1.15: Suspendiendo y relanzando hebras: suspend y resume

El uso de `yield() `puede usarse como un mecanismo muy primitivo de sincronización entre hebras) pues, si el planificador nos hace caso, estaríamos cediendo el procesador a la otra hebra para que continúe. No obstante
resulta un mecanismo bastante incierto) pues yield es solo una sugerencia) y, en cualquier caso, en un sistema multiprocesador las dos hebras que pretendemos sincronizar podrían estar en ejecución siempre.

Una alternativa es el uso de `suspend()` y `resume():`

* `suspend ()`: suspende la ejecución de la hebra, de modo que no avanzará hasta que no se invoque (desde otra hebra) a su método resume().

* `resume()`: si la hebra está viva pero suspendida, se la reactiva para

que vuelva a realizar progreso (recibir el procesador).

Ten en cuenta que _ambos métodos están desaconsejados_. Su uso no se recomienda, tal y como entenderemos en prácticas posteriores. En cualquier caso aquí lo usaremos como intento de sincronización.

Lo que queremos hacer es tener las dos mismas hebras que teníamos antes, pero que se coordinen de manera que los números se escriban de manera alterna por parte de cada hebra. Para eso:

* Crearemos las dos hebras. Cada una tendrá una referencia a la otra.

* Una de las hebras se suspenderá a sí misma nada más empezar.

* Cuando una hebra escriba un número, despertará a la otra (`resume()` para que continúe, y se suspenderá a sí misma (`suspend()`).

```
class MiHebra extends Thread {
 
    public MiHebra(boolean tabular) {
        _tabular = tabular;
    }
 
    public void setOtherThread(Thread thread) {
        _thread = thread;
    }
 
    public void run() {
        if (_tabular)
            suspend();
        long i = 0;
        while(true) {
            ++i;
            if ((i % 100) == 0) {
                if (_tabular)
                    System.out.print("\t");
                System.out.println(i);
                _thread.resume();
                suspend();
            }
        } // while
         
    } // run
 
    boolean _tabular;
     
    Thread _thread;
 
} // MiHebra
 
//-------------------------------------------------------------------
 

public class SuspendResume {

    public static void main(String[] args) {
         
        MiHebra mh1 = new MiHebra(false);
        MiHebra mh2 = new MiHebra(true);
        mh1.setOtherThread(mh2);
        mh2.setOtherThread(mh1);
        mh1.start();
        mh2.start();
 
    } // main
 
} // class Yield

```

1.- Ejecuta el programa; como las hebras se coordinan entre ellas, no hace falta que fuerces el uso de un único procesador.

2.- Comprueba el resultado. ¿Es el esperado?

> Al principio parece que funciona, pero al rato se produce un deadlock

3.- Utiliza `jps` y `jstack` para ver el estado de la hebra suspendida.

4.- Ves algún problema en este programa?