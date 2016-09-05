# Práctica 1.8: Haciendo dormir a una hebra: sleep

La clase **Thread** tiene algunos _métodos estáticos_. Uno de los más usados es _sleep_, que suspende la hebra durante el tiempo solicitado. Hay dos variantes:

* `void sleep(long milis):` recibe el número de milisegundos que la hebra actual estará suspendida.

* `void sleep(long milís, long nanos):` recibe el número de milisegundos y nanosegundos que la hebra actual estará suspendida.

La precisión conseguida dependerá de la precisión y exactitud del planiñcador subyacente) por lo que en general la segunda Opción no se utiliza. Ambas pueden generar la excepción InterruptedException de la que hablaremos en una práctica posterior. Por el momento) tendremos que capturar la excepción, pero la ignoraremos.

1.-Crea un nuevo proyecto y llámalo Sleep. Crea una clase nueva con el mismo nombre.

2.-Crea una clase no pública que herede de Thread y que alterne un sleep de un segundo y espera activa en un bucle. En el main) crea una de esas hebras y lánzala:

```
class MiHebra extends Thread {

	/**
	 * Código principal de la hebra. Se lanzará en un hilo de
	 * ejecución diferente cuando se llame al método start() del
	 * objeto. Se alterna entre un sleep y un bucle que "cuenta"
	 * (espera activa).
	 */
	public void run() {

		long i;
		while(true) {
			// Dormimos un rato.
			System.out.println("Dormimos...");
			try {
				Thread.sleep(1000);
			} catch (InterruptedException e) {
				// Si salta esta excepción, la ignoramos.
			}
			// Espera activa.
			System.out.println("Espera activa...");
			for (i = 0; i < 0x7FFFFFFF; ++i)
				;
		}
	} // run

} // MiHebra

//-------------------------------------------------------------------

public class Sleep {

	public static void main(String[] args) {
		
		MiHebra mh = new MiHebra();
		mh.start();
		
		// Bucle infinito.
		while(true)
			;

	} // main
	
} // Sleep

```

3.- Usa `ps aux -L` para ver el estado de las hebras. ¿Eres capaz de identificar la nueva hebra que alterna entre sleep y la espera activa?

4.- Usa _VisualVM_ para ver el estado de la hebra desde el punto de vista de la JVM. ¿Cambia de estado?

5.- Usa _jstack_ para hacer lo mismo.

Habrás comprobado que cuando se llama a sleep, la hebra es suspendida a nivel del sistema Operativo, pero también cambia de estado a nivel de la JVM, algo que no ocurría al leer de teclado. En este caso, la J VM está z'n-
teresada en saber que la hebra está “durmiendo”, por lo que cambia su estado internamente antes de pedir al sistema operativo que la suspenda. La gestión del sleep la realiza por tanto la JVM directamente. Esto tiene relación con
la excepción InterruptedException que analizaremos más adelante.