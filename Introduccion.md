# ¿Qué es un compilador?
Un compilador es un programa traductor la cual tiene como función traducir/compilar un programa fuente que está escrito en un lenguaje de alto nivel a lenguaje máquina. Por lo genera leste genera un lenguaje ensamblador primero y luego traduce el lenguaje ensamblado al lenguaje máquina.
Los compiladores son proceso que son complejos ya que estos tienen varias fases por las que un programa fuente debe pasar antes de convertirse en un programa ejecutable, consta de 6 pasos los cuales son los siguientes:

* Analizador léxico: Esta es la primera etapa la cual se reconocer los elementos que pertenecen al lenguaje dentro de la entrada. Identifica los tokens

* Analizador Sintáctico: Toma el token del analizador léxico como entrada y genera un árbol de sintaxis, es decir el analizados comprueba si la expresión de los tokens es sintácticamente correcta.

* Analizador Semántico: Comprueba si el árbol de sintaxis construido sigue las reglas del idioma.

* Generación de código intermedio: Convierte lo que entra en el código fuente a lenguaje intermedio.

* Optimización de código: Optimiza el código para que cuando se ejecute este sea más rápido.

* Analizador léxico: Se transforma el código intermedio en código objeto.

## ANTLR
Para la creación del compilador se utilizo el antlr4 o Another Tool for Language Recognition que básicamente es una librería que es utilizada para la lectura, ejecución, procesamiento o traducción de archivos binarios o algún texto estructurado. Este también puede generar automáticamente un árbol de sintaxis basado en la entrado y mostrarlo visualmente.

![image](https://user-images.githubusercontent.com/65974286/204049376-049ac442-4377-4215-8b86-e753941550a9.png)


## JASMIN
Jasmin es una librería ensambladora para la maquina virtual de java. lo que hace esta librería es que toma como entrada un código que contiene descripciones que son adaptadas a texto de archivos de clase java y esto lo convierte en archivo de objeto binario apropiado. mas concisamente un ensamblador de código de bytes java.

![image](https://user-images.githubusercontent.com/65974286/204049430-6e6a1874-b183-4347-9ebb-fc593ad24205.png)

