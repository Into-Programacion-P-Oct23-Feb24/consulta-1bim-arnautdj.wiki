# Condicionales y Ciclos en Python
## Condicionales
Un condicional es una estructura que permite ejecutar cierto bloque de código o tomar decisiones basadas en una condición evaluada como verdadera o falsa. Estas estructuras son fundamentales para controlar el flujo de ejecución de un programa. 

### if
La instrucción "if" permite ejecutar un bloque de código si una expresión condicional es evaluada como verdadera. 

La sintaxis es la siguiente:

1 if condicion:
2      Instrucciones a ejecutar si la condición es verdadera

### if...else
La combinación de "if" y "else" se utiliza para crear una estructura condicional más completa. La instrucción "if" se encarga de ejecutar un bloque de código si una condición es verdadera, mientras que la instrucción "else" especifica un bloque de código que se ejecutará si la condición en el "if" es falsa. La sintaxis básica es la siguiente:

1 if condicion:
2      Instrucciones a ejecutar si la condición es verdadera
3 else:
4      Instrucciones a ejecutar si la condición es falsa

### elif
Se utiliza para agregar condiciones adicionales a una estructura condicional que ya tiene un if (y opcionalmente un else). elif es una abreviatura de "else if" y se utiliza para evaluar múltiples condiciones de manera secuencial.

La sintaxis básica es la siguiente:

1. if condicion1:
2.     Instrucciones a ejecutar si condicion1 es verdadera
3. elif condicion2:
4.     Instrucciones a ejecutar si condicion2 es verdadera

Como se mencionó anteriormente, esto es una forma de abreviar "else if", por lo que el ejemplo dado sería lógicamente equivalente a decir:

1 if condición1:
2     Instrucciones a ejecutar si condicion1 es verdadera
3 else:
4     if condicion2:
5          Instrucciones a ejecutar si condicion2 es verdadera

## Ciclos Repetitivos