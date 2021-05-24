**Multiplexores**

Dentro de nuestro proyecto haremos uso de distintos multiplexores, herramientas necesarias para poder condicionar que información es que atravesara los cables y los valores que estos tomaran. Los desarrollaremos de forma comportamental haciendo uso de un bloque _always_ y de un _case_. Donde por medio de una entrada se regulará que valor es que tomará la salida. Aunque también se puede crear con un condicional _if_. Haremos dos tipos de multiplexores, donde lo único en que varían es en el rango de las entradas y salidas. Siendo uno de 5 bits y otro de 32; este último lo usaremos varias veces dentro del _top level_.

Dentro de la línea 10 de ambas imágenes podemos observar como es que se inicia cada uno de los bloques _always_. En el siguiente renglón haciendo uso del _case_ podemos ver que evaluando la entrada de _regule_ y el valor que este tiene es que se le asignará un valor a la salida del mismo multiplexor. 


![mux_5](https://user-images.githubusercontent.com/84328528/119281675-2b725d00-bbfc-11eb-9079-2aa3e18adb93.jpg)

![mux_32](https://user-images.githubusercontent.com/84328528/119281685-34fbc500-bbfc-11eb-9319-e12504413835.jpg)
