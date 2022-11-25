El Lenguaje Minion termina generando un código objeto para el lenguaje ensamblado de Jasmin.

Siendo Jasmin un ensamblador para la máquina virtual de Java. Toma descripciones ASCII de clases Java, escritas en una sintaxis simple similar a la de un ensamblador que utiliza el conjunto de instrucciones de la máquina virtual Java. Las convierte en archivos binarios de clases Java, adecuados para ser cargados por un sistema de ejecución Java.

El proceso de la generación del código objeto es muy parecido al proceso por el cual funciona el traductor de Lenguaje C a Lenguaje Minion, empezando principalmente por el encabezado del del código. 

 ![jasminScope](https://user-images.githubusercontent.com/65974286/204052267-cc63a415-98cf-40a7-aa38-4d6de3763b8b.png)

Para trabajar con la máquina de java Jasmin es necesario llevar la pista de todas las variables con las que se trabajaran, ya que no funciona por nombre de variables, si no por posiciones en la pila de memoria de Jasmin.
Así como tenemos que estar al tanto de las variables es Jasmin, también tenemos que tener en cuenta las etiquetas para cualquier estructura de control o repetitiva con la que se vaya a trabajar, por lo cual también se utilizaran diversas ArrayList para llevar a cabo esta tarea.

## Encabezado
Para la creación del encabezado correcto para Jasmin, visitaremos mediante nuestra gramática del Lenguaje Minion, para poder detectar donde se deberá colocar el encabezado, así como también el tamaño de la pila de memoria para nuestra clase de Jasmin.

![jasminEncabezado](https://user-images.githubusercontent.com/65974286/204052290-a6da3f64-cbc4-42f2-9f4e-ce6533f9e70c.png)

Una vez colocado nuestro encabezado podemos continuar con las instrucciones de nuestro código objeto.

## Declaración y Asignación de Variables
Al momento de declarar una variable para nuestro código en Jasmin, solamente le reservamos su espacio en nuestro control de variables, ya que para guardar una variable como tal es necesario saber su valor para después reservarle su espacio en la pila de la memoria.

![jasminDeclarar](https://user-images.githubusercontent.com/65974286/204052454-54f8d548-cb31-422a-85c8-05619a1ba6fd.png)

Después, para una asignación cargamos el valor de la variable, mediante la visita de nuestro expr en la variable, haciendo una operación de ser necesario o simplemente cargar el valor a nuestra memoria, para después de ser declarada previamente buscar la variable en la posición reservada en nuestro ArrayList de variables para cargarlo en su espacio correspondiente.

![jasminAsignar](https://user-images.githubusercontent.com/65974286/204052458-1a82d753-203c-44c2-86f8-fdb065928eb0.png)

![jasminDeclaracionAsignacion](https://user-images.githubusercontent.com/65974286/204052466-d697e27e-fbca-4ce7-a000-59fcac5fa9c9.png)

## Aritmética y condiciones en Jasmin
La manera de trabajar con operaciones aritméticas en Jasmin es muy distinta a cualquier otro lenguaje, ya que en Jasmin tenemos que cargar los 2 valores a nuestros registros de trabajo, por lo cual la aritmética funciona de la siguiente forma:

![jasminAritmetica](https://user-images.githubusercontent.com/65974286/204052687-f0bf6e61-3e6e-45d9-880b-dcdcf23e7384.png)

![jasminIdInt](https://user-images.githubusercontent.com/65974286/204052816-a66184fb-4ea5-46b3-9ac8-444dd60303e4.png)

Asi mismo las condiciones se trabajan de diferente manera:

![jasminLogicaMayor](https://user-images.githubusercontent.com/65974286/204052714-0a884a26-b71f-48de-9063-065bae2fb013.png)

Primero se visitan cada uno de los valores en la comparación y se cargan los valores de estos para la realización de la misma por la máquina virtual de Java, mediante la visita a nuestra gramática de expresión (igual que la que se realiza al momento de asignar un valor). Después se pregunta si el operador es un mayor o menor, y según la situación se pregunta si estamos trabajando con un IF para otorgarle una etiqueta o otra según la situación (siendo EJEMPLO para un IF y REPETIR para un FOR).

## IF

La creación de una estructura IF para la máquina virtual de java es mucho más compleja que haciéndolo en un lenguaje de alto nivel ya que el código se convierte en un denominado "código spaguetti", algo difícil de comprender para una persona solo leyendo, pero gracias a nuestras ArrayList para el control de etiquetas al momento de la creación de IF puede ser bastante fácil de crear para una máquina. Así que la visita a una estructura IF sería la siguiente:

![jasminFor](https://user-images.githubusercontent.com/65974286/204052923-91294841-27c7-46ec-89de-2a67b93bc764.png)

Funciona otorgándole un espacio en el control de IF, así como declarando nuestra variable de "ifj" que es una bandera para saber si estamos trabajando con un IF o una estructura repetitiva, después visitamos la condición implícita en nuestro Lenguaje Minion ya que Jasmin maneja la etiqueta IF de diferente manera según el operador lógico que se utilice para la realización de una comparación de valores.

![jasminElse](https://user-images.githubusercontent.com/65974286/204053000-747368a2-9e33-4b33-8789-356e8b210b91.png)

![jasminElseIf](https://user-images.githubusercontent.com/65974286/204052993-6fea11d2-ac3d-4f78-97af-cb95ee690a88.png)
 
Se visitan las instrucciones del ELSE si es que lo hay, si no lo hay se crea un salto a la etiqueta SEGUIR que es nuestra salida de nuestro conjunto de instrucciones en un IF o ELSE, así como después se crea la etiquete EJEMPLO y las instrucciones que habría dentro del IF y por último nuestra etiqueta SEGUIR para salir de nuestro IF.

## FOR
Al igual que con el IF la creación de una estructura es mucho más complicada de lo que es con el Lenguaje Minion o cualquier otro lenguaje de alto nivel, pero es bastante parecido a la creación de un IF solo que esta vez se crea una etiqueta que devuelve a la comparación para saber si se cumplió la condición de nuestro FOR.

![jasminFor](https://user-images.githubusercontent.com/65974286/204053218-3b1c8130-d153-43d3-bfcf-20927cbf4c19.png)

Al momento de finalizar un ciclo de nuestro FOR, se hace un incremento a la variable declarada dentro de este mismo en el lenguaje Minion, esto siendo de la siguiente manera:

![jasminIncremento](https://user-images.githubusercontent.com/65974286/204053313-eeb3ef57-6bc7-4e49-b327-b0ff7cbd5986.png)

## Cerrar la clase en Jasmin

Finalmente, después de todas las visitas de nuestras instrucciones, es necesario cerrar nuestra clase de Jasmin para que funcione con la máquina virtual de Java, por lo que se implementó el método de cerrar, al terminar la visita del árbol de la gramática de nuestro programa, para así generar el archivo .j correspondiente para su posterior compilación con la máquina virtual de Java.

![jasminCerrar](https://user-images.githubusercontent.com/65974286/204053382-1bc53db7-22b2-4167-8eb8-54b286f8f333.PNG)

# Ejecución en Jasmin
Finalmente, al nosotros ejecutar dentro de nuestro compilador, se ejecutan unos procesos ocultos que compilan nuestra clase Jasmin mediante el propio .jar de jasmin y se ejecuta la clase de java resultante, para después obtener el resultado que se mostraría en la consola y desplegándolo en nuestra interfaz del compilador.
![jasminEjecucion](https://user-images.githubusercontent.com/65974286/204053442-36ff4f53-c2e4-4956-a480-12574994a713.png)
