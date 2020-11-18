En este programa, en el textArea de la parte central, podemos ingresar código, que el programa interpreta gracias al uso de jflex y jcup, para arrojar un desglose de la estructura semántica del código.

1) En esta primera prueba se crea una sentencia para iniciar el programa, un main. Como se puede observar, el programa gracias al uso de jflex y jcup, desglosa cada elemento del código en el área de abajo, identificando cada uno de los elementos que lo componen.

![](https://i.ibb.co/1z94PmS/Captura-de-pantalla-669.png" )

2) Agregamos una sentencia if. Justo entre los paréntesis debemos meter un booleano. Como podemos observar, el programa en su Sintax.cup tiene reservado que true es un booleano y, por lo tanto, se indica que el análisis se ha completado correctamente.

![](https://i.ibb.co/q5FbYtN/Captura-de-pantalla-681.png)

Aquí podemos observar un error que puede presentarse al no introducir un parámetro correctamente y al no ser identificado correctamente por el compilador.

![](https://i.ibb.co/hCHR8kV/Captura-de-pantalla-682.png)

3) Aquí observamos un ejemplo con la sentencia while. Observamos que recibe una sentencia booleana y que el análisis se completa correctamente.

![](https://i.ibb.co/SmpxBdQ/Captura-de-pantalla-684.png)
