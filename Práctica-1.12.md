# Práctica 1.12: Finalización de una hebra por excepción no controlada

El método run() de una hebra podría terminar de manera abrupta por
una excepción no controlada. Probémoslo.

1.- Crea un proyecto nuevo y llámalo HebrasYExcepciones. Crea una clase con el mismo nombre.

2.- Crea una clase no pública que herede de Thread y que en su método run() genere una excepción NullPointerException.

3.- En el programa principal) lanza la hebra… espera a que termine (con join()) y muestra un mensaje de despedida: