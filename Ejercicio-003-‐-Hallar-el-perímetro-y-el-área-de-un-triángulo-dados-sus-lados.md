> Enlace al [código](https://github.com/davidgimenezs/estructuras-de-datos-y-algoritmos/blob/main/Semana%201/perimetro-area.c)

Este algoritmo calcula correctamente el área y perímetro de un triángulo, pero con un enfoque más riguroso que el típico ejercicio académico. En lugar de asumir que los valores ingresados forman un triángulo válido, primero valida si es geométricamente posible.

### El problema con el enfoque tradicional

Muchos ejercicios de programación básica piden calcular el área de un triángulo usando `A = (base × altura) / 2`, pero esto presenta varios problemas:

* Solo funciona si conocés la base y altura específicamente
* No valida si los tres lados pueden formar realmente un triángulo
* Ignora casos donde los valores son inválidos

### La solución: Fórmula de Herón + Validación

Este código implementa un enfoque más completo:

```c
// Primero validamos con la desigualdad triangular
if (lado_a + lado_b > lado_c && lado_a + lado_c > lado_b && lado_b + lado_c > lado_a) {
    // Calculamos perímetro
    perimetro = lado_a + lado_b + lado_c;
    
    // Calculamos semi-perímetro
    perimetro = perimetro / 2;  // Ahora perimetro es el semi-perímetro
    
    // Aplicamos fórmula de Herón
    area = sqrt(perimetro * (perimetro - lado_a) * (perimetro - lado_b) * (perimetro - lado_c));
}
```

### ¿Qué es la desigualdad triangular?

Para que tres segmentos puedan formar un triángulo, deben cumplir que **la suma de dos lados cualquiera siempre sea mayor al tercer lado**:

* `a + b > c`
* `a + c > b` 
* `b + c > a`

Si alguna de estas condiciones falla, es imposible cerrar el triángulo.

### Ejemplo: caso válido

Con los lados:
```
lado_a = 3
lado_b = 4  
lado_c = 5
```

Verificamos:
* `3 + 4 = 7 > 5` ✓
* `3 + 5 = 8 > 4` ✓
* `4 + 5 = 9 > 3` ✓

Es un triángulo válido. Aplicamos Herón:

1. `perimetro = 3 + 4 + 5 = 12`
2. `semi_perimetro = 12 / 2 = 6`
3. `area = √(6 × (6-3) × (6-4) × (6-5)) = √(6 × 3 × 2 × 1) = √36 = 6`

### Ejemplo: caso inválido

Con los lados:
```
lado_a = 1
lado_b = 2
lado_c = 5
```

Verificamos:
* `1 + 2 = 3 < 5` ✗

No cumple la desigualdad triangular, por lo que el programa correctamente informa que no es un triángulo.

### La fórmula de Herón explicada

La fórmula de Herón permite calcular el área de cualquier triángulo conociendo solo sus tres lados:

> **A = √[s × (s-a) × (s-b) × (s-c)]**
> 
> Donde `s` es el semi-perímetro: `s = (a + b + c) / 2`

Esta fórmula funciona para **cualquier tipo de triángulo** (equilátero, isósceles, escaleno), no solo para triángulos rectángulos como la fórmula base × altura / 2.