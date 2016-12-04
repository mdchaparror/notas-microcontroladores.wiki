La tarjeta TM4C123 cuenta con un led RGB, en el IDE Energia tenemos configurados los 3 pines del led RGB
como `RED_LED` , `GREEN_LED`, `BLUE_LED`, con la combinación de estos 3 bit podemos obtener 8 colores.

<pre>
<font color="#95a5a6">/*Hola mundo TivaC RGB*/</font>
<font color="#5e6d03">#define</font> <font color="#000000">MASK_R</font> <font color="#000000">0X01</font>
<font color="#5e6d03">#define</font> <font color="#000000">MASK_G</font> <font color="#000000">0X02</font>
<font color="#5e6d03">#define</font> <font color="#000000">MASK_B</font> <font color="#000000">0X04</font>

<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 <font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">RED_LED</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 <font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">GREEN_LED</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 <font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">BLUE_LED</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">}</font>

<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;<font color="#00979c">unsigned</font> <font color="#000000">i</font><font color="#000000">;</font>
 &nbsp;<font color="#5e6d03">for</font><font color="#000000">(</font><font color="#000000">i</font><font color="#434f54">=</font><font color="#000000">0</font><font color="#000000">;</font><font color="#000000">i</font><font color="#434f54">&lt;</font><font color="#000000">8</font><font color="#000000">;</font><font color="#000000">i</font><font color="#434f54">++</font><font color="#000000">)</font><font color="#000000">{</font>
 &nbsp;&nbsp;&nbsp;<font color="#000000">writeRGB</font><font color="#000000">(</font><font color="#000000">i</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">500</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">}</font>
 &nbsp;
<font color="#000000">}</font>
<font color="#00979c">void</font> <font color="#000000">writeRGB</font><font color="#000000">(</font><font color="#00979c">unsigned</font> <font color="#00979c">int</font> <font color="#000000">num</font><font color="#000000">)</font><font color="#000000">{</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">RED_LED</font><font color="#434f54">,</font> <font color="#000000">num</font> <font color="#434f54">&</font> <font color="#000000">MASK_R</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">GREEN_LED</font><font color="#434f54">,</font> <font color="#000000">num</font> <font color="#434f54">&</font> <font color="#000000">MASK_G</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">BLUE_LED</font><font color="#434f54">,</font> <font color="#000000">num</font> <font color="#434f54">&</font> <font color="#000000">MASK_B</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">}</font>
</pre>
[GitHub code: Hola Mundo RGB](https://github.com/mdchaparror/notas-microcontroladores/tree/master/TM4C1294/HolaMundoRGB)  
[![Video youtube](https://i.ytimg.com/vi/cweOei34z1E/hqdefault.jpg?custom=true&w=196&h=110&stc=true&jpg444=true&jpgq=150&sp=400&sigh=wtdUy44S1WS2AjzR-m9ACgfAI0E)](https://www.youtube.com/watch?v=cweOei34z1E "Hola Mundo TivaC RGB")
