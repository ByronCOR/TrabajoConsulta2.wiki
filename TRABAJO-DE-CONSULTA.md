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


