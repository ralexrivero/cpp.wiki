# introduccion

## ¿Que es un programa?

Un programa es un conjunto de instrucciones escritas en un lenguaje de programación, diseñadas para realizar una tarea específica en una computadora o dispositivo electrónico.

En el caso de **C++**, un programa se escribe utilizando el lenguaje de programación **C++**, que es un lenguaje de programación de alto nivel y de propósito general. Para escribir un programa en **C++**, se utiliza un editor de texto o un entorno de desarrollo integrado (IDE, por sus siglas en inglés) como Visual Studio Code o Clion.

Un programa en **C++** consta de una serie de instrucciones que son interpretadas y ejecutadas por el sistema operativo y la unidad central de procesamiento (CPU) de la computadora. Las instrucciones se escriben en un archivo de texto, conocido como "código fuente", que es luego compilado por un compilador de **C++** en un archivo ejecutable que la computadora puede entender y ejecutar.

El objetivo principal de un programador es resolver problemas utilizando un lenguaje de programación para desarrollar un algoritmo.

> 💡 *Un programa en **C++** es una serie de instrucciones escritas en lenguaje de programación **C++** que se compilan y ejecutan para realizar una tarea específica en una computadora o dispositivo electrónico.*

## ¿Qué es un algorítmo?

Un algoritmo son los pasos que se deben seguir para resolver un problema. Son un conjunto de instrucciones lógicas y ordenadas diseñadas con el propósito de resolver un problema en concreto.

> *Un algoritmo es una secuencia de pasos bien definidos que se siguen para alcanzar un objetivo determinado*

Los algoritmos son una parte fundamental de la programación, ya que son la base de la solución de problemas a través del código.

Un ejemplo simple de un algoritmo sería una receta de cocina. En una receta de cocina, se sigue una serie de pasos definidos para obtener un resultado específico, en este caso, preparar un plato. Los pasos pueden incluir agregar distintos ingredientes y sus respectivas medidas, mezclarlos en un orden específico, cocinarlos por un tiempo y a una temperatura determinadas y servirlos en un plato de una forma en particular.

En la programación, los algoritmos se utilizan para resolver problemas mediante la aplicación de estructuras de control, operaciones matemáticas y manipulación de datos. En **C++**, los algoritmos se implementan utilizando el lenguaje de programación, a través de *funciones* y *estructuras de control de flujo*, como `if-else`, `while`, `do-while` y `for`.

> 💡 *Un algoritmo es un conjunto de instrucciones lógicas y ordenadas diseñadas para resolver un problema específico. En la programación, los algoritmos son fundamentales para la resolución de problemas y se implementan mediante el uso de estructuras de control y operaciones matemáticas en lenguajes de programación como **C++**.*

## Diagramas de flujo

Una de las formas de representar un algoritmo es mediante diagramas de flujo.

Mediante los **diagramas de flujo** se pueden representar la secuencia de pasos de un **algorítmo**, permitiendo visualizar de forma clara y sencilla su flujo de control. Son una ayuda visual para el diseño, comprensión y comunicación.

Un diagrama de flujo consta de símbolos y flechas que representan las diferentes etapas de un algoritmo y las relaciones entre cada una. Cada símbolo tiene un significado específico y se utiliza para representar una acción o un flujo de control determinado.

### Simbolos

#### `Inicio/Fin`: inicio o el final del algoritmo

```mermaid
flowchart LR
  A((Inicio))
```

#### `Proceso`: operación o tarea que se debe realizar

```mermaid
flowchart LR
  B(Proceso)
```

#### `Decisión`: una condición que se evalúa y que lleva a diferentes ramas del algoritmo

```mermaid
flowchart LR
  C{Decisión}
```

#### `Entrada`: datos que se ingresan al algoritmo

```mermaid
flowchart LR
  D[/Entrada/]
```

#### `Salida`: datos que se obtienen del algoritmo

```mermaid
flowchart LR
  E[\Salida\]
```

#### `Conector`: une los diferentes símbolos del diagrama

```mermaid
flowchart LR
  A --> B
```

Para construir un diagrama de flujo, se sigue una serie de reglas y convenciones, como por ejemplo, el uso de flechas para indicar la dirección del flujo, la utilización de símbolos bien definidos y la organización clara de los diferentes símbolos y ramas del algoritmo.

Es mucho más fácil entender un algoritmo mediante un diagrama de flujo que mediante un texto.

> 💡 *Los diagramas de flujo son una herramienta gráfica que se utiliza para representar la secuencia de pasos de un algoritmo. Permiten visualizar de manera clara y sencilla el flujo de control de un algoritmo y son una ayuda visual para el diseño, la comprensión y la comunicación de algoritmos.*

### Codigo en c++

```cpp
#include <iostream>

using namespace std;

int main()
{
    int a, b, c;
    cout << "Ingrese el primer numero: ";
    cin >> a;
    cout << "Ingrese el segundo numero: ";
    cin >> b;
    cout << "Ingrese el tercer numero: ";
    cin >> c;
    if (a > b && a > c)
    {
        cout << "El numero mayor es: " << a << endl;
    }
    else if (b > a && b > c)
    {
        cout << "El numero mayor es: " << b << endl;
    }
    else
    {
        cout << "El numero mayor es: " << c << endl;
    }
    return 0;
}
```

## Estructura secuencial

La **estructura secuencial** es la forma más simple de estructurar un algoritmo. En esta estructura, las instrucciones se ejecutan una tras otra, en el orden en que se encuentran escritas.

```mermaid
---
title: Estructura secuencial
---
flowchart LR

A((Inicio))-->B
B(Paso 1)-->C
C(Paso 2)-->D
D((Fin))
```

Por ejemplo un algoritmo que calcule el el área de un rectángulo, se puede estructurar de la siguiente forma:

```mermaid
---
title: Area de un rectangulo
---
flowchart LR

A((Inicio))-->B
B(Leer base)-->C
C(Leer altura)-->D
D(Calcular area)-->E
E(Mostrar area)-->F
F((Fin))
```

