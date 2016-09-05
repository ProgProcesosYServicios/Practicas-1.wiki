# Práctica 1.5: Ejecución paralela

1.- Ejecuta de nuevo el programa de la práctica 1.4, esta vez usando time para ver el tiempo de ejecución. Tras un instante, pulsa Ctrl-C para pararlo:
```
$ time java p5.PrimeraHebra
^C
real 0m2.281s
user 0m4.468s
sys 0m0.0208s
```


2.- Qué conclusión se puede sacar?

> Hay dos cpus, por eso el tiempo real ha sido la mitad._

3.-  Podemos restringir el uso de procesadores (0 cores):

* En Linux:
`taskset <máscara> <comando>`
* En Windows:
`start /affínity <máscara> <comando>`

donde <máscara> es una máscara de bits donde el bit 0 (menos significativo) hace referencia al primer procesador) el bit 1 al segundo, etcétera. Por ejemplo, la máscara 0x01 indica que queremos usar únicamente el primer procesador) mientras que 0x09 que queremos usar el primero y el cuarto.

Ejecuta de nuevo el comando anterior usando taskset:
```
$ time taskset 0x01 java p5.PrimeraHebra
^C
real 0m2.196s
user 0m2.124s
sys 0m0.608s
```

Tiene sentido este resultado?

> Sí, ahora como solo utiliza un procesador, el tiempo real es igual al del usuario.

4.-  Lanza de nuevo el programa limitando a un único núcleo la ejecución. Utiliza VisualVM para monitorizar las hebras y mira su estado. ¿Hay algo que te llame la atención?

> Con ps -eO nlwp vemos que sigue habiendo 15 hebras.  En VisualVM vemos las dos en estado Running. 

5.- Utiliza `ps aux -L `para ver el porcentaje de consumo de CPU de las hebras. ¿Sacas alguna conclusión?

> Vemos que hay dos hebras con el 50% del tiempo de utilización, ya que hemos marcado que solo pueden utilizar un procesador y se reparten el tiempo de utilización de la CPU
