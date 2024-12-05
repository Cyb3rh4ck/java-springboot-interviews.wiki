<html>
<body>
<!--StartFragment--><html><head></head><body><p>La diferencia entre una clase abstracta y una interfaz radica en su propósito, uso y cómo permiten la herencia y el diseño en la programación orientada a objetos. A continuación, te explico las diferencias principales:</p>
<hr>
<h3><strong>1. Definición</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong>
Es una clase que puede contener métodos abstractos (sin implementación) y métodos concretos (con implementación). Sirve como base para otras clases que heredan su funcionalidad.</p>
</li>
<li>
<p><strong>Interfaz:</strong>
Es un contrato que define un conjunto de métodos abstractos que una clase debe implementar. A partir de Java 8, también puede incluir métodos predeterminados (<code inline="">default</code>) y métodos estáticos.</p>
</li>
</ul>
<hr>
<h3><strong>2. Uso principal</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong>
Se usa cuando existe una relación <strong>"es-un" (is-a)</strong> entre clases. Proporciona una base común para clases relacionadas y permite compartir código entre ellas.</p>
</li>
<li>
<p><strong>Interfaz:</strong>
Se usa para definir un contrato o comportamiento común que varias clases no relacionadas pueden compartir. Representa una relación <strong>"puede-hacer" (can-do)</strong>.</p>
</li>
</ul>
<hr>
<h3><strong>3. Herencia</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong>
Una clase puede heredar de una sola clase abstracta, ya que Java solo permite <strong>herencia simple</strong>.</p>
</li>
<li>
<p><strong>Interfaz:</strong>
Una clase puede implementar múltiples interfaces, lo que permite la <strong>herencia múltiple</strong> de comportamiento.</p>
</li>
</ul>
<hr>
<h3><strong>4. Métodos</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong></p>
<ul>
<li>Puede tener métodos abstractos y concretos.</li>
<li>Los métodos abstractos deben ser implementados por las subclases.</li>
<li>Puede tener modificadores de acceso para métodos y atributos (por ejemplo: <code inline="">private</code>, <code inline="">protected</code>, <code inline="">public</code>).</li>
</ul>
</li>
<li>
<p><strong>Interfaz:</strong></p>
<ul>
<li>Hasta Java 7, todos los métodos eran públicos y abstractos (sin implementación).</li>
<li>Desde Java 8:
<ul>
<li>Puede tener métodos concretos con el modificador <code inline="">default</code>.</li>
<li>Puede tener métodos estáticos.</li>
</ul>
</li>
<li>Desde Java 9, puede tener métodos privados.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>5. Atributos</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong>
Puede tener atributos con cualquier modificador de acceso y puede incluir lógica en ellos.</p>
</li>
<li>
<p><strong>Interfaz:</strong>
Todos los atributos son implícitamente <code inline="">public static final</code> (constantes) y no se puede cambiar su valor.</p>
</li>
</ul>
<hr>
<h3><strong>6. Constructores</strong></h3>
<ul>
<li>
<p><strong>Clase Abstracta:</strong>
Puede tener constructores para inicializar variables comunes a las subclases.</p>
</li>
<li>
<p><strong>Interfaz:</strong>
No puede tener constructores, ya que no se pueden crear instancias de interfaces.</p>
</li>
</ul>
<hr>
<h3><strong>7. Ejemplo práctico</strong></h3>
<h4>Clase Abstracta:</h4>
<pre><code class="language-java">abstract class Animal {
    String name;

    // Método concreto
    public void eat() {
        System.out.println(name + " está comiendo.");
    }

    // Método abstracto
    public abstract void makeSound();
}

class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Guau Guau");
    }
}
</code></pre>
<h4>Interfaz:</h4>
<pre><code class="language-java">interface Flyable {
    // Método abstracto
    void fly();

    // Método concreto (desde Java 8)
    default void land() {
        System.out.println("Aterrizando...");
    }
}

class Bird implements Flyable {
    @Override
    public void fly() {
        System.out.println("Volando alto...");
    }
}
</code></pre>
<hr>
<h3><strong>8. Resumen en una tabla</strong></h3>

Característica | Clase Abstracta | Interfaz
-- | -- | --
Métodos | Abstractos y concretos | Abstractos y concretos (default, static)
Atributos | Cualquier modificador de acceso | public static final
Herencia | Herencia simple | Herencia múltiple
Constructores | Permitidos | No permitidos
Relación entre clases | "Es-un" | "Puede-hacer"


<hr>
<h3><strong>¿Cuándo usar cada uno?</strong></h3>
<ul>
<li>Usa <strong>clases abstractas</strong> cuando las clases comparten atributos y comportamientos comunes que deseas heredar.</li>
<li>Usa <strong>interfaces</strong> cuando quieres definir comportamientos comunes que pueden ser implementados por clases no relacionadas.</li>
</ul>

</body>
</html>