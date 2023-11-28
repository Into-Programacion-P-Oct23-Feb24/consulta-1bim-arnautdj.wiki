# Ingreso de datos en Python
## Uso de la función input()
La funcion input(), provoca que el programa se interrumpa esperando alguna entrada por parte del usuario. Una vez el usuario ingresa un dato, debe presionar enter para confirmar el ingreso de los datos y continuar con la ejecución del programa.

### Relación de input() con print()
Lógicamente, debemos indicar al usuario qué es lo que esperamos que ingrese por teclado y para ello, presentamos un mensaje indicando la instrucción al usuario mediante la función print()

### Ejemplo:

1. print("Ingrese su nombre")
2. nombre = input()

En la primera línea imprimimos la instrucción hacia el usuario, mientras que en la segunda, le indicamos al programa que debe interrumpirse para esperar una entrada por parte del usuario. A la vez, le decimos al programa que debe guardar lo que el usuario ingrese en la variable nombre.

Esta forma de trabajar es válida, pero existe una manera mucho más sencilla de simplificar estos pasos:

1. nombre = input("Ingrese su nombre")

Esta es una forma de presentar un mensaje mientras solicitamos una entrada mucho más simplificada y es la que normalmente se usa para trabajar.

Python asume que la entrada es de tipo cadena, por lo que en el caso de que queramos leer una variable de otro tipo, debemos indicarlo en la misma línea de la siguiente manera:

1. número = int(input("Ingrese un número"))

"int" está indicando que el programa debe leer la entrada como un entero.


