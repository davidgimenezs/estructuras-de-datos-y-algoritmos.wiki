Si se quieren intercambiar dos variables enteras sin declarar una tercera como auxiliar, una opción válida es utilizar operaciones aritméticas básicas. Este método permite modificar los valores de ambas variables directamente en memoria, sin necesidad de espacio adicional.

```c
a = a + b;
b = a - b;
a = a - b;
```

### Paso a paso

1. ```c
a = a + b;
```
   Se almacena la suma de los dos valores originales en `a`.

2. `b = a - b;`
   Como `a` ahora contiene `a + b`, al restarle el valor original de `b`, el resultado es el valor original de `a`. Ese resultado se guarda en `b`.

3. `a = a - b;`
   Finalmente, al restar a la suma original (`a + b`) el nuevo valor de `b` (que ya es el original de `a`), se obtiene el valor original de `b`, que se asigna a `a`.

Este procedimiento garantiza que los valores de `a` y `b` queden intercambiados, sin utilizar variables adicionales.

---

### Alternativa con operaciones bitwise (XOR)

Otra forma de lograr el mismo resultado es mediante el uso del operador bit a bit XOR (`^`). Esta técnica se basa en propiedades lógicas del operador XOR que permiten codificar y recuperar información con reversibilidad:

```c
a = a ^ b;
b = a ^ b;
a = a ^ b;
```

Este método es útil porque:

* No depende de sumas ni restas, por lo que evita posibles errores por overflow.
* No requiere espacio extra.
* Es eficiente y puede ser más rápido en algunos contextos de bajo nivel o sistemas embebidos.

---

Si querés continuar con otras estrategias o casos relacionados, podés volver al [[índice general del repositorio](https://chatgpt.com/)](../) o seguir con la siguiente entrada teórica.