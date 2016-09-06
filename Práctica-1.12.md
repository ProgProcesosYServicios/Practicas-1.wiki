# Práctica 1.12: Finalización de una hebra por excepción no controlada

El método run() de una hebra podría terminar de manera abrupta por
una excepción no controlada. Probémoslo.

1.- Crea un proyecto nuevo y llámalo `HebrasYExcepciones`. Crea una clase con el mismo nombre.

2.- Crea una clase no pública que herede de `Thread` y que en su método `run()` genere una excepción `NullPointerException`.

3.- En el programa principal) lanza la hebra… espera a que termine (con `join()`) y muestra un mensaje de despedida:

```
class MiHebra extends Thread {

	public void run() {

		throw new NullPointerException();
		
	} // run

} // MiHebra

//-------------------------------------------------------------------

public class HebrasYExcepciones {
	
	public static void main(String[] args) throws InterruptedException {
		
		MiHebra mh = new MiHebra();
		mh.start();
		
		mh.join();
		
		System.out.println("La hebra ha terminado.");

	} // main

} // HebrasYExcepciones 

```

4.- Lanza el programa. ¿Qué ocurre?

Capturar una posible excepción de finalización de una hebra no es intuitivo. No tiene sentido encerrar, por ejemplo, la llamadas a `start()` entre un `try-catch` porque la ejecución de `start()` dura muy poco, potencialmente
mucho menos que la ejecución de la hebra. Tampoco tiene sentido hacerlo al llamar a `join()`, porque la excepción de la hebra puede saltar en cualquier momento, no sólo cuando estemos esperándola. De hecho, ni siquiera tienen sentido semánticamente ninguna de las dos cosas, porque el `start()` o el `join()` no han fallado; quién lo ha hecho ha sido la hebra.

Para que un programa tenga la Oportunidad de reaccionar ante la finalización de una hebra debido a una excepción no controlada, los objetos de la clase Thread permiten que se establezca un manejador que será llamado si algo así ocurre.

El manejador debe ser un objeto instancia de una clase que implemente el interfaz `Thread.UncaughtExceptionHandler`. Este interfaz exite la implementación de un único método, `uncaughtException(Thread t , Throwable`
`e)`.

Para pedir a una hebra que llame a un manejador en caso de terminar con una excepción se utiliza el método `setUncaughtExceptionHandler() `de la clase `Thread`.

1.- Haz una copia del proyecto anterior.

2.- Modifica la clase principal para que implemente el interfaz del manejador. En el método uncaughtExceptíon muestra un mensaje indicando lo que ha ocurrido.

3.- En el programa principal, establece como manejador de la hebra que vas a lanzar un objeto nuevo de la clase principal.

```

class MiHebra extends Thread {

	public void run() {

		throw new NullPointerException();
		
	} // run

} // MiHebra

//-------------------------------------------------------------------


public class HebrasYExcepciones
             implements Thread.UncaughtExceptionHandler {
	
	public static void main(String[] args) throws InterruptedException {
		
		MiHebra mh = new MiHebra();
		mh.setUncaughtExceptionHandler(new HebrasYExcepciones());
		mh.start();
		
		mh.join();
		
		System.out.println("La hebra ha terminado.");

	} // main

	//---------------------------------------------------------------
	

	@Override
	public void uncaughtException(Thread t, Throwable e) {

		System.out.println("La hebra " + t + " acabó por " + e);
		System.out.println("(ejecutándome desde " + Thread.currentThread() + ")");

	} // uncaughtException

} // HebrasYExcepciones 

```

4.- Ejecuta el programa y observa lo que ocurre.

5.- ¿Eres capaz de averiguar _qué hebra_ ejecuta el manejador?

> Con Thread.currentThread().getId(), es la hebra que produce la excepción la que lo ejecuta.