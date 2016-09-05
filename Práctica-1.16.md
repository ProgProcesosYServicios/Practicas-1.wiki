Práctica 1.16: Deteniendo hebras: stop y destroy

Si queremos detener una hebra que hayamos lanzado, podemos llamar a
su método stop(). Como en el caso de suspend() y resume()) el método
está desaconsejado, tal y como entenderemos en prácticas posteriores.

Internamente lo que hace la J VM es lanzar, en el interior de la ejecución

de la hebra que va a ser detenida) una excepción ThreadDeath. Esa excepción,
que no debe ser capturada, termina forzando la finalización de la hebra.
El manejador de excepciones no controladas predeñnido (práctica 1.12) no
muestra nada por la salida cuando una hebra termina debido a esa excepción,
de manera que la fontanería de detención a través de una excepción pasa
desapercibida.

Crea un nuevo proyecto y llámalo Stop. Crea una clase con ese nombre.

Crea una clase no pública que herede de Thread y que tenga en su
método run() un bucle inñnito.

En el programa principal, crea una hebra de esa clase y lánzala. Usa
sleep() para esperar un segundo y detén la hebra con stop(). Para
darla tiempo a terminan espera medio segundo y luego consulta su
estado. Si aún sigue viva, muestra un mensaje al usuario.

package libro . azul;
class MiHebra extends Thread
public void run
while (true)
run
MiHebra