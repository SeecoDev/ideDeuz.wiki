Al momento de trabajar con las estructuras de control o repetición, podemos llegar a encontrarnos con errores si es que no contamos con un Scope de variables. Este puede definirse como el alcance que una variable tendrá en nuestro código. En otras palabras, el scope decides a qué variables tienes acceso en cada parte del código. Por lo cual el lenguaje Minion implementan el siguiente Scope para las variables:

![scopeScope](https://user-images.githubusercontent.com/65974286/204051851-171ac84e-7b98-4369-866f-87cd7377083a.png)

Clase Scope para la creación de estos mismos, los cuales tienen como atributos un mapa de variables y un Scope padre

![scopeDeclarar](https://user-images.githubusercontent.com/65974286/204051908-19adceb2-00dd-43e3-b425-0f039036cad8.png)

Método para declarar una variable.

![scopeAsignar](https://user-images.githubusercontent.com/65974286/204051923-7ed6cd1b-da01-498d-98b2-627d1fcd7155.png)
Método para asignar una variable.

![scopeRegresar](https://user-images.githubusercontent.com/65974286/204051951-049b14ae-1491-4ea2-b898-fc6fd9e4e4d8.png)

Método para regresar una variable.

![scopeBuscar](https://user-images.githubusercontent.com/65974286/204051975-2e0b2beb-8ce9-4208-b8d9-057111f77952.png)

Método para buscar una variable

Ahora al momento de crear una variable, es necesario declararla en nuestro scope, así como al momento de asignarle algún valor, y al momento de entrar a una estructura se crea un scope local dependiente del scope global para cada una de las estructuras que se utilizaran.
