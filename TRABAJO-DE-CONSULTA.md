# 1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:

## 1. El tipo de dato que devolverá la función integracion
la funcion delvolvera un tipo de dato Double

## 2. ¿Cuáles son los parámetros que recibe la función?
La función integracion toma cinco parámetros Double
```scala
def integracion(a:Double,b:Double,x0:Double,x1:Double,x2:Double):Double =
  {(b-a)*((x0+(4*x1)+x2)/6)}
```

(a:Double,b:Double,x0:Double,x1:Double,x2:Double)


# 2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.


