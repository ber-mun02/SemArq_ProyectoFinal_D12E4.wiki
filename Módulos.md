**Multiplexores**

Dentro de nuestro proyecto haremos uso de distintos multiplexores, herramientas necesarias para poder condicionar que información es que atravesara los cables y los valores que estos tomaran. Los desarrollaremos de forma comportamental haciendo uso de un bloque _always_ y de un _case_. Donde por medio de una entrada se regulará que valor es que tomará la salida. Aunque también se puede crear con un condicional _if_. Haremos dos tipos de multiplexores, donde lo único en que varían es en el rango de las entradas y salidas. Siendo uno de 5 bits y otro de 32; este último lo usaremos varias veces dentro del _top level_.

Dentro de la línea 10 de ambas imágenes podemos observar como es que se inicia cada uno de los bloques _always_. En el siguiente renglón haciendo uso del _case_ podemos ver que evaluando la entrada de _regule_ y el valor que este tiene es que se le asignará un valor a la salida del mismo multiplexor. 


![mux_5](https://user-images.githubusercontent.com/84328528/120080554-1fb0eb80-c07f-11eb-8f2c-e4be8115ed3a.jpg)

***

**Memoria**

Dentro de nuestro datapath  haremos uso de una memoria. Este elemento ya lo habíamos creado y estudiado previamente, donde podemos describir que haremos uso de un arreglo bidimensional o de una matriz dentro de la cual guardaremos datos. Para ello cuenta con una entrada de datos, una de dirección y una salida de datos en caso de lectura. 
Cabe destacar que la hemos modificado en este caso para que la señal de lectura/escritura esté separada en dos ya que así lo específica el datapath. Para ello utilizaremos dos condicionales if en las líneas 14 y 17. Donde de acuerdo a la señal de escritura o lectura es que se llevará a cabo la operación. Esta señal las recibe de la unidad de control y nunca coinciden en 1.


![memoria foto](https://user-images.githubusercontent.com/84328528/120080913-7834b880-c080-11eb-918a-806397fc016d.png)

***

**Banco de registros**

Igual que la memoria, el banco era un elemento con el cual también habíamos trabajado previamente. Donde tenemos un arreglo bidimensional dentro del cual tenemos 3 entradas de direcciones, de las cuales 2 se conectan con los registros fuente de la instrucción, y el tercero se conecta con el registro destino. 
Igual contamos con una entrada de 32 bits cuyo valor se imprimirá dentro del registro destino si el enable está en uno. O sea si se ordena escribir, por parte de la unidad de control. Por otro lado, las dos salidas de datos de 32 bits se conectarán con la ALU, siendo los operandos sobre los que se efectuará una operación. 

![image](https://user-images.githubusercontent.com/84328528/120081077-3e17e680-c081-11eb-8bda-c962f5c78fed.png)

***

**ALU**

Ya mencionada anteriormente, la ALU es la encargada de llevar a cabo las operaciones sobre los operandos que se introducen en sus entradas, ambas de 32 bits. También cuenta con una salida de resultado; la ALU funciona de forma comportamental de acuerdo a la operación que se quiera realizar. Por ello el resultado siempre equivale a la operación de ambos operandos.
Entonces gracias a  un bloque always es que gracias a la palabra reservada case es que se evalúa el valor de sel o selector de operación, el cual le dice al sistema que es lo que se debe de ejecutar. Esta entrada es definida por la ALU control previamente. 
También contamos con otra salida, la llamada zero flag  la cual está encargada de avisarnos si el resultado de la operación es igual a 0. En este caso por medio de un bloque always y un condicional if evaluamos el valor final del resultado, donde solo si este es igual a 0 es que nuestra zero flag tomará un valor de verdadero. Este valor próximamente se conectará con una compuerta and y un multiplexor. 

![image](https://user-images.githubusercontent.com/84328528/120081178-cb5b3b00-c081-11eb-868a-3ae29b607b92.png)

***

**ALU Control**

La ALU control es un módulo que se encargará de dar señales de acción a la ALU del sistema, esto lo logra a través de decodificar la parte de función de la instrucción que se da por entrada. Y en base a esa entrada es que se decide las salidas que está unidad dará a la ALU la orden de la operación a ejecutar, todo esto haciendo uso de un bloque  always y distintos cases; ya que se debe evaluar tanto la entrada de la unidad de control como la entrada de la función de la instrucción. A continuación podemos ver las posibles salidas que puede dar la ALU control dependiendo de la función que se dé en la entrada:

![image](https://user-images.githubusercontent.com/84328528/120081243-4f152780-c082-11eb-90f6-6b58e2ff5c69.png)

![image](https://user-images.githubusercontent.com/84328528/120081389-0b6eed80-c083-11eb-8ea1-751889c5054f.png)


