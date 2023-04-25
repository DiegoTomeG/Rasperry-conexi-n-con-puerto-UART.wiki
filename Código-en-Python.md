Este programa lee una cantidad definida de líneas de entrada por el puerto serial y los imprime en terminal. La cantidad de líneas a leer es definida por el usuario dentro del ciclo, puesto que el ciclo con el que se envían los datos desde el arduino es un "LOOP" infinito. 

**Código empleado:**

Se importa la librería "serial" que permite la comunicación serie con dispositivos.
<html><body><pre>
#Importamos las librerias
import serial
</pre></body></html>

En esta línea se crea un objeto de la clase "Serial" que establece la conexión con el dispositivo Arduino. El primer parámetro ('/dev/ttyACM0') es el nombre del puerto serie en el que está conectado el Arduino. Este puede variar dependiendo del sistema operativo por lo que al conectarlo a la raspberry pudimos acceder a los puertos y ver cuál era el que se agregaba cuando conectábamos el Arduino y así fue más fácil hallarlo, y el segundo parámetro (9600) es la velocidad de transmisión de datos en bits por segundo. Por último se imprimirá el nombre del puerto.
<html><body><pre>
arduino = serial.Serial('/dev/ttyACM0',9600)
print (arduino.name)
</pre></body></html>

Después creamos el bucle que se ejecutará 7 veces que será para leer 7 líneas de datos enviadas por el Arduino. En cada iteración del bucle, se lee una línea de datos del Arduino con la ayuda del método "readline()". Los datos se van a recibir como bytes, por lo que usamos el método "decode()" para convertirlos a una cadena de caracteres, continuando con el parámetro 'utf-8' que indica la codificación de caracteres utilizada por el Arduino. El método "rstrip()" se utiliza para poder eliminar cualquier carácter de nueva línea o espacio en blanco que pueda haber al final de la cadena y finalmente Con el "print" se imprime esta cadena de caracteres y finalmente el "close" para cerrar la conexión con el Arduino.
<html><body><pre>
for i in range(7):
    x=arduino.readline().decode('utf-8').rstrip()
    print(x)
arduino.close()
</pre></body></html>


**Ejecución del programa:**

A continuación se puede observar nuestra ejecución del programa con la terminal de la raspberry. Nosotros decidimos hacer un contador por lo que contará las 7 veces del bucle; del 0 al 6. Con ello observamos que se imprimen correctamente cada uno de los números de forma ascendente:

![Codigo de phyton](https://user-images.githubusercontent.com/94876975/234134684-a26c8d54-7c77-4778-99a6-0fadeaa9f3a0.jpeg)

También para demostrar mejor la funcionalidad de como esque se van imprimiendo cada uno de los caracteres, grabamos un video en el cual se observa la ejecución del programa de manera que se observa que se va imprimiendo número por número hasta llegar al bucle de 7 veces, es decir, al número del contador del 6: https://youtu.be/N51tc5QI7DM

