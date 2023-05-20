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


# Funciones 
A continuación describimos algunas de las funciones principales del programa:

