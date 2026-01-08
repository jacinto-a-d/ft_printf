*Este proyecto ha sido creado como parte del currículo de 42 por jabad-di.*

# ft_printf

## Descripción

**ft_printf** es un proyecto del currículo de 42 cuyo objetivo es reprogramar la función estándar `printf()` de la biblioteca C (`libc`).  
El resultado es una librería estática llamada **libftprintf.a**, que implementa una versión simplificada de `printf`, respetando estrictamente las funciones autorizadas y las normas del proyecto.

Este proyecto permite profundizar en:
- El uso de funciones variádicas en C
- El análisis y procesamiento de cadenas de formato
- La conversión y representación de distintos tipos de datos
- La escritura directa en salida estándar usando `write`

El prototipo de la función principal es:

```c
int ft_printf(char const *format, ...);
```

### Funcionalidades soportadas
```c
La función ft_printf implementa las siguientes conversiones:

%c → imprime un solo carácter

%s → imprime una cadena de caracteres

%p → imprime un puntero (void *) en formato hexadecimal

%d → imprime un número decimal (base 10)

%i → imprime un entero en base 10

%u → imprime un número decimal sin signo

%x → imprime un número hexadecimal en minúsculas

%X → imprime un número hexadecimal en mayúsculas

%% → imprime el carácter %
```

El comportamiento de ft_printf se compara con el printf() original para verificar su correcta implementación.

# Instrucciones 

## Requisitos

Sistema Unix (Linux o macOS)

Compilador `gcc`

`make`

## Compilación

Para compilar la librería, ejecuta:

`make`

Esto generará el archivo `libftprintf.a` en la raíz del repositorio.

## Reglas del Makefile

El Makefile contiene las siguientes reglas obligatorias:

`make o make all` → compila la librería

`make clean` → elimina los archivos objeto

`make fclean` → elimina los archivos objeto y la librería

`make re` → recompila el proyecto desde cero

## Ejemplo de uso:

Incluye el header correspondiente en tu proyecto:

```c
#include "ft_printf.h"
```
la main de ejemplo
```c
#include "ft_printf.h"

int main(void)
{
	int	ret1;
	int	ret2;

	ret1 = ft_printf("Hello %s!\n", "42");
	ret2 = printf("Hello %s!\n", "42");

	ft_printf("\nComparación de retornos:\n");
	ft_printf("ft_printf retornó: %d\n", ret1);
	ft_printf("printf retornó:    %d\n", ret2);

	ft_printf("\nPruebas de conversiones:\n");
	ft_printf("Char: %c\n", 'A');
	ft_printf("String: %s\n", "libft");
	ft_printf("Pointer: %p\n", &ret1);
	ft_printf("Decimal: %d\n", 42);
	ft_printf("Integer: %i\n", -42);
	ft_printf("Unsigned: %u\n", 42);
	ft_printf("Hex lower: %x\n", 255);
	ft_printf("Hex upper: %X\n", 255);
	ft_printf("Percent: %%\n");

	return (0);
}
```
primero utiliza el comando:
```c
make
```

Y compila enlazando la librería:

```c
cc main.c libftprintf.a
```
ejecuta
```c
./a.out
```

## Nucleo
El núcleo de ft_printf se basa en el uso de macros de <stdarg.h>:

`va_start`

`va_arg`

`va_copy`

`va_end`

Estas permiten acceder a un número variable de argumentos de forma segura y controlada.

## Análisis del formato

El algoritmo recorre la cadena de formato carácter por carácter:

Si el carácter no es `%`, se imprime directamente con write.

Al encontrar `%`, se analiza el carácter siguiente para identificar el tipo de conversión.

Cada conversión se gestiona mediante una función específica.

Se devuelve el número total de caracteres impresos.

No se implementa la gestión de buffers del printf original, tal como exige el proyecto.

## Estructura de datos

No se utilizan estructuras complejas.
La implementación se basa en:

Conversión manual de números a diferentes bases

Uso de bucles o recursividad para la impresión de números

Este enfoque garantiza simplicidad, eficiencia y cumplimiento de las normas de 42.

# Recursos

## Documentación y referencias

man 3 printf

man stdarg

GNU C Library Documentation

## Uso de Inteligencia Artificial

Se ha utilizado Inteligencia Artificial como apoyo para:

Comprender el funcionamiento general de printf

Consultar conceptos teóricos sobre funciones variádicas

Mejorar la claridad y redacción del archivo README

La implementación del código ha sido realizada manualmente por el autor del proyecto.
