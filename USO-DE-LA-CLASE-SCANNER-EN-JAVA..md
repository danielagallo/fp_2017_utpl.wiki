## La clase Scanner no está disponible automáticamente cuando programas con Java. Para poder utilizar  la clase Scanner es necesario llamarla y para eso necesitamos el siguiente código: **import java.util.Scanner;**
* Esta declaración le dice al compilador donde está ubicado la librería donde la clase Scanner esta. 
* La clase Scanner está diseñada para leer los bytes y convertirlo en valores primitivos (int, double, bool, etc) o en valores String.
* Java tiene un método llamado **System.in** la cual obtiene la información de usuario, pero **Sytem.in** no es tan fácil como **System.out** ya que solo lee la información en bytes.
## FUNCIONAMIENTO DE ESTA CLASE: 
Primero hay que crear un objeto Scanner y conectarlo con System.in que sería este: **Scanner teclado = new Scanner(System.in);**
* **Scanner teclado:** Este código declara una variable llamado teclado, el tipo de dato de esta variable es Scanner ya que es una clase y  la variable teclado es un objeto de la clase Scanner.
* **= new Scanner(System.in);** el símbolo **=** esta asignando un valor a la variable teclado. **new** crea un nuevo objeto en la memoria para  guardar la información de System.in. El valor es **Scanner(System.in)** en pocas palabras está diciendo que el valor de teclado es lo que System.in tenga, es decir; cuando un usuario presiona una tecla, la computadora convierte esta información en bytes. Estos bytes son guardados en el objeto System.in, y por ultimo son asignados a la variable teclado.
### Existen varios métodos de la clase Scanner para convertir bytes en valores que sean más útiles. Por Ejemplo:
* _nextByte._
* _nextDouble._
* _nextFloat._
* _nextInt._
* _nextLine._
* _nextLong._
### BIBLIOGRAFÍA:
https://principiosjava.wordpress.com/2010/09/02/ejemplo-completo-con-la-clase-scanner/
https://principiosjava.wordpress.com/2010/09/02/clase-scanner-en-java/ 
