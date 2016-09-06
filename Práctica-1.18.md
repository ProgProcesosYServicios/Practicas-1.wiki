# Práctica 1.18: Ejecución de procesos externos

Hasta ahora nos hemos preocupado únicamente de la creación de hebras, que afectan al proceso de la máquina virtual. También podemos lanzar _procesos_ nuevos, que no se ejecutarán en el contexto de la JVM.

Hay dos formas de lanzar procesos:

1.- Utilizando los métodos `java.lang.Runtime.exec(): hay varias versiones diferentes, al igual que ocurre con el juego de llamadas de Posix `execl, execlp, execle`, etcétera. Se utilizza una u otra según cómo se quiera especificar el comando a lanzar, si se quieren indicar o no variables de entorno o el directorio de trabajo.

2.- Utilizando la clase `java.lang.ProcessBuilder`(desde el JDK 1.5). La clase proporciona la misma funcionalidad, pero permite una configuración más cómoda de la ejecución. El lanzamiento del proceso se consigue finalmente llamando al método `start()`.

En ambos casos se consigue un objeto de la clase `java.lang.Process`. Ésta es en realidad abstracta, y cada plataforma implementa una subclase con sus peculiaridades.

1.- Crea un nuevo proyecto y llámalo `Exec`. Crea una clase con ese nombre.

2.- Utiliza `Runtime.getRuntime().exec()` para lanzar el comando que se reciba como parámetro de la aplicación.

3.- Utiliza `Process.exitValue()` para recoger el valor del resultado.

``````

1.- Ejecútalo pasando como paŕametro `ls -l`. ¿Qué ocurre?

2.- Cambia el programa para que utilice el método `Process.waitFor()` en lugar de `exitValue()`y vuelve a probar. ¿Funciona ahora? ¿Hace lo que esperas?

3.- Ejecútalo pasando como parámetro `ls -l /usr/bin` ¿Qué ocurre? Utiliza `ps`para ver el proceso `ls`que se ha lanzado y su estado.

Aunque la ejecución del nuevo proceso es independiente del nuestro, sus _streams_ estándar (entrada, salida y error) están conectados con el nuestro como en los _pipes_ (cauces o tuberías) de los _shells_. Si queremos que se muestre la salida de `ls -l`tendremos que leerlo nosotros y escribirlo. Además, el _pipe_ asociado a cada _stream_ tiene un tamaño limitado. Si el programa escribe demasiado y se llena, el sistema lo bloqueará. Es lo que está ocurriendo al ejecutar `ls -l /usr/bin`

1.- Antes de esperar a que el proceso termine, obten nuestro extremo de su salida estándar todo lo que leas.

``````

2.- Vuelve a hacer las pruebas anteriores con la ejecución del comando `ls`. ¿Funcionan?

3.- Ejecuta ahora `javac` (sin más opciones). ¿Qué ocurre? ¿Cómo lo solucionarías?

Dado que tenemos que leer simultáneamente de la salida estándar y de error, `necesitamos hebras`:

``````