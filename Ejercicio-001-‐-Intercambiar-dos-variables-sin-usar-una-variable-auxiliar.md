> Enlace al [código](https://github.com/davidgimenezs/estructuras-de-datos-y-algoritmos/blob/main/Semana%201/intercambiar-variable.c)

## Con operaciones aritméticas

Si se quieren intercambiar dos variables enteras sin declarar una tercera como auxiliar, una opción válida es utilizar operaciones aritméticas básicas. Este método modifica los valores directamente en memoria, sin necesidad de espacio adicional.

Supongamos que:

```
int a = 5;
int b = 9;
```

Aplicamos el siguiente procedimiento:

1. `a = a + b;`

   ```
   a = 5 + 9 = 14
   // ahora a = 14, b = 9
   ```

2. `b = a - b;`

   ```
   b = 14 - 9 = 5
   // ahora a = 14, b = 5 (b tiene el valor original de a)
   ```

3. `a = a - b;`

   ```
   a = 14 - 5 = 9
   // ahora a = 9 (valor original de b), b = 5
   ```

### Resultado final

Después de ejecutar las tres líneas:

```
a = a + b;
b = a - b;
a = a - b;
```

* `a` contiene el valor original de `b` (9)
* `b` contiene el valor original de `a` (5)

Los valores fueron intercambiados correctamente sin utilizar ninguna variable auxiliar.

## Con operaciones bitwise (XOR)

Otra forma de intercambiar dos variables sin una auxiliar es mediante el operador XOR (`^`), que funciona a nivel de bits. Esta técnica aprovecha las propiedades de la operación XOR:

* Un bit XOR con sí mismo da `0`: `x ^ x = 0`
* Un bit XOR con `0` da el mismo bit: `x ^ 0 = x`
* Y lo más importante para este caso:

  > Si `a = a ^ b`, y luego hacés `b = a ^ b`, entonces `b` se convierte en el valor original de `a`.
  > Luego si hacés `a = a ^ b`, `a` toma el valor original de `b`.

### ¿Por qué funciona?

Supongamos que tenemos:

```
int a = 5;  // en binario: 0101
int b = 9;  // en binario: 1001
```

Ahora aplicamos los pasos:

```
a = a ^ b;
```

Esto da:

```
  0101  (5)
^ 1001  (9)
------------
= 1100  (12) → ahora a = 12
```

```
b = a ^ b;
```

Usamos el nuevo valor de `a` (12) y el viejo valor de `b` (9):

```
  1100  (12)
^ 1001  (9)
------------
= 0101  (5) → ahora b = 5 (valor original de a)
```

```c
a = a ^ b;
```

Ahora usamos el nuevo valor de `a` (12) y el nuevo valor de `b` (5):

```
  1100  (12)
^ 0101  (5)
------------
= 1001  (9) → ahora a = 9 (valor original de b)
```

### Resultado

Al final del proceso:

* `a` contiene el valor original de `b`
* `b` contiene el valor original de `a`

Y todo esto ocurrió sin declarar variables adicionales y sin hacer sumas ni restas.

### Ventajas del método XOR

* **Evita overflow**: no hay riesgo de que una suma exceda el rango de un entero.
* **Bajo nivel y eficiencia**: útil en sistemas embebidos o microcontroladores donde cada byte cuenta.
* **Simbólico**: muestra entendimiento del manejo de bits, lo que puede ser valorado en entrevistas técnicas.