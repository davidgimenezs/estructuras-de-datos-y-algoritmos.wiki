> Enlace al código [Ejercicio 002 ‐ Mostrar en pantalla solo el dígito más a la derecha de la suma de dos números](https://github.com/davidgimenezs/estructuras-de-datos-y-algoritmos/wiki/Ejercicio-002-%E2%80%90-Mostrar-en-pantalla-solo-el-d%C3%ADgito-m%C3%A1s-a-la-derecha-de-la-suma-de-dos-n%C3%BAmeros)

Este algoritmo resuelve un problema común: obtener el dígito más a la derecha (unidades) del resultado de sumar dos números enteros positivos.

## El enfoque directo

La solución más directa utiliza una variable temporal para almacenar la suma y luego aplica el operador módulo (`%`) para extraer el último dígito:

```
// Después de leer a y b...
suma = a + b;
ultimo_digito = suma % 10;
```

### ¿Cómo funciona el módulo 10?

El operador `%` devuelve el resto de una división. Cuando dividimos cualquier número por 10, el resto siempre será el dígito de las unidades:

* `347 % 10 = 7` (porque 347 ÷ 10 = 34 resto 7)
* `1258 % 10 = 8` (porque 1258 ÷ 10 = 125 resto 8)
* `20 % 10 = 0` (porque 20 ÷ 10 = 2 resto 0)

Supongamos que el usuario ingresa:

```
a = 67
b = 28
```

Aplicamos las operaciones:

1. `suma = a + b;`
   ```
   suma = 67 + 28 = 95
   // ahora suma = 95
   ```

2. `ultimo_digito = suma % 10;`
   ```
   ultimo_digito = 95 % 10 = 5
   // ahora ultimo_digito = 5
   ```

El programa mostrará: `"El ultimo digito de la suma 95 es: 5"`

### ¿Por qué funciona?

El módulo 10 es la operación matemática perfecta para extraer dígitos individuales porque:

* Todo número se puede expresar como `número = (dígitos_anteriores × 10) + último_dígito`, que son potencias de 10 si se presta atención.
* Por ejemplo: `9524 = (9 × 1000) + (5*100) + (2*10) + 4` (que en potencias de 10 es: `9524 = (9 × 10^3) + (5*10^2) + (2*10^1) + (4*10^0)`)
* Al hacer `9524 % 10`, obtenemos exactamente ese último dígito que "sobra" después de quitar todos los grupos de 10

Esta técnica es fundamental en muchos algoritmos que procesan dígitos individualmente, como validación de números de tarjetas de crédito o conversión de bases numéricas.