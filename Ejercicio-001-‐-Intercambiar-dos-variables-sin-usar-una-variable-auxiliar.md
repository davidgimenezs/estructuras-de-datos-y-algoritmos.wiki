## 
¿Alguna vez te preguntaste si se puede cambiar el valor de dos variables sin usar una variable intermedia? Bueno, este pequeño programa en C lo hace posible, y en esta entrada te explico paso a paso cómo.

c
Copiar
Editar
#include<stdio.h>

int main () {
	int a, b;
	
	printf("Ingrese el numero a: ");
	scanf("%d", &a);
	printf("Ingrese el numero b: ");
	scanf("%d", &b);
	
	a = a + b;
	b = a - b;
	a = a - b;

	printf("El nuevo numero a es: %d, y el nuevo numero y: %d", a, b);
	
	return 0;
}
🧠 ¿Qué está pasando acá?
Cuando llegás a esta parte:

c
Copiar
Editar
a = a + b;
b = a - b;
a = a - b;
puede parecer raro al principio, pero funciona porque:

Primero sumás ambos valores y guardás el resultado en a.

Ahora a contiene la suma total de los dos números originales.

Después, le restás a ese total el valor original de b, lo que te deja el valor original de a.

O sea, ya lograste que b tenga el valor original de a.

Por último, hacés lo mismo a la inversa: le restás a la suma total el nuevo b (que es el original a), y te queda el original b en a.

¡Y listo! Los valores se invirtieron sin usar una variable extra.

⚡ Bonus para cerebritos: método bitwise
Si te animás a un nivel más nerd, también podés hacer el intercambio usando operaciones a nivel de bits:

c
Copiar
Editar
a = a ^ b;
b = a ^ b;
a = a ^ b;
¿Y por qué esto funciona?

Porque el operador ^ (XOR) tiene propiedades especiales:

Cualquier número XOR con otro guarda diferencias.

Si hacés XOR otra vez con uno de los originales, podés recuperar el otro.

Además, este método es rapidísimo y evita posibles problemas de overflow con números muy grandes.

💡 Tip: probalo en tu compu y fijate cómo se comporta con diferentes valores, incluso negativos.