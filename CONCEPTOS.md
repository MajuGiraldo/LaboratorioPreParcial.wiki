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

RTA/ 

