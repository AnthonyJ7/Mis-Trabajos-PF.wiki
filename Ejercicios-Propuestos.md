Aproxima el valor de las siguientes integrales definidas usando la función integración:

# Ejercicio 1: 

$$
\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33
$$

```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => -(x * x) + 8 * x - 12
  val a = 3.0
  val b = 5.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) //7.333333333333333

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(7.33, integracion(f, a, b))

  println("El margen de error es de: " + resul2) //0.0033333333333329662
```

# Ejercicio 2: 

$$
\int_{0}^{2} 3x^2 dx ≅ 8
$$

```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => 3 * Math.pow(x,2)
  val a = 0.0
  val b = 2.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 8.0

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(8.00, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 0.0
```
# Ejercicio 3: 

$$
\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333
$$


```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => x + (2 * Math.pow(x,2)) - (Math.pow(x,3)) + (5 * Math.pow(x,4))
  val a = -1.0
  val b = 1.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 4.666666666666667

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(3.333, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 1.3336666666666668
```
# Ejercicio 4: 

$$
\int_{1}^{2} \frac{2x + 1}{x^2 + x}dx ≅ 1.09861
$$


```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => (2 * x + 1)/(Math.pow(x,2) + x)
  val a = 1.0
  val b = 2.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 1.0999999999999999

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(1.09861, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 0.0013899999999997803
```
# Ejercicio 5: 

$$
\int_{1}^{2} \frac{2x + 1}{x^2 + x}dx ≅ 1.09861
$$


```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => (2 * x + 1)/(Math.pow(x,2) + x)
  val a = 1.0
  val b = 2.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 1.0999999999999999

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(1.09861, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 0.0013899999999997803
```
# Ejercicio 6: 

$$
\int_{0}^{1} e^xdx ≅ 1.71828
$$


```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => Math.pow(2.71828,x)
  val a = 0.0
  val b = 1.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 1.7188604774611995

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(1.71828, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 5.804774611994912E-4
```

# Ejercicio 7: 

$$
\int_{2}^{3} \frac{1}{\sqrt{x - 1}}dx ≅ 0.828427
$$


```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => 1/sqrt(x-1)
  val a = 2.0
  val b = 3.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 0.8288488508162422

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(0.828427, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 4.2185081624213083E-4
```
# Ejercicio 8: 

$$
\int_{0}^{1} \frac{1}{1 + x^2}dx ≅ 0.785398
$$

```scala
  def integracion(f: Double => Double, a: Double, b: Double): Double = {
    (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
  }
  
  val f: Double => Double = x => 1/(1 + Math.pow(x,2))
  val a = 0.0
  val b = 1.0
  val resultado = integracion(f, a, b)

  println("El resultado de la integración de Simpson 1/3 es: " + resultado) // 0.7833333333333333

```

### Margen de error:

```scala
  def margenError(valorEsperado: Double, valorObtenido: Double): Double = Math.abs(valorEsperado - valorObtenido)

  val resul2 = margenError(0.785398, integracion(f, a, b))

  println("El margen de error es de: " + resul2) // 0.0020646666666667146
```


