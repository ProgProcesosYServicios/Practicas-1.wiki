# Práctica 1.18: Ejecución de procesos externos

Hasta ahora nos hemos preocupado únicamente de la creación de hebras, que afectan al proceso de la máquina virtual. También podemos lanzar _procesos_ nuevos, que no se ejecutarán en el contexto de la JVM.

Hay dos formas de lanzar procesos:

1.- Utilizando los métodos `java.lang.Runtime.exec(): hay varias versiones diferentes, al igual que ocurre con el juego de llamadas de Posix `execl, execlp, execle`, etcétera. Se utilizza una u otra según cómo se quiera especificar el comando a lanzar, si se quieren indicar o no variables de entorno o el directorio de trabajo.

2.- Utilizando la clase `java.lang.ProcessBuilder`(desde el JDK 1.5). La clase proporciona la misma funcionalidad, pero permite una configuración más cómoda de la ejecución. El lanzamiento del proceso se consigue finalmente llamando al método `start()`.

En ambos casos se consigue un objeto de la clase `java.lang.Process`. Ésta es en realidad abstracta, y cada plataforma implementa una subclase con sus peculiaridades.

1.- Crea un nuevo proyecto y llámalo `Exec`. Crea una clase con ese nombre.

2.- Utiliza `Runtime.getRuntime().exec()` para lanzar el comando que se reciba como parámetro de la aplicación.

3.- Utiliza `Process.exitValue()` para recoger el valor del resultado.

```
package p18;

import java.io.IOException;

public class Exec {

	public static void main(String[] args) {
		
		if (args.length == 0) {
			System.err.println("No has especificado parámetros");
			return;
		} else if (args.length > 1) {
			System.err.println("Demasiados parámetros. "
					+ "Pon el comando entre comillas.");
			return;
		}
		String comando = args[0];
		
		try {
			
			Process proc = Runtime.getRuntime().exec(comando);
			int result = proc.exitValue();
			System.out.println("Resultado de "+comando+": " + result);

		} catch (IOException e) {
			e.printStackTrace();
		} catch (InterruptedException e) {
			e.printStackTrace();
		} catch (Throwable e){
			e.printStackTrace();
		}
		
		

	}

}


```

1.- Ejecútalo pasando como paŕametro `ls -l`. ¿Qué ocurre?

> Exception in thread "main" java.lang.IllegalThreadStateException: process hasn't exited
> 	at java.lang.UNIXProcess.exitValue(UNIXProcess.java:172)
> 	at p18.Exec.main(Exec.java:22)

2.- Cambia el programa para que utilice el método `Process.waitFor()` en lugar de `exitValue()`y vuelve a probar. ¿Funciona ahora? ¿Hace lo que esperas?

> Ya no falla, pero no muestra nada.

3.- Ejecútalo pasando como parámetro `ls -l /usr/bin` ¿Qué ocurre? Utiliza `ps`para ver el proceso `ls`que se ha lanzado y su estado.

> El programa se queda petado: madrid    4093  4107  0.0   15  0.1 3140520 14048 pts/0   Sl+  16:31   0:00 java p18.Exec ls -l /usr/bin/

Aunque la ejecución del nuevo proceso es independiente del nuestro, sus _streams_ estándar (entrada, salida y error) están conectados con el nuestro como en los _pipes_ (cauces o tuberías) de los _shells_. Si queremos que se muestre la salida de `ls -l`tendremos que leerlo nosotros y escribirlo. Además, el _pipe_ asociado a cada _stream_ tiene un tamaño limitado. Si el programa escribe demasiado y se llena, el sistema lo bloqueará. Es lo que está ocurriendo al ejecutar `ls -l /usr/bin`

1.- Antes de esperar a que el proceso termine, obten nuestro extremo de su salida estándar todo lo que leas.

```
InputStream is = proc.getInputStream();
			byte [] buffer = new byte[BUFFER];
			int leidos;
			while ( (leidos = is.read(buffer)) != -1){
				System.out.write(buffer, 0, leidos);
			}
```

2.- Vuelve a hacer las pruebas anteriores con la ejecución del comando `ls`. ¿Funcionan?

> Ahora si muestra el contenido con ls -l, pero con ls -l /usr/bin muestra Resultado de ls -l /bin/usr/: 2

3.- Ejecuta ahora `javac` (sin más opciones). ¿Qué ocurre? ¿Cómo lo solucionarías?

> Resultado de javac: 2, está devolviendo del flujo de salida estándar y de error, por lo que tendríamos que leer de dos flujos a la vez, para ello crearemos dos hilos.

Dado que tenemos que leer simultáneamente de la salida estándar y de error, `necesitamos hebras`:

```
class PassThrough implements Runnable {

	private static final int BUFFER = 1024 * 16;
	InputStream is;
	OutputStream os;

	public PassThrough(InputStream is, OutputStream os) {
		this.is = is;
		this.os = os;

	}

	public void run() {
		byte[] buffer = new byte[BUFFER];
		int leidos;
		try {
			while ((leidos = is.read(buffer)) != -1) {
				os.write(buffer, 0, leidos);
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

```