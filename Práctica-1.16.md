# Práctica 1.16: Deteniendo hebras: stop y destroy

Si queremos detener una hebra que hayamos lanzado, podemos llamar a su método `stop()`. Como en el caso de `suspend()` y `resume()`) el método está desaconsejado, tal y como entenderemos en prácticas posteriores.

Internamente lo que hace la J VM es lanzar, en el interior de la ejecución de la hebra que va a ser detenida) una excepción `ThreadDeath`. Esa excepción, que no debe ser capturada, termina forzando la finalización de la hebra.
El manejador de excepciones no controladas predefinido ([práctica 1.12](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.12)) no muestra nada por la salida cuando una hebra termina debido a esa excepción, de manera que la fontanería de detención a través de una excepción pasa
desapercibida.

1.- Crea un nuevo proyecto y llámalo `Stop`. Crea una clase con ese nombre.

2.- Crea una clase no pública que herede de `Thread` y que tenga en su método `run()` un bucle infinito.

3.- En el programa principal, crea una hebra de esa clase y lánzala. Usa `sleep()` para esperar un segundo y detén la hebra con `stop()`. Para darla tiempo a terminan espera medio segundo y luego consulta su estado. Si aún sigue viva, muestra un mensaje al usuario.

```
class MiHebra extends Thread {
 
   
    public void run() {
 
        // Bucle infinito.
        while(true)
            ;
         
    } // run
 
} // MiHebra
 
//-------------------------------------------------------------------
 
public class Stop {
 
    /**
     * Programa principal. Lanza la hebra y ejecuta un bucle
     * infinito.
     * 
     * @param args Argumentos enviados desde la línea de
     * comandos. No se utilizan.
     * @throws InterruptedException 
     */
    public static void main(String[] args) throws InterruptedException {
         
        MiHebra mh = new MiHebra();
        System.out.println("Lanzamos la hebra y esperamos un momento...");
        mh.start();
        Thread.sleep(1000);
        System.out.println("Detenemos la hebra...");
        mh.stop();
        // Esperamos un momento para darla tiempo a terminar.
        Thread.sleep(500);
        if (mh.isAlive())
            System.out.println("La hebra sigue viva! Pulsa Ctrl-C para terminar...");
 
    } // main
 
} // class PrimeraHebra

```

4.- Lanza la aplicación y observa que ocurre.

5.- Modifica la hebra para que en el interior del bucle se capture (e ignore) la excepción `ThreadStop`. Lanza de nuevo el programa y comprueba
que ocurre.

Hay una versión sobrecargada de `stop()` que recibe como parámetro un objeto `Throwable` para lanzarlo en la hebra destino. Al igual que el anterior, su uso está desaconsejado.

Por último, la clase `Thread` tiene un método `destroy() `para destruir una hebra. La idea es que fuera similar a `stop()` pero mucho más drástico, eliminando la hebra sin el truco de la excepción. En la práctica _nunca se implementó_. Si se invoca) el programa compila pero al ejecutarlo salta una excepción `NoSuchMethodError`. Hoy `destroy() `está desaconsejado, por lo que nunca se llegará a implementar.