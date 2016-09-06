# Práctica 1.14: Cediendo el procesador: yield

En las primeras máquinas virtuales de Java, que usaban hebras verdes sin expropiación, era necesario utilizar _multitarea cooperativa_, devolviendo el control a la máquina virtual de vez en cuando si una hebra realizaba cálculos
durante un largo periodo de tiempo. Para eso se usa el método `yield()`.
Hoy su uso es muy poco habitual, dado que actualmente las máquinas virtuales usan hebras nativas. En cualquier caso, el método sigue estando disponible como “consejo” al planificador de que la hebra actual está dispuesta a ceder la CPU a otra. El planificador puede ignorar completamente la sugerencia.
Vamos a probarlo.

1.- Crea un nuevo proyecto y llámalo `Yield`. Crea una clase con ese mismo nombre.

2.- Crea una clase que herede de `Thread`. En su método `run() `haz un bucle infinito que incremente de uno en uno una variable de tipo `long`, escribiendo su valor una de cada 100 veces.

3.- Añade a esa clase un atributo _booleano_ `_tabular`, establecido desde el constructor en función de un parámetro. Si ese atributo es cierto, el método `run()` deberá escribir un `\t` antes del número.

4.- Crea dos de esas hebras en el bucle principal, pidiendo a una que escriba el `\t` y a otra que no. Lánzalas y observa el resultado. Recuerda utilizar `taskset` o `start /affinity `para restringir la ejecución a un único procesador

```

class MiHebra extends Thread {
 
    public MiHebra(boolean tabular) {
        _tabular = tabular;
    }
 
    public void run() {
         
        long i = 0;
        while(true) {
            ++i;
            if ((i % 100) == 0) {
                if (_tabular)
                    System.out.print("\t");
                System.out.println(i);
            }
        } // while
         
    } // run
 
    boolean _tabular;
 
} // MiHebra
 
//-------------------------------------------------------------------
 

public class Yield {
     

    public static void main(String[] args) {
         
        MiHebra mh = new MiHebra(false);
        mh.start();
        mh = new MiHebra(true);
        mh.start();
 
    } // main
 
} // class Yield
```

5.- Modifica la hebra para que llame a yield() cada vez que escribe el número. ¿Notas algún cambio en el comportamiento?

> Cuando utilizan un único procesador, se alternan, pero si no tienen que compartirlo, se imprime igual.

6.- En el código anterior ¿ves algún problema?

> cuando una hebra ejecute System.out.print("\t"); puede que la segunda ejecute su System.out.println(i);