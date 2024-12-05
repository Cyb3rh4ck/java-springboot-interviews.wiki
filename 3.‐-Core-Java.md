# What are constructors #
En Java, un constructor es un bloque especial de código que se ejecuta cuando se crea una instancia de una clase. Su principal función es inicializar el objeto recién creado, asignando valores a sus variables de instancia (atributos) o realizando otras tareas necesarias al momento de la creación del objeto.

Algunas características de los constructores en Java:

Mismo nombre que la clase: El constructor debe tener el mismo nombre que la clase donde está definido.

No tiene tipo de retorno: A diferencia de los métodos, el constructor no especifica un tipo de retorno, ni siquiera void.

Pueden ser sobrecargados: Puedes tener varios constructores en una misma clase con diferentes parámetros (esto se llama sobrecarga de constructores).

Invocación automática: El constructor se invoca automáticamente al crear un objeto usando la palabra clave new.

Constructor por defecto: Si no defines un constructor en una clase, Java proporciona un constructor por defecto que no toma parámetros y no realiza ninguna acción específica.

```java
public class Persona {
    private String nombre;
    private int edad;

    // Constructor con parámetros
    public Persona(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    // Método para mostrar la información de la persona
    public void mostrarInfo() {
        System.out.println("Nombre: " + nombre + ", Edad: " + edad);
    }

    public static void main(String[] args) {
        // Crear un objeto de la clase Persona usando el constructor
        Persona persona1 = new Persona("Juan", 30);
        persona1.mostrarInfo();
    }
}

```

En este ejemplo:

* El constructor `Persona(String nombre, int edad)` inicializa los atributos nombre y edad con los valores proporcionados.
* El constructor se llama automáticamente cuando creamos un nuevo objeto persona1 con `new Persona("Juan", 30)`.