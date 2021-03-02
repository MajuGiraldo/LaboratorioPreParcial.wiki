1. ¿Qué es la sobrecarga de métodos?, ¿Cuándo es útil o apropiado realizar una sobrecarga de un método y cuáles son sus beneficios?

 RTA/ La sobrecarga de métodos se refiere a la posibilidad de tener dos o más métodos con el mismo identificador pero con funcionalidad diferente. Es 
 decir, un método esta sobrecargado si dentro de una clase existen dos o mas declaraciones de dicho método con el mismo nombre pero con parámetros 
 distintos o en un orden distinto. Cuando se llama a un método sobrecargado, Java utiliza el tipo y/o número de argumentos como guía para determinar que 
 versión del método debe ejecutar. Por lo tanto, los métodos sobrecargados deben ser diferentes en el tipo y/o en el numero de parámetros. También 
 importa el orden de los parámetros.

 La importancia en la sobrecarga radica en que permite relacionar los métodos a los que puede accederse mediante el uso de un nombre común. Cuando se 
 sobrecarga un método, cada versión de este método puede realizar la actividad que queramos. Además, permite que el código que estamos trabajando sea 
 mucho mas sencillo y legible debido a que no tenemos la necesidad de crear una gran cantidad de métodos, todos con nombre distinto, como sucede en los 
 lenguajes que no admiten sobrecarga de métodos, y que al final conduce a un código mucho mas complejo que si se usara un nombre en común para varios 
 métodos. Por otra parte, gracias a la sobrecarga de métodos, una clase puede tener distinto comportamiento dependiendo de cual método sobrecargado se 
 use, a esta característica se lo conoce como polimorfismo de sobrecarga. La palabra polimorfismo viene de la capacidad de cambiar su comportamiento. En 
 el caso del polimorfismo por sobrecarga, el cambio del comportamiento de una clase  se define sobrecargando los métodos necesarios para lograr dicho 
 polimorfismo.

 En conclusión, los beneficios de utilizar la sobrecarga de métodos son muchos, pero los principales son: simplicidad en el código, incremento de la 
 legibilidad del programa, flexibilidad para llamar a un método similar para diferentes tipos de datos, multiplicidad de acciones de un método con el 
 mismo nombre, y el más importante; la sobrecarga de métodos soporta el polimorfismo porque es una de las formas en que Java implementa el paradigma de 
 "una interfaz, múltiples métodos".

2. ¿Cuáles son las 5 etapas del proceso de desarrollo de software vistas en clase? ¿Cuál es el propósito de cada una de ellas?

RTA/ Las 5 etapas del proceso de desarrollo de software son las siguientes:

    1. Requirements: Esta fase responde a la pregunta ¿Qué necesita el cliente?. Su propósito es entender la necesidad del cliente y como un proceso 
       automatizable puede ser útil para resolver su problema o incluso si es necesario o no construir un nuevo programa automatizable para dicha 
       situación.
    2. Analysis: Esta fase responde a la pregunta ¿Qué se necesita construir?. Su propósito es definir un scope (alcance del programa) para implementar 
       solamente las funcionalidades requeridas en un principio por el cliente para evitar complejidad innecesaria en el programa. Esto también va de la 
       mano con el budget o presupuesto de dicho programa.
    3. Design: Esta fase responde a la pregunta ¿Cómo se va a hacer?. Su propósito es identificar que lenguaje de programación que se usará y cuales son 
       los componentes que tendrá el programa (clases, métodos, accesos, entre otros), en que plataforma correrá el programa y como lo hará, entre muchas 
       otras preguntas que sirven como parte de un planificador para una posterior implementación, lo cual ahorrara significativamente tiempo, esfuerzo y 
       dinero. Esto también va de la mano con el schedule u horario.
    4. Build: Esta fase es conocida como la implementación. Su propósito es como su nombre lo indica, implementar lo diseñado anteriormente directamente 
       en el código del lenguaje de programación establecido.
    5. Test: Esta fase responde a la pregunta ¿Se hizo bien?. Su propósito es asegurar que lo que se hizo durante todo el proceso de desarrollo del 
       programa este correcto y haya sido lo indicado, especialmente el paso 4 de construcción del código. Si los test son aprobados significa que el 
       programa esta correctamente implementado, de lo contrario, se tiene que revisar de nuevo el código en busca de bugs o errores, repararlos y probar 
       de nuevo el programa hasta que no hayan errores.

