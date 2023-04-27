# Comunicacion serial Raspberry y UART

En este trabajo se analizo la forma en la que funciona el puerto UART dentro de la Raspberry. Para establecer la comunicacion entre la tarjeta Arduino UNO y la Raspberry pi4 se empleó un cable USB que permite la transferencia de datos. La ventaja que ofrece el cable USB es que así podemos evitar lidiar con las diferencias de voltaje entre las terminales o pines de la Raspberry y la lógica empleada por otro microcontrolador.

Es importante recordar que el puerto UART es un tipo de puerto de comunicación serial que permite la transmisión y recepción de datos en serie de manera asíncrona. En esta actividad se empleará la tarjeta arduino como emisor de 7 diferentes mensajes a través de UART. Los mensajes se recibirán en la Raspberry y se imprimirán en pantalla mediante la terminal conforme se hace la transmisión.

Imagen descriptiva del modelo de hardware empleado:

<img width="500" alt="magen ilustrativa de conexion" src="https://www.aranacorp.com/wp-content/uploads/connection-serie-raspberrypi-arduino_bb.png">


