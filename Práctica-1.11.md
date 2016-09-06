# Práctica 1.11: Finalización de un programa con múltiples hebras: demonios

En todas las prácticas anteriores hemos puesto siempre en el main un bucle infinito para que no terminara. ¿Qué ocurre si no lo ponemos?

1.- Haz una copia del proyecto de la [práctica 1.4](https://github.com/ProgProcesosYServicios/Practicas-1/wiki/Pr%C3%A1ctica-1.4).

2.- Modifica el `main()`) quitando el bucle infinito que pusimos después de crear y lanzar la hebra.

3.- Ejecuta la aplicación. ¿Qué ocurre?

La máquina virtual no termina hasta que todas sus hebras hayan terminado. Por tanto, si todo el procesamiento se hace en hebras, el bucle infinito en el `main` para “no terminar el programa” no es necesario (además de consumir recursos inútilmente). Si quisiéramos hacer una hebra “de servicio” que actúe como un “demonio”
y que no queramos que evite el cierre de la aplicación, podemos utilizar el método `setDaemon()`. VisualVM nos muestra cuantas de las hebras lanzadas son demonios (10 en vez de 9).

1.- Haz una copia del proyecto anterior.

2.- Antes de lanzar la ejecución de la segunda hebra, llama a su método `setDaemon (true)`.

3.- Ejecuta el programa y observa el resultado.

El método `setDaemon()` no puede invocarse una vez que la hebra ha sido lanzada. Se dispone además de `isDaemon() `para saber si una hebra es un demonio o una hebra de usuario normal.
Ten en cuenta que aquí la idea de "demonio" es en relación _a la aplicación_ en Java. Sirve para marcar hebras _de servicio_ para la aplicación, que no son importantes para el usuario y deben ser eliminadas cuando el resto terminen. Si se quiere realizar una aplicación en Java que sea un demonio del sistema (por ejemplo un servidor) entonces _no_ etiquetaremos sus hebras como demonios, porque el programa terminaría.
