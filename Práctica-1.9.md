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