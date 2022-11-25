## Instrucciones Básicas

### Encabezado

Para el comenzar el a codificar en cualquier lenguaje se debe crear primero el método main por lo cual para el lenguaje Minion lo hacemos de la siguiente manera:

![minionMain](https://user-images.githubusercontent.com/65974286/204050407-c3f0d120-0c63-4aad-82ad-c945736e0ad1.png)

Mientras que en un lenguaje como C utilizaríamos void main(){} en lenguaje los siguiente lenguajes usamos lo que se muestra en las siguientes tablas comparativas.

| C | Minion |
| --- | --- |
| void | papoi |
| main() | banana() |

### Declaración y Asignación
Una de las instrucciones fundamentales para cualquier lenguaje de programación es la declaración de variables, así también como la asignación de valores para las variables previamente declaradas. Por lo cual en el lenguaje Minion se declararon los siguientes tokens:

![minionDeclaracionAsignacion](https://user-images.githubusercontent.com/65974286/204050685-04641a65-2d75-45fe-ac66-3ee2784075e6.png)

Mientras que en un lenguaje como C se utilizaría "float id" para la declaración de una variable de tipo flotante o Float en lenguaje Minion se utiliza la palabra que se muestra en la tabla

| C | Minion |
| --- | --- |
| float | dul |

### Impresión
Las impresiones son la manera que tenemos de ver los resultados de una instrucción, por lo cual el lenguaje Minion implementa esta instrucción, solo que a diferencia del lenguaje C y en nuestro lenguaje nuestra impresión es con la instrucción "poopaye(imprimir)".

![minionPrint](https://user-images.githubusercontent.com/65974286/204050763-4b265700-23bc-40a9-96c5-789268365e6b.png)

| C | Minion |
| --- | --- |
| printf | poopaye |

### Comentarios
Los comentarios al momento de programar son muy importantes ya que permiten a las personas que revisen nuestro código entenderlo, o al menos los ayuda a darse una idea de lo que estas haciendo con las instrucciones que hayas puesto mientras vas codificando, por lo cual el lenguaje Minion utiliza el sistema de comentarios de C por lo cual los comentarios quedarían de la siguiente forma.

| C | Minion | Tipo de Comentario | 
| --- | --- | --- |
| \\ | \\ | Comentario de Linea |
| \* comentario *\ | \* comentario *\ | Bloque de Comentarios |

## Visitas a las instrucciones básicas
Para la realización de nuestras instrucciones básicas se utilizan los siguientes métodos de visita, que nos ayudan a ejecutar el bloque de instrucciones correspondiente, que al ser instrucciones básicas son bastante fáciles de comprender.

![visitasBasicas](https://user-images.githubusercontent.com/65974286/204051176-3d63f999-3ab3-46dc-b7ae-75dda32c784a.png)

## Estructuras de Control
### IF
Las estructuras de control son fundamentales ya que nos permiten modificar el flujo de la ejecución de nuestros programas o algoritmos. Para lo cual el lenguaje Minion implementa la estructura IF, así como todas sus variaciones posibles. El if en lenguaje Minion se implementa como "hana(condición)".

| C | Minion |
| --- | --- |
| if | hana |
| else | sae |

Un ejemplo de la implementación de la estructura IF seria el siguiente:

![minionIfBasico](https://user-images.githubusercontent.com/65974286/204051354-41d735a1-72f2-4473-b903-ef52ffedbe9a.png)

Si a es mayor a b, imprime: A es mayor a B. Siendo a=20 y b=10 obtenemos una impresión.

### ELSE
Una de las principales variaciones del IF es el IF Else, en que si no se cumple la condición dentro del if se realiza el bloque de instrucciones dentro del Else.

![minionElse](https://user-images.githubusercontent.com/65974286/204051431-ec161ffd-2cf3-4f30-b590-0ced7cb09c24.png)

Si a es mayor a b, imprime: A es mayor a B, si no imprime: B es mayor a A. Siendo a=10 y b=20 obtenemos una impresión.

### ELSE-IF
Otra de las variaciones del IF es el ELSE IF, en la que, si no se cumple la condición dentro del if, pero se cumple la otra condición dentro del ELSE IF, se ejecuta ese bloque de instrucciones. A continuación, un ejemplo.

![minionIf](https://user-images.githubusercontent.com/65974286/204051501-025b500b-5faa-4a6c-ad0e-c07f857b4bce.png)

Si A es mayor a B, imprime: 1, si no, si A es igual a B imprime: 2, si ninguna de estas se cumple, imprime 3. Siendo a=3 y b=3, obtenemos 2 como impresión.

### Visitas a las estructuras IF
l haber declarado en nuestra gramática que si encuentra una estructura IF, puede venir pegada de varios ELSE-IF se necesita hacer un recorrido de estos para comprobar si alguna de las condiciones se cumplen, pero como solo puede haber un ELSE solo se visita este en caso de existir.

![visitasIf](https://user-images.githubusercontent.com/65974286/204051560-33004857-47d7-4869-a89d-61a48f7da015.png)
![visitasIfElse](https://user-images.githubusercontent.com/65974286/204051570-616fcba6-5552-4fd3-857a-66cc16e55573.png)

## Estructuras Repititivas
### FOR
Los ciclos de repetición o bucle hacen posible ejecutar una o más instrucciones repetidamente. La repetición de estructuras nos permite ejecutar la misma línea de código varias veces. Estos siendo muy importantes al momento de la ejecución de cualquier programa, son representados con un FOR, mientras que en lenguaje Minion es codificado como chasy(condición).

![minionFor](https://user-images.githubusercontent.com/65974286/204051688-c8982e46-8c09-485b-bf65-fc65f946e1ca.png)

| C | Minion |
| --- | --- |
| for | chasy |

### Visita FOR
Para la creación de un ciclo for, se utilizó un ciclo while que revisa la condición deseada cada que se ejecuta, por lo cual antes de terminar una vuelta al ciclo se incrementa a la variable declarada previamente para el control del ciclo.

![visitasFor](https://user-images.githubusercontent.com/65974286/204051763-feb1d9da-9771-4468-9aa4-2aea40d73d9c.png)


