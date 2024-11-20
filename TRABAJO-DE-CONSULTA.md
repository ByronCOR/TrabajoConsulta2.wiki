# 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
```scala
def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={...}
```
## 1. El tipo de dato que devolverá la función integracion
la función integracion devolverá un tipo de dato Double

## 2. ¿Cuáles son los parámetros que recibe la función?
La función integracion toma como parametros: 
* una funcion que recibe un Double y devuelve un Double y dos Doubles


# 2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
## 1.
$$
\int_{3}^{5} (-x^2 + 8x - 12) \, dx \approx 7.33
$$
```scala
def f1(n:Double):Double = -(n*n)+(8*n)-12

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f1, 3, 5)

```
## 2.
$$
\int_{0}^{2} 3x^2 \, dx \approx 8
$$
```scala
def f2(n:Double):Double = 3*(n*n)

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f2,0,2)
```

## 3.
$$
\int_{-1}^{1} (x + 2x^2 − x^3 + 5x^4)  \, dx \approx 3.333
$$
```scala
def f3(n:Double):Double = n + 2*(n*n) − (n*n*n) + 5*(n*n*n*n)

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f3,-1,1)
```
## 4.
$$
\int_{1}^{2} \frac{2x + 1}{x^2 + x} \, dx \approx 1.09861
$$
```scala
def f4(n:Double):Double = ((2*n) + 1)/((n*n) + n)

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f4,1,2)
```
## 5.
$$
\int_{0}^{1} \frac{2x + 1}{x^2 + x}\, dx \approx 1.71828
$$
```scala
def f5(n:Double):Double = Math.exp(n)

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f5,0,1)
```
## 6.
$$
\int_{2}^{3} \frac{1}{\sqrt{x-1}}\, dx \approx  0.828427
$$
```scala
def f6(n:Double):Double = 1/(Math.sqrt(n-1))

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f6,2,3)
```
## 7.
$$
\int_{0}^{1} \frac{1}{1+x^2}\, dx \approx  0.785398
$$
```scala

def f7(n:Double):Double = 1/(1+(n*n))

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
  val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
  val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

integracion(f7,0,1)
```
# 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

$$
|valorEsperado − valorObtenido|
$$
# Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

```scala
def f1(n:Double):Double = -(n*n)+(8*n)-12
def f2(n:Double):Double = 3*(n*n)
def f3(n:Double):Double = n + 2*(n*n) - (n*n*n) + 5*(n*n*n*n)
def f4(n:Double):Double = ((2*n) + 1)/((n*n) + n)
def f5(n:Double):Double = Math.exp(n)
def f6(n:Double):Double = 1/(Math.sqrt(n - 1))
def f7(n:Double):Double = 1/(1+(n*n))

def integracion(f:Double=>Double,intervalo_inf:Double,intervalo_sup:Double):Double={
 val punto_medio:Double = (intervalo_inf + intervalo_sup)/2
 val solucion: Double = (intervalo_sup - intervalo_inf) * (f(intervalo_inf) + 4 * f(punto_medio) + f(intervalo_sup)) / 6
solucion
}

def error(valorEsperado:Double,valorObtenido:Double):Double={
Math.abs(valorEsperado-valorObtenido)
}

val sol1: Double = integracion(f1, 3, 5)
println(error(7.33,sol1))

val sol2: Double = integracion(f2,0,2)
println(error(8,sol2))

val sol3: Double =integracion(f3,-1,1)
println(error(3.333,sol3))

val sol4: Double =integracion(f4,1,2)
println(error(1.09861,sol4))

val sol5: Double =integracion(f5,0,1)
println(error(1.71828,sol5))

val sol6: Double =integracion(f6,2,3)
println(error(0.828427,sol6))

val sol7: Double =integracion(f7,0,1)
println(error(0.785398,sol7))
```