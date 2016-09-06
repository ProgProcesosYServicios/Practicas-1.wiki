# Práctica 1.9: Relanzando una hebra. Thread.State

En esta práctica vamos a aprovechar nuestro recién adquirido conocimiento del sleep() para hacer una hebra que termina un segundo después de haber sido iniciada, y que es relanzada desde el bucle principal.

1.- Crea un nuevo proyecto y llámalo RelanzandoHebra. Crea una clase del mismo nombre.

2.- Crea una clase que sea una hebra que duerma un segundo y termine. Escribe por la salida estándar lo que hace para que el usuario sepa que está pasando.

3.- En el programa principal, lanza una hebra, espera tres segundos para dar tiempo a que termine, y relánzala por segunda vez llamando al método start

```
class MiHebra3 extends Thread {

	public void run() {

		System.out.println("[hebra]:\tDormimos un rato.");
		try {
			Thread.sleep(1000);
		} catch (InterruptedException e) {
			// Ignoramos la excepción.
		}
		System.out.println("[hebra]:\tTerminamos.");
		
	} // run

} // MiHebra

//-------------------------------------------------------------------


public class RelanzandoHebra {
	
	/**
	 * Programa principal.
	 * 
	 * @param args Argumentos enviados desde la línea de
	 * comandos. No se utilizan.
	 */
	public static void main(String[] args) throws InterruptedException {

		MiHebra3 mh = new MiHebra3();
		System.out.println("[main]: Lanzando la hebra...");
		mh.start();
		System.out.println("[main]: Dormimos un rato.");
		Thread.sleep(3000);
		// Hemos dado tiempo suficiente para que la hebra termine.
		System.out.println("[main]: Relanzamos la hebra.");
		mh.start();

		// Bucle infinito.
		while(true)
			;

	} // main
	
} // RelanzandoHebra

```

Por comodidad, en lugar de capturar la excepción Interrupted Exception al llamar al `sleep()` en el `main` hemos usado la cláusula `throws` para indicar que el main podría generar esa excepción.

4.- Lanza el programa y mira que ocurre. ¿Qué conclusión sacas?

> Solo se puede ejecutar una vez el método start() de un hilo

5.- Modifica el programa principal para que en lugar de llamar a `mh.start()` la segunda vez, llame a `mh.run()`. ¿Tiene sentido?

> Sí, el hilo sigue activo, y de esta forma llamámos al método run

Cuando el programa principal intenta relanzar la hebra por segunda vez,recibe una excepción `IllegalThreadStateException`. Esto nos dice que una hebra que ya ha terminado (o que esta en marcha) no puede ser relanzada otra vez. El método start fallará con esa excepción si se intenta.
Esto significa que, además de los estados RUNNABLE) y TIMED_WAITING que ya conocemos, debe haber otros para los objetos Thread (no para “las hebras”) que nos indique si se ha lanzado anteriormente o no.
Esos estados están representados en la clase Thread. State. Sus valores posibles son:

* NEW: es el estado de una “hebra” que aún no ha sido lanzada.

* RUNNABLE: la hebra está en ejecución, o a la espera del procesador desde el punto de vista de la J VM. Ya hemos visto que el sistema operativo podría tenerla suspendida si ha hecho alguna llamada bloqueante.

* TIMED_WAITING: la hebra está esperando a que ocurra algo) limitado por un tiempo máximo. La hemos visto con sleep(), pero se consigue con algunos otros métodos que veremos más adelante.

* WAITING: la hebra esta a la espera de que ocurra algo, sin límite de tiempo.

* BLOCKED: la hebra está bloqueada en un monitor. Lo veremos más adelante.

* TERMINATED: la hebra ha sido lanzada) y ya ha terminado. Es el estado
en el que nos encontramos el objeto mh en esta práctica.

Ten en cuenta que los estados _NEW_ y _TERMINATED_ no son de la hebra como “flujo de ejecución”, sino del objeto. Un objeto `Thread` que esté en alguno de esos dos estados no aparecerá en el listado suministrado por _jstack_, ni
tendrá hebra nativa (visible con ps) subyacente. Por su parte, VisualVM muestra las hebras terminadas _que haya visto en ejecución_) porque conserva su información como referencia.

