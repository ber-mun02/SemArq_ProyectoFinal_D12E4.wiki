Las instrucciones son operaciones básicas que puede realizar un computador; una acción más compleja a realizar debe ser llevada a cabo por un programa. Los microprocesadores del tipo MIPS comparten un set de instrucciones específicos que comparten la misma longitud de 32 bits, del largo de una palabra. Por lo tanto cada instrucción se compone de una sintaxis definida separada en segmentos los cuales cada uno describe una parte de la función. Estas partes son:

* **Op:** operación básica de la instrucción, código de operación.
* **Rs:** primer registro operando fuente.
* **Rt:** segundo registro operando 
* **Rd:** registro operando destino, almacena el resultado de la operación.
* **Shamt:** tamaño de desplazamiento (shift amount).
* **Funct:** función, selecciona la variante específica del campo op, código de función.
* **Offset:** o desplazamiento.

![instrucciones_mips](https://user-images.githubusercontent.com/84328528/119277745-fad3f880-bbe6-11eb-895c-81d9d13c9cb4.jpg)

***

Referencias:
* https://www.infor.uva.es/~bastida/OC/TRABAJO1_MIPS.pdf
* http://www.dirinfo.unsl.edu.ar/arquitectura2/teorias/unidad_1_a.pdf