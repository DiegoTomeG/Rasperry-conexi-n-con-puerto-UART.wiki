Este código se encarga de mandar mensajes por el puerto serial desde la tarjeta arduino a la Raspberry. En este caso se envían números consecutivos de un programa contador infinito. 

Primeramente declaramos e inicializamos una variable "cont" que es de tipo entero con un valor de 0.
<html><body><pre>
int cont=0; //Inicio del contador
</pre></body></html>

Se define la función "setup" que se ejecuta una sola vez al inicio del programa. Aquí se inicia la comunicación serie con una velocidad de 9600 bits por segundo utilizando el método "begin" de la clase "Serial".
<html><body><pre>
void setup(){
  //iniciamos el puerto serie
  Serial.begin(9600);
}
</pre></body></html>

Se define la función "loop" que se ejecuta de forma repetitiva después de que la función "setup" haya terminado de ejecutarse. En este caso, se imprime el valor de la variable "cont" utilizando el método "print" y "println" de la clase "Serial" para imprimir la cadena de caracteres "Contador: " y el valor de "cont" en una nueva línea. Luego se incrementa el valor de "cont" en 1 y se espera un segundo utilizando la función "delay" antes de volver a ejecutar la función "loop".
<html><body><pre>
void loop(){
  //Imprimimos el valor del contador
  Serial.print("Contador: ");
  Serial.println(cont);
  
  //incrementamos el contador y esperamos un segundo
  cont++;
  delay(1000);
}
</pre></body></html>