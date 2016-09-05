# Práctica 1.4: Nuestra primera hebra

Las hebras en Java heredan de la clase java.lang.Thread. Para crear una nueva hebra) creamos una subclase suya, y reimplementamos el método público void run(). Ese método no debe llamarse directamente, porque de hacerlo se ejecutaría en la hebra del método invocante. Para lanzar la hebra) se llama al método start (). La J VM se encargará de realizar las operaciones subyacentes para conseguir ejecutar el código del método run() de manera
independiente en un nuevo hilo de ejecución.

* Crea un nuevo proyecto en Eclipse y llámalo PrimeraHebra. Crea una nueva clase con ese mismo nombre y escribe el siguiente código:

```
package libro.azul;

class MiHebra extends Thread {

	public void run() {

		// Bucle infinito.
		while(true)
			;
		
	} // run

} // MiHebra


public class PrimeraHebra {

	public static void main(String[] args) {
		
		MiHebra mh = new MiHebra();
		mh.start();
		
		// Bucle infinito.
		while(true)
			;

	} // main

} // class PrimeraHebra

```

Observa que, por claridad, hay dos clases, una pública que contiene el main, y otra que no lo es que hereda de java.lang.Thread. Tanto el programa principal como el método run() de la nueva hebra contienen
un bucle infnito.

* Lanza la aplicación:
```
java -cp . libro.azul.PrimeraHebra
```

* Utiliza ``` ps -eo nlwp ``` para averiguar el número de hebras que tiene el proceso. Verás que hay una más de las que había en la práctica 1.3.

* Utiliza ```ps aux -L``` o Process Explorer para ver el estado de las hebras. ?Cuántas hay en ejecución?
21

* Usa jstack para ver las hebras Java. ¿Qué nombre recibe la hebra asociada al objeto de la clase MiHebra? 
Muchas, pero hay dos hebras al 100% con el campo Rl que están en ejecución.

* Lanza VisualVM y monitoriza el programa. ¿Cuántas hebras ves? ¿Esta la hebra nueva? ¿En que estado están ella y main?

11 hebras, si se llama Thread 0. Están las dos en Running.

* Modifica el código y sustituye la llamada ```mh.start()``` por ```mh.run()```. Repite todas las pruebas anteriores. ¿Qué ocurre?
Ahora hay 14 hebras, en VisualVM solo aparece main esta vez.