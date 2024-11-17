# 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
```scala
def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
```
## 1. El tipo de dato que devolverá la función integracion
la función  integracion devolverá un tipo de dato Double

## 2. ¿Cuáles son los parámetros que recibe la función?
La función integracion toma cinco parámetros Double


# 2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
## 1.
$$
\int_{3}^{5} (-x^2 + 8x - 12) \, dx \approx 7.33
$$
```scala
def ejer1(n:Double):Double = -(n*n)+(8*n)-12

val intervalo_inf:Double = 3
val intervalo_sup:Double = 5
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```
## 2.
$$
\int_{0}^{2} 3x^2 \, dx \approx 8
$$
```scala
def ejer1(n:Double):Double = 3*(n*n)

val intervalo_inf:Double = 0
val intervalo_sup:Double = 2
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```

## 3.
$$
\int_{-1}^{1} (x + 2x^2 − x^3 + 5x^4)  \, dx \approx 3.333
$$
```scala
def ejer1(n:Double):Double = n + 2*(n*n) − (n*n*n) + 5*(n*n*n*n)

val intervalo_inf:Double = -1
val intervalo_sup:Double = 1
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```
## 4.
$$
\int_{1}^{2} \frac{2x + 1}{x^2 + x} \, dx \approx 1.09861
$$
```scala
def ejer1(n:Double):Double = ((2*n) + 1)/((n*n) + n)

val intervalo_inf:Double = 1
val intervalo_sup:Double = 2
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```
## 5.
$$
\int_{0}^{1} \frac{2x + 1}{x^2 + x}\, dx \approx 1.71828
$$
```scala
def ejer1(n:Double):Double = Math.exp(n)

val intervalo_inf:Double = 0
val intervalo_sup:Double = 1
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
{(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```
## 6.
$$
\int_{2}^{3} \frac{1}{\sqrt{x-1}}\, dx \approx  0.828427
$$
```scala
def ejer1(n:Double):Double = 1/(Math.sqrt(n-1))

val intervalo_inf:Double = 2
val intervalo_sup:Double = 3
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
{(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)

```
## 7.
$$
\int_{0}^{1} \frac{1}{1+x^2}\, dx \approx  0.785398
$$
```scala
def ejer1(n:Double):Double = 1/(1+(n*n))

val intervalo_inf:Double = 0
val intervalo_sup:Double = 1
val intervalo:(Double,Double)=>Double = (a:Double,b:Double)=>(a+b)/2

val x0:Double= ejer1(intervalo_inf)
val x1:Double= ejer1(intervalo(intervalo_inf,intervalo_sup))
val x2:Double= ejer1(intervalo_sup)

def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
{(b-a)*((x0+(4*x1)+x2)/6)}
val solucion:Double = integracion(intervalo_inf,intervalo_sup,x0,x1,x2)
```
# 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así: