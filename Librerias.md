
### 1) jflex-full-1.8.2.jar

La primera se utiliza para el analizador léxico, que justo identifica las palabras de manera individual. Para usarla creamos una empty class donde reservamos cada caracter según se quiera usar después.

En la imagen podemos observar algunos elementos identificados, como las palabras reservadas do, while, for, los operadores matemáticos, operadores lógicos, etc.

![](https://i.ibb.co/58sTMRy/Captura-de-pantalla-687.png)

### 2) java-cup-11.jar y java_cup.jar

Estas librerías nos permiten hacer uso del analizador de sintxis. Una vez que ya tenemos palabras y caracteres reservados e identificados, lo que sigue es analizar la relación entre cada una de éstas y su manera de combinarse. Esta librería nos sirve para identificar si el código esta bien estructura según indiquemos en el Sintax.cup

En la imagen se observa cómo reservamos ciertas estructuras sintácticas para que el programa las identifique. Podemos ver como se indican las sentancias de inicio, las del if o las declaraciones de datos.

![](https://i.ibb.co/nRBWx8B/Captura-de-pantalla-688.png)

### 3) rsyntaxtextarea-3.1.1.jar

Esta librería nos ayuda a poner efectos en el text area. Como mostrar los números de línea del archivo, o poner color a las distintas palabras reservadas y de más caracteres. La librería, de hecho, permite colorear las palabras en base a los léxicos utilizados en distintos lenguajes. Para este ejemplo al ser el que creamos un lenguaje similar a Java, seleccionamos esa opción, teniendo como resultado lo mostrado en la imagen.

![](https://i.ibb.co/w4XhgjZ/Captura-de-pantalla-690.png)