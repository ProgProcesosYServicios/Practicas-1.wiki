# Práctica 1.7: Saturación de hebras: buscando los límites

La creación de una hebra lleva un coste asociado, en tiempo y en memoria. Con esta práctica, vamos a probar la agilidad de Java creando hebras cuando el número crece sustancialmente, para ver si existe algún límite en el número
máximo de hebras que se pueden crear.

Para eso recuperaremos el programa de la [práctica 1.4](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.4) y lo modificaremos para crear tantas hebras como se indique en el parámetro del programa. Si se indica 0. se crearán hebras indefinidamente.

1.- Crea un nuevo proyecto y llámalo **SaturacionDeHebras**. Crea una nueva clase con ese mismo nombre.

2.- Escribe el código siguiente. Puedes comenzar con el código de la [práctica 1.4](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.4) y modificar el código del main.

```
class MiHebra extends Thread {

	/**
	 * Código principal de la hebra. Se lanzará en un hilo de
	 * ejecución diferente cuando se llame al método start() del
	 * objeto. Ejecuta un bucle infinito que no hace nada.
	 */
	public void run() {

		// Bucle infinito.
		while(true)
			;
		
	} // run

} // MiHebra

//_________________________________________________________

public class SaturacionDeHebras {

public static void main(String[] args) {

		int numHebras = 0;
		if (args.length > 0) {
			try {
				numHebras = Integer.parseInt(args[0]);
				System.out.println("Crearemos " + numHebras + " hebras.");
			}
			catch (NumberFormatException nfe) {
				// El número no lo entendemos...
				System.out.println("Parámetro inválido. Se asume 0.");
			}
		}

int i = 0;
		while ((numHebras == 0) || (i < numHebras)) {
			System.out.println("Creando hebra número " + i);
			MiHebra mh;
			mh = new MiHebra();
			mh.start();
			++i;
		} // while

		// Bucle infinito para cuando no se lancen
		// infinitas hebras.
		System.out.println("Todas creadas!. Esperamos...");
		while(true)
			;

	} // main

} // SaturacionDeHebras
```

3.- Lánzalo de manera reiterada incrementando el parámetro de uno en uno. Utiliza las ideas de la [práctica 1.5](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.05) para averiguar el número de procesadores del sistema.

4.- Lánzalo sin parámetros (o con un 0). ¿Crece deprisa el número de hebras? ¿Hay algún límite?

5.- Modifica el programa para poner un retardo antes de empezar a crear las hebras. Por ejemplo) puedes pedir al usuario que escriba algo) igual que hicimos en la [práctica 1.6](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.6).

6.- Lanza el programa. Antes de escribir nada, usa VisualVM para monitorizar la aplicación. Comprueba el crecimiento del número de hebras en la gráfica temporal. Usa también ps para ver el crecimiento.

La velocidad de creación de hebras puede parecer rápida, pero no lo es. Para comprobarlo, vemos el mismo programa en C.

1.- Crea un fichero `SaturacionNativa.c` y añade el siguiente código:

```
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

void *Hebra (void *argumento) {

	while(1);

	return NULL;
}

int main (void) {
	
	int i=0;
	pthread_t thread;

	while(1){

		printf("Creando hebra %d\n",i);
		pthread_create(&thread, NULL, Hebra, NULL);
		++i;
	}

}

```

1.- Compila el programa:
``
   gcc SaturacionNativa.c -lpthread -o SaturacionNativa

``
2.- Ejecútalo, y comprueba la diferente velocidad en la creación de las hebras