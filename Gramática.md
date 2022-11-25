Para la creación de un lenguaje es importante contar con un analizador de gramatical que sea fiable, por lo cual para la creación del Lenguaje Minion se utilizó la herramienta ANTLR. ANTLR (ANother Tool for Language Recognition) es un potente generador de parser que puede leer, procesar, ejecutar o traducir archivos de texto estructurado o binarios. Se utiliza ampliamente para construir lenguajes, herramientas y marcos de trabajo. A partir de una gramática, ANTLR genera un analizador sintáctico que puede construir y recorrer árboles del análisis. 
Con la ayuda de ANTLR se genero la siguiente gramática, como regla de inicio:

![gramaticaPrograma](https://user-images.githubusercontent.com/65974286/204049721-025d45db-cc52-41bf-a573-9fd115271844.png)

Donde un programa, contiene un encabezado, una llave abierta, instrucciones y una llave cerrado. Y un encabezado es un token de VOID, MAIN, Paréntesis Abierto y Paréntesis Cerrado.

## Instrucciones

Las instrucciones son la parte mas importante de un lenguaje de programación, por lo cual el lenguaje Minion tiene el siguiente set de instrucciones, que aunque básicas, nos sirven para hacer cosas interesantes con el lenguaje Minion.

![gramaticaBasicas](https://user-images.githubusercontent.com/65974286/204049799-c7549444-c707-4a28-b252-0ee885267f14.png)

## Expresión Aritmética y Condición o Lógica

Para el funcionamiento de cualquiera de las instrucciones es necesario poder realizar expresiones aritméticas, también es necesario poder comparar estas mismas para la utilización de nuestras estructuras de control. Por lo cual se emplearon las siguientes gramáticas para las expresiones.

![gramaticaAritmetica](https://user-images.githubusercontent.com/65974286/204049899-031b6c02-77cc-46b4-a716-1d91f63c0f63.png)

![gramaticaCondicion](https://user-images.githubusercontent.com/65974286/204049917-48a21770-221b-4841-90e5-6837fb84d352.png)

## Estructuras de Control

Las estructuras de control le permiten modificar el flujo de ejecución de las instrucciones del programa. Usando estructuras de control, puede: Ejecutar uno u otro conjunto de declaraciones basadas en condiciones.
En el caso de la gramática de lenguaje Minion contamos con el If y sus diferentes variaciones:

![gramaticaControl](https://user-images.githubusercontent.com/65974286/204049970-f39e9f75-1817-4028-96ed-efd76a4016fb.png)

## Estructuras Repetitivas
Las estructuras repetitivas permiten que una acción (o grupo de acciones) se repita varias veces.

En el caso de la gramática de lenguaje Minion contamos con el For:

![gramaticaCiclos](https://user-images.githubusercontent.com/65974286/204050002-eca72d50-7122-4046-9314-f3215cb33aad.png)

## Palabras Reservadas
as palabras reservadas o palabras clave en programación tienen un significado especial para el compilador de cualquier lenguaje de programación. Estas palabras identifican los tipos de datos que se pueden usar y las diferentes rutinas de programación que permite cada lenguaje.

En el caso de la gramática de lenguaje Minion tenemos la siguiente lista de palabras reservadas:

![gramaticaReservadas](https://user-images.githubusercontent.com/65974286/204050104-ef2b65df-dbf3-4884-b1c1-200c27279e3d.png)

## Símbolos
Para la realización de nuestras diferentes instrucciones, así como de nuestras diferentes estructuras de control, etc. Es necesaria la utilización de algunos símbolos especiales, como podrían los símbolos aritméticos o los símbolos de comparación

En el caso de la gramática de lenguaje Minion utilizamos los siguientes símbolos:

![gramaticaSimbolos](https://user-images.githubusercontent.com/65974286/204050153-1b8bffeb-272d-4bda-98b5-f4786b7ae9bc.png)

![gramaticaSimbolos2](https://user-images.githubusercontent.com/65974286/204050166-cd6c6ff3-e221-48d8-a2d0-b771bf0bc58a.png)










