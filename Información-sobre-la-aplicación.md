# Data & Sources
Esta aplicación consiste en poner a disposición de cualquier público, conocimientos sobre las distintas propiedades que posee el agua de las fuentes de tres barrios de Madrid (Chamberí, Salamanca y Lavapiés), puede tener un uso académico o informativo. Esperamos que te sea de utilidad.

![imagen1](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101127695/c2acf340-84c3-4684-a48a-2ef5e95efeb9)

# Objetivos 
![imagen2](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101127695/6c67dc20-053c-4540-8435-10f103e1c5f4)
Nuestro objetivo principal es ofrecer a un público muy amplio los beneficios que tiene el conocimiento sobre la calidad del agua de las fuentes públicas, y consecuentemente el conocimiento medioambiental. Concretamente hemos basado nuestros estudios en las fuentes de tres barrios de la capital de España.

A nivel de programación los objetivos alcanzados son:
* Establecer un menú de opciones que permita: 1. visualizar las instrucciones de la aplicación; 2. inicio de sesión: aportando nombre, apellidos, profesión y provincia; 3. verificación de datos, es decir, el programa muestra por pantalla los datos introducidos para que el usuario compruebe que son correctos; 4. inicio del programa, donde se abre el menú inicial con cuatro alternativas (1. consultar datos almacenados de fuentes; 2. promedio de propiedades de las fuentes; 3. valoración final; 4. salir). Por último, la opción 5. salida del programa.

* Se utilizarán 9 ficheros (archivo.txt), 8 de lectura: 3 son de tres barrios distintos con sus correspondientes fuentes; otros 4 con la información relativa a los coliformes, turbidez, pH y conductividad; y otro con las instrucciones. El último fichero se genera automáticamente cuando el usuario introduce sus datos personales.

* Describimos funciones para varias funcionalidades descritas a continuación:
    * Banner.
    * Inicio de sesión. 
    * Imprimir datos del fichero de inicio de sesión, es decir, de los datos personales introducidos (generación de un fichero). 
    * Imprimir datos de los ficheros.
    * Verificación de datos personales. 
    * Promedio encuestas.
    * Encuesta de valoración final de la aplicación.
    * Menú promedio de los parámetros del agua.
    * Menú inicial.
    * Doce funciones, tres de cada parámetro (conductividad, turbidez, pH y coliformes) sobre la media, contador y calidad.

* Utilización de 3 vectores de estructuras: para guardar los datos del usuario, para las propiedades del agua de las fuentes, y para leer la cabecera de los ficheros.

# Funcionamiento 
Menú de opciones que permita:
   1. Visualizar las instrucciones de la aplicación.
   2. Inicio de sesión: aportando nombre, apellidos, profesión y provincia.
   3. Verificación de datos, es decir, el programa muestra por pantalla los datos introducidos para que el usuario compruebe que son correctos.
   4. Inicio del programa, donde se abre el menú inicial con cuatro alternativas:
      * Consultar datos almacenados de fuentes, en esta opción el usuario puede consultar los ficheros divididos por barrio de las fuentes y cada uno de   
      sus parámetros
      * Promedio de propiedades de las fuentes, en esta alternativa se abre un nuevo menú con cuatro opciones según los cuatro parámetros estudiados en    
      las distintas fuentes, una vez elegido el parámetro tenemos diferentes estadísticas que hemos creado tras una búsqueda de información sobre los 
      mejores valores para el agua de las fuentes apta para el consumo   
      * Valoración final, con esta opción desarrollamos una manera de tener la opinión de los usuarios y mejorar en distintos aspectos la aplicación. 
      * Salir (vuelta al menú de opciones inicial). 
   5. Fin del programa.


# Programación
A continuación describimos algunas de las funciones principales del programa:

Para poder desarrollar el apartado 4 del menú de opciones y continuar con el apartado 2 del menú inicial necesitaremos dos estructuras y tres funciones.

![imagen 3](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101257820/9dbc54ec-322b-4ac7-a1ba-63e2fbfaa3ac)



La estructura TFuente sirve para almacenar los datos de los distintos parámetros que tienen los ficheros. La estructura TCabecera es utilizada para almacenar los datos escritos, ya  que no se utilizarán para ninguna de las funciones porque no aportan valores sino que indican  los nombres que parámetros se miden en el fichero.


![Imagen 4](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101257820/a62ae665-e098-448b-8878-bd84b47497c7)


Esta función se utiliza para calcular el promedio de los valores de las fuentes. En esta función se mide la turbidez para el resto de los parámetros será la misma a diferencia de que para el sumatorio será cada vez de un parámetro distinto.
Al ser la media un valor con decimales y querer que nos devuelva un valor la función se declarará de tipo float. También declaramos una variable llamada “nombreFichero” que es de tipo char que nos permitirá utilizar esta función para cualquier tipo de fichero.

Declaramos las estructuras y las variables necesarias y comenzamos con la apertura del fichero. El primer fscanf con el que nos encontramos sirve para guardar los datos de la cabecera y que no interfieran con el cálculo de la media. Seguimos con un bucle while para ahora almacenar los datos numéricos del fichero.

El condicional lo utilizamos para saber si el fichero está vacío. Y el bucle for es utilizado una vez que sepamos cuántas fuentes tenemos, gracias al bucle while anterior, hacemos la sumatoria de los valores del fichero del parámetro de la turbidez, de los coliformes, de la conductividad y del pH. 

Cerramos el archivo y devolvemos el valor de la media.

![imagen 5](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101257820/457973a4-fc4e-4437-bde7-89f3d0d7da60)




Esta función se utiliza para calcular el número de fuentes que son mejores para el consumo. En esta función se mide la turbidez, para el resto de los parámetros será la misma a diferencia de que para el sumatorio será cada vez de un parámetro distinto.

Al ser el contador un valor de tipo entero y querer que nos devuelva un valor la función se declarará de tipo int. También declaramos una variable llamada “nombreFichero” que es de tipo char que nos permitirá utilizar esta función para cualquier tipo de fichero.

Declaramos las estructuras y las variables necesarias y comenzamos con la apertura del fichero. El primer fscanf con el que nos encontramos sirve para guardar los datos de la cabecera y que no interfieran con el cálculo de la media. Seguimos con un bucle while para ahora almacenar los datos numéricos del fichero.

El condicional lo utilizamos para saber si el fichero está vacío. En el bucle for cada vez que encontramos un valor que está dentro del intervalo establecido se sumará uno al contador. Cerramos el fichero y devolvemos el contador.

![imagen 6](https://github.com/aigora/twQ103_2223-data-and-sources/assets/101257820/ea56c17c-11f0-4848-ad08-80102dc8a1e3)


Esta es la última función utilizada ya que se necesitan las dos primeras para llevar a cabo esta función. Será de tipo void porque no se necesita que devuelva ningún valor. Declaramos una variable de tipo int para guardar el valor de la opción que se desea realizar y también se utiliza un comando para poder escribir tildes.

Hacemos un bucle do while para que el usuario vea el menú las veces que el usuario considere oportunas.

La opción uno utiliza la función calcularturbidez que nos da la media de este parámetro aunque se realizará el mismo procedimiento para el resto de los parámetros. Se utiliza la función tres veces una vez por cada fichero.

La opción dos utiliza la función Contadorturbidez que nos dice el número de fuentes que son aptas teniendo en cuenta el intervalo establecido previamente.

La opción tres hace una comparación entre los contadores de los barrios para saber el barrio que tiene más fuentes aptas para decir cuál de los barrios es mejor. Como la medias al ser muy parecidas entre sí se utilizan los contadores.

Por último la opción cuatro hace que salgas del menú y vuelvas al menú inicial.


<img width="280" alt="Imagen 7" src="https://github.com/aigora/twQ103_2223-data-and-sources/assets/101555103/6710015f-492f-4752-9cab-471bda7f6b8f">


Esta función consiste en la lectura de los distintos ficheros utilizados durante el programa. Es de tipo entero ya que en caso de no existir el fichero nos devolvería al menú dependiendo de la opción en la que nos encontremos.

Utilizamos la variable de tipo char “nombreFichero” para que se pueda utilizar la función las veces que sean necesarias pudiendo llamar así a cualquier fichero. La función primero abre el fichero y comprueba que no está vacío. Una vez hecha esta comprobación se declara una variable tipo char para que se almacenen los caracteres uno a uno y los imprima por pantalla. Por último se cierra el fichero.



<img width="417" alt="Imagen 8" src="https://github.com/aigora/twQ103_2223-data-and-sources/assets/101555103/6756a546-d691-40ac-b8ad-ecffaf105130">



En esta función es utilizada para comprobar que los datos introducidos previamente son correctos. La función te los muestra por pantalla y pregunta al usuario si son esos sus datos. Si son correctos continúa con el programa, en el caso de no serlo vuelve a llamar a la función de inicio de sesión (en la cual se pregunta por pantalla los datos al usuario y según se van introduciendo se imprimen en el fichero). Si no se introduce ninguna opción válida, la función te devuelve al menú.



<img width="668" alt="Imagen 9" src="https://github.com/aigora/twQ103_2223-data-and-sources/assets/101555103/57aaa98f-eb72-453c-9aaa-3cea9aaf052d">


Esta función sirve para imprimir los ficheros de las fuentes de los barrios por pantalla. Empieza preguntando qué fichero quiere ver. Una vez seleccionado el proceso es igual para todos los ficheros, primero se abre el fichero y se comprueba que no está vacío. 

Primero se escanea la cabecera ya que el tipo de variable no es el mismo que el de los datos, después se inicia un bucle while que va escaneando los datos hasta el fin del fichero mientras que se van imprimiendo los datos. Si hay más fuentes de las esperadas del fichero la función para. Se cierra el fichero y se vuelve a mostrar el menú.


# Tutorial para el uso de la aplicación

https://github.com/aigora/twQ103_2223-data-and-sources/assets/101127695/cec1daa9-226a-441b-9e24-1c39e05fac2b

# Conclusión
Con la realización de este proyecto hemos podido desarrollar y ampliar los conocimientos de programación en lenguaje C adquiridos en clase. Además, ha sido muy satisfactorio poder aplicarlos en un programa funcional como es una aplicación utilizada en el mundo medioambiental y sostenible en el que vivimos. 










