Finalmente llegamos a armar el datapath, para poder realizarlo solo es necesario de conectar los módulos entre ellos. Lo que puede resultar siendo una tarea confusa debido a la gran cantidad de módulos con los que contamos. Por ello hicimos uso de la siguiente imagen, donde marcamos cada uno de los cables de tener:

![image](https://user-images.githubusercontent.com/84328528/120085158-5e549f00-c09b-11eb-9d1e-2d70e6b72737.png)

Dentro del datapath omitimos el uso del módulo de add 4 ya que este puede ser resumido dentro de otro cable a cuyo valor solo le añadiremos 4. De igual manera debemos de añadir otro cable que resulte del valor de una compuerta and entre la salida del branch de la unidad de control y del zero flag proveniente de la ALU. Podemos observar esto en las líneas 13 y 14 de la imagen.

![image](https://user-images.githubusercontent.com/84328528/120085375-42ea9380-c09d-11eb-8a10-57c66e3f8ed7.png)

***

**Testbench**

Para el testbench primero estableceremos un registro clk el cual estará conectado con la única entrada del datapath que es el reloj. Este lo inicializaremos en cero. 
Luego haremos la instancia del módulo previo.  Y por último y lo más importante utilizaremos un bloque always el cual siempre operará cada 100 nanosegundos.  Este se comprenderá de un condicional if-else donde de acuerdo al valor que tenga el reloj se le asignará el valor contrario. Por lo tanto al inicio tendremos 0, pero después de 100 nanosegundos se volverá un 1; y dentro de otros 100 nanosegundos se hará cero de nuevo. 

![image](https://user-images.githubusercontent.com/84328528/120085434-b5f40a00-c09d-11eb-9674-de383889102d.png)

En la simulación podemos observar cómo es que cada ciclo de 100 nanosegundos es que el valor del clk se alterna de bajo a alto y viceversa. 

![image](https://user-images.githubusercontent.com/84328528/120085481-12efc000-c09e-11eb-8d0a-80e6ae73cd4d.png)  

A continuación podemos observar los valores de la simulación dentro del datapath y como estos son transportados a través de los cables. (El cable C21 con una señal x y un valor desconocido es así debido a que representa la lectura de un espacio de la memoria, pero nuestro datapath nunca solicita leer nada de la memoria). El bloque Instruct representa la instrucción a realizar. Otros datos importantes son los cables C13 (operando 1), C14 (operando 2) y C15 (resultado de la operación).

![image](https://user-images.githubusercontent.com/84328528/120085513-737efd00-c09e-11eb-8f30-daba93f55cd6.png)

Sin embargo, observarlo de esta manera puede ser muy confuso, para ello elaboraremos una tabla donde se muestren los datos. 

![image](https://user-images.githubusercontent.com/84328528/120085530-8f829e80-c09e-11eb-93cc-3cfbe13831ac.png)

![image](https://user-images.githubusercontent.com/84328528/120085535-990c0680-c09e-11eb-99ff-4f61458abf74.png)

Igualmente podemos observar los valores de los registros de ambos operandos y resultados de las operaciones dentro del banco de registros. 

![image](https://user-images.githubusercontent.com/84328528/120085552-bd67e300-c09e-11eb-9995-8d941cc41e60.png)