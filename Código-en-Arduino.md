Este código se encarga de mandar mensajes por el puerto serial desde la tarjeta arduino a la Raspberry. En este caso se envían números consecutivos de un programa contador infinito. 

<pre>
<font color="#00979c">int</font> <font color="#000000">cont</font><font color="#434f54">=</font><font color="#000000">0</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47;Inicio del contador</font>

<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font><font color="#000000">{</font>
 &nbsp;<b><font color="#d35400">Serial</font></b><font color="#434f54">.</font><font color="#d35400">begin</font><font color="#000000">(</font><font color="#000000">9600</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47;Iniciamos el puerto serie</font>
<font color="#000000">}</font>

<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font><font color="#000000">{</font>
 &nbsp;<font color="#434f54">&#47;&#47;Imprimimos el valor del contador</font>
 &nbsp;<b><font color="#d35400">Serial</font></b><font color="#434f54">.</font><font color="#d35400">print</font><font color="#000000">(</font><font color="#005c5f">&#34;Contador: &#34;</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<b><font color="#d35400">Serial</font></b><font color="#434f54">.</font><font color="#d35400">println</font><font color="#000000">(</font><font color="#000000">cont</font><font color="#000000">)</font><font color="#000000">;</font> 
 &nbsp;<font color="#000000">cont</font><font color="#434f54">++</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Incrementamos el contador y esperamos un segundo</font>
 &nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">1000</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">}</font>

</pre>