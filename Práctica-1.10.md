# Práctica 1.10: Esperando a una hebra: join

En la práctica anterior hemos confiado que, tras esperar tres segundos en el programa principal, la hebra secundaria hubiera terminado. _Esto es muy mala idea_. La _programación concurrente no_ debe asumir un orden temporal
de ejecución entre las hebras. Si el sistema hubiera estado muy ocupado, la hebra secundaria podría haber recibido el procesador _después_ de que lo hiciera la hebra principal, incluso a pesar de los dos segundos de diferencia en la espera. Es por esto por lo que la programación concurrente es compleja;debe hacerse de manera `pesimista`, y utilizar métodos de sincronización que garanticen el orden de ejecución en los puntos en los que el programa necesite
alguno específico.

Para programar correctamente la práctica anterior, no podemos asumir que tras el `sleep` de tres segundos del `main` la hebra haya terminado. Para asegurarnos, podemos utilizar alguno de los dos siguientes métodos de la clase `Thread`:

* `Thread.State getState()`: devuelve el estado de la hebra.

* `boolean isAlive()`: indica si la hebra está viva (ha sido lanzada) y aún no ha terminado.

Utilizando cualquiera de ellos) repetiríamos el sleep si se detecta que la hebra no ha terminado aún:

```
do

Thread . sleep (3000);
while (mh.get8tate() != Thread. State.TERlX/[INATED);
```

1.- Haz una copia del proyecto de la [práctica 1.9](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.9), encierra el sleep en un bucle como el anterior y ejecútalo de nuevo.

2.- Aunque la programación concurrente deba ser pesimista, hay que reconocer que es muy poco probable que el bucle tenga que repetirse. En cualquier caso, ahora podemos reducir el tiempo del `sleep` (por ejemplo a medio segundo) para esperar menos a relanzar la hebra una vez que ha terminado. Mueve el` System.out` al interior del bucle, reduce
el tiempo a medio segundo y prueba el programa.

3.- Modifica el programa y usa `isAlive()` en lugar de `getState() `(o alrevés).

En esta práctica lo que estamos persiguiendo es esperar hasta que la hebra termine. Aunque usemos `sleep() `en realidad _es espera activa _porque tenemos que comprobar periódicamente si la hebra ha terminado. La elección de la cantidad de tiempo que esperamos entre comprobaciones afecta al tiempo de CPU que consumimos en la espera activa a costa de, en el caso peor) aumentar el tiempo que tardamos en reaccionar desde que la hebra terminó.

Un método mucho mejor de esperar la finalización de una hebra es el método `Thread. join()` que suspende la hebra actual hasta que otra termine.

1.- Haz una nueva copia del proyecto.

2.- Elimina el bucle de llamada a sleep y sustituyelo por: 
``mh. join``

Como ocurre con `sleep`, el método `join` también puede generar la excepción `InterruptedExceptíon`; no obstante como la declaramos en el prototipo del `main` no es necesario capturarla.

3.-Lanza de nuevo la aplicación. Observa que el tiempo entre la finalización de la hebra y su relanzado desde el `main` es imperceptible.

4.- Modifica la hebra para que en lugar de esperar un segundo antes de terminar, espere un minuto.

5.- Relanza la aplicación.

6.- Utiliza `ps aux -L`para ver el estado de las hebras. ¿En qué estado están?

7.- Utilizando `jps` y `jstack` mira en qué estado está la hebra `main`.

8.- Haz lo mismo con VisualVM.

Con jstack descubrimos el estado _WAITING_, que VisualVM llama Wait. Es el estado que se usa cuando la hebra está esperando que ocurra algún suceso; veremos más sobre esto en prácticas posteriores. Hay dos versiones alternativas de join() que reciben un tiempo máximo de espera a que la hebra termine. Como con sleep()) una recibe el tiempo
en milisegundos y otra en milisegundos y nanosegundos.

1.- Haz una copia del proyecto anterior.

2.- Modifícalo para que, usando join(long milis)) la hebra principal espere hasta que la hebra secundaria termine, pero escriba un “.” indicando progreso cada segundo. 

```
mh.start();

System.out.print( " [main]: Esperamos a que termine");
do{
System.out.print(".");
mh.join (1000);
while (mh.isAlive());
System.out.println();

```

3.- Utiliza jps y jstack para comprobar el estado de las dos hebras; mira también el estado con VisualVM. ¿Notas algo curioso?