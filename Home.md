# Tarea Clase 04
**Nombre:** Rommel Alexander Ojeda Riera

**Docente:** Rene Rolando Elizalde

**Tema:** Uso del método toString en lenguaje Java

## Método toString():
El método toString nos permite mostrar la información completa de un objeto, es decir, el valor de sus atributos. Este método devuelve un **String** que representa el objeto. El contenido de este String depende del objeto sobre el que se esté aplicando.El método se invoca de forma automática cuando se nuestra un objeto mediante la instrucción "System.out.println" o "System.out.print".

## Características del Método toString():
**1.** Es un miembro de la clase Object

**2.** Siempre devuelve una String y no toma parámetros

**3.** Es utilizado en general para tener una representación en texto de un objeto

**4.** Todos los objetos disponen de uno.

## Ejemplo Practico 1: 

El método toString() se usará para tener un texto fácil de leer y representativo de un objeto:

public class Coche {

      String modelo = ""Toyota"";

      String color= "Azul";

      int numeroDeRuedas= 5;

  }

public String toString() {

      return "Coche [modelo=" + modelo + ", color=" + color + ", numeroDeRuedas=" + numeroDeRuedas + "]";

  }

**Resultado:** "Coche [modelo = Toyota, color = Azul, numerosDeRuedas = 5]"

## Ejercicio Practico 2: 

public String toString (){

        String mensaje="El empleado se llama "+nombre+" "+apellido+" con "+edad+" años " +
                "y un salario de "+salario;

        return mensaje;

    }

public class EmpleadoApp {
 
    public static void main(String[] args) {
 
        Empleado empleado1=new Empleado("Rommel", "Ojeda", 23, 600);
        Empleado empleado2=new Empleado("Omar", "Alexander", 28, 900);
        Empleado empleado3=new Empleado("Pablo", "Sanchez", 19, 800);
 
        System.out.println(empleado1.toString());
        System.out.println(empleado2.toString());
        System.out.println(empleado3.toString());
    }
}

**Resultado:**

El empleado se llama Rommel Ojeda con 23 años y con un salario de 600.0

El empleado se llama OmarAlexander con 28 años y con un salario de 900.0

El empleado se llama Pablo Sanchez con 19 años y con un salario de 800.0

**Bibliográfia**

http://www.hijosdelspectrum.com/2018/10/objetos-metodo-tostring.html

https://www.discoduroderoer.es/funcion-tostring-para-clases-en-java/

https://riptutorial.com/es/java/example/568/metodo-tostring---

https://javautodidacta.es/metodo-tostring-java/