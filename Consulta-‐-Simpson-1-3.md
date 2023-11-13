**Método Simpson 1/3**

**Definición:**

El **método de Simpson 1/3** es una técnica de integración numérica que se utiliza para aproximar el valor de una integral definida. Esta técnica se basa en la idea de aproximar una función dentro de un intervalo mediante polinomios de segundo orden (polinomios cuadráticos). La regla de Simpson 1/3 aproxima la función como segmentos de parábolas sobre subintervalos equidistantes y luego integra estos segmentos para calcular la integral.

La fórmula básica de la regla compuesta de Simpson 1/3 para la aproximación de una integral es la siguiente:

\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}

\[ \int_{a}^{b} f(x) \, dx \approx \frac{b - a}{6} \left[ f(a) + 4f\left(\frac{a + b}{2}\right) + f(b) \right] \]

El **método de Simpson 1/3** es más preciso que la regla del trapecio para funciones que pueden aproximarse razonablemente bien con polinomios cuadráticos. Sin embargo, para funciones más complicadas o con curvas irregulares, se pueden utilizar otros métodos de integración numérica más precisos y adaptativos.

**Utilidades:**

El **método de Simpson 1/3** es comúnmente utilizado para aproximar el valor de integrales definidas en cálculos numéricos y análisis numérico. Este método es útil en una variedad de campos donde se necesitan aproximaciones de integrales de funciones que no se pueden resolver de forma analítica. Aquí tienes algunos ejemplos de casos donde se puede implementar el método de Simpson 1/3:

Cálculos de áreas y volúmenes: El método de Simpson 1/3 se puede utilizar para aproximar áreas bajo curvas o volúmenes de regiones bidimensionales o tridimensionales.

Física y ingeniería: Se puede aplicar en problemas de mecánica, como cálculos de trabajo y energía, así como en problemas de ingeniería que implican análisis de estructuras y propiedades físicas.

Modelado y simulación: En muchas áreas de modelado y simulación, como en ciencias de la computación, el método de Simpson 1/3 se puede usar para aproximar integrales que surgen en la modelización de fenómenos complejos.

Investigación científica: En campos como la química, la biología y otras ciencias naturales, el método de Simpson 1/3 se puede aplicar en cálculos de propiedades físicas y químicas, así como en análisis de datos y modelos matemáticos.

El método implementado en Scala 3 quedaría de la siguiente forma:

```@main
def main(): Unit = {

  // Descripción:
  // Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
  // método estable lo siguiente:

  // 1. Primero definimos la funcion "integracion" la cual recibira como parametros la funcion a integrar,
  // el punto inferior a y el punto superior b

  def integracion(f: Double => Double, a: Double, b: Double): Double = {

    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)

  }

  // Prueba:

  // "f" es la funcion a integrar, en este caso, val f sera igual a una funcion (-(x*x) +8*x - 12 )

  val f: Double => Double = x => -(x * x) + 8 * x - 12

  // "a" sera nuestro limite inferior de la integral

  val a = 3.0

  // "b" sera nuestro limite superior de la integral

  val b = 5.0

  // para presentar, asignamos la funcion integracion a resultado, en la cual le proporcionaremos
  // los datos antes creados, f, a, b

  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado)

}
```
El bloque de código creado nos devuelve un valor aproximado a una función a integrar de un rango "a" hasta "b"
