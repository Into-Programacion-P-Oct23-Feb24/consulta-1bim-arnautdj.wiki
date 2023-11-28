# Condicionales y Ciclos en Python
## Condicionales
### if
La instrucción "if" permite ejecutar un bloque de código si una expresión condicional es evaluada como verdadera. 

La sintaxis es la siguiente:

1.      if condicion:
2.           Instrucciones a ejecutar si la condición es verdadera

### if...else
La combinación de "if" y "else" se utiliza para crear una estructura condicional más completa. La instrucción "if" se encarga de ejecutar un bloque de código si una condición es verdadera, mientras que la instrucción "else" especifica un bloque de código que se ejecutará si la condición en el "if" es falsa. La sintaxis básica es la siguiente:

1.      if condicion:
2.           Instrucciones a ejecutar si la condición es verdadera
3.      else:
4.           Instrucciones a ejecutar si la condición es falsa

### elif
Se utiliza para agregar condiciones adicionales a una estructura condicional que ya tiene un if (y opcionalmente un else). elif es una abreviatura de "else if" y se utiliza para evaluar múltiples condiciones de manera secuencial.

La sintaxis básica es la siguiente:

1.      if condicion1:
2.           Instrucciones a ejecutar si condicion1 es verdadera
3.      elif condicion2:
4.           Instrucciones a ejecutar si condicion2 es verdadera

Como se mencionó anteriormente, esto es una forma de abreviar "else if", por lo que el ejemplo dado sería lógicamente equivalente a decir:

1.      if condición1:
2.           Instrucciones a ejecutar si condicion1 es verdadera
3.      else:
4.           if condicion2:
5.                Instrucciones a ejecutar si condicion2 es verdadera

## Ciclos Repetitivos

### Ciclo While
While es una estructura de control de flujo que se utiliza para repetir un bloque de código mientras una condición específica sea verdadera. La sintaxis básica del ciclo while es la siguiente:

1.     while condicion:
2.          Código (una o varias líneas) a ejecutar mientras la condición sea verdadera

En este caso, si la condición es verdadera, el programa ingresará al ciclo y ejecutará las instrucciones dadas. Una vez terminan de ejecutarse dichas instrucciones, el programa volverá while, y comprobará si la condición sigue siendo verdadera. En caso de serlo, se repetirá el proceso, en caso de no serlo, simplemente no ingresará al ciclo y continuará hacia las siguientes líneas de código.

### Ciclo For
For se utiliza para iterar sobre una secuencia (como una lista, un diccionario, una cadena, etc.) o cualquier objeto iterable. La sintaxis básica del ciclo for es la siguiente:

1.     for variable in secuencia: 
2.          Código (una o varias líneas) a ejecutar en cada iteración

Aquí, variable es una variable que toma el valor de cada elemento en la secuencia en cada iteración del ciclo. El bloque de código dentro del ciclo for se ejecuta una vez para cada elemento en la secuencia.