# Práctica 1.6: Estado de las hebras: hebras verdes vs. hebras nativas

1.- Crea un nuevo proyecto y llámalo LecturaTeclado. Crea una nueva clase con el mismo nombre, y escribe el código siguiente. Es igual que el de la [práctica 1.4](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.4), salvo porque en el programa principal antes de entrar
en el bucle infinito se pide al usuario que escriba un texto arbitrario:

```
class MiHebra extends Thread {

	/**
	 * Código principal de la hebra. Se lanzará en un hilo de
	 * ejecución diferente cuando se llame al método start() del
	 * objeto. Ejecuta un bucle infinito que no hace nada.
	 */
	public void run() {

		// Bucle infinito.
		while(true)			;
		
	} // run

} // MiHebra

//_____________________________________________________________________

public class LecturaTeclado {

	/**
	 * Programa principal. Lanza la hebra, lee por teclado una cadena,
	 * y entra en un bucle infinito.
	 * 
	 * @param args Argumentos enviados desde la línea de
	 * comandos. No se utilizan.
	 */
	public static void main(String[] args) {
		
		MiHebra mh = new MiHebra();
		mh.start();

		System.out.println("Escribe algo (¡no la línea vacía!): ");
		// Leemos de teclado (y despreciamos) el siguiente token. 
		java.util.Scanner scanner;
		scanner = new java.util.Scanner(System.in);
		scanner.next();

		// Bucle infinito.
		while(true)
			;

	} // main

} // class LecturaTeclado

```

2.- Lanza la aplicación desde una consola.

3.- Usa `ps -eO nlwp` y comprueba que el número de hebras lanzadas es el mismo que en la práctica 1.4, lo que indica que tenemos la segunda hebra funcionando.

> 15, 13 más 2

4.- Usa `ps aux -L` para ver el estado de las hebras. ¿Cuántas hay en ejecución (estado **R**)? ¿Por qué?

> Sólo hay una. Por que el main no se ejecuta hasta que el usuario introduzca algo por teclado. 

5.- Escribe cualquier cosa en la aplicación para salir de la lectura y vuelve a mirar el estado de las hebras. ¿Es razonable lo que ves?

> Una vez introducido algo, ya se ven dos hilos en ejecución, es decir, el main ya se ejecuta.

6.- Detén la ejecución del programa) y lánzalo de nuevo. Utiliza jps y jstack para ver el estado de las hebras de usuario (**main** y **Thread-O**). Haz lo mismo con VisualVM o jConsole.

> En VisualVM y jConsole se ve la hebra de main como running, aunque está esperando a que el usuario introduzca una línea. Desde el punto del sistema operativo, solo hay una hebra, pero para la máquina virtual hay dos

7.- Verás que ambas hebras están en **RUNNABLE** (j stack) o **RUNNING** (VisualVM). ¿Qué explicación le das?

8.- Introduce cualquier cosa en la aplicación para terminar la lectura) y vuelve a mirar el estado de las hebras. ¿Ha cambiado?

Aunque a nivel del sistema Operativo durante la lectura de teclado la hebra esté suspendida, en lo que respecta a la JVM la hebra esta en ejecución. Esto es debido a que la máquina virtual no ha detenido la hebra; si la hebra
está parada es porque el sistema operativo la ha suspendido al invocarle para solicitarle algún servicio. Pero la JVM no se preocupa de esos detalles y en lo que a ella respecta la hebra está en ejecución. Por tanto los estados de la
hebra a nivel del sistema operativo no tienen una relación uno a uno con los estados a nivel de la máquina virtual.

De hecho, todo esto demuestra que cada hebra Java se mapea a una hebra nativa (del sistema Operativo). Pero esto podría no ser así. En algunas versiones iniciales de Java (hasta 1.1 en Solaris) las hebras Java se simu-
laban en la propia J VM. A este tipo de “hebras de usuario” se las conocía como hebras verdes. Las implementaciones de la JVM con hebras verdes no utilizaban hebras por debajo, por lo que su implementación era mucho más
complicada porque la concurrencia tenía que conseguirse a nivel de usuario.

1.- Usando **ps**, comprueba que las hebras de Eclipse no están haciendo uso de la CPU.

2.- Usando **jps** y **jstack** comprueba que “están haciendo” las hebras en estado **RUNNABLE**.